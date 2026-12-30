---
title: "UD03 · Teoría"
weight: 1
bookToc: true
---

# UD03 · Conmutadores

## Resumen del tema

El **conmutador** (*{{< g "conmutador" "switch" >}}*) es el dispositivo al que se conectan todos los equipos de una red local. Aprende solo qué equipo está detrás de cada puerto y envía cada trama únicamente por donde toca. Un conmutador **gestionable** además se configura: se le pone nombre y contraseñas, se le da una IP para administrarlo a distancia, se protegen sus puertos, se actualiza su sistema operativo y, cuando hay enlaces redundantes, **{{< g "stp" "Spanning Tree" >}}** evita que una trama dé vueltas para siempre. En esta unidad trabajas con el **{{< g "ios" "IOS" >}}** de Cisco, que es el que usan Packet Tracer y los equipos del aula; los conceptos son los mismos en cualquier fabricante.

{{< ra "RA3" >}}

> [!TIP]
> **Desde cero.** Un *hub* es como gritar en una sala: todos oyen todo. Un conmutador es como una centralita que **sabe en qué despacho está cada persona** y le pasa la llamada solo a ella. Lo aprende escuchando quién habla desde cada despacho.

### Objetivos de aprendizaje

- Explicar los {{< g "colision" "dominios de colisión" >}} y difusión y los métodos de conmutación.
- Conectar conmutadores e interpretar sus LED.
- Acceder al conmutador por consola, Telnet y SSH y moverse por los modos del IOS.
- Gestionar los archivos de configuración y el sistema operativo.
- Administrar la {{< g "tablamac" "tabla MAC" >}} y configurar la {{< g "portsec" "seguridad de puerto" >}}.
- Usar los comandos de diagnóstico y verificar y ajustar Spanning Tree.

---

## 1. Cómo trabaja un conmutador

### 1.1 Dominios de colisión y de difusión

- Un **dominio de colisión** es el conjunto de equipos cuyas transmisiones pueden chocar. Con un *hub*, todos sus puertos forman uno. Con un conmutador, **cada puerto es su propio dominio** (**microsegmentación**), y con dúplex completo no hay colisiones.
- Un **dominio de difusión** es el conjunto de equipos a los que llega una trama de difusión (`FF:FF:FF:FF:FF:FF`). Un conmutador **reenvía las difusiones por todos sus puertos**: todos sus puertos (de la misma {{< g "vlan" "VLAN" >}}) forman un único dominio de difusión. Solo un **{{< g "router" "router" >}}** (o las VLAN, UD05) los separa.

{{< ilustra id="ud03-dominios" alt="Con un concentrador, los tres equipos comparten un dominio de colisión. Con un conmutador, cada cable es un dominio de colisión y todos forman un dominio de difusión. Un router entre dos conmutadores separa dos dominios de difusión." pie="El conmutador separa las colisiones y el router separa las difusiones." >}}

**Segmentar** una red, con puentes y conmutadores, reduce las colisiones; con routers y VLAN, reduce las difusiones.

### 1.2 Aprender y reenviar

Para cada trama que entra, el conmutador:

1. **Aprende:** guarda en su **tabla {{< g "mac" "MAC" >}}** (también llamada CAM) la MAC de **origen** y el puerto por el que ha llegado.
2. **Decide** con la MAC de **destino**:
   - Si está en la tabla → **reenvía** solo por ese puerto (*forwarding*).
   - Si está en la tabla y es el mismo puerto de entrada → la **descarta** (*filtering*).
   - Si no está, o es de difusión o multidifusión → la **inunda** (*flooding*) por todos los puertos menos el de entrada.

Las entradas dinámicas **caducan** a los 300 segundos sin tráfico.

### 1.3 Métodos de conmutación

| Método | Cuándo reenvía | Ventaja | Inconveniente |
|---|---|---|---|
| **Almacenamiento y reenvío** (*store-and-forward*) | Tras recibir la trama entera y comprobar el FCS | Descarta tramas erróneas | Algo más de retardo |
| **Corte** (*cut-through*) | En cuanto lee la MAC de destino (6 bytes) | Mínimo retardo | Propaga tramas con errores |
| **Libre de fragmentos** (*fragment-free*) | Tras los primeros 64 bytes | Filtra los fragmentos de colisión | Intermedio |

Los conmutadores Cisco Catalyst de acceso usan *store-and-forward*.

## 2. Conectar el conmutador y leer sus LED

- **Equipos finales:** cable directo a un puerto de acceso.
- **Otro conmutador:** cable cruzado (o directo si hay Auto-MDIX), preferiblemente por los puertos de **enlace ascendente** (*uplink*), más rápidos o de fibra (SFP).

En un Catalyst 2960 el frontal tiene:

{{< ilustra id="ud03-frontal" alt="Frontal de un conmutador Catalyst 2960: a la izquierda, los LED SYST, RPS, STAT, DUPLX y SPEED y el botón MODE; en el centro, dos filas de puertos con un LED cada uno; a la derecha, dos puertos de enlace ascendente. Verde es enlace, verde parpadeante es tráfico, ámbar es bloqueado y apagado es sin enlace." pie="Dibujo orientativo del frontal: el número de puertos y la posición cambian según el modelo." >}}

| LED | Color | Significado |
|---|---|---|
| **SYST** | Verde | Funciona bien |
| | Ámbar | Arranca con fallos o hay un error de hardware |
| | Apagado | Sin alimentación |
| **RPS** | Verde / ámbar | Estado de la fuente redundante |
| **LED de puerto** (modo STAT) | Verde fijo | Enlace, sin tráfico |
| | Verde parpadeante | Enlace con tráfico |
| | Ámbar fijo | Enlace bloqueado por **STP** o puerto deshabilitado por el administrador |
| | Alterna verde y ámbar | Errores en el enlace |
| | Apagado | Sin enlace (o puerto apagado) |

El botón **MODE** cambia lo que indican los LED de puerto: **STAT** (estado), **SPEED** (velocidad), **DUPLX** (dúplex) y **POE** si el modelo lo tiene.

{{< practicas "ud03-conmutadores/ud03-teoria#2" >}}

## 3. Acceder a la configuración

### 3.1 Métodos de acceso

| Método | Cómo | Cuándo |
|---|---|---|
| **Consola** | Cable de consola al puerto *Console*, terminal a **9600 bit/s, 8N1**, sin control de flujo | Primera configuración, recuperación. No necesita red |
| **Telnet** | Por la red, a la IP de gestión, puerto 23 | **Nunca** en producción: todo viaja en claro |
| **SSH** | Por la red, puerto 22, cifrado | El método normal de administración |
| **Web / API** | Navegador o herramientas de automatización | Según modelo y fabricante |

### 3.2 Modos del IOS

```mermaid
flowchart LR
    A["Switch><br/>EXEC de usuario"] -->|enable| B["Switch#<br/>EXEC privilegiado"]
    B -->|configure terminal| C["Switch(config)#<br/>Configuración global"]
    C -->|interface g0/1| D["Switch(config-if)#<br/>Interfaz"]
    C -->|line vty 0 15| E["Switch(config-line)#<br/>Líneas"]
    D -->|exit| C
    C -->|end · Ctrl+Z| B
    B -->|disable| A
```

Trucos del IOS: **`?`** muestra las opciones, **Tab** completa, los comandos se pueden **abreviar** (`conf t`, `sh run`), **`no`** delante deshace un comando y **`do`** permite ejecutar un `show` desde el modo de configuración.

### 3.3 Configuración básica y segura

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW-OFI
SW-OFI(config)# no ip domain-lookup                  ! que un error de tecleo no busque un DNS
SW-OFI(config)# enable secret clase                  ! contraseña del modo privilegiado (cifrada)
SW-OFI(config)# service password-encryption          ! oculta las contraseñas en texto de la configuración
SW-OFI(config)# banner motd #Acceso solo para personal autorizado de Hortanova#
SW-OFI(config)# line console 0
SW-OFI(config-line)# password cisco
SW-OFI(config-line)# login
SW-OFI(config-line)# logging synchronous             ! que los avisos no corten lo que escribes
SW-OFI(config-line)# exec-timeout 10 0
SW-OFI(config-line)# exit
SW-OFI(config)# interface vlan 1                     ! interfaz virtual de gestión (SVI)
SW-OFI(config-if)# ip address 10.20.1.18 255.255.255.240
SW-OFI(config-if)# no shutdown
SW-OFI(config-if)# exit
SW-OFI(config)# ip default-gateway 10.20.1.17        ! para administrarlo desde otras redes
```

Para **SSH** hacen falta un nombre de dominio, un par de claves RSA y usuarios locales:

```text
SW-OFI(config)# ip domain-name hortanova.local
SW-OFI(config)# crypto key generate rsa general-keys modulus 2048
SW-OFI(config)# ip ssh version 2
SW-OFI(config)# username admin privilege 15 secret clase
SW-OFI(config)# line vty 0 15
SW-OFI(config-line)# login local
SW-OFI(config-line)# transport input ssh             ! solo SSH: Telnet queda prohibido
```

> [!NOTE]
> En la UD05 la gestión se moverá de la VLAN 1 a la **VLAN 99**: dejar la gestión en la VLAN 1, que es la de todos los puertos por defecto, es una mala práctica.

> [!TIP]
> **Atajos del IOS que ahorran mucho tiempo.** El signo `?` muestra qué puedes escribir, el tabulador completa la palabra y `do` permite usar `show` sin salir de la configuración: `do show ip interface brief`.

> [!WARNING]
> **Error típico:** equivocarse al escribir un comando y que el equipo se quede un rato pensando. Cree que es un nombre y lo busca en el DNS. Se evita con `no ip domain-lookup`.

{{< practicas "ud03-conmutadores/ud03-teoria#3" >}}

## 4. Archivos de configuración y sistema operativo

| Archivo | Dónde está | Qué es |
|---|---|---|
| **running-config** | RAM | La configuración **activa**. Se pierde al apagar |
| **startup-config** | NVRAM | La que se carga al arrancar |
| **Imagen del IOS** (`*.bin`) | Flash | El sistema operativo |
| **vlan.dat** | Flash | La base de datos de VLAN (UD05) |

```text
SW-OFI# show running-config
SW-OFI# copy running-config startup-config        ! guardar (también: write memory)
SW-OFI# show startup-config
SW-OFI# show flash:
SW-OFI# copy running-config tftp:                 ! copia de seguridad a un servidor TFTP
SW-OFI# copy tftp: running-config                 ! restaurar (se FUSIONA con la activa)
SW-OFI# erase startup-config                      ! borrar (también: write erase)
SW-OFI# delete flash:vlan.dat
SW-OFI# reload
```

### 4.1 Actualizar el IOS

1. Comprueba la versión y el modelo (`show version`) y el **espacio libre** en flash (`show flash:`).
2. Descarga del fabricante la imagen compatible con el modelo y déjala en un servidor **TFTP** (o SCP, más seguro).
3. Copia la imagen: `copy tftp: flash:` (pide IP del servidor y nombre del archivo) y verifica su integridad con `verify /md5 flash:<imagen>`.
4. Indica que arranque con ella: `boot system flash:<imagen>`, guarda la configuración y `reload`.
5. Comprueba con `show version` y, si sobra espacio, conserva la imagen anterior como plan B.

{{< practicas "ud03-conmutadores/ud03-teoria#4" >}}

## 5. La tabla de direcciones MAC

```text
SW-OFI# show mac address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0001.4211.a1b2    DYNAMIC     Fa0/3
   1    0060.2f84.cc01    DYNAMIC     Gi0/1
SW-OFI# show mac address-table dynamic interface fa0/3
SW-OFI# clear mac address-table dynamic
SW-OFI(config)# mac address-table static 0060.2f84.cc01 vlan 1 interface fa0/24
SW-OFI(config)# mac address-table aging-time 600
```

Las entradas **estáticas** no caducan y fijan una MAC a un puerto (por ejemplo, un servidor). Si ves **muchas MAC detrás de un puerto de acceso**, detrás hay otro conmutador (o alguien está inundando la tabla).

{{< animacion titulo="El conmutador aprende las direcciones MAC" alto="260" >}}
nodos:
  - {id: sw, x: 320, y: 100, t: "Conmutador", sub: "tabla MAC vacía", w: 190, h: 60, c: 5}
  - {id: a, x: 80, y: 60, t: "PC A", sub: "MAC aa:aa · puerto 1", forma: pc, w: 120, h: 62, c: 1}
  - {id: b, x: 80, y: 190, t: "PC B", sub: "MAC bb:bb · puerto 2", forma: pc, w: 120, h: 62, c: 2}
  - {id: c, x: 560, y: 60, t: "PC C", sub: "puerto 3", forma: pc, w: 110, h: 62, c: 3}
  - {id: d, x: 560, y: 190, t: "PC D", sub: "puerto 4", forma: pc, w: 110, h: 62, c: 4}
flechas:
  - {id: f1, de: a, a: sw, sin: true}
  - {id: f2, de: b, a: sw, sin: true}
  - {id: f3, de: c, a: sw, sin: true}
  - {id: f4, de: d, a: sw, sin: true}
pasos:
  - texto: "Al arrancar, el conmutador **no sabe** qué hay en cada puerto: su tabla de direcciones MAC está vacía."
    mostrar: [sw, a, b, c, d, f1, f2, f3, f4]
  - texto: "A envía una trama a B. El conmutador **aprende**: «`aa:aa` está en el puerto 1» (mira la MAC **origen**)."
    cambiar: {sw: {sub: "aa:aa → puerto 1"}}
    resaltar: [a, sw]
    viaje: [{de: a, a: sw, t: "A → B", c: 1}]
  - texto: "No conoce a B, así que **inunda**: reenvía la trama por todos los demás puertos. Solo B la acepta."
    viaje: [{de: sw, a: b, t: "A → B", c: 1}, {de: sw, a: c, t: "A → B", c: 1}, {de: sw, a: d, t: "A → B", c: 1}]
  - texto: "B responde a A. El conmutador aprende también a B (puerto 2)…"
    cambiar: {sw: {sub: "aa:aa → 1 · bb:bb → 2"}}
    resaltar: [b, sw]
    viaje: [{de: b, a: sw, t: "B → A", c: 2}]
  - texto: "…y como ya conoce a A, reenvía **solo por el puerto 1**. C y D no ven nada. Así un conmutador separa el tráfico, a diferencia de un concentrador."
    resaltar: [a]
    viaje: [{de: sw, a: a, t: "B → A", c: 2}]
{{< /animacion >}}

{{< practicas "ud03-conmutadores/ud03-teoria#5" >}}

## 6. Seguridad de puerto

Un ataque de **inundación de la tabla MAC** llena la tabla con miles de MAC falsas: el conmutador ya no sabe dónde está cada equipo e inunda todo, y el atacante ve el tráfico ajeno. La **seguridad de puerto** (*port security*) limita qué MAC y cuántas se admiten en cada puerto de acceso.

```text
SW-OFI(config)# interface range fa0/1 - 20
SW-OFI(config-if-range)# switchport mode access                 ! obligatorio para port-security
SW-OFI(config-if-range)# switchport port-security
SW-OFI(config-if-range)# switchport port-security maximum 2     ! un PC y un teléfono IP
SW-OFI(config-if-range)# switchport port-security mac-address sticky
SW-OFI(config-if-range)# switchport port-security violation restrict
SW-OFI(config)# interface range fa0/21 - 24
SW-OFI(config-if-range)# shutdown                               ! los puertos sin uso, apagados
```

| Modo de violación | Descarta el tráfico ajeno | Avisa (log, SNMP) | Contador | Apaga el puerto |
|---|:-:|:-:|:-:|:-:|
| **protect** | Sí | No | No | No |
| **restrict** | Sí | Sí | Sí | No |
| **shutdown** (por defecto) | Sí | Sí | Sí | **Sí** (*err-disabled*) |

Un puerto en **err-disabled** se recupera con `shutdown` y `no shutdown` (o automáticamente con `errdisable recovery cause psecure-violation`). Para comprobar: `show port-security`, `show port-security interface fa0/3`, `show port-security address`.

> [!WARNING]
> **Error típico:** configurar `maximum` y `violation` y olvidar la línea `switchport port-security` a secas. Sin ella no se activa nada. Compruébalo con `show port-security interface`.

{{< practicas "ud03-conmutadores/ud03-teoria#6" >}}

## 7. Diagnóstico

| Comando | Para qué |
|---|---|
| `show version` | Modelo, IOS, tiempo encendido, motivo del último reinicio |
| `show interfaces status` | Estado, VLAN, dúplex y velocidad de cada puerto |
| `show interfaces fa0/3` | Contadores: errores de entrada, CRC, colisiones, *late collisions* (síntoma de **dúplex desigual**) |
| `show ip interface brief` | Interfaces con IP y su estado (*up/up*, *up/down*, *administratively down*) |
| `show logging` | Mensajes del sistema (un puerto que sube y baja, violaciones de seguridad) |
| `show cdp neighbors detail` · `show lldp neighbors` | Qué equipos hay conectados y en qué puerto |
| `show mac address-table` | Dónde está cada MAC |
| `ping` · `traceroute` | Conectividad desde el propio conmutador |
| `debug …` / `undebug all` | Mensajes en tiempo real. Con cuidado: carga la CPU |

Una interfaz **up/down** tiene el puerto activo pero sin enlace (cable, otro extremo apagado); **administratively down** está apagada con `shutdown`.

{{< practicas "ud03-conmutadores/ud03-teoria#7" >}}

## 8. Spanning Tree Protocol (STP)

### 8.1 El problema de los bucles

Para que un fallo no deje una planta sin red se ponen **enlaces redundantes** entre conmutadores. Pero en capa 2 una trama no tiene TTL: si hay un bucle, las difusiones dan vueltas sin fin (**tormenta de difusión**), las tablas MAC cambian sin parar de puerto (**inestabilidad**) y llegan **tramas duplicadas**. En segundos la red se colapsa.

**STP** (IEEE 802.1D) resuelve el problema **bloqueando** los puertos necesarios para que quede un árbol sin bucles, y los vuelve a abrir si un enlace activo falla.

{{< ilustra id="ud03-bucle" alt="Dos conmutadores unidos por un cable tienen un solo camino: si se corta, uno queda aislado. Unidos por dos cables, STP bloquea un puerto, con el LED en ámbar, y lo abre si falla el otro enlace. Sin STP, una difusión daría vueltas sin fin." pie="El segundo cable es una reserva, no el doble de velocidad: STP lo mantiene en espera." >}}

### 8.2 Cómo elige el árbol

```mermaid
flowchart TB
    R["SW-CORE<br/>Puente raíz<br/>prioridad 4096"]
    A["SW-OFI<br/>32768"]
    B["SW-ALM<br/>32768"]
    R -- "RP · DP" --- A
    R -- "RP · DP" --- B
    A -- "DP · ✕ bloqueado" --- B
```

1. **Elegir el puente raíz.** Cada conmutador tiene un **ID de puente (BID)** = **prioridad** (por defecto 32768, en múltiplos de 4096) + **MAC**. Gana el BID **más bajo**. Si nadie toca nada, gana el conmutador con la MAC más baja, que suele ser **el más viejo**: por eso hay que elegir la raíz a propósito.
2. **Puertos raíz (RP).** Cada conmutador no raíz elige el puerto con **menor coste** hasta la raíz.
3. **Puertos designados (DP).** En cada segmento, el puerto con menor coste hacia la raíz reenvía hacia ese segmento. Todos los puertos de la raíz son designados.
4. **El resto se bloquea** (puerto alternativo o no designado).

| Velocidad | Coste STP (corto) |
|---|--:|
| 10 Mb/s | 100 |
| 100 Mb/s | 19 |
| 1 Gb/s | 4 |
| 10 Gb/s | 2 |

Los conmutadores intercambian esta información en tramas **BPDU** cada 2 segundos.

### 8.3 Estados y variantes

En 802.1D un puerto pasa por **bloqueo → escucha (15 s) → aprendizaje (15 s) → reenvío**: hasta 50 segundos para recuperar un enlace. Por eso se usan variantes más rápidas:

| Variante | Qué aporta |
|---|---|
| **PVST+** (Cisco) | Un árbol por cada VLAN |
| **RSTP** (802.1w) | Convergencia en 1-2 s; estados descarte, aprendizaje y reenvío |
| **Rapid PVST+** (Cisco) | RSTP por VLAN. Recomendado en equipos Cisco |
| **MSTP** (802.1s) | Agrupa varias VLAN en cada instancia de árbol |

### 8.4 Configurar y comprobar

```text
SW-CORE(config)# spanning-tree mode rapid-pvst
SW-CORE(config)# spanning-tree vlan 1 root primary        ! o: spanning-tree vlan 1 priority 4096
SW-OFI(config)# spanning-tree vlan 1 root secondary       ! raíz de reserva (prioridad 28672)
SW-OFI(config)# interface range fa0/1 - 20
SW-OFI(config-if-range)# spanning-tree portfast           ! puertos de PC: pasan directamente a reenvío
SW-OFI(config-if-range)# spanning-tree bpduguard enable   ! si llega una BPDU (alguien conecta un switch), se apaga
SW-OFI# show spanning-tree
SW-OFI# show spanning-tree vlan 1 detail
SW-OFI# show spanning-tree summary
```

En la salida de `show spanning-tree` busca: **Root ID** (quién es la raíz y su prioridad), **This bridge is the root** si eres tú, y el **papel** (*Root, Desg, Altn*) y **estado** (*FWD, BLK/BLK*) de cada puerto.

{{< practicas "ud03-conmutadores/ud03-teoria#8" >}}

## Autoevaluación

{{< quiz >}}
- q: "Un conmutador recibe una trama cuya MAC de destino no está en su tabla. ¿Qué hace?"
  options: ["La descarta", "La inunda por todos los puertos menos el de entrada", "La envía al router", "Pregunta con ARP"]
  answer: 1
  explain: "Inunda (flooding); cuando el destino responda, aprenderá su puerto."
- q: "¿Dónde se guarda la configuración que se carga al encender el conmutador?"
  options: ["RAM (running-config)", "NVRAM (startup-config)", "Flash (vlan.dat)", "ROM"]
  answer: 1
  explain: "La running-config está en RAM y se pierde; hay que copiarla a la startup-config, en NVRAM."
- q: "Un puerto con port-security en modo shutdown recibe una MAC no permitida. ¿Cómo queda?"
  options: ["Igual, pero descarta esa trama", "En estado err-disabled", "En la VLAN 666", "Bloqueado por STP"]
  answer: 1
  explain: "El modo shutdown apaga el puerto (err-disabled) hasta que el administrador lo reactive o actúe la recuperación automática."
- q: "Tres conmutadores con prioridad 32768 están en triángulo. ¿Cuál será el puente raíz?"
  options: ["El de más puertos", "El de MAC más baja", "El más moderno", "El que se encendió primero"]
  answer: 1
  explain: "Con la misma prioridad desempata la MAC más baja, que suele ser la del equipo más antiguo."
- q: "¿Por qué se configura PortFast solo en puertos de equipos finales?"
  options: ["Porque es más lento", "Porque salta los estados de STP y, con un conmutador detrás, podría crear un bucle", "Porque solo funciona en fibra", "Porque desactiva la tabla MAC"]
  answer: 1
  explain: "PortFast pasa directamente a reenvío; si se conecta otro conmutador, BPDU Guard debería apagar el puerto."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud03-conmutadores/ud03-juego/): quiz, parejas y caza de errores.
