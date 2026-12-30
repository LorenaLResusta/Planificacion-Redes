---
title: "UD04 · Teoría"
weight: 1
bookToc: true
---

# UD04 · Routers: funciones básicas

## Resumen del tema

Un **{{< g "router" "router" >}}** (encaminador) une **redes distintas** y decide, paquete a paquete, por qué interfaz debe salir cada uno para acercarse a su destino. Para ello consulta su **{{< g "tablarutas" "tabla de rutas" >}}**, que se llena con las redes que tiene conectadas, con las **{{< g "rutaestatica" "rutas estáticas" >}}** que escribe el administrador y con las que aprende de otros routers (UD06). Además de encaminar, un router de empresa suele **repartir direcciones por {{< g "dhcp" "DHCP" >}}** y **filtrar tráfico** con {{< g "acl" "listas de control de acceso" >}}. En esta unidad configuras todo eso en un router Cisco.

{{< ra "RA4" >}}

> [!TIP]
> **Desde cero.** La tabla de rutas es como los carteles de una rotonda: «Valencia → 2.ª salida», «Sueca → 3.ª salida», «Resto de destinos → 1.ª salida». El router no conoce el camino completo; solo sabe **la siguiente salida** para cada destino.

### Objetivos de aprendizaje

- Identificar los componentes de un router, sus LED y su secuencia de arranque.
- Acceder al router y aplicar la configuración básica.
- Gestionar los archivos de configuración y recuperar el acceso perdido.
- Configurar rutas estáticas, por defecto y flotantes.
- Diagnosticar problemas de encaminamiento con los comandos del {{< g "ios" "IOS" >}}.
- Configurar el router como servidor DHCP.
- Describir y configurar el filtrado de tráfico con ACL.

---

## 1. Funciones y componentes

Un router hace dos trabajos:

1. **Determinar el camino:** buscar en su tabla de rutas la entrada que mejor coincide con la IP de destino.
2. **Reenviar (conmutar) el paquete:** desencapsular la trama, decrementar el **TTL**, recalcular la suma de comprobación y encapsular el paquete en una nueva trama para la interfaz de salida.

| Componente | Qué guarda o hace |
|---|---|
| **CPU** | Ejecuta el IOS y los protocolos |
| **ROM** | Programa de arranque (*bootstrap*), diagnósticos POST y **ROMMON** (modo de recuperación) |
| **Flash** | La imagen del IOS |
| **NVRAM** | La **startup-config** y el **registro de configuración** |
| **RAM** | IOS en ejecución, **running-config**, tabla de rutas, caché ARP, búferes |
| **Interfaces** | LAN (GigabitEthernet), WAN (serie, DSL, fibra SFP), consola y AUX |

{{< ilustra id="ud04-memorias" alt="Memorias de un router. Se conservan sin corriente la ROM, con el arranque; la Flash, con la imagen del IOS; y la NVRAM, con la startup-config. La RAM se borra al apagar y guarda el IOS en ejecución, la running-config, las rutas y la caché ARP. La orden copy running-config startup-config guarda de la RAM a la NVRAM." pie="Lo que está en el recuadro rojo desaparece al apagar. Por eso hay que guardar." >}}

### 1.1 LED de un router ISR

| LED | Significado |
|---|---|
| **SYS / PWR** | Verde fijo: funciona. Parpadeando: arrancando o en ROMMON. Ámbar: fallo |
| **ACT** | Parpadea con actividad en los buses del sistema |
| **LINK (S/L)** de cada interfaz | Verde: enlace. Parpadeando: tráfico. Apagado: sin enlace |
| **SPEED** | Indica 10/100/1000 según el modelo |
| **CF / Flash** | Acceso a la tarjeta de memoria: **no la extraigas** mientras parpadea |

{{< practicas "ud04-routers/ud04-teoria#1" >}}

## 2. Secuencia de arranque

```mermaid
flowchart TB
    A["1. POST<br/>(ROM): prueba del hardware"] --> B["2. Bootstrap<br/>(ROM): lee el registro de configuración"]
    B --> C["3. Localiza y carga el IOS<br/>flash → TFTP → ROMMON"]
    C --> D["4. Localiza la configuración<br/>startup-config de NVRAM"]
    D -->|existe| E["Router con su configuración"]
    D -->|no existe| F["Diálogo de configuración inicial<br/>(setup)"]
```

El **registro de configuración** decide qué hacer al arrancar: `0x2102` es el normal (carga el IOS de la flash y la {{< g "runningconfig" "startup-config" >}}); `0x2142` **ignora la startup-config** (se usa para recuperar contraseñas). Se ve al final de `show version`.

{{< practicas "ud04-routers/ud04-teoria#2" >}}

## 3. Acceso y configuración básica

Se accede exactamente igual que a un conmutador (UD03): **consola** para empezar, **SSH** para administrar, Telnet nunca. La configuración básica también es la misma; lo nuevo son las **interfaces con IP**, que en un router vienen **apagadas**.

```text
Router(config)# hostname R-ALZ
R-ALZ(config)# enable secret clase
R-ALZ(config)# service password-encryption
R-ALZ(config)# no ip domain-lookup
R-ALZ(config)# banner motd #Acceso solo para personal autorizado de Hortanova#
R-ALZ(config)# interface g0/0
R-ALZ(config-if)# description LAN administracion
R-ALZ(config-if)# ip address 10.20.0.129 255.255.255.192
R-ALZ(config-if)# ipv6 address 2001:db8:20:10::1/64
R-ALZ(config-if)# no shutdown
R-ALZ(config-if)# interface s0/0/0
R-ALZ(config-if)# description Enlace con R-SUE
R-ALZ(config-if)# ip address 10.20.1.49 255.255.255.252
R-ALZ(config-if)# clock rate 64000            ! solo en el extremo DCE del cable serie
R-ALZ(config-if)# no shutdown
R-ALZ(config)# ipv6 unicast-routing           ! para que el router encamine IPv6
```

La configuración de SSH, usuarios y líneas VTY es idéntica a la del conmutador.

> [!WARNING]
> **Error típico:** olvidar `no shutdown`. Las interfaces de un router vienen apagadas, al contrario que las de un conmutador. Si ves «administratively down», es eso.

{{< practicas "ud04-routers/ud04-teoria#3" >}}

## 4. Archivos de configuración

```text
R-ALZ# show running-config
R-ALZ# copy running-config startup-config
R-ALZ# copy running-config tftp:
R-ALZ# copy tftp: startup-config
R-ALZ# show flash:
R-ALZ# show version              ! IOS, memorias, registro de configuración
R-ALZ(config)# archive           ! copias automáticas en cada write memory
R-ALZ(config-archive)# path tftp://10.20.1.25/$h-$t
R-ALZ(config-archive)# write-memory
```

### 4.1 Recuperar la contraseña

Si nadie recuerda la contraseña del modo privilegiado (y hay **acceso físico**: por eso los routers van en armarios cerrados):

1. Conecta por consola, apaga y enciende, y pulsa **Ctrl+Pausa** en los primeros 60 s para entrar en **ROMMON**.
2. `confreg 0x2142` y `reset`: arranca **sin** la startup-config.
3. `enable` (sin contraseña) y `copy startup-config running-config` para recuperar la configuración.
4. Cambia la contraseña (`enable secret …`), activa las interfaces (`no shutdown`, porque al copiar quedan apagadas) y vuelve al registro normal: `config-register 0x2102`.
5. `copy running-config startup-config` y `reload`.

{{< practicas "ud04-routers/ud04-teoria#4" >}}

## 5. La tabla de rutas

```text
R-ALZ# show ip route
Codes: L - local, C - connected, S - static, R - RIP, O - OSPF, * - candidate default
Gateway of last resort is 198.51.100.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 198.51.100.1
      10.0.0.0/8 is variably subnetted, 6 subnets, 4 masks
C        10.20.0.128/26 is directly connected, GigabitEthernet0/0
L        10.20.0.129/32 is directly connected, GigabitEthernet0/0
C        10.20.1.48/30 is directly connected, Serial0/0/0
L        10.20.1.49/32 is directly connected, Serial0/0/0
S        10.20.0.224/27 [1/0] via 10.20.1.50
```

Cada entrada tiene: **origen** (C, L, S, O…), **red de destino/prefijo**, **[distancia administrativa/métrica]**, **siguiente salto** e **interfaz de salida**.

### 5.1 Cómo elige el router

1. **Coincidencia más larga.** Entre todas las rutas que contienen el destino, gana la del **prefijo más largo** (la más específica). Para `10.20.0.230`, una ruta `/27` gana a una `/8` y esta a `0.0.0.0/0`.
2. **Distancia administrativa (AD).** Si hay dos rutas al mismo prefijo aprendidas por **orígenes distintos**, gana la de menor AD (la fuente más fiable).
3. **Métrica.** Si el origen es el mismo protocolo, gana la de menor métrica.

| Origen | AD |
|---|--:|
| Conectada | 0 |
| Estática | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |
| Desconocida (no se usa) | 255 |

{{< animacion titulo="Cómo decide un router por dónde reenviar" alto="260" >}}
nodos:
  - {id: pc, x: 60, y: 120, t: "PC", sub: "10.20.0.10", forma: pc, w: 90, h: 60, c: 1}
  - {id: r, x: 270, y: 120, t: "Router R1", sub: "tabla de rutas", w: 150, h: 60, c: 5}
  - {id: rn, x: 500, y: 40, t: "R2", sub: "192.168.50.2", w: 100, h: 44, c: 3}
  - {id: web, x: 500, y: 120, t: "Red 172.16.0.0/16", w: 150, h: 44, c: 2}
  - {id: isp, x: 500, y: 200, t: "Internet", sub: "0.0.0.0/0", w: 130, h: 44, c: 4}
  - {id: tab, x: 270, y: 230, t: "", forma: texto, w: 520, h: 20}
flechas:
  - {id: f0, de: pc, a: r, sin: true}
  - {id: f1, de: r, a: rn, discont: true}
  - {id: f2, de: r, a: web, discont: true}
  - {id: f3, de: r, a: isp, discont: true}
pasos:
  - texto: "R1 tiene tres salidas. Su **tabla de rutas** dice por cuál enviar cada destino."
    mostrar: [pc, r, rn, web, isp, f0, f1, f2, f3, tab]
    cambiar: {tab: "172.16.0.0/16 → directa · 10.30.0.0/16 → R2 · 0.0.0.0/0 → Internet"}
  - texto: "El PC envía un paquete a `172.16.4.9`. El router mira la IP **destino**."
    resaltar: [pc]
    viaje: [{de: pc, a: r, t: "→ 172.16.4.9", c: 1}]
  - texto: "Busca en la tabla la ruta que **mejor coincide** (la de máscara más larga): `172.16.0.0/16`, red conectada. Lo entrega por ahí."
    resaltar: [web, f2]
    viaje: [{de: r, a: web, t: "→ 172.16.4.9", c: 1}]
  - texto: "Otro paquete, a `10.30.5.5`: coincide con una ruta estática y se envía al **siguiente salto**, R2."
    resaltar: [rn, f1]
    viaje: [{de: pc, a: r, t: "→ 10.30.5.5", c: 2, dur: 800}, {de: r, a: rn, t: "→ 10.30.5.5", c: 2, tras: 850}]
  - texto: "Si ninguna ruta coincide, usa la **ruta por defecto** `0.0.0.0/0`. Sin ruta por defecto, el paquete se descarta (*destination unreachable*)."
    resaltar: [isp, f3]
    viaje: [{de: pc, a: r, t: "→ 8.8.8.8", c: 3, dur: 800}, {de: r, a: isp, t: "→ 8.8.8.8", c: 3, tras: 850}]
{{< /animacion >}}

{{< practicas "ud04-routers/ud04-teoria#5" >}}

## 6. Rutas estáticas

Una **ruta estática** la escribe el administrador: «para llegar a tal red, envía al siguiente salto X (o por la interfaz Y)».

```text
R-ALZ(config)# ip route 10.20.0.224 255.255.255.224 10.20.1.50        ! por siguiente salto
R-ALZ(config)# ip route 10.20.0.224 255.255.255.224 s0/0/0            ! por interfaz (enlaces punto a punto)
R-ALZ(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.1                  ! ruta por defecto
R-ALZ(config)# ip route 10.20.0.224 255.255.255.224 10.20.1.54 5      ! flotante: AD 5, de reserva
R-ALZ(config)# ipv6 route 2001:db8:20:100::/64 2001:db8:20:f1::2       ! estática IPv6
```

| Tipo | Para qué |
|---|---|
| **De red** | Llegar a una red remota concreta |
| **Por defecto** (`0.0.0.0/0`) | Todo lo que no esté en la tabla; típicamente, la salida a Internet. Es el **gateway of last resort** |
| **Resumida** | Una sola ruta para varias redes contiguas (CIDR, UD06) |
| **Flotante** | Ruta de reserva con **AD mayor**: solo entra en la tabla si cae la principal |
| **De host** (`/32`) | Un único equipo |

> [!IMPORTANT]
> **Las rutas tienen que existir en los dos sentidos.** Si R-ALZ sabe llegar a Sueca pero R-SUE no sabe volver a Alzira, el {{< g "icmp" "ping" >}} sale… y la respuesta se pierde. Es el error número uno de esta unidad.

Ventajas de las estáticas: control total, nada de tráfico de protocolos, seguras. Inconvenientes: no se adaptan a los fallos (salvo las flotantes) y con muchas redes son inmanejables. Por eso existen los protocolos dinámicos (UD06).

{{< practicas "ud04-routers/ud04-teoria#6" >}}

## 7. Diagnóstico

| Comando | Qué te dice |
|---|---|
| `show ip interface brief` | IP y estado de cada interfaz. *up/up* es lo único bueno |
| `show ip route` · `show ip route 10.20.0.230` | La tabla entera o qué ruta se usaría para un destino |
| `show interfaces s0/0/0` | Errores, encapsulado, ancho de banda; `show controllers s0/0/0` dice si el extremo es **DCE** |
| `ping` (simple y **extendido**) | Conectividad. El ping extendido (`ping` sin argumentos en modo privilegiado) permite elegir la **interfaz de origen**, el tamaño y el número |
| `traceroute 10.20.0.230` | Por qué routers pasa y dónde se corta |
| `show cdp neighbors detail` | Los vecinos directos y sus IP |
| `show arp` | Caché ARP del router |
| `debug ip icmp` · `debug ip packet` | Ver los paquetes en tiempo real (`undebug all` para parar) |

Símbolos del ping del IOS: `!` respuesta, `.` sin respuesta en el tiempo, `U` destino inalcanzable (algún router sabe que no hay ruta), `Q` congestión, `?` desconocido.

{{< practicas "ud04-routers/ud04-teoria#7" >}}

## 8. El router como servidor DHCP

```text
R-ALZ(config)# ip dhcp excluded-address 10.20.0.129 10.20.0.139   ! puerta y equipos con IP fija
R-ALZ(config)# ip dhcp pool ADMINISTRACION
R-ALZ(dhcp-config)# network 10.20.0.128 255.255.255.192
R-ALZ(dhcp-config)# default-router 10.20.0.129
R-ALZ(dhcp-config)# dns-server 10.20.1.2
R-ALZ(dhcp-config)# domain-name hortanova.local
R-ALZ(dhcp-config)# lease 1                                         ! 1 día
R-ALZ# show ip dhcp binding
R-ALZ# show ip dhcp pool
R-ALZ# show ip dhcp conflict
```

Las peticiones DHCP son **difusiones** y un router no las reenvía. Si el servidor DHCP está en otra red, el router de la red de los clientes hace de **agente de retransmisión** (*relay*):

```text
R-SUE(config)# interface g0/0
R-SUE(config-if)# ip helper-address 10.20.1.2    ! servidor DHCP central en el CPD de Alzira
```

{{< practicas "ud04-routers/ud04-teoria#8" >}}

## 9. Filtrado de tráfico: listas de control de acceso

Una **ACL** es una lista ordenada de reglas **permit** y **deny** que el router compara con cada paquete. Sirve para **filtrar tráfico** (cortafuegos básico), pero también para **seleccionar** tráfico en otras funciones: qué direcciones se traducen en {{< g "nat" "NAT" >}} (UD07), quién puede entrar por SSH, qué se anuncia en un protocolo de rutas.

### 9.1 Cómo se evalúa

- Las reglas se comparan **de arriba abajo** y se aplica **la primera que coincide**; el resto se ignora.
- Al final de toda ACL hay un **deny any implícito**: si no hay ningún permit, se bloquea todo.
- Una ACL se aplica a una **interfaz** y en un **sentido**: `in` (paquetes que entran al router por esa interfaz) u `out` (que salen). Una ACL por interfaz, sentido y protocolo.

{{< ilustra id="ud04-acl" alt="Un móvil de la wifi de socios quiere entrar por SSH en 10.20.1.10. La regla 1, que permite DNS, no coincide. La regla 2, que deniega la red interna, coincide y el paquete se descarta. Las reglas 3, 4 y 5 y el deny any implícito ya no se miran." pie="La lista se lee de arriba abajo y se para en la primera regla que coincide. Es la ACL del [apartado 9.4](#94-ejemplos-para-hortanova)." >}}

### 9.2 Tipos

| Tipo | Números | Compara | Dónde colocarla |
|---|---|---|---|
| **Estándar** | 1-99, 1300-1999 o con nombre | Solo la **IP de origen** | **Cerca del destino** (si no, bloquea de más) |
| **Extendida** | 100-199, 2000-2699 o con nombre | Protocolo, IP de origen **y** destino, **puertos** | **Cerca del origen** (el tráfico no deseado no viaja) |

### 9.3 Máscara comodín (*wildcard*)

Las ACL no usan {{< g "mascara" "máscaras de red" >}} sino **máscaras comodín**: un bit a **0** significa «tiene que coincidir» y a **1**, «da igual». Es la máscara invertida: para `/26` (`255.255.255.192`) la comodín es `0.0.0.63`. Atajos: `host 10.20.1.10` = `10.20.1.10 0.0.0.0` y `any` = `0.0.0.0 255.255.255.255`.

### 9.4 Ejemplos para Hortanova

**Solo la red de administración puede entrar por SSH al router** (ACL estándar aplicada a las líneas VTY):

```text
R-ALZ(config)# ip access-list standard GESTION-SSH
R-ALZ(config-std-nacl)# permit 10.20.1.16 0.0.0.15
R-ALZ(config-std-nacl)# deny any log
R-ALZ(config)# line vty 0 15
R-ALZ(config-line)# access-class GESTION-SSH in
```

**La wifi de socios solo puede navegar por la web y resolver nombres, y nunca llegar a los servidores internos** (ACL extendida, cerca del origen):

```text
R-ALZ(config)# ip access-list extended WIFI-SOCIOS
R-ALZ(config-ext-nacl)# remark Socios: DHCP, DNS y web, nada interno
R-ALZ(config-ext-nacl)# permit udp any eq bootpc any eq bootps
R-ALZ(config-ext-nacl)# permit udp 10.20.0.0 0.0.0.127 host 10.20.1.2 eq 53
R-ALZ(config-ext-nacl)# deny   ip  10.20.0.0 0.0.0.127 10.20.0.0 0.0.1.255
R-ALZ(config-ext-nacl)# permit tcp 10.20.0.0 0.0.0.127 any eq 80
R-ALZ(config-ext-nacl)# permit tcp 10.20.0.0 0.0.0.127 any eq 443
R-ALZ(config-ext-nacl)# deny   ip any any log
R-ALZ(config)# interface g0/1
R-ALZ(config-if)# ip access-group WIFI-SOCIOS in
R-ALZ# show access-lists           ! con contadores de coincidencias por regla
R-ALZ# show ip interface g0/1      ! qué ACL tiene aplicada y en qué sentido
```

La primera regla deja pasar las peticiones DHCP (del puerto 68 al 67). Sin ella, el `deny ip any any` final las descarta y los móviles de los socios no reciben IP.

Con las ACL con nombre se pueden **insertar y borrar reglas por número de secuencia** (`15 permit …`, `no 20`) sin reescribir la lista.

> [!NOTE]
> Las ACL de un router son **sin estado**: miran cada paquete por separado y no saben si es la respuesta a una conexión. Los cortafuegos con estado (*stateful*) se ven en **Seguridad y alta disponibilidad** (2.º ASIR).

> [!TIP]
> **Calcula la máscara comodín restando.** Resta cada número de la máscara a 255. Para 255.255.255.240 queda 0.0.0.15.

{{< practicas "ud04-routers/ud04-teoria#9" >}}

## Autoevaluación

{{< quiz >}}
- q: "La tabla tiene 10.0.0.0/8 vía A, 10.20.0.0/16 vía B y 0.0.0.0/0 vía C. ¿Por dónde sale un paquete a 10.20.5.9?"
  options: ["A", "B", "C", "Por las tres, repartiendo"]
  answer: 1
  explain: "Gana la coincidencia más larga: /16 es más específica que /8 y que /0."
- q: "Configuras una ruta estática con distancia administrativa 130 hacia una red que también aprendes por OSPF. ¿Cuál se usa?"
  options: ["La estática, siempre", "La de OSPF, porque 110 < 130", "Las dos", "Ninguna"]
  answer: 1
  explain: "Es una ruta flotante: solo entra en la tabla si desaparece la de OSPF."
- q: "¿Qué registro de configuración hace que el router arranque ignorando la startup-config?"
  options: ["0x2102", "0x2142", "0x2100", "0x0000"]
  answer: 1
  explain: "0x2142 se usa para recuperar la contraseña; después se vuelve a 0x2102."
- q: "Una ACL tiene solo la regla deny host 10.20.0.140. ¿Qué pasa con el resto del tráfico?"
  options: ["Pasa todo", "Se bloquea todo por el deny any implícito", "Solo pasa el de la misma red", "Depende del sentido"]
  answer: 1
  explain: "Toda ACL termina con un deny any implícito: hace falta al menos un permit."
- q: "¿Cuál es la máscara comodín de 255.255.255.240?"
  options: ["0.0.0.240", "0.0.0.15", "0.0.0.16", "255.255.255.15"]
  answer: 1
  explain: "255 − 240 = 15: los cuatro últimos bits dan igual."
- q: "Los PC de Sueca piden IP por DHCP a un servidor de Alzira, pero no la reciben. ¿Qué falta?"
  options: ["Una ruta por defecto en los PC", "ip helper-address en la interfaz LAN de R-SUE", "Una ACL", "STP"]
  answer: 1
  explain: "El DISCOVER es una difusión y el router no la reenvía si no actúa como relay."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud04-routers/ud04-juego/): quiz, parejas y caza de errores.
