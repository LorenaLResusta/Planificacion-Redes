---
title: "UD02 · Teoría"
weight: 1
bookToc: true
---

# UD02 · Integrar equipos en la red

## Resumen del tema

Integrar un equipo en una red es conseguir tres cosas: que tenga **conexión física** (un cable bien hecho o una asociación wifi), que tenga una **dirección lógica** correcta (IP, máscara, {{< g "gateway" "puerta de enlace" >}} y DNS) y que **se pueda comprobar** que llega a donde tiene que llegar. En esta unidad aprendes los estándares {{< g "ethernet" "Ethernet" >}} y 802.11, el {{< g "cableado" "cableado estructurado" >}}, el direccionamiento {{< g "ipv4" "IPv4" >}} con subredes, lo esencial de {{< g "ipv6" "IPv6" >}}, los protocolos que ayudan ({{< g "dhcp" "DHCP" >}}, {{< g "arp" "ARP" >}}, {{< g "icmp" "ICMP" >}}), la configuración de adaptadores en Linux y Windows, cómo documentar la red en mapas y cómo vigilarla con {{< g "snmp" "SNMP" >}}.

{{< ra "RA2" >}}

> [!TIP]
> **Desde cero.** La dirección IP es como la dirección postal de tu casa (calle y número): la **parte de red** es la calle y la **parte de host** el número. La **máscara** dice dónde acaba la calle y empieza el número. Si el destino está en tu calle, vas andando (entrega directa por el conmutador); si no, se lo das al cartero (la **puerta de enlace**).

### Objetivos de aprendizaje

- Identificar los estándares de redes cableadas (IEEE 802.3) e inalámbricas (IEEE 802.11).
- Montar y comprobar cables directos, cruzados y de consola.
- Asignar direcciones IPv4 y máscaras, dividir redes en subredes y reconocer direcciones IPv6.
- Configurar adaptadores cableados e inalámbricos en Linux y Windows.
- Integrar dispositivos y comprobar la conectividad.
- Representar el mapa físico y lógico de una red y monitorizarla con SNMP.

---

## 1. Ethernet (IEEE 802.3)

**Ethernet** es el estándar de las redes locales cableadas. Define la capa física (cables, velocidades) y la subcapa de **control de acceso al medio ({{< g "mac" "MAC" >}})** de la capa de enlace.

### 1.1 La trama Ethernet II

| Preámbulo + SFD | MAC destino | MAC origen | Tipo | Datos | FCS |
|---|---|---|---|---|---|
| 8 bytes | 6 bytes | 6 bytes | 2 bytes (`0x0800` IPv4, `0x86DD` IPv6, `0x0806` ARP) | 46-1500 bytes | 4 bytes (CRC) |

{{< ilustra id="ud02-trama" alt="Trama Ethernet II en orden: preámbulo de 8 bytes, MAC de destino de 6, MAC de origen de 6, tipo de 2, datos de 46 a 1500 y FCS de 4. La MAC de destino dice para quién es, el tipo dice qué lleva dentro y el FCS permite saber si ha llegado bien." pie="Tres preguntas que se responden mirando la trama. Los bloques no están a escala." >}}

La **dirección MAC** tiene 48 bits escritos en {{< g "binario" "hexadecimal" >}} (`00:1A:2B:3C:4D:5E`). Los 24 primeros bits son el **OUI**, que identifica al fabricante. La MAC `FF:FF:FF:FF:FF:FF` es la de **difusión**: la trama va a todos.

### 1.2 CSMA/CD

En el Ethernet original todos compartían el cable. **CSMA/CD** (acceso múltiple por detección de portadora con detección de colisiones) funciona así: escucho si alguien transmite; si está libre, transmito; si detecto una colisión, envío una señal de atasco, espero un tiempo aleatorio y vuelvo a intentarlo. Con **{{< g "conmutador" "conmutadores" >}} y dúplex completo** ya no hay colisiones y CSMA/CD queda inactivo, aunque el estándar lo mantiene.

### 1.3 Variantes de Ethernet

| Nombre | Velocidad | Medio | Distancia máx. |
|---|---|---|---|
| 100BASE-TX (Fast Ethernet) | 100 Mb/s | UTP cat. 5 | 100 m |
| **1000BASE-T** (Gigabit) | 1 Gb/s | UTP cat. 5e/6 (4 pares) | 100 m |
| 1000BASE-SX / LX | 1 Gb/s | Fibra multimodo / monomodo | 550 m / 5-10 km |
| 2.5GBASE-T / 5GBASE-T | 2,5 / 5 Gb/s | UTP cat. 5e / 6 | 100 m |
| **10GBASE-T** | 10 Gb/s | UTP cat. 6A | 100 m |
| 10GBASE-SR / LR | 10 Gb/s | Fibra multimodo / monomodo | 300-400 m / 10 km |

La nomenclatura se lee: **velocidad** + **BASE** (banda base) + **medio** (T = par trenzado, S/L = fibra de onda corta/larga).

## 2. Redes inalámbricas (IEEE 802.11)

### 2.1 Terminología

| Término | Significado |
|---|---|
| **SSID** | Nombre de la red inalámbrica (hasta 32 caracteres) |
| **BSS** | Conjunto básico de servicio: un punto de acceso y sus clientes |
| **BSSID** | Identificador del BSS: la MAC de la radio del punto de acceso |
| **ESS** | Varios BSS con el mismo SSID unidos por la red cableada (el usuario pasa de uno a otro: *roaming*) |
| **IBSS** | Red *ad hoc*: equipos entre sí sin punto de acceso |
| **CSMA/CA** | Acceso al medio con **prevención** de colisiones: en radio no se pueden detectar, así que se espera, se confirma cada trama (ACK) y opcionalmente se reserva el canal (RTS/CTS) |

### 2.2 Estándares

| Estándar | Nombre comercial | Bandas | Velocidad máxima teórica | Año |
|---|---|---|---|---|
| 802.11b / g | — | 2,4 GHz | 11 / 54 Mb/s | 1999 / 2003 |
| 802.11a | — | 5 GHz | 54 Mb/s | 1999 |
| 802.11n | **Wi-Fi 4** | 2,4 y 5 GHz | 600 Mb/s | 2009 |
| 802.11ac | **Wi-Fi 5** | 5 GHz | ~6,9 Gb/s | 2013 |
| 802.11ax | **Wi-Fi 6 / 6E** | 2,4, 5 (y 6 GHz en 6E) | ~9,6 Gb/s | 2019-2021 |
| 802.11be | **Wi-Fi 7** | 2,4, 5 y 6 GHz | ~46 Gb/s | 2024 |

En **2,4 GHz** solo hay tres canales que no se solapan (1, 6 y 11): llega más lejos pero hay más interferencias. **5 y 6 GHz** tienen muchos más canales y menos ruido, con menos alcance.

### 2.3 Asociación, autenticación y cifrado

Un cliente se une a una WLAN en tres pasos: **descubre** la red (balizas o *beacons* que emite el AP, o sondas que envía el cliente), se **autentica** y se **asocia**. La seguridad ha evolucionado así:

| Mecanismo | Estado | Comentario |
|---|---|---|
| Red abierta | Solo para invitados, con portal cautivo | Sin cifrado (salvo OWE, *Enhanced Open*) |
| **WEP** | **Roto** | Se descifra en minutos. No usar nunca |
| **WPA** (TKIP) | Obsoleto | Transición desde WEP |
| **WPA2-Personal** (AES-CCMP, clave compartida) | Aceptable con clave larga | Casa, pequeñas oficinas |
| **WPA2/WPA3-Enterprise** (802.1X + servidor RADIUS) | Recomendado en empresa | Cada usuario entra con su propia credencial |
| **WPA3-Personal** (SAE) | Recomendado | Resiste ataques de diccionario fuera de línea |

{{< practicas "ud02-integracion/ud02-teoria#2" >}}

## 3. Cableado estructurado

El **cableado estructurado** es una forma normalizada de cablear un edificio para que cualquier toma sirva para cualquier equipo. Las normas de referencia son **ANSI/TIA-568** e **ISO/IEC 11801**.

```mermaid
flowchart LR
    EXT[Entrada del operador] --> CPD["Cuarto de equipos<br/>(CPD)"]
    CPD -->|Cableado vertical<br/>o troncal: fibra| A1[Armario de planta 1]
    CPD -->|fibra| A2[Armario de planta 2]
    A1 -->|Cableado horizontal<br/>UTP ≤ 90 m| T1[Toma de usuario]
    T1 -->|Latiguillo| PC[PC]
```

| Subsistema | Qué incluye |
|---|---|
| **Instalación de entrada** | Donde llega el operador |
| **Cuarto de equipos / CPD** | Servidores, núcleo de la red |
| **Cableado vertical (troncal)** | Une el CPD con los armarios de cada planta, normalmente con fibra |
| **Armario de telecomunicaciones** | Paneles de parcheo y conmutadores de acceso |
| **Cableado horizontal** | Del panel de parcheo a cada toma: **máximo 90 m** de cable fijo + 10 m de latiguillos = 100 m |
| **Área de trabajo** | La toma de la pared y el latiguillo hasta el equipo |

### 3.1 Cables de pares: directo, cruzado y de consola

Los conectores RJ-45 se crimpan siguiendo las normas **T568A** o **T568B**:

| Pin | T568A | T568B |
|--:|---|---|
| 1 | Blanco-verde | **Blanco-naranja** |
| 2 | Verde | **Naranja** |
| 3 | Blanco-naranja | **Blanco-verde** |
| 4 | Azul | Azul |
| 5 | Blanco-azul | Blanco-azul |
| 6 | Naranja | **Verde** |
| 7 | Blanco-marrón | Blanco-marrón |
| 8 | Marrón | Marrón |

{{< ilustra id="ud02-t568" alt="Dos conectores RJ-45 vistos con los contactos hacia arriba. T568A, del 1 al 8: blanco-verde, verde, blanco-naranja, azul, blanco-azul, naranja, blanco-marrón y marrón. T568B: blanco-naranja, naranja, blanco-verde, azul, blanco-azul, verde, blanco-marrón y marrón." pie="Busca las diferencias: solo cambian de sitio los pines 1, 2, 3 y 6." >}}

| Cable | Extremos | Para qué |
|---|---|---|
| **Directo** | T568B – T568B (o A – A) | Equipos de distinto tipo: PC ↔ conmutador, router ↔ conmutador |
| **Cruzado** | T568A – T568B | Equipos del mismo tipo: PC ↔ PC, conmutador ↔ conmutador, router ↔ PC |
| **Consola** (*rollover*) | Pines invertidos 1↔8, 2↔7… (RJ-45 a DB-9 o a USB) | Configurar un conmutador o un router desde el puerto *Console* |

> [!NOTE]
> Casi todos los equipos actuales tienen **Auto-MDIX**: detectan el tipo de cable y cruzan solos. Aun así hay que saber montar los dos, y en Packet Tracer **sí importa** usar el cable correcto si desactivas Auto-MDIX.

{{< practicas "ud02-integracion/ud02-teoria#3" >}}

## 4. Sistemas de numeración

Las direcciones se manejan en tres bases:

| Decimal | Binario | Hexadecimal |
|--:|---|---|
| 0 | 0000 0000 | 00 |
| 10 | 0000 1010 | 0A |
| 128 | 1000 0000 | 80 |
| 192 | 1100 0000 | C0 |
| 224 | 1110 0000 | E0 |
| 255 | 1111 1111 | FF |

Para pasar un octeto de binario a decimal suma los pesos de los bits a 1: **128 64 32 16 8 4 2 1**. Por ejemplo, `1010 1000` = 128 + 32 + 8 = **168**. Cada dígito hexadecimal son 4 bits.

## 5. Direccionamiento IPv4

Una dirección **IPv4** tiene **32 bits**, escritos como cuatro octetos en decimal: `192.168.10.77`. La **máscara** (o el **prefijo**, `/24`) indica cuántos bits son de red.

### 5.1 Direcciones especiales de cada red

En una red `192.168.10.0/24`:

| Dirección | Valor | Uso |
|---|---|---|
| **Red** | `192.168.10.0` | Bits de host a 0. Identifica la red; no se asigna a equipos |
| **Hosts** | `192.168.10.1` – `.254` | Equipos. Normalmente la primera (`.1`) es la puerta de enlace |
| **Difusión** | `192.168.10.255` | Bits de host a 1. Llega a todos los equipos de la red |

Número de hosts utilizables: **2<sup>h</sup> − 2**, donde *h* son los bits de host.

### 5.2 Clases, direcciones privadas y especiales

Las **clases** (A: 1-126, B: 128-191, C: 192-223, D: multidifusión, E: experimental) son historia: desde 1993 se usa **{{< g "cidr" "CIDR" >}}** y el prefijo puede ser cualquiera. Sí siguen vigentes estos rangos:

| Rango | Uso |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | **Privadas** (RFC 1918): no se enrutan en Internet |
| `127.0.0.0/8` | Bucle local (*loopback*) |
| `169.254.0.0/16` | Enlace local (APIPA): el equipo no consiguió DHCP |
| `100.64.0.0/10` | Compartidas por los operadores (CGNAT) |
| `224.0.0.0/4` | Multidifusión |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Documentación (los ejemplos de estos apuntes) |

### 5.3 Subredes

**Dividir en subredes** es tomar bits de la parte de host para crear varias redes más pequeñas. Cada bit prestado **duplica** el número de subredes y **divide a la mitad** sus hosts.

**Ejemplo.** Hortanova tiene `192.168.10.0/24` y quiere **4 subredes** iguales. Necesita 2 bits (2² = 4), así que el prefijo pasa a **/26** (máscara `255.255.255.192`) y cada subred tiene 2⁶ − 2 = **62 hosts**. El **salto** entre subredes es 256 − 192 = **64**.

| Subred | Red | Primer host | Último host | Difusión |
|--:|---|---|---|---|
| 0 | `192.168.10.0/26` | `.1` | `.62` | `.63` |
| 1 | `192.168.10.64/26` | `.65` | `.126` | `.127` |
| 2 | `192.168.10.128/26` | `.129` | `.190` | `.191` |
| 3 | `192.168.10.192/26` | `.193` | `.254` | `.255` |

{{< ilustra id="ud02-subredes" alt="La red 192.168.10.0/24, de 256 direcciones, partida en cuatro subredes /26 de 62 equipos, que empiezan en .0, .64, .128 y .192. La dirección 192.168.10.77 cae en la segunda, entre .64 y .127." pie="Partir en subredes es cortar la misma cinta en trozos iguales. Busca siempre en qué trozo cae la IP." >}}

**¿A qué red pertenece una IP?** Se hace un **AND** bit a bit entre la IP y la máscara: `192.168.10.77 AND 255.255.255.192` → el último octeto `0100 1101 AND 1100 0000 = 0100 0000` = 64. Red: `192.168.10.64/26`.

Prueba con la calculadora: cambia la IP y mueve el prefijo para ver cómo se desplaza la frontera entre red y host.

{{< subred ip="192.168.10.77" prefijo="26" >}}

| Prefijo | Máscara | Salto (último octeto) | Hosts |
|---|---|--:|--:|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

> [!NOTE]
> Si las subredes necesitan **tamaños distintos** (100 equipos en una, 10 en otra) se usa **{{< g "vlsm" "VLSM" >}}**, y para anunciar varias redes como una sola, **superredes** o **CIDR**. Los dos se trabajan a fondo en la [UD06](/ud06-enrutamiento/ud06-teoria/).

> [!TIP]
> **El número mágico de las subredes.** Resta a 256 el último número de la máscara. Con 255.255.255.224 sale 32, así que las redes empiezan en 0, 32, 64, 96… Busca entre qué dos cae tu IP y ya tienes la red y la difusión.

{{< practicas "ud02-integracion/ud02-teoria#5" >}}

## 6. Direccionamiento IPv6

**IPv6** usa direcciones de **128 bits** escritas en 8 grupos de 4 dígitos hexadecimales: `2001:0db8:0020:0010:0000:0000:0000:0001`. Se **abrevian** quitando los ceros a la izquierda de cada grupo y sustituyendo **una sola vez** la secuencia más larga de grupos a cero por `::` → `2001:db8:20:10::1`.

| Tipo | Prefijo | Para qué |
|---|---|---|
| **Unidifusión global** | `2000::/3` | Direcciones públicas en Internet (`2001:db8::/32` es de documentación) |
| **Enlace local** | `fe80::/10` | Solo dentro del segmento. Todo interfaz IPv6 tiene una, automática |
| **Local única** | `fc00::/7` (en la práctica `fd00::/8`) | Equivalente a las privadas |
| **Multidifusión** | `ff00::/8` | Un grupo de equipos. En IPv6 **no hay difusión** |
| **Bucle local** | `::1/128` | El propio equipo |

En una LAN se usa casi siempre un prefijo **/64**: los 64 primeros bits son la red y los otros 64 el identificador del interfaz. Un equipo puede configurarse solo con **SLAAC** (el {{< g "router" "router" >}} anuncia el prefijo y el equipo genera su parte), con **DHCPv6** o manualmente. En lugar de ARP, IPv6 usa **NDP** (descubrimiento de vecinos, con mensajes ICMPv6).

{{< practicas "ud02-integracion/ud02-teoria#6" >}}

## 7. Protocolos de apoyo: DHCP, ARP e ICMP

### 7.1 DHCP

**DHCP** reparte automáticamente IP, máscara, puerta de enlace y DNS. El diálogo tiene cuatro mensajes (**DORA**):

```mermaid
sequenceDiagram
    participant C as Cliente (0.0.0.0)
    participant S as Servidor DHCP
    C->>S: DISCOVER (difusión: ¿hay algún servidor?)
    S->>C: OFFER (te ofrezco 10.20.0.150)
    C->>S: REQUEST (difusión: me quedo con 10.20.0.150)
    S->>C: ACK (confirmado, durante 24 h)
```

La dirección se presta por un tiempo (**concesión** o *lease*). Las **reservas** asocian siempre la misma IP a una MAC (impresoras, servidores).

### 7.2 ARP y RARP

**ARP** traduce una IP de la red local a su MAC: el equipo pregunta por difusión «¿quién tiene 10.20.0.129?» y el dueño responde con su MAC. La respuesta se guarda en la **caché ARP** (`ip neigh` en Linux, `arp -a` en Windows). **RARP** hacía lo contrario (de MAC a IP) y lo sustituyeron BOOTP y DHCP.

### 7.3 ICMP

**ICMP** transporta mensajes de control y error: *echo request/reply* (lo que usa **ping**), *destination unreachable*, *time exceeded* (lo que aprovecha **traceroute**, aumentando el TTL de uno en uno).

{{< animacion titulo="DHCP: los cuatro mensajes DORA" alto="230" >}}
nodos:
  - {id: pc, x: 100, y: 120, t: "PC nuevo", sub: "sin IP", forma: pc, w: 130, h: 64, c: 1}
  - {id: srv, x: 540, y: 120, t: "Servidor DHCP", sub: "pool 192.168.10.100-200", forma: cilindro, w: 190, h: 76, c: 3}
  - {id: m, x: 320, y: 210, t: "", forma: texto, w: 480, h: 20}
pasos:
  - texto: "El PC se conecta a la red. No tiene dirección IP ni sabe quién es el servidor: va a **preguntar a todos**."
    mostrar: [pc, srv, m]
  - texto: "**D**iscover: el PC envía un *broadcast*: «¿hay algún servidor DHCP?»"
    cambiar: {m: "DHCPDISCOVER (a todos, 255.255.255.255)"}
    viaje: [{de: pc, a: srv, t: "Discover", c: 1}]
  - texto: "**O**ffer: el servidor ofrece una dirección libre del *pool*, con máscara, puerta de enlace, DNS y tiempo de concesión."
    cambiar: {m: "DHCPOFFER: 192.168.10.101 /24, gw .1, DNS .1, 8 h"}
    viaje: [{de: srv, a: pc, t: "Offer", c: 3}]
  - texto: "**R**equest: el PC dice «acepto esa oferta» (y avisa a otros servidores de que rechaza las suyas)."
    cambiar: {m: "DHCPREQUEST: quiero 192.168.10.101"}
    viaje: [{de: pc, a: srv, t: "Request", c: 1}]
  - texto: "**A**ck: el servidor confirma y apunta la concesión. El PC ya puede usar la red."
    cambiar: {m: "DHCPACK ✔ · IP 192.168.10.101 asignada", pc: {sub: "192.168.10.101"}}
    resaltar: [pc]
    viaje: [{de: srv, a: pc, t: "Ack", c: 2}]
{{< /animacion >}}

{{< practicas "ud02-integracion/ud02-teoria#7" >}}

## 8. Adaptadores de red

### 8.1 En Linux (Debian 13)

```bash
ip -br link                      # interfaces y su estado
ip -br address                   # direcciones
sudo ip address add 10.20.0.140/26 dev enp0s3    # IP temporal (se pierde al reiniciar)
sudo ip route add default via 10.20.0.129
```

Configuración permanente en Debian con **ifupdown** (`/etc/network/interfaces`):

```text
auto enp0s3
iface enp0s3 inet static
    address 10.20.0.140/26
    gateway 10.20.0.129
    dns-nameservers 10.20.1.2

iface enp0s3 inet6 auto
```

En escritorios con **NetworkManager** se usa `nmcli`:

```bash
nmcli con mod "Wired connection 1" ipv4.method manual \
  ipv4.addresses 10.20.0.140/26 ipv4.gateway 10.20.0.129 ipv4.dns 10.20.1.2
nmcli con up "Wired connection 1"
nmcli dev wifi connect "Hortanova-Personal" --ask   # unirse a una wifi
```

### 8.2 En Windows 11

- **Gráfico:** *Configuración* → *Red e Internet* → *Ethernet* (o *{{< g "wifi" "Wi-Fi" >}}*) → *Asignación de IP* → *Editar*.
- **Consola:** `ipconfig /all`, `ipconfig /release` y `/renew` (DHCP), `netsh interface ipv4 set address "Ethernet" static 10.20.0.141 255.255.255.192 10.20.0.129`.
- **PowerShell:** `Get-NetIPConfiguration`, `New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.20.0.141 -PrefixLength 26 -DefaultGateway 10.20.0.129`.

> [!WARNING]
> **Error típico:** escribir bien la IP y mal la máscara. El equipo llega a unos vecinos y a otros no, y parece un fallo de cable. Comprueba siempre las dos.

{{< practicas "ud02-integracion/ud02-teoria#8" >}}

## 9. Comprobar la conectividad

Se comprueba **de dentro hacia fuera**, para saber en qué punto se rompe:

| Paso | Comando (Linux · Windows) | Si falla… |
|--:|---|---|
| 1 | `ping 127.0.0.1` | La pila TCP/IP del propio equipo está mal |
| 2 | `ping <mi IP>` | El adaptador o su configuración |
| 3 | `ping <puerta de enlace>` | Cable, conmutador, VLAN o máscara |
| 4 | `ping <IP de otra red>` | La puerta de enlace o las rutas del router |
| 5 | `ping www.ejemplo.es` | El **DNS** (si el paso 4 funciona) |
| 6 | `traceroute` · `tracert` | En qué salto se pierde |

Otros comandos útiles: `ip neigh` / `arp -a` (caché ARP), `ss -tulpn` / `netstat -ano` (puertos abiertos), `nslookup` o `dig` (DNS), `ethtool enp0s3` (velocidad y dúplex negociados).

> [!TIP]
> **Diagnostica de cerca a lejos.** Haz ping a 127.0.0.1, después a tu puerta de enlace, después a 8.8.8.8 y al final a un nombre. El primero que falla te dice dónde está el problema.

{{< practicas "ud02-integracion/ud02-teoria#9" >}}

## 10. Diseño jerárquico y documentación

Las redes de empresa se diseñan en **tres capas**:

| Capa | Función | Equipos |
|---|---|---|
| **Núcleo** | Transportar mucho tráfico muy rápido y sin fallos | Conmutadores multicapa redundantes |
| **Distribución** | Políticas: enrutamiento entre VLAN, ACL, agregación | Conmutadores multicapa |
| **Acceso** | Conectar los equipos finales | Conmutadores de acceso, puntos de acceso |

En redes pequeñas, núcleo y distribución se unen (**núcleo colapsado**). Toda red debe estar **documentada** con dos mapas:

- **Mapa físico:** dónde está cada equipo, armario, toma y cable, y por qué puerto se conecta.
- **Mapa lógico:** redes, {{< g "vlan" "VLAN" >}}, direcciones, puertas de enlace y protocolos.

Herramientas: diagrams.net, Packet Tracer (vistas *Logical* y *Physical*), Nmap para descubrir equipos (`nmap -sn 10.20.0.128/26`) y los propios protocolos CDP/LLDP de los equipos de red.

{{< practicas "ud02-integracion/ud02-teoria#10" >}}

## 11. Monitorización con SNMP

**SNMP** (*Simple Network Management Protocol*) permite consultar y vigilar los equipos de red desde una estación de gestión.

| Elemento | Qué es |
|---|---|
| **Gestor** (NMS) | Programa que pregunta y recibe avisos: LibreNMS, Zabbix, Nagios, PRTG |
| **Agente** | Servicio que corre en el equipo gestionado (conmutador, router, servidor) |
| **MIB** | Base de información: el «catálogo» de lo que se puede consultar |
| **OID** | Identificador numérico de cada dato, por ejemplo `1.3.6.1.2.1.1.5.0` = nombre del equipo (`sysName`) |
| **Comunidad** | En SNMPv1/v2c, una palabra que hace de contraseña (viaja **en claro**) |
| **Trap** | Aviso que el agente envía por su cuenta al gestor (un puerto que se cae) |

Las operaciones son **GET** (consultar), **GETNEXT/GETBULK** (recorrer), **SET** (modificar) y **TRAP/INFORM** (avisar). Usa UDP **161** (consultas) y **162** (traps). La versión **SNMPv3** añade usuarios, autenticación y cifrado: es la que debe usarse en producción.

{{< practicas "ud02-integracion/ud02-teoria#11" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Cuál es la dirección de difusión de la red a la que pertenece 172.16.5.200/27?"
  options: ["172.16.5.223", "172.16.5.255", "172.16.5.207", "172.16.5.231"]
  answer: 0
  explain: "/27 da saltos de 32: 192-223. La red es 172.16.5.192 y la difusión 172.16.5.223."
- q: "Un PC tiene la IP 169.254.33.10. ¿Qué ha pasado?"
  options: ["Tiene una IP pública", "No ha conseguido respuesta de un servidor DHCP", "Está en una VLAN de gestión", "Usa IPv6"]
  answer: 1
  explain: "169.254.0.0/16 es el rango de enlace local (APIPA) que el equipo se asigna cuando DHCP falla."
- q: "¿Qué cable necesitas para configurar un conmutador nuevo desde su puerto Console?"
  options: ["Directo", "Cruzado", "De consola (rollover)", "Fibra"]
  answer: 2
  explain: "El puerto de consola usa un cable con los pines invertidos, normalmente RJ-45 a USB o DB-9."
- q: "¿Cómo se abrevia correctamente 2001:0db8:0000:0000:0010:0000:0000:0001?"
  options: ["2001:db8::10::1", "2001:db8::10:0:0:1", "2001:db8:0:0:10::1", "Las dos últimas son válidas"]
  answer: 3
  explain: "El :: solo puede usarse una vez; da igual qué bloque de ceros sustituya, aunque se recomienda el más largo (y el primero si empatan)."
- q: "Puedes hacer ping a 8.8.8.8 pero no abrir ningún nombre de dominio. ¿Qué revisas?"
  options: ["El cable", "La puerta de enlace", "El servidor DNS configurado", "La máscara"]
  answer: 2
  explain: "Si llegas a una IP de Internet, el cable, la máscara y la puerta de enlace funcionan: falla la resolución de nombres."
- q: "¿Por qué no se debe usar WEP?"
  options: ["Porque es lento", "Porque su cifrado se rompe en minutos", "Porque solo funciona en 5 GHz", "Porque necesita RADIUS"]
  answer: 1
  explain: "WEP tiene fallos de diseño que permiten recuperar la clave capturando tráfico."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud02-integracion/ud02-juego/): quiz, parejas y caza de errores.
