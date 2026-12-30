---
title: "UD06 · Teoría"
weight: 1
bookToc: true
---

# UD06 · Enrutamiento dinámico

## Resumen del tema

Con tres sedes, escribir {{< g "rutaestatica" "rutas estáticas" >}} es asumible; con treinta, es imposible y, peor aún, la red no reacciona sola si cae un enlace. Los **protocolos de {{< g "dinamico" "enrutamiento dinámico" >}}** permiten que los {{< g "router" "routers" >}} **se cuenten unos a otros qué redes conocen**, construyan sus tablas solos y las corrijan cuando algo cambia. Antes de configurarlos hay que saber repartir bien las direcciones: con **{{< g "vlsm" "VLSM" >}}** se crean subredes de tamaños distintos sin desperdiciar, y con **{{< g "cidr" "CIDR" >}}** se agrupan redes para anunciar menos rutas. En esta unidad configuras **{{< g "rip" "RIP" >}}** (vector distancia) y **{{< g "ospf" "OSPF" >}}** (estado de enlace), los diagnosticas y propagas con OSPF la ruta por defecto hacia Internet.

{{< ra "RA6" >}}

> [!TIP]
> **Desde cero.** Un protocolo de **vector distancia** es como preguntar el camino por la calle: cada vecino te dice «a Sueca hay 3 calles por aquí» y tú te fías. Uno de **estado de enlace** es como tener **el mapa completo** de la ciudad: cada router conoce todas las calles y calcula él mismo el camino más corto.

### Objetivos de aprendizaje

- Valorar la necesidad de las máscaras de longitud variable y dividir una red con VLSM.
- Agrupar redes con CIDR y calcular rutas resumidas.
- Explicar el funcionamiento de los protocolos de vector distancia y de estado de enlace.
- Configurar y diagnosticar RIPv1 y RIPv2.
- Habilitar y configurar OSPF de área única.
- Establecer y propagar una ruta por defecto con OSPF.

---

## 1. VLSM: subredes de tamaños distintos

En la UD02 dividiste redes en **subredes iguales**. Pero Hortanova necesita una red de 100 equipos (wifi), otra de 50, varias de 10 a 25 y enlaces punto a punto de solo **2**. Con subredes iguales de /25 (126 hosts) para todo, cada enlace serie desperdiciaría 124 direcciones y no cabría todo en el bloque `10.20.0.0/23`.

**VLSM** (*Variable Length Subnet Mask*) aplica máscaras distintas a cada subred, dividiendo **una subred ya dividida**. El método:

1. Ordena las redes de **mayor a menor** número de hosts.
2. Para cada una, elige el **prefijo más pequeño** que cumpla 2<sup>h</sup> − 2 ≥ hosts.
3. Asígnalas **consecutivamente**, empezando por la mayor, siempre en una frontera de su tamaño.

| Red | Hosts | Bits de host | Prefijo | Tamaño del bloque |
|---|--:|--:|---|--:|
| Wifi | 100 | 7 | /25 | 128 |
| Administración | 50 | 6 | /26 | 64 |
| Almacén | 25 | 5 | /27 | 32 |
| Sueca | 20 | 5 | /27 | 32 |
| Servidores, gestión, València | 10 | 4 | /28 | 16 |
| Enlaces WAN | 2 | 2 | /30 | 4 |

El resultado es el [plan de referencia del proyecto](/guia/proyecto-hortanova/#plan-de-referencia): todo cabe en `10.20.0.0/23` y aún sobran casi 200 direcciones para crecer.

```mermaid
flowchart LR
    A["10.20.0.0/23<br/>512 direcciones"] --> B["10.20.0.0/24"]
    A --> C["10.20.1.0/24"]
    B --> B1["/25 wifi<br/>.0-.127"]
    B --> B2["/26 admin<br/>.128-.191"]
    B --> B3["/27 almacén<br/>.192-.223"]
    B --> B4["/27 Sueca<br/>.224-.255"]
    C --> C1["/28 servidores · /28 gestión<br/>/28 València"]
    C --> C2["/30 enlaces<br/>.48 · .52 · .56 · .60"]
    C --> C3["libre<br/>.64-.255"]
```

> [!WARNING]
> VLSM exige un protocolo **sin clase** (*classless*), que envíe la **máscara** junto con cada ruta: RIPv2, OSPF, EIGRP. Un protocolo **con clase** como RIPv1 no envía máscaras y supone la de la clase (/8, /16, /24), así que con VLSM se equivoca.

{{< animacion titulo="VLSM: cada subred, del tamaño que necesita" alto="240" >}}
nodos:
  - {id: tot, x: 320, y: 40, t: "10.20.0.0/23 · 512 direcciones", w: 600, h: 36, c: 4}
  - {id: s1, x: 125, y: 110, t: "10.20.0.0/24", sub: "Alzira · 200 equipos", w: 230, h: 44, c: 1}
  - {id: s2, x: 345, y: 110, t: "10.20.1.0/25", sub: "Sueca · 100", w: 190, h: 44, c: 2}
  - {id: s3, x: 545, y: 110, t: "10.20.1.128/26", sub: "València · 50", w: 150, h: 44, c: 3}
  - {id: s4, x: 400, y: 170, t: "10.20.1.192/30", sub: "enlace 1 (2 usables)", w: 130, h: 40, c: 5}
  - {id: s5, x: 540, y: 170, t: "10.20.1.196/30", sub: "enlace 2 (2 usables)", w: 130, h: 40, c: 5}
  - {id: tx, x: 320, y: 220, t: "", forma: texto, w: 600, h: 20}
pasos:
  - texto: "Tenemos un bloque `10.20.0.0/23` (512 direcciones) y sedes de distintos tamaños. Con subredes iguales, **sobrarían o faltarían** direcciones."
    mostrar: [tot, tx]
    cambiar: {tx: "Ordena las redes de mayor a menor y reparte"}
  - texto: "Primero la **más grande**: Alzira necesita 200 → una `/24` (254 usables)."
    mostrar: [s1]
    cambiar: {tx: "Quedan 256 direcciones: 10.20.1.0 – 10.20.1.255"}
    resaltar: [s1]
  - texto: "Sueca necesita 100 → una `/25` (126 usables), justo detrás."
    mostrar: [s2]
    cambiar: {tx: "Quedan 128: 10.20.1.128 – 10.20.1.255"}
    resaltar: [s2]
  - texto: "València necesita 50 → una `/26` (62 usables)."
    mostrar: [s3]
    cambiar: {tx: "Quedan 64: 10.20.1.192 – 10.20.1.255"}
    resaltar: [s3]
  - texto: "Los enlaces punto a punto entre routers solo necesitan 2 direcciones → `/30` (2 usables). Se aprovecha todo el bloque, **sin solaparse**."
    mostrar: [s4, s5]
    cambiar: {tx: "Quedan 56 direcciones libres para crecer"}
    resaltar: [s4, s5]
{{< /animacion >}}

> [!TIP]
> **Comprueba tu reparto sin calculadora.** Escribe en una lista la primera y la última dirección de cada subred. Si una empieza antes de que acabe la anterior, se solapan.

{{< practicas "ud06-enrutamiento/ud06-teoria#1" >}}

## 2. CIDR: agrupar redes

**CIDR** (*Classless Inter-Domain Routing*, 1993) eliminó las clases y permite cualquier prefijo. Además de VLSM, permite **agrupar** varias redes contiguas en una sola ruta (**superred** o **ruta resumida**), lo que reduce las tablas de rutas: en Internet, sin CIDR, las tablas serían inmanejables.

**Cómo se calcula un resumen:** se escriben las redes en {{< g "binario" "binario" >}} y se cuentan los **bits comunes** de la izquierda.

| Red | Tercer octeto en binario |
|---|---|
| `172.16.8.0/24` | 0000 **1**000 |
| `172.16.9.0/24` | 0000 **1**001 |
| `172.16.10.0/24` | 0000 **1**010 |
| `172.16.11.0/24` | 0000 **1**011 |

Coinciden los 8 + 8 + **6** primeros bits → **`172.16.8.0/22`**. Una sola ruta sustituye a cuatro.

{{< ilustra id="ud06-resumen" alt="Las redes 172.16.8.0/24, 172.16.9.0/24, 172.16.10.0/24 y 172.16.11.0/24 llegan a un router que anuncia una sola ruta, 172.16.8.0/22. En el tercer octeto coinciden los seis primeros bits, 000010, y cambian los dos últimos." pie="Los bits que no cambian marcan el prefijo del resumen." >}}

Para Hortanova, el operador y las otras sedes solo necesitan saber que **`10.20.0.0/23`** está detrás de R-ALZ (en la práctica, Sueca y València tienen sus redes dentro, así que se resume con cuidado). Los resúmenes se configuran como ruta estática (`ip route 10.20.0.0 255.255.254.0 …`) o en el protocolo de enrutamiento.

> [!CAUTION]
> Un resumen **demasiado amplio** puede incluir redes que no están detrás de ese router y atraer tráfico que luego se pierde. Resume solo bloques que de verdad son contiguos y tuyos.

{{< practicas "ud06-enrutamiento/ud06-teoria#2" >}}

## 3. Enrutamiento estático frente a dinámico

| | Estático | Dinámico |
|---|---|---|
| Configuración | A mano, red por red | Se activa el protocolo y se anuncian las redes |
| Adaptación a fallos | No (salvo rutas flotantes) | Automática |
| Consumo | Nada de CPU ni de ancho de banda | Mensajes periódicos o por cambios, CPU y memoria |
| Seguridad | Alta: nadie inyecta rutas | Hay que autenticar a los vecinos |
| Escala | Redes pequeñas o rutas puntuales (por defecto, flotantes) | Redes medianas y grandes |

### 3.1 Conceptos clave

- **Convergencia:** el momento en que todos los routers tienen una visión coherente de la red. Cuanto antes converja tras un cambio, menos paquetes se pierden.
- **Métrica:** el «coste» con el que un protocolo compara caminos: saltos en RIP, coste según el ancho de banda en OSPF.
- **Sistema autónomo (AS):** conjunto de redes bajo una misma administración. Dentro se usan protocolos **interiores (IGP)**: RIP, OSPF, EIGRP, IS-IS. Entre sistemas autónomos, el protocolo **exterior (EGP)** de Internet es **BGP**.
- **Con clase** (RIPv1) frente a **sin clase** (RIPv2, OSPF): si envían o no la máscara.

### 3.2 Tipos de protocolo interior

{{< ilustra id="ud06-rumor-mapa" alt="A la izquierda, vector distancia: R3 le dice a R2 que la red X está a 1 salto y R2 le dice a R1 que por él está a 2 saltos; R1 solo sabe lo que le cuentan. A la derecha, estado de enlace: R1, R2 y R3 tienen el mismo mapa completo y calculan el camino." pie="Vector distancia es preguntar el camino a un vecino. Estado de enlace es llevar el mapa." >}}

| | Vector distancia | Estado de enlace |
|---|---|---|
| Qué conoce cada router | Lo que le cuentan sus vecinos («rumores») | El mapa completo de su área |
| Qué envía | Su tabla de rutas, periódicamente | Pequeños anuncios del estado de sus enlaces (LSA), solo cuando cambian |
| Algoritmo | Bellman-Ford | **SPF** de Dijkstra |
| Convergencia | Lenta | Rápida |
| Recursos | Pocos | Más memoria y CPU |
| Ejemplos | RIPv1, RIPv2, (EIGRP es avanzado de vector distancia) | OSPF, IS-IS |

{{< practicas "ud06-enrutamiento/ud06-teoria#3" >}}

## 4. Vector distancia y sus bucles

Un router de vector distancia solo sabe **la distancia** ({{< g "metrica" "métrica" >}}) y **la dirección** (vecino) de cada red. Si una red cae, la mala noticia viaja despacio y pueden formarse **bucles**: R1 cree que R2 sabe llegar y R2 cree que R1 sabe, y la métrica sube y sube (**cuenta hasta el infinito**). Las defensas son:

| Mecanismo | Qué hace |
|---|---|
| **Métrica máxima** | En RIP, 16 saltos = inalcanzable. La cuenta hasta el infinito termina en 16 |
| **Horizonte dividido** (*split horizon*) | No anunciar una ruta por la interfaz por la que se aprendió |
| **Envenenamiento de ruta** (*route poisoning*) | Anunciar enseguida una red caída con métrica 16 |
| **Envenenamiento en reversa** (*poison reverse*) | Devolver la ruta envenenada al que la anunció |
| **Temporizadores de espera** (*hold-down*) | Ignorar durante un tiempo información dudosa sobre una ruta que acaba de caer |
| **Actualizaciones desencadenadas** | Avisar en cuanto hay un cambio, sin esperar al siguiente envío periódico |

## 5. RIP

**RIP** (*Routing Information Protocol*) es el protocolo de enrutamiento más antiguo y sencillo: métrica en **saltos**, máximo **15** (16 = inalcanzable), envía su tabla **cada 30 segundos**, AD **120**.

| | RIPv1 | RIPv2 |
|---|---|---|
| Clase | **Con clase**: no envía máscara | **Sin clase**: envía máscara (VLSM y CIDR) |
| Envío | Difusión `255.255.255.255` | Multidifusión **`224.0.0.9`** |
| Autenticación | No | Sí (MD5) |
| Resumen automático | Siempre | Activado por defecto; se desactiva con `no auto-summary` |
| IPv6 | — | Versión aparte: **RIPng** |

### 5.1 Configuración

```text
R-ALZ(config)# router rip
R-ALZ(config-router)# version 2
R-ALZ(config-router)# no auto-summary          ! imprescindible con VLSM y redes discontinuas
R-ALZ(config-router)# network 10.0.0.0         ! RIP solo admite redes con clase en network
R-ALZ(config-router)# passive-interface g0/0   ! no enviar anuncios hacia la LAN (sí se anuncia la red)
R-ALZ(config-router)# default-information originate   ! anunciar la ruta por defecto
```

El comando `network` hace dos cosas: **activa RIP** en las interfaces cuya IP está dentro de esa red y **anuncia** esas redes. Con `network 10.0.0.0` se activan todas las interfaces de Hortanova.

### 5.2 Diagnóstico

```text
R-ALZ# show ip protocols            ! versión, redes, interfaces pasivas, vecinos, temporizadores
R-ALZ# show ip route rip            ! rutas aprendidas: R 10.20.0.224/27 [120/1] via 10.20.1.50
R-ALZ# show ip rip database
R-ALZ# debug ip rip                 ! ver los anuncios enviados y recibidos
R-ALZ# clear ip route *
```

Fallos típicos: versiones distintas en cada router (v1 y v2 no se entienden por defecto), `network` que no cubre una interfaz, interfaz pasiva donde hay un vecino, `auto-summary` activo con redes discontinuas, o más de 15 saltos.

{{< practicas "ud06-enrutamiento/ud06-teoria#5" >}}

## 6. OSPF

**OSPF** (*Open Shortest Path First*) es el protocolo interior abierto más usado en empresas. Es de **estado de enlace**, sin clase, converge rápido, no tiene límite de saltos, usa como métrica un **coste** basado en el ancho de banda y tiene AD **110**.

### 6.1 Cómo funciona

```mermaid
sequenceDiagram
    participant A as R-ALZ
    participant B as R-SUE
    A->>B: Hello (224.0.0.5) cada 10 s
    B->>A: Hello: ya somos vecinos (2-Way)
    A->>B: DBD: resumen de mi base de datos
    B->>A: LSR: mándame los LSA que me faltan
    A->>B: LSU con los LSA
    B->>A: LSAck
    Note over A,B: Full: misma base de datos (LSDB).<br/>Cada uno ejecuta SPF y calcula su tabla de rutas
```

1. **Vecinos:** los routers se descubren con paquetes **Hello** (multidifusión `224.0.0.5`). Para ser vecinos deben coincidir el **área**, la **red y máscara** del enlace, los temporizadores **Hello** (10 s) y **Dead** (40 s) y la autenticación.
2. **Base de datos:** se intercambian sus **LSA** (anuncios de estado de enlace) hasta tener todos la misma **LSDB**: el mapa del área.
3. **SPF:** cada router aplica el algoritmo de **Dijkstra** y calcula el árbol de caminos más cortos con él como raíz.
4. **Mantenimiento:** solo se envían LSA cuando algo cambia (y se refrescan cada 30 minutos).

En redes con varios routers en el mismo segmento ({{< g "ethernet" "Ethernet" >}}) se elige un **DR** (router designado) y un **BDR** de reserva, para que todos hablen con el DR y no todos con todos. Gana la mayor **prioridad** de interfaz y, a igualdad, el mayor **router ID**.

### 6.2 Coste y router ID

**Coste** = ancho de banda de referencia / ancho de banda de la interfaz. Con la referencia por defecto (100 Mb/s), FastEthernet y GigabitEthernet valen **1**: no se distinguen. Por eso se sube la referencia en todos los routers:

```text
R-ALZ(config-router)# auto-cost reference-bandwidth 10000    ! 10 Gb/s: Gi = 10, Fa = 100, serie 1,5 Mb/s ≈ 6476
```

El **router ID** (identificador de 32 bits con forma de IP) se elige así: el configurado con `router-id`; si no, la IP más alta de una interfaz *loopback*; si no, la IP más alta de una interfaz activa. Conviene fijarlo.

### 6.3 Áreas

OSPF divide las redes grandes en **áreas** para limitar el tamaño de la LSDB. Todas las áreas se unen al **área 0** (*backbone*). En redes como la de Hortanova basta con **OSPF de área única** (todo en el área 0).

### 6.4 Configuración

```text
R-ALZ(config)# router ospf 1                          ! 1 = número de proceso, local
R-ALZ(config-router)# router-id 1.1.1.1
R-ALZ(config-router)# auto-cost reference-bandwidth 10000
R-ALZ(config-router)# network 10.20.0.0 0.0.1.255 area 0     ! máscara COMODÍN
R-ALZ(config-router)# passive-interface g0/0
R-ALZ(config)# interface s0/0/0
R-ALZ(config-if)# ip ospf cost 50                     ! (opcional) forzar el coste de un enlace
```

También se puede activar OSPF **directamente en la interfaz**, más claro y preciso:

```text
R-ALZ(config)# interface s0/0/0
R-ALZ(config-if)# ip ospf 1 area 0
```

### 6.5 Ruta por defecto en OSPF

El router que tiene la salida a Internet (R-ALZ, con su ruta estática hacia el operador) la **anuncia** al resto, que la aprenden como **O\*E2**:

```text
R-ALZ(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.1
R-ALZ(config)# router ospf 1
R-ALZ(config-router)# default-information originate
```

```text
R-SUE# show ip route
Gateway of last resort is 10.20.1.49 to network 0.0.0.0
O*E2  0.0.0.0/0 [110/1] via 10.20.1.49, Serial0/0/0
```

Si se añade `always`, se anuncia aunque el propio router no tenga ruta por defecto (con cuidado: puede atraer tráfico a un agujero negro).

### 6.6 Diagnóstico de OSPF

| Comando | Qué mirar |
|---|---|
| `show ip ospf neighbor` | Cada vecino debe estar en **FULL** (o 2WAY/DROTHER entre routers no DR). Si no aparece, no hay adyacencia |
| `show ip ospf interface brief` | En qué interfaces corre OSPF, su área, su coste y su papel (DR, BDR, P2P) |
| `show ip protocols` | Router ID, redes, interfaces pasivas, distancia |
| `show ip route ospf` | Rutas `O` aprendidas y su coste |
| `show ip ospf database` | La LSDB |
| `debug ip ospf adj` | Por qué no se forma una adyacencia (área, máscara, temporizadores) |

Fallos típicos: área o máscara distinta en un enlace, temporizadores Hello/Dead distintos, interfaz pasiva donde hay un vecino, router ID duplicado o una {{< g "acl" "ACL" >}} que bloquea `224.0.0.5`.

### 6.7 OSPF fuera de Cisco

OSPF es un **estándar abierto** (RFC 2328, y OSPFv3 para {{< g "ipv6" "IPv6" >}} en el RFC 5340). En Linux lo implementa **FRRouting**, con una sintaxis casi igual a la del {{< g "ios" "IOS" >}}:

```text
router ospf
 ospf router-id 4.4.4.4
 network 10.20.1.64/30 area 0
 passive-interface eth1
```

> [!WARNING]
> **Error típico:** poner la máscara normal en `network` de OSPF. Se usa la máscara comodín: `network 10.20.1.0 0.0.0.255 area 0`.

{{< practicas "ud06-enrutamiento/ud06-teoria#6" >}}

## Autoevaluación

{{< quiz >}}
- q: "Necesitas una subred para 60 hosts. ¿Qué prefijo es el más ajustado?"
  options: ["/25", "/26", "/27", "/28"]
  answer: 1
  explain: "/26 da 2^6 − 2 = 62 hosts; /27 se queda en 30."
- q: "¿Cuál es el resumen más ajustado de 192.168.4.0/24, 192.168.5.0/24, 192.168.6.0/24 y 192.168.7.0/24?"
  options: ["192.168.0.0/16", "192.168.4.0/22", "192.168.4.0/23", "192.168.4.0/21"]
  answer: 1
  explain: "4-7 en binario comparten los 6 primeros bits del tercer octeto: 8 + 8 + 6 = /22."
- q: "¿Por qué RIPv1 no sirve para la red de Hortanova?"
  options: ["Porque es de Cisco", "Porque no envía la máscara y no admite VLSM", "Porque solo funciona en serie", "Porque usa coste en lugar de saltos"]
  answer: 1
  explain: "RIPv1 es con clase: supone la máscara /8 para 10.x.x.x y no distingue las subredes VLSM."
- q: "Dos routers OSPF conectados no se hacen vecinos. Uno tiene el enlace en el área 0 y el otro en el área 1. ¿Qué pasa?"
  options: ["Se hacen vecinos igualmente", "No forman adyacencia: el área debe coincidir en el enlace", "Se elige DR", "Se usa RIP"]
  answer: 1
  explain: "Área, red/máscara, Hello/Dead y autenticación deben coincidir para formar la adyacencia."
- q: "Con la referencia de ancho de banda por defecto, ¿qué coste OSPF tienen FastEthernet y GigabitEthernet?"
  options: ["10 y 1", "1 y 1", "100 y 10", "19 y 4"]
  answer: 1
  explain: "100 Mb/s / 100 Mb/s = 1 y para Gigabit el resultado se redondea a 1: por eso se sube auto-cost reference-bandwidth."
- q: "¿Qué comando hace que R-ALZ anuncie por OSPF su ruta por defecto al resto de routers?"
  options: ["network 0.0.0.0 area 0", "default-information originate", "redistribute static", "ip default-network"]
  answer: 1
  explain: "default-information originate inyecta la 0.0.0.0/0 en OSPF si el router tiene una ruta por defecto."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud06-enrutamiento/ud06-juego/): quiz, parejas y caza de errores.
