---
title: "UD01 · Prácticas"
weight: 2
bookToc: true
---

# UD01 · Prácticas

{{< ra "RA1" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [1.1 Tu red, dibujada](#práctica-11--tu-red-dibujada) | Guiada | ●○○ | 2 | RA1: a, c, g |
| [1.2 Medios de transmisión en la mano](#práctica-12--medios-de-transmisión-en-la-mano) | Guiada | ●○○ | 2 | RA1: b |
| [1.3 Encapsulamiento con Wireshark](#práctica-13--encapsulamiento-con-wireshark) | Guiada | ●●○ | 3 | RA1: d, e, f |
| [1.4 Primer contacto con Packet Tracer](#práctica-14--primer-contacto-con-packet-tracer) | Guiada | ●○○ | 2 | RA1: f, h |
| [1.5 Cada dispositivo en su capa](#práctica-15--cada-dispositivo-en-su-capa) | Autónoma | ●○○ | 1,5 | RA1: g, h |
| [Tarea del proyecto · Inventario y topología de Hortanova](#tarea-del-proyecto--inventario-y-topología-de-hortanova) | Proyecto | ●○○ | 1,5 | RA1: c, g, h |
| **Total** | | | **12 h** | |

## Preparación

Instala **Packet Tracer** (con tu cuenta de Networking Academy) y **Wireshark** en tu máquina o usa la máquina virtual Debian 13 del aula ([entorno](/guia/entorno/)).

```bash
sudo apt update && sudo apt install -y wireshark curl
sudo usermod -aG wireshark "$USER"   # capturar sin ser root; cierra sesión y vuelve a entrar
```

---

## Práctica 1.1 · Tu red, dibujada

{{< practica num="1.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA1: a, c, g" entorno="Debian 13 o Windows 11 · diagrams.net" entrega="p1_1.md + diagrama" >}}

{{< teoria "1.1" >}}

#### Objetivo

Reconocer los elementos, el tipo de red y la {{< g "topologia" "topología" >}} de una red que conoces: la de tu casa (o la del aula).

#### Desarrollo

{{% steps %}}

1. **Inventario.** Haz una tabla con **todos** los dispositivos conectados en tu casa: PC, móviles, televisor, consola, impresora, {{< g "router" "router" >}} del operador, repetidores wifi… Para cada uno anota si es **equipo final o intermedio** y si se conecta **por cable o por wifi**.

2. **Tu equipo en la red.** Averigua tu dirección IP, tu máscara, tu {{< g "gateway" "puerta de enlace" >}} y tu {{< g "mac" "dirección MAC" >}}.

    ```bash
    ip -br address        # Linux: direcciones de cada interfaz
    ip route              # la línea "default via" es la puerta de enlace
    ip -br link           # direcciones MAC
    ```

    ```text
    ipconfig /all         (Windows)
    ```

3. **El router de casa por dentro.** El aparato del operador hace muchas funciones a la vez. Identifica cuáles: router, conmutador (¿cuántos puertos?), punto de acceso wifi, módem u ONT (fibra), servidor {{< g "dhcp" "DHCP" >}}, cortafuegos.

4. **Dibuja** la red en [diagrams.net](https://app.diagrams.net/) con los iconos de *Network*. Señala el **tipo de red** (PAN, {{< g "lanwan" "LAN" >}}, WLAN, WAN) de cada parte y la **topología física**.

5. **Por qué crece.** Compara con la red de tu casa de hace diez años (pregunta en casa). Escribe tres **factores** que expliquen la diferencia.

{{% /steps %}}

#### Lista de comprobación

- [ ] La tabla tiene todos los equipos, con su papel y su medio.
- [ ] Sabes tu IP, máscara, puerta de enlace y MAC.
- [ ] Has separado las funciones del router de casa.
- [ ] El diagrama indica tipos de red y topología.
- [ ] Hay tres factores de crecimiento argumentados.

---

## Práctica 1.2 · Medios de transmisión en la mano

{{< practica num="1.2" tipo="Guiada" duracion="2 h" nivel="1" ra="RA1: b" entorno="Muestras de cable del aula" entrega="p1_2.md" >}}

{{< teoria "1.2" >}}

#### Objetivo

Diferenciar los medios de transmisión reales: coaxial, {{< g "utp" "UTP" >}}, FTP, {{< g "stp" "STP" >}}, fibra multimodo y monomodo, y los conectores de cada uno.

#### Desarrollo

{{< ilustra id="ud01-conectores" alt="Cuatro conectores: RJ-45 para par trenzado, F para coaxial, SC cuadrado y LC más pequeño y con pestaña, los dos para fibra. Color de la cubierta de la fibra: naranja para OM1 y OM2, aguamarina para OM3 y OM4, amarilla para OS2." pie="Guía rápida para reconocer las muestras. El color orienta, pero manda lo que pone en la cubierta." >}}

{{% steps %}}

1. **Estaciones.** En la mesa del profesorado hay seis muestras numeradas. Para cada una, anota en una tabla: tipo de medio, categoría o tipo (lee lo que viene impreso en la cubierta), conector, si está apantallado, distancia máxima y velocidad.

2. **Lee la cubierta.** Copia literalmente el texto de dos cables (por ejemplo `CAT.6 U/UTP 4PR 23AWG LSZH`) y explica cada parte: categoría, apantallado (U/UTP, F/UTP, S/FTP), número de pares, calibre y tipo de cubierta (LSZH, sin halógenos).

3. **Fibra.** Distingue la multimodo (cubierta naranja o aguamarina, OM3/OM4) de la monomodo (amarilla, OS2). Identifica los conectores **LC** y **SC**.

    > [!CAUTION]
    > **Nunca mires el extremo de una fibra conectada.** La luz de los transceptores es infrarroja: no la ves, pero puede dañar la retina.

4. **Inalámbrico.** Con una aplicación de análisis wifi en el móvil, o con `nmcli dev wifi` en Linux, lista las redes que ves, su **banda** (2,4, 5 o 6 GHz), su **canal** y su **intensidad** de señal. Muévete a otra aula y compara: ¿qué factores físicos afectan?

    ```bash
    nmcli -f SSID,CHAN,FREQ,SIGNAL,SECURITY dev wifi list
    ```

5. **Elige el medio.** Para cada caso, justifica el medio: (a) PC de una oficina a 30 m del armario; (b) dos edificios a 800 m; (c) almacén con carretillas eléctricas y motores; (d) socio con el móvil en el salón de actos.

{{% /steps %}}

#### Lista de comprobación

- [ ] Las seis muestras están identificadas con conector, distancia y velocidad.
- [ ] Sabes interpretar la nomenclatura U/UTP, F/UTP y S/FTP.
- [ ] Distingues fibra multimodo y monomodo y los conectores LC y SC.
- [ ] Tienes la lista de redes wifi con banda y canal.
- [ ] Los cuatro casos tienen un medio justificado.

---

## Práctica 1.3 · Encapsulamiento con Wireshark

{{< practica num="1.3" tipo="Guiada" duracion="3 h" nivel="2" ra="RA1: d, e, f" entorno="Debian 13 · Wireshark · curl" entrega="p1_3.md + captura .pcapng" >}}

{{< teoria "1.3" >}}

#### Objetivo

Ver con tus ojos las capas, las cabeceras y las direcciones de cada nivel en tráfico real.

#### Desarrollo

{{% steps %}}

1. **Empieza a capturar.** Abre Wireshark, elige tu interfaz (la que tiene la ruta por defecto) y pulsa la aleta azul (Start). En el filtro de visualización escribe:

    ```text
    dns or tcp.port == 80 or arp
    ```

2. **Genera tráfico.** En una terminal pide una página web sin cifrar (así se ven los datos de aplicación):

    ```bash
    curl -s http://neverssl.com/ -o /dev/null
    ```

    Para la captura cuando termine.

3. **DNS.** Busca la consulta DNS a `neverssl.com`. Despliega el paquete en el panel central y anota, capa por capa: **{{< g "ethernet" "Ethernet" >}} II** ({{< g "mac" "MAC" >}} origen y destino), **{{< g "ipv4" "IPv4" >}}** (IP origen y destino, TTL, {{< g "protocolo" "protocolo" >}} = 17), **UDP** (puertos), **DNS** (pregunta y respuesta). ¿De quién es la MAC de destino? (pista: compárala con la de tu {{< g "gateway" "puerta de enlace" >}} en `ip neigh`).

4. **El saludo TCP.** Filtra por `tcp.port == 80`. Localiza los tres primeros segmentos (**SYN, SYN-ACK, ACK**) y anota los números de secuencia relativos y los puertos. ¿Qué puerto de origen ha elegido tu equipo?

5. **Los datos.** Abre el segmento que contiene `GET / HTTP/1.1`. Haz clic en cada capa y observa en el panel inferior qué bytes ocupa cada cabecera. Rellena:

    | Capa | Protocolo | Bytes de cabecera | Direcciones |
    |---|---|--:|---|
    | Enlace | Ethernet II | 14 (+4 de FCS, que Wireshark no suele mostrar) | MAC → MAC |
    | Red | IPv4 | | IP → IP |
    | Transporte | TCP | | puerto → puerto |
    | Aplicación | HTTP | | — |

6. **Sigue la conversación.** Botón derecho sobre el segmento → *Follow* → *TCP Stream*. Explica qué es un **protocolo** usando lo que ves: quién habla primero, en qué formato y qué responde el otro.

7. **{{< g "arp" "ARP" >}}.** Si aparece algún paquete ARP, explica para qué sirve. Si no, fuerza uno: `sudo ip neigh flush all && ping -c1 <tu puerta de enlace>`.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tienes la captura guardada (`p1_3.pcapng`).
- [ ] Has identificado las cuatro capas {{< g "tcpip" "TCP/IP" >}} del DNS y del HTTP.
- [ ] Has localizado el saludo en tres pasos y los puertos.
- [ ] La tabla de cabeceras está completa.
- [ ] Sabes explicar por qué la MAC de destino es la del {{< g "router" "router" >}} y la IP de destino la del servidor.

---

## Práctica 1.4 · Primer contacto con Packet Tracer

{{< practica num="1.4" tipo="Guiada" duracion="2 h" nivel="1" ra="RA1: f, h" entorno="Cisco Packet Tracer" entrega="p1_4.pkt + p1_4.md" >}}

{{< teoria "1.4" >}}

#### Objetivo

Construir una red mínima en el simulador y seguir un paquete capa por capa en el **modo simulación**, comparando un concentrador con un conmutador.

#### Desarrollo

{{% steps %}}

1. **Red con hub.** Coloca un **Hub-PT** y cuatro **PC-PT**. Únelos con cable directo (*Copper Straight-Through*). Configura en cada PC (*Desktop* → *IP Configuration*) las IP `192.168.1.11` a `.14` con máscara `255.255.255.0`.

2. **Modo simulación.** Pulsa *Simulation* (abajo a la derecha). En *Edit Filters* deja solo **{{< g "icmp" "ICMP" >}}** y **{{< g "arp" "ARP" >}}**. Con el sobre (*Add Simple PDU*) envía un ping de PC1 a PC3 y avanza con *Capture/Forward*. ¿A cuántos PC llega cada trama?

3. **Mira dentro.** Haz clic en el sobre de un paquete: la pestaña *{{< g "osi" "OSI" >}} Model* muestra qué hace cada capa al entrar y salir del dispositivo, y *Inbound/Outbound PDU Details* las cabeceras. Anota qué capas usa el hub.

4. **Cambia el hub por un {{< g "conmutador" "switch" >}}** (**2960**) sin tocar los PC. Repite el ping. ¿A cuántos PC llega ahora? Repite una segunda vez: ¿por qué ya no hay ARP?

5. **Añade un {{< g "router" "router" >}}.** Coloca un router **1941** y una segunda red con otro switch y dos PC (`192.168.2.0/24`). Configura las interfaces del router desde la pestaña *Config* (`192.168.1.1` y `192.168.2.1`, ambas *On*) y la {{< g "gateway" "puerta de enlace" >}} de cada PC. Haz ping entre redes en modo simulación y comprueba **qué capa** usa el router para decidir.

{{% /steps %}}

#### Lista de comprobación

- [ ] El ping funciona en las tres versiones de la red.
- [ ] Explicas la diferencia entre hub (capa 1) y switch (capa 2) con lo que viste.
- [ ] Sabes por qué el segundo ping no necesita ARP.
- [ ] El router llega a la capa 3 y cambia las {{< g "mac" "MAC" >}} de la trama.

---

## Práctica 1.5 · Cada dispositivo en su capa

{{< practica num="1.5" tipo="Autónoma" duracion="1,5 h" nivel="1" ra="RA1: g, h" entorno="Navegador" entrega="p1_5.md" >}}

{{< teoria "1.5" >}}

#### Objetivo

Clasificar elementos físicos y lógicos de una red y situar cada dispositivo de interconexión en su nivel.

#### Enunciado

1. Busca la **ficha técnica** (hoja de datos del fabricante) de tres dispositivos reales: un conmutador gestionable de 24 puertos, un punto de acceso wifi 6 y un {{< g "router" "router" >}} de oficina. Para cada uno resume: puertos y velocidades, capa en la que trabaja, funciones de capa 3 o superiores si las tiene, y gestión (web, consola, SSH, {{< g "snmp" "SNMP" >}}).
2. Clasifica esta lista en **elementos físicos** y **lógicos**: tarjeta de red, {{< g "mac" "dirección MAC" >}}, {{< g "vlan" "VLAN" >}}, conector LC, {{< g "protocolo" "protocolo" >}} {{< g "dhcp" "DHCP" >}}, panel de parcheo, {{< g "tablarutas" "tabla de rutas" >}}, latiguillo, sistema operativo {{< g "ios" "IOS" >}}, armario rack.
3. Completa una tabla con **repetidor, hub, puente, {{< g "conmutador" "switch" >}}, punto de acceso, router, switch multicapa y cortafuegos**: capa {{< g "osi" "OSI" >}}, dirección que usa para decidir y si separa {{< g "colision" "dominios de colisión" >}} o de difusión.

#### Pistas

- La clave de un dispositivo es **qué cabecera lee** para decidir.
- Un mismo aparato (el router de casa) puede tener funciones de varias capas.

#### Lista de comprobación

- [ ] Tres fichas técnicas resumidas con su fuente.
- [ ] Diez elementos bien clasificados.
- [ ] Tabla de ocho dispositivos completa y correcta.

---

## Tarea del proyecto · Inventario y topología de Hortanova

{{< practica etiqueta="Proyecto" num="UD01" tipo="Proyecto" duracion="1,5 h" nivel="1" ra="RA1: c, g, h" entorno="diagrams.net" entrega="hortanova_ud01.md + diagrama" >}}

Lee lo que pide la [cooperativa Hortanova](/guia/proyecto-hortanova/) y entrega:

1. El **inventario** de equipos de cada lugar (Alzira oficinas, almacén, CPD, wifi y Sueca), con su número y si se conectan por cable o por wifi.
2. Una **{{< g "topologia" "topología" >}} física** inicial en estrella extendida: qué {{< g "conmutador" "conmutadores" >}} harían falta en Alzira (cuenta puertos), dónde va el {{< g "router" "router" >}} y cómo se une Sueca.
3. Los **dispositivos de interconexión** que propones, con la capa de cada uno y por qué.
4. El **medio** de cada tramo: puestos, unión entre los armarios de oficinas y almacén (separados 150 m) y enlace con Sueca (lo da un operador).
