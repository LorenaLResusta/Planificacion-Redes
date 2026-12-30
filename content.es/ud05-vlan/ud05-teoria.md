---
title: "UD05 · Teoría"
weight: 1
bookToc: true
---

# UD05 · Redes locales virtuales (VLAN)

## Resumen del tema

Una **{{< g "vlan" "VLAN" >}}** (red local virtual) divide un conmutador, o un conjunto de {{< g "conmutador" "conmutadores" >}}, en varias **redes lógicas independientes**: cada VLAN es su propio {{< g "colision" "dominio de difusión" >}} y, para pasar de una a otra, hace falta un {{< g "router" "router" >}}. Así el almacén, la administración y la wifi de socios de Hortanova pueden compartir cables y conmutadores sin verse entre sí. En esta unidad creas VLAN, asignas puertos, configuras los **{{< g "troncal" "enlaces troncales" >}}** 802.1Q que las transportan entre conmutadores, enrutas entre ellas y las gestionas de forma centralizada con **{{< g "vtp" "VTP" >}}**.

{{< ra "RA5" >}}

> [!TIP]
> **Desde cero.** Imagina un edificio de oficinas con un solo pasillo para varias empresas. Las VLAN son como pintar el suelo de colores: cada empresa solo puede pisar su color. El **troncal** es el ascensor de servicio, por el que suben todos, pero cada uno con su **etiqueta** de color. Para pasar de una empresa a otra hay que ir a **recepción** (el router).

### Objetivos de aprendizaje

- Describir las ventajas de las VLAN y sus tipos.
- Crear VLAN y asignarles puertos.
- Configurar enlaces troncales 802.1Q y la VLAN nativa.
- Enrutar entre VLAN con un router (*{{< g "rons" "router-on-a-stick" >}}*) y con un conmutador multicapa.
- Describir y configurar VTP para administrar las VLAN de forma centralizada.
- Diagnosticar las incidencias más habituales.

---

## 1. Para qué sirven las VLAN

Sin VLAN, todos los equipos conectados a los conmutadores de un edificio forman **un solo dominio de difusión**: cada {{< g "arp" "ARP" >}} o {{< g "dhcp" "DHCP" >}} llega a todos, cualquiera puede ver los servidores y un problema en un sitio afecta a todo. Las VLAN aportan:

| Ventaja | Ejemplo en Hortanova |
|---|---|
| **Seguridad** | La wifi de socios no llega a los servidores ni a la red de gestión sin pasar por una ACL |
| **Menos difusiones** | Los ARP del almacén no llegan a las oficinas |
| **Rendimiento** | Menos tráfico inútil en cada puerto |
| **Flexibilidad** | Un PC de contabilidad que se muda al almacén sigue en su VLAN solo cambiando el puerto de VLAN, sin recablear |
| **Menos coste** | Un conmutador sirve a varios departamentos |
| **Gestión** | Las redes se organizan por función, no por dónde está el cable |

{{< ilustra id="ud05-edificio" alt="Dos plantas, oficinas y almacén, cada una con su conmutador y unidas por un troncal que lleva todas las VLAN. En las dos hay equipos de administración en la VLAN 10 y móviles de socios en la VLAN 40; en el almacén hay además un equipo en la VLAN 20." pie="Sigue un color: los equipos de la misma VLAN están juntos aunque estén en plantas distintas." >}}

### 1.1 Tipos de VLAN

| Tipo | Qué es |
|---|---|
| **De datos** | La de los equipos de los usuarios (VLAN 10, 20…) |
| **Por defecto** | La **VLAN 1**: todos los puertos están en ella al principio. No se puede borrar |
| **Nativa** | La que viaja **sin etiqueta** por un troncal (por defecto, la 1) |
| **De gestión** | La de las IP de administración de los conmutadores (en Hortanova, la 99) |
| **De voz** | Separa los teléfonos IP con prioridad (QoS) |

Según **cómo se asigna** un equipo a una VLAN: **estáticas** o **por puerto** (el administrador fija la VLAN de cada puerto: es lo más común) y **dinámicas** (la VLAN depende de la {{< g "mac" "MAC" >}} o del usuario, con un servidor como RADIUS y 802.1X).

Las VLAN normales van de la **1 a la 1005** (se guardan en `vlan.dat`); las extendidas, de la **1006 a la 4094**.

{{< practicas "ud05-vlan/ud05-teoria#1" >}}

## 2. Crear VLAN y asignar puertos

```text
SW-OFI(config)# vlan 10
SW-OFI(config-vlan)# name ADMINISTRACION
SW-OFI(config-vlan)# vlan 20
SW-OFI(config-vlan)# name ALMACEN
SW-OFI(config-vlan)# vlan 40
SW-OFI(config-vlan)# name WIFI
SW-OFI(config-vlan)# vlan 99
SW-OFI(config-vlan)# name GESTION
SW-OFI(config-vlan)# vlan 666
SW-OFI(config-vlan)# name SIN-USO
SW-OFI(config-vlan)# vlan 999
SW-OFI(config-vlan)# name NATIVA
SW-OFI(config)# interface range fa0/1 - 12
SW-OFI(config-if-range)# switchport mode access
SW-OFI(config-if-range)# switchport access vlan 10
SW-OFI(config)# interface range fa0/21 - 24
SW-OFI(config-if-range)# switchport mode access
SW-OFI(config-if-range)# switchport access vlan 666
SW-OFI(config-if-range)# shutdown
SW-OFI# show vlan brief
```

Y la gestión pasa de la VLAN 1 a la 99:

```text
SW-OFI(config)# interface vlan 1
SW-OFI(config-if)# shutdown
SW-OFI(config)# interface vlan 99
SW-OFI(config-if)# ip address 10.20.1.19 255.255.255.240
SW-OFI(config-if)# no shutdown
```

{{< practicas "ud05-vlan/ud05-teoria#2" >}}

## 3. Enlaces troncales 802.1Q

Un **troncal** (*trunk*) transporta **varias VLAN** por un mismo cable, normalmente entre conmutadores o entre conmutador y router. Para que el otro extremo sepa a qué VLAN pertenece cada trama, se le añade una **etiqueta** IEEE **802.1Q** de 4 bytes:

| MAC destino | MAC origen | **Etiqueta 802.1Q** | Tipo | Datos | FCS |
|---|---|---|---|---|---|
| 6 B | 6 B | **TPID `0x8100`** (2 B) + **PRI** (3 bits, prioridad) + DEI (1 bit) + **VID** (12 bits, n.º de VLAN) | 2 B | 46-1500 B | 4 B (recalculado) |

Los 12 bits del VID permiten 4096 valores (0 y 4095 están reservados): de ahí las **4094 VLAN**.

```mermaid
flowchart LR
    subgraph SW-OFI
      P1[PC VLAN 10] --- A1((Fa0/1))
      P2[PC VLAN 20] --- A2((Fa0/13))
    end
    subgraph SW-ALM
      B1((Fa0/1)) --- P3[PC VLAN 10]
      B2((Fa0/13)) --- P4[PC VLAN 20]
    end
    SW-OFI ==>|"Troncal 802.1Q<br/>tramas etiquetadas 10, 20, 40, 99<br/>nativa 999 sin etiqueta"| SW-ALM
```

```text
SW-OFI(config)# interface g0/1
SW-OFI(config-if)# switchport mode trunk
SW-OFI(config-if)# switchport trunk native vlan 999
SW-OFI(config-if)# switchport trunk allowed vlan 10,20,30,40,99
SW-OFI(config-if)# switchport nonegotiate          ! no negociar con DTP
SW-OFI# show interfaces trunk
SW-OFI# show interfaces g0/1 switchport
```

> [!WARNING]
> La **VLAN nativa** debe ser **la misma en los dos extremos** del troncal (si no, aparece el aviso *native VLAN mismatch* y el tráfico se mezcla) y conviene que sea una VLAN **sin equipos** (999). Dejar la nativa en la VLAN 1 facilita el ataque de *doble etiquetado* (*VLAN hopping*).

### 3.1 DTP

**DTP** (Cisco) negocia automáticamente si un enlace es troncal. Los modos son `access`, `trunk`, `dynamic auto` y `dynamic desirable`. Por seguridad, fija siempre el modo (`access` o `trunk`) y desactiva la negociación (`switchport nonegotiate`): un atacante podría convertir un puerto de usuario en troncal.

{{< animacion titulo="Un enlace troncal lleva varias VLAN con etiqueta 802.1Q" alto="250" >}}
nodos:
  - {id: a1, x: 70, y: 50, t: "PC A1", sub: "VLAN 10", w: 100, h: 40, c: 1}
  - {id: a2, x: 70, y: 130, t: "PC A2", sub: "VLAN 20", w: 100, h: 40, c: 2}
  - {id: s1, x: 230, y: 90, t: "Switch 1", w: 100, h: 54, c: 5}
  - {id: s2, x: 450, y: 90, t: "Switch 2", w: 100, h: 54, c: 5}
  - {id: b1, x: 590, y: 50, t: "PC B1", sub: "VLAN 10", w: 100, h: 40, c: 1}
  - {id: b2, x: 590, y: 130, t: "PC B2", sub: "VLAN 20", w: 100, h: 40, c: 2}
  - {id: tr, x: 340, y: 175, t: "enlace troncal (todas las VLAN)", forma: texto, w: 260, h: 20}
  - {id: nt, x: 340, y: 215, t: "", forma: texto, w: 560, h: 20}
flechas:
  - {id: f1, de: a1, a: s1, sin: true}
  - {id: f2, de: a2, a: s1, sin: true}
  - {id: f3, de: s1, a: s2, sin: true}
  - {id: f4, de: s2, a: b1, sin: true}
  - {id: f5, de: s2, a: b2, sin: true}
pasos:
  - texto: "Dos plantas, dos conmutadores y **dos VLAN** (10 y 20) en cada uno. Un solo cable entre ellos."
    mostrar: [a1, a2, s1, s2, b1, b2, f1, f2, f3, f4, f5, tr, nt]
  - texto: "El PC A1 (VLAN 10) envía una trama normal, sin etiqueta. El puerto de acceso del switch 1 sabe que pertenece a la VLAN 10."
    cambiar: {nt: "puerto de acceso: la trama no lleva etiqueta"}
    viaje: [{de: a1, a: s1, t: "trama", c: 1}]
  - texto: "Para cruzar el **troncal**, el switch 1 le **inserta una etiqueta 802.1Q** con el número de VLAN (10)."
    cambiar: {nt: "troncal: la trama lleva etiqueta VLAN 10"}
    resaltar: [f3]
    viaje: [{de: s1, a: s2, t: "VLAN 10", c: 1}]
  - texto: "El switch 2 lee la etiqueta, **la quita** y entrega la trama solo por puertos de la VLAN 10: a B1, no a B2."
    cambiar: {nt: "puerto de acceso: etiqueta quitada"}
    resaltar: [b1]
    viaje: [{de: s2, a: b1, t: "trama", c: 1}]
  - texto: "El tráfico de la VLAN 20 hace lo mismo con la etiqueta 20. Las VLAN **no se ven entre sí**: para comunicarlas hace falta un router (*router on a stick* o un switch de capa 3)."
    cambiar: {nt: "VLAN 10 y VLAN 20 comparten cable pero no tráfico"}
    resaltar: [a2, b2]
    viaje: [{de: a2, a: s1, t: "trama", c: 2, dur: 700}, {de: s1, a: s2, t: "VLAN 20", c: 2, tras: 750, dur: 800}, {de: s2, a: b2, t: "trama", c: 2, tras: 1600, dur: 700}]
{{< /animacion >}}

> [!WARNING]
> **Error típico:** escribir `switchport trunk allowed vlan 30` para añadir una VLAN. Sustituye la lista entera y deja fuera las demás. Lo correcto es `switchport trunk allowed vlan add 30`.

{{< practicas "ud05-vlan/ud05-teoria#3" >}}

## 4. Enrutamiento entre VLAN

Cada VLAN es una red IP distinta (en Hortanova, la 10 es `10.20.0.128/26` y la 20 `10.20.0.192/27`). Para que un equipo de la VLAN 10 hable con uno de la 20 hace falta **un dispositivo de capa 3**.

### 4.1 Router-on-a-stick

Un **único enlace troncal** entre el conmutador y el router, dividido en **subinterfaces**, una por VLAN, cada una con su etiqueta y con la IP que será la **{{< g "gateway" "puerta de enlace" >}}** de esa VLAN.

```text
R-ALZ(config)# interface g0/0
R-ALZ(config-if)# no shutdown                         ! la física, sin IP
R-ALZ(config)# interface g0/0.10
R-ALZ(config-subif)# encapsulation dot1Q 10
R-ALZ(config-subif)# ip address 10.20.0.129 255.255.255.192
R-ALZ(config)# interface g0/0.20
R-ALZ(config-subif)# encapsulation dot1Q 20
R-ALZ(config-subif)# ip address 10.20.0.193 255.255.255.224
R-ALZ(config)# interface g0/0.99
R-ALZ(config-subif)# encapsulation dot1Q 99
R-ALZ(config-subif)# ip address 10.20.1.17 255.255.255.240
R-ALZ(config)# interface g0/0.999
R-ALZ(config-subif)# encapsulation dot1Q 999 native
```

{{< ilustra id="ud05-doble-paso" alt="Un paquete va de un PC de la VLAN 10 a uno de la VLAN 20. Uno, sale del PC sin etiqueta. Dos, sube del conmutador al router con la etiqueta 10. Tres, el router lo pasa a g0/0.20 y baja con la etiqueta 20. Cuatro, el conmutador quita la etiqueta y lo entrega." pie="Los dos equipos están en el mismo conmutador y, aun así, el paquete sube hasta el router y vuelve." >}}

Es barato y sencillo, pero **todo el tráfico entre VLAN sube y baja por el mismo cable**: un cuello de botella en redes grandes.

### 4.2 Conmutador multicapa (SVI)

Un **conmutador multicapa** enruta en hardware entre sus **interfaces virtuales de VLAN (SVI)**, sin cables extra. Es lo habitual en la capa de distribución o en un núcleo colapsado.

```text
SW-CORE(config)# ip routing                           ! activa el enrutamiento
SW-CORE(config)# interface vlan 10
SW-CORE(config-if)# ip address 10.20.0.129 255.255.255.192
SW-CORE(config-if)# no shutdown
SW-CORE(config)# interface vlan 20
SW-CORE(config-if)# ip address 10.20.0.193 255.255.255.224
SW-CORE(config-if)# no shutdown
SW-CORE(config)# interface g0/2                       ! hacia el router: puerto enrutado
SW-CORE(config-if)# no switchport
SW-CORE(config-if)# ip address 10.20.1.62 255.255.255.252
SW-CORE(config)# ip route 0.0.0.0 0.0.0.0 10.20.1.61
SW-CORE# show ip route
```

Una SVI solo está *up* si la VLAN existe y hay al menos un puerto activo en ella (de acceso o troncal que la permita).

{{< ilustra id="ud05-entre-vlan" alt="A la izquierda, router-on-a-stick: el tráfico de la VLAN 10 sube por un cable hasta el router y baja por el mismo a la VLAN 20. A la derecha, un conmutador de capa 3 enruta por dentro entre la SVI 10 y la SVI 20." pie="Las dos soluciones hacen lo mismo. Cambia por dónde pasa el tráfico." >}}

| | Router-on-a-stick | Conmutador multicapa |
|---|---|---|
| Rendimiento | Limitado por un enlace | Velocidad de conmutación |
| Coste | Usa el router que ya hay | Requiere un conmutador de capa 3 |
| Configuración | Subinterfaces en el router | SVI y `ip routing` |
| Uso típico | Oficinas pequeñas, laboratorio | Empresas medianas y grandes |

> [!TIP]
> **Pon a la subinterfaz el número de su VLAN:** `g0/0.10` para la VLAN 10. No es obligatorio, pero evita la mitad de los errores al escribir `encapsulation dot1Q`.

{{< practicas "ud05-vlan/ud05-teoria#4" >}}

## 5. Administración centralizada de VLAN: VTP

En una red con veinte conmutadores, crear la misma VLAN a mano en todos es lento y fácil de equivocar. Los **protocolos de administración centralizada** de VLAN propagan la base de datos de VLAN por los troncales: **VTP** (VLAN Trunking Protocol) de Cisco, y el estándar **MVRP** (IEEE 802.1ak, sucesor de GVRP).

**Ventajas:** consistencia (todos tienen las mismas VLAN con el mismo nombre), menos trabajo y menos errores, y los troncales podan (*pruning*) las VLAN que no hacen falta en cada tramo.

| Modo VTP | Crea, modifica y borra VLAN | Envía anuncios | Aplica los anuncios recibidos |
|---|:-:|:-:|:-:|
| **Servidor** (por defecto) | Sí | Sí | Sí |
| **Cliente** | No | Reenvía | Sí |
| **Transparente** | Solo localmente | Reenvía sin aplicar | No |
| **Off** (VTPv3) | Solo localmente | No | No |

Para que dos conmutadores compartan VLAN deben tener el mismo **dominio VTP**, la misma **contraseña** (si se usa) y estar unidos por un **troncal**. Cada cambio incrementa el **número de revisión**; un conmutador acepta la base de datos con revisión mayor.

```text
SW-CORE(config)# vtp domain HORTANOVA
SW-CORE(config)# vtp mode server
SW-CORE(config)# vtp password Naranjo2027
SW-CORE(config)# vtp version 2
SW-OFI(config)# vtp domain HORTANOVA
SW-OFI(config)# vtp mode client
SW-OFI(config)# vtp password Naranjo2027
SW-OFI# show vtp status
SW-OFI# show vtp password
```

> [!CAUTION]
> **El peligro de VTP.** Si conectas a la red un conmutador de pruebas, en modo servidor, del mismo dominio y con un **número de revisión mayor**, su base de datos **sustituye a la de todos**: si en él solo existe la VLAN 1, toda la empresa pierde sus VLAN de golpe. Antes de conectar un conmutador usado, ponlo en modo transparente (eso reinicia la revisión a 0) o bórrale `vlan.dat`. VTPv3 añade un *servidor primario* que evita este problema.

{{< practicas "ud05-vlan/ud05-teoria#5" >}}

## 6. Diagnóstico de VLAN

| Síntoma | Causa probable | Cómo se ve |
|---|---|---|
| Un PC no llega a su puerta de enlace | Puerto en la VLAN equivocada | `show vlan brief`, `show interfaces fa0/5 switchport` |
| Dos PC de la misma VLAN en conmutadores distintos no se ven | El troncal no está activo o no permite esa VLAN | `show interfaces trunk` (columnas *allowed* y *active*) |
| Aviso *%CDP-4-NATIVE_VLAN_MISMATCH* | VLAN nativa distinta en cada extremo | `show interfaces trunk` en ambos |
| Funciona dentro de la VLAN, pero no entre VLAN | Falta la subinterfaz o la SVI, `encapsulation` con número equivocado, IP o máscara mal, o el PC no tiene puerta de enlace | `show ip interface brief`, `show running-config interface g0/0.20` |
| Han desaparecido las VLAN de varios conmutadores | VTP con revisión mayor | `show vtp status` |
| La VLAN no existe en un conmutador y el puerto queda inactivo | La VLAN no se creó (o no llegó por VTP) | `show vlan brief`: el puerto no aparece |
| Una SVI está *down* | No hay ningún puerto activo en esa VLAN | `show ip interface brief` |

Método: **de abajo arriba**. Primero el enlace físico, después que el puerto esté en la VLAN correcta, después el troncal y, por último, el enrutamiento entre VLAN.

{{< practicas "ud05-vlan/ud05-teoria#6" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Cuántos dominios de difusión hay en un conmutador con 4 VLAN con puertos activos?"
  options: ["1", "4", "24", "Ninguno"]
  answer: 1
  explain: "Cada VLAN es un dominio de difusión independiente."
- q: "¿Qué añade 802.1Q a una trama que viaja por un troncal?"
  options: ["Una cabecera IP", "Una etiqueta de 4 bytes con el número de VLAN", "Un CRC adicional", "Una dirección MAC nueva"]
  answer: 1
  explain: "Inserta 4 bytes con el TPID 0x8100, la prioridad y el VID de 12 bits (y recalcula el FCS)."
- q: "En un router-on-a-stick, la subinterfaz g0/0.20 tiene encapsulation dot1Q 30. ¿Qué pasa?"
  options: ["Nada, el número de subinterfaz es lo que cuenta", "La VLAN 20 se queda sin puerta de enlace", "Se crea la VLAN 30", "Se desactiva el troncal"]
  answer: 1
  explain: "Lo que asocia la subinterfaz a la VLAN es el número de encapsulation; el de la subinterfaz es solo un nombre."
- q: "¿En qué modo VTP un conmutador mantiene sus propias VLAN, no aplica las recibidas pero las reenvía?"
  options: ["Servidor", "Cliente", "Transparente", "Primario"]
  answer: 2
  explain: "El modo transparente solo reenvía los anuncios y gestiona sus VLAN localmente."
- q: "¿Por qué se cambia la VLAN nativa de la 1 a una VLAN sin uso?"
  options: ["Para que el troncal sea más rápido", "Para dificultar ataques de doble etiquetado y no mezclar tráfico de usuarios sin etiquetar", "Porque la VLAN 1 no se puede usar en troncales", "Para que funcione VTP"]
  answer: 1
  explain: "El tráfico sin etiquetar de la nativa facilita el VLAN hopping si coincide con una VLAN de usuarios."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud05-vlan/ud05-juego/): quiz, parejas y caza de errores.
