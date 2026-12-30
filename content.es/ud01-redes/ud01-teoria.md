---
title: "UD01 · Teoría"
weight: 1
bookToc: true
---

# UD01 · Redes de datos: estructura y modelos

## Resumen del tema

Una **red de datos** es un conjunto de equipos unidos por **medios de transmisión** que se ponen de acuerdo, mediante **{{< g "protocolo" "protocolos" >}}**, para intercambiar información. Para que un vídeo llegue de un servidor a tu móvil intervienen cables, ondas de radio, tarjetas de red, {{< g "conmutador" "conmutadores" >}}, {{< g "router" "routers" >}} y una pila de protocolos que trocea, numera, dirige y comprueba cada fragmento. En esta unidad montas el **mapa mental** que usarás todo el curso: qué tipos de red hay, por dónde viajan los bits, cómo se organizan los protocolos en capas y qué dispositivo trabaja en cada capa.

{{< ra "RA1" >}}

> [!TIP]
> **Desde cero.** Enviar un paquete por una red se parece a mandar una carta: escribes el mensaje (los datos), lo metes en un sobre con la dirección (cabeceras), Correos lo lleva de oficina en oficina (routers) y en el último tramo un cartero lo entrega en el buzón correcto (conmutador y tarjeta de red). Cada nivel solo se ocupa de su parte.

### Objetivos de aprendizaje

- Explicar por qué las redes no paran de crecer y evolucionar.
- Distinguir los medios de transmisión guiados y no guiados y sus características.
- Reconocer los tipos de red por su alcance y las {{< g "topologia" "topologías" >}} físicas y lógicas.
- Describir las arquitecturas {{< g "osi" "OSI" >}} y {{< g "tcpip" "TCP/IP" >}}, sus niveles y qué es un protocolo.
- Explicar el {{< g "encapsulamiento" "encapsulamiento" >}} y cómo trabaja una pila de protocolos.
- Clasificar los elementos de una red y los dispositivos de interconexión por su nivel.

---

## 1. Por qué las redes no dejan de crecer

Hace treinta años una red conectaba unos pocos ordenadores de una oficina. Hoy conecta teléfonos, televisores, coches, sensores de riego y básculas de almacén. Los **factores** que impulsan esa expansión son:

| Factor | Ejemplo |
|---|---|
| **Más dispositivos por persona** | Móvil, portátil, reloj, televisor, altavoz inteligente |
| **Internet de las cosas (IoT)** | Sensores de humedad en un campo de naranjos que envían datos cada minuto |
| **Servicios en la nube** | Correo, ofimática y copias de seguridad que ya no están en el ordenador |
| **Vídeo y tiempo real** | Videollamadas, *streaming* y juegos en línea que exigen ancho de banda y poco retardo |
| **Movilidad** | Trabajar desde cualquier sitio con wifi o 5G |
| **Abaratamiento** | Fibra hasta casa, puntos de acceso y conmutadores cada vez más baratos |
| **Estándares abiertos** | TCP/IP, Ethernet y wifi permiten que equipos de fabricantes distintos se entiendan |

Esta presión obliga a las redes a **evolucionar**: de 10 Mb/s a 10 Gb/s en el puesto de trabajo, de {{< g "ipv4" "IPv4" >}} a {{< g "ipv6" "IPv6" >}} porque se acaban las direcciones, del cable a la radio y de las redes separadas para voz, datos y vídeo a una sola **red convergente**.

## 2. Tipos de red

### 2.1 Por su alcance

| Tipo | Alcance | Ejemplo | Tecnología típica |
|---|---|---|---|
| **PAN** (personal) | Unos metros | Móvil con auriculares y reloj | Bluetooth, USB |
| **LAN** (local) | Un edificio o un campus | La red de un instituto | Ethernet, wifi |
| **MAN** (metropolitana) | Una ciudad | Red de fibra que une las sedes de un ayuntamiento | Fibra, Metro Ethernet |
| **WAN** (extensa) | Países o continentes | La red de un operador; Internet | Fibra, enlaces de operador, satélite |

Otras clasificaciones útiles: **WLAN** ({{< g "lanwan" "LAN" >}} inalámbrica), **SAN** (red de almacenamiento), redes **públicas** frente a **privadas**, y por su relación entre equipos, **cliente-servidor** o **entre iguales** (*peer-to-peer*).

### 2.2 Topologías

La **topología física** es cómo están colocados los cables; la **topología lógica**, cómo circula la información.

{{< ilustra id="ud01-topologias" alt="Cinco topologías. Bus: tres equipos colgados de un cable común. Estrella: cuatro equipos unidos a un conmutador central. Árbol: un conmutador arriba, dos debajo y dos equipos en cada uno. Anillo: cuatro equipos en círculo. Malla: cuatro routers unidos todos con todos." pie="Tapa con el dedo un cable de cada dibujo: ¿quién se queda sin red? En la malla, nadie." >}}

| Topología | Cómo es | Ventaja | Inconveniente | Dónde se ve hoy |
|---|---|---|---|---|
| **Bus** | Un cable común al que se cuelgan todos | Barata | Un corte tumba toda la red; colisiones | Histórica (coaxial) |
| **Estrella** | Todos al mismo dispositivo central | Fácil de ampliar y diagnosticar | El centro es un punto único de fallo | **Cualquier LAN Ethernet** |
| **Estrella extendida / árbol** | Estrellas unidas jerárquicamente | Escala a edificios enteros | Depende de los niveles superiores | Campus, institutos |
| **Anillo** | Cada equipo con el siguiente, cerrado | Acceso ordenado | Un fallo rompe el anillo (salvo doble anillo) | Redes de operador en fibra |
| **Malla** | Varios caminos entre nodos | Muy tolerante a fallos | Cara y compleja | Núcleo de Internet, routers de un operador |

> [!NOTE]
> Una red con **topología física en estrella** (todos los cables van a un concentrador) se comportaba con **topología lógica en bus**: el *hub* repetía cada trama a todos. Con un **conmutador** la topología lógica pasa a ser de **circuitos punto a punto**: cada trama va solo a su destino.

### 2.3 Modos de comunicación

- **Símplex:** en un solo sentido (la emisión de radio).
- **Semidúplex:** en los dos sentidos, pero no a la vez (un *walkie-talkie*; el wifi clásico).
- **Dúplex completo:** en los dos sentidos a la vez (un enlace {{< g "ethernet" "Ethernet" >}} entre PC y conmutador).

{{< ilustra id="ud01-modos" alt="Tres formas de comunicarse. Símplex: una antena envía a un receptor en un solo sentido. Semidúplex: dos equipos se envían por turnos. Dúplex completo: un PC y un conmutador se envían a la vez en los dos sentidos." pie="La diferencia está en las flechas: una sola, dos por turnos o dos a la vez." >}}

> [!TIP]
> **Dibuja la red en un papel antes de abrir Packet Tracer.** Si no puedes señalar con el dedo por dónde va un mensaje, todavía no has entendido la topología.

{{< practicas "ud01-redes/ud01-teoria#2" >}}

## 3. Medios de transmisión

Un **medio de transmisión** es lo que transporta la señal. Se dividen en **guiados** (la señal va por un cable) y **no guiados** (la señal viaja por el aire).

### 3.1 Conceptos para comparar medios

| Concepto | Qué mide | Unidad |
|---|---|---|
| **Ancho de banda** | Rango de frecuencias que admite el medio; por extensión, capacidad teórica | Hz · bit/s |
| **Tasa de transferencia** (*throughput*) | Datos útiles que de verdad pasan | bit/s |
| **Atenuación** | Pérdida de potencia de la señal con la distancia | dB |
| **Diafonía** (*crosstalk*) | Interferencia de un par de cables sobre otro | dB |
| **Interferencia electromagnética (EMI)** | Ruido externo: motores, fluorescentes | — |
| **Retardo** | Tiempo que tarda la señal en recorrer el medio | ms |

Para viajar, los bits se **codifican** (se convierten en niveles de tensión, pulsos de luz u ondas) y, en los medios inalámbricos y las líneas largas, se **modulan** sobre una portadora variando su amplitud, su frecuencia o su fase.

### 3.2 Medios guiados

| Medio | Cómo es | Distancia típica | Velocidades | Uso |
|---|---|---|---|---|
| **Coaxial** | Conductor central, aislante, malla y cubierta | Cientos de metros | Hasta ~1 Gb/s (DOCSIS) | Televisión por cable, redes antiguas |
| **Par trenzado UTP** | 4 pares de cobre trenzados, sin apantallar | **100 m** | Cat 5e: 1 Gb/s · Cat 6: 1 Gb/s (10 Gb/s hasta 55 m) · Cat 6A: 10 Gb/s | **Puestos de trabajo** |
| **Par trenzado FTP / STP** | Igual, con pantalla de aluminio global (F) o por par (S) | 100 m | Igual que UTP, con menos interferencias | Naves industriales, almacenes con motores |
| **Fibra multimodo** | Núcleo de 50 o 62,5 µm; varios haces de luz | Hasta ~550 m a 10 Gb/s | 1-100 Gb/s | Dentro de un edificio, CPD |
| **Fibra monomodo** | Núcleo de ~9 µm; un único haz (láser) | Decenas de km | 10-400 Gb/s | Entre edificios, operadores, fibra hasta casa |

{{< ilustra id="ud01-cables" alt="Cables cortados por la mitad. Coaxial: hilo central, aislante y malla alrededor. UTP: cuatro pares trenzados sin pantalla. STP: cuatro pares, cada uno con su pantalla y otra general. Fibra multimodo: núcleo ancho con varios haces de luz que rebotan. Fibra monomodo: núcleo muy fino con un solo haz recto." pie="Los cables por dentro. Cuanto más fino es el núcleo de la fibra, menos rebota la luz y más lejos llega." >}}

El trenzado del cobre reduce la diafonía y la EMI. La fibra no conduce electricidad: es **inmune a la EMI**, aísla eléctricamente edificios distintos y llega mucho más lejos, pero es más delicada de instalar.

### 3.3 Medios no guiados

| Medio | Frecuencias | Alcance | Ejemplo |
|---|---|---|---|
| **Radio** | 2,4, 5 y 6 GHz | Decenas de metros | Wifi, Bluetooth |
| **Microondas terrestres** | 2-40 GHz, con visión directa | Kilómetros | Radioenlaces entre edificios o repetidores |
| **Satélite** | Bandas Ku, Ka | Global | Internet por satélite en zonas rurales |
| **Infrarrojos** | Luz no visible | Pocos metros, sin obstáculos | Mandos a distancia |

Los factores físicos que más afectan al medio inalámbrico son la **distancia**, los **obstáculos** (paredes, agua, metal), las **interferencias** con otras redes en el mismo canal y el **número de equipos** que comparten el medio.

{{< practicas "ud01-redes/ud01-teoria#3" >}}

## 4. Arquitecturas de red y protocolos

### 4.1 Qué es un protocolo

Un **protocolo de comunicación** es el conjunto de **reglas** que dos equipos siguen para entenderse: el **formato** de los mensajes, su **orden**, qué hacer si algo se pierde y cómo empezar y terminar la conversación. HTTP, TCP, IP y Ethernet son protocolos.

Un protocolo define:

- **Sintaxis:** qué campos tiene cada mensaje y su tamaño.
- **Semántica:** qué significa cada campo y qué acción provoca.
- **Temporización:** cuándo se envía cada mensaje, cuánto se espera una respuesta.

### 4.2 Arquitecturas en capas

Una **arquitectura de red** organiza los protocolos en **capas** o **niveles**. Cada capa ofrece **servicios** a la de encima y usa los de la de debajo, y en cada extremo una capa habla *de igual a igual* con la misma capa del otro equipo. Así puedes cambiar el cable por wifi sin tocar el navegador.

| N.º | Capa OSI | Qué hace | Unidad de datos (PDU) | Ejemplos | TCP/IP |
|--:|---|---|---|---|---|
| 7 | **Aplicación** | Servicios para el usuario | Datos | HTTP, DNS, SMTP, SNMP | **Aplicación** |
| 6 | **Presentación** | Formato, cifrado, compresión | Datos | TLS, JPEG, UTF-8 | (Aplicación) |
| 5 | **Sesión** | Abrir, mantener y cerrar diálogos | Datos | RPC, NetBIOS | (Aplicación) |
| 4 | **Transporte** | Comunicación extremo a extremo entre procesos, puertos, fiabilidad | **Segmento** (TCP) · datagrama (UDP) | TCP, UDP | **Transporte** |
| 3 | **Red** | Direccionamiento lógico y encaminamiento entre redes | **Paquete** | IPv4, IPv6, ICMP | **Internet** |
| 2 | **Enlace de datos** | Entrega en el mismo medio, direcciones MAC, detección de errores | **Trama** | Ethernet, 802.11, PPP | **Acceso a la red** |
| 1 | **Física** | Señales, conectores, velocidades | **Bits** | 1000BASE-T, fibra, radio | (Acceso a la red) |

> [!TIP]
> Una regla para recordar las capas OSI de abajo arriba: **F**ísica, **E**nlace, **R**ed, **T**ransporte, **S**esión, **P**resentación, **A**plicación. OSI es el **modelo de referencia** para explicar y diagnosticar; **TCP/IP** es la **pila que funciona de verdad** en Internet.

### 4.3 Encapsulamiento

Cuando un equipo envía datos, cada capa **añade su cabecera** (y la capa de enlace, también una cola) a lo que le da la capa superior. El receptor hace el camino inverso: **desencapsula**.

```mermaid
flowchart TB
    A["Datos HTTP<br/>GET /pedidos"] --> B["Cabecera TCP + datos<br/>puertos 50312 → 443 = SEGMENTO"]
    B --> C["Cabecera IP + segmento<br/>10.20.0.140 → 10.20.1.10 = PAQUETE"]
    C --> D["Cabecera Ethernet + paquete + FCS<br/>MAC origen → MAC destino = TRAMA"]
    D --> E["0110 1001 0100 ... = BITS en el cable"]
```

Cada cabecera contiene las **direcciones de su capa**:

| Capa | Dirección | Identifica | Ejemplo |
|---|---|---|---|
| Transporte | **Puerto** | El proceso dentro del equipo | 443 (HTTPS), 53 (DNS) |
| Red | **Dirección IP** | El equipo en el conjunto de redes | `10.20.1.10`, `2001:db8:20:30::10` |
| Enlace | **Dirección MAC** | La tarjeta de red en el mismo segmento | `00:1A:2B:3C:4D:5E` |

La dirección IP de origen y destino **no cambia** en todo el viaje (salvo {{< g "nat" "NAT" >}}, UD07); las {{< g "mac" "direcciones MAC" >}} **cambian en cada salto**, porque cada router abre la trama, mira el paquete y lo mete en una trama nueva para el siguiente tramo.

### 4.4 Cómo funciona la pila en las distintas arquitecturas

- En **TCP/IP**, una petición web baja por Aplicación (HTTP) → Transporte (TCP, establece la conexión con el *three-way handshake* SYN, SYN-ACK, ACK) → Internet (IP decide si el destino está en su red o hay que ir a la {{< g "gateway" "puerta de enlace" >}}) → Acceso a la red ({{< g "arp" "ARP" >}} averigua la MAC del siguiente salto y Ethernet envía la trama).
- En **OSI**, las mismas funciones se reparten en siete capas; sesión y presentación, que TCP/IP deja dentro de la aplicación, están separadas.
- Otras arquitecturas históricas (IPX/SPX de Novell, AppleTalk, SNA de IBM) seguían la misma idea de capas con protocolos propios. Hoy prácticamente todo es TCP/IP.

{{< animacion titulo="Encapsulación: cada capa añade su cabecera" alto="250" >}}
nodos:
  - {id: l5, x: 140, y: 40, t: "Aplicación", sub: "Datos", w: 200, h: 36, c: 1}
  - {id: l4, x: 140, y: 85, t: "Transporte", sub: "Segmento (puertos)", w: 200, h: 36, c: 2}
  - {id: l3, x: 140, y: 130, t: "Red", sub: "Paquete (IP)", w: 200, h: 36, c: 3}
  - {id: l2, x: 140, y: 175, t: "Enlace", sub: "Trama (MAC)", w: 200, h: 36, c: 4}
  - {id: l1, x: 140, y: 220, t: "Física", sub: "Bits", w: 200, h: 36, c: 5}
  - {id: d, x: 470, y: 40, t: "DATOS", w: 220, h: 34, c: 1}
  - {id: s, x: 470, y: 85, t: "TCP │ DATOS", w: 220, h: 34, c: 2}
  - {id: p, x: 470, y: 130, t: "IP │ TCP │ DATOS", w: 220, h: 34, c: 3}
  - {id: t, x: 470, y: 175, t: "MAC │ IP │ TCP │ DATOS │ FCS", w: 270, h: 34, c: 4}
  - {id: b, x: 470, y: 220, t: "010011010110…", w: 220, h: 34, c: 5}
pasos:
  - texto: "Enviamos una página web. La aplicación genera los **datos** y los entrega a la capa de transporte."
    mostrar: [l5, l4, l3, l2, l1, d]
    resaltar: [l5, d]
  - texto: "**Transporte** añade su cabecera (puertos origen y destino): ya es un **segmento**."
    mostrar: [s]
    resaltar: [l4, s]
    viaje: [{de: d, a: s, t: "+TCP", c: 2}]
  - texto: "**Red** añade la cabecera IP (direcciones origen y destino): ahora es un **paquete**."
    mostrar: [p]
    resaltar: [l3, p]
    viaje: [{de: s, a: p, t: "+IP", c: 3}]
  - texto: "**Enlace** añade la MAC y un código de comprobación al final: una **trama**."
    mostrar: [t]
    resaltar: [l2, t]
    viaje: [{de: p, a: t, t: "+MAC", c: 4}]
  - texto: "La capa **física** lo convierte en bits (señales eléctricas, luz u ondas). El receptor hace el camino inverso, **quitando una cabecera por capa**."
    mostrar: [b]
    resaltar: [l1, b]
    viaje: [{de: t, a: b, t: "bits", c: 5}]
{{< /animacion >}}

{{< practicas "ud01-redes/ud01-teoria#4" >}}

## 5. Elementos de una red

Los **elementos funcionales** de una red son los que intervienen en la comunicación:

| Tipo | Elementos |
|---|---|
| **Físicos** (hardware) | Equipos finales (PC, servidores, impresoras, teléfonos IP), tarjetas de red, medios (cables, fibra, antenas), conectores (RJ-45, LC, SC), dispositivos de interconexión, armarios y paneles de parcheo |
| **Lógicos** (software) | Protocolos, direcciones (MAC, IP), sistemas operativos de red, servicios (DNS, DHCP), configuraciones (VLAN, rutas) |

Y los **papeles** de los equipos: **equipo final** (origen o destino de los datos), **equipo intermedio** (los reenvía: conmutador, router, punto de acceso) y **medio** (por donde viajan).

{{< practicas "ud01-redes/ud01-teoria#5" >}}

## 6. Dispositivos de interconexión por capa

| Dispositivo | Capa | Qué mira | Qué hace | Dominios |
|---|---|---|---|---|
| **Repetidor** | 1 | Nada: bits | Regenera la señal para llegar más lejos | No separa nada |
| **Concentrador** (*hub*) | 1 | Nada | Repite cada bit por todos los puertos | Un dominio de colisión y de difusión |
| **Puente** (*bridge*) | 2 | MAC | Separa dos segmentos y filtra por MAC | Separa dominios de colisión |
| **Conmutador** (*switch*) | 2 | MAC | Puente con muchos puertos: envía cada trama solo por el puerto del destino | Un dominio de colisión **por puerto**; uno de difusión (por VLAN) |
| **Punto de acceso** | 2 | MAC | Puente entre la red inalámbrica y la cableada | — |
| **Router** (encaminador) | 3 | IP | Une redes distintas y elige el camino | Separa dominios de **difusión** |
| **Conmutador multicapa** | 2 y 3 | MAC e IP | Conmuta y enruta en hardware | Separa difusión entre VLAN |
| **Cortafuegos, balanceador, proxy** | 3-7 | Puertos, aplicación | Filtran, reparten o intermedian | — |

{{< ilustra id="ud01-que-mira" alt="La misma trama llega a tres dispositivos. El concentrador solo ve bits y los repite a todos. El conmutador lee la dirección MAC y elige el puerto. El router abre la trama, lee la dirección IP y elige la red." pie="Cada dispositivo abre el mensaje un poco más que el anterior." >}}

> [!WARNING]
> **Error típico:** decir que un conmutador «reparte Internet». El conmutador une equipos de la misma red. Quien une redes distintas, y por tanto quien te lleva a Internet, es el router.

{{< practicas "ud01-redes/ud01-teoria#6" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿En qué capa del modelo OSI trabaja un conmutador clásico?"
  options: ["Física", "Enlace de datos", "Red", "Transporte"]
  answer: 1
  explain: "Lee la dirección MAC de destino de cada trama para decidir el puerto: capa 2."
- q: "Un paquete viaja de tu PC a un servidor de otra ciudad atravesando cinco routers. ¿Qué cambia en cada salto?"
  options: ["La IP de destino", "La IP de origen", "Las direcciones MAC de la trama", "El puerto de destino"]
  answer: 2
  explain: "Cada router desencapsula la trama y crea una nueva con las MAC del siguiente tramo; las IP no cambian (salvo NAT)."
- q: "Hay que unir dos naves separadas 400 m, con motores eléctricos cerca. ¿Qué medio eliges?"
  options: ["UTP categoría 6", "FTP categoría 6A", "Fibra óptica", "Coaxial"]
  answer: 2
  explain: "El par trenzado llega a 100 m y la fibra es inmune a la interferencia electromagnética."
- q: "¿Qué PDU corresponde a la capa de transporte con TCP?"
  options: ["Trama", "Paquete", "Segmento", "Bit"]
  answer: 2
  explain: "TCP produce segmentos; IP, paquetes; Ethernet, tramas."
- q: "¿Qué dispositivo separa dominios de difusión?"
  options: ["Hub", "Conmutador sin VLAN", "Router", "Repetidor"]
  answer: 2
  explain: "Un router no reenvía las difusiones de capa 2 de una red a otra."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud01-redes/ud01-juego/): quiz, parejas y caza de errores.
