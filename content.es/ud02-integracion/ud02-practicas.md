---
title: "UD02 · Prácticas"
weight: 2
bookToc: true
---

# UD02 · Prácticas

{{< ra "RA2" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [2.1 Montar cables directos, cruzados y de consola](#práctica-21--montar-cables-directos-cruzados-y-de-consola) | Guiada | ●○○ | 4 | RA2: b |
| [2.2 Comprobar los cables](#práctica-22--comprobar-los-cables) | Guiada | ●○○ | 2 | RA2: c |
| [2.3 Subredes IPv4 a mano](#práctica-23--subredes-ipv4-a-mano) | Guiada | ●●○ | 4 | RA2: d |
| [2.4 Adaptadores en Linux y Windows](#práctica-24--adaptadores-en-linux-y-windows) | Guiada | ●●○ | 4 | RA2: e |
| [2.5 Una red inalámbrica segura](#práctica-25--una-red-inalámbrica-segura) | Guiada | ●●○ | 3 | RA2: a, f, g |
| [2.6 Comprobar la conectividad con método](#práctica-26--comprobar-la-conectividad-con-método) | Guiada | ●●○ | 3 | RA2: g |
| [2.7 IPv6 en la red local](#práctica-27--ipv6-en-la-red-local) | Guiada | ●●○ | 2 | RA2: d |
| [2.8 El mapa físico y lógico](#práctica-28--el-mapa-físico-y-lógico) | Guiada | ●○○ | 2 | RA2: h |
| [2.9 Vigilar la red con SNMP](#práctica-29--vigilar-la-red-con-snmp) | Guiada | ●●○ | 3 | RA2: i |
| [Tarea del proyecto · Plan de direcciones de Hortanova](#tarea-del-proyecto--plan-de-direcciones-de-hortanova) | Proyecto | ●●○ | 1 | RA2: d, h |
| **Total** | | | **28 h** | |

---

## Práctica 2.1 · Montar cables directos, cruzados y de consola

{{< practica num="2.1" tipo="Guiada" duracion="4 h" nivel="1" ra="RA2: b" entorno="Crimpadora · cable UTP cat. 6 · RJ-45" entrega="Los tres cables etiquetados" >}}

{{< teoria "2.1" >}}

#### Objetivo

Montar, con las normas T568A y T568B, un cable directo, uno cruzado y uno de consola que funcionen a la primera (o a la segunda).

#### Desarrollo

{{< ilustra id="ud02-montaje" alt="Cuatro pasos para montar un cable. Uno, pelar unos 3 centímetros. Dos, ordenar los hilos en T568B. Tres, cortarlos rectos a 12 milímetros. Cuatro, insertar y crimpar: bien si la cubierta entra en el conector, mal si se queda fuera." pie="El cable en cuatro pasos. Antes de crimpar, compara tu conector con los dos del paso 4." >}}

{{% steps %}}

1. **Corta y pela.** Corta 1,5 m de cable. Con la peladora quita unos 3 cm de cubierta sin dañar el aislante de los pares. Si el cable trae hilo de rasgado o separador en cruz, córtalos al ras.

2. **Ordena.** Destrenza solo lo justo, alisa los hilos y ordénalos según **T568B** (blanco-naranja, naranja, blanco-verde, azul, blanco-azul, verde, blanco-marrón, marrón). Córtalos rectos dejando unos **12 mm**: la cubierta debe quedar dentro del conector.

3. **Inserta y crimpa.** Con la pestaña del RJ-45 hacia abajo, empuja los hilos hasta que se vean las puntas de cobre en el frente del conector. Crimpa con firmeza.

4. **Cable directo:** el otro extremo también en T568B. **Cable cruzado:** el otro extremo en **T568A**. **Cable de consola:** el otro extremo con el orden **completamente invertido** (el pin 1 con el 8, el 2 con el 7…).

5. **Etiqueta** cada cable en los dos extremos con cinta: `DIR`, `CRU` o `CON` y tus iniciales.

6. **Pruébalos de verdad.** Conecta el directo entre un PC y el conmutador del rack; el cruzado entre dos PC con IP fija (`ping`); el de consola, con el adaptador DB-9/USB, al puerto *Console* de un conmutador ([práctica 3.2](/ud03-conmutadores/ud03-practicas/)).

{{% /steps %}}

> [!WARNING]
> El error más común es destrenzar demasiado o dejar la cubierta fuera del conector: el cable funciona en el comprobador, pero falla a 1 Gb/s o se rompe al tirar.

#### Lista de comprobación

- [ ] Los tres cables están etiquetados.
- [ ] La cubierta entra en el conector y los hilos llegan al fondo.
- [ ] El directo y el cruzado pasan el comprobador (práctica 2.2).
- [ ] El cable de consola permite entrar en el conmutador.

---

## Práctica 2.2 · Comprobar los cables

{{< practica num="2.2" tipo="Guiada" duracion="2 h" nivel="1" ra="RA2: c" entorno="Comprobador de cables · Debian 13" entrega="p2_2.md" >}}

{{< teoria "2.2" >}}

#### Objetivo

Verificar con un comprobador la continuidad y el orden de los hilos y diagnosticar cables defectuosos.

#### Desarrollo

{{% steps %}}

1. **Comprobador básico.** Conecta cada extremo a la unidad principal y a la remota. Los LED se encienden del 1 al 8 en orden. Anota la secuencia de LED de la unidad remota para tus tres cables. ¿Cómo se ve un directo? ¿Y un cruzado?

2. **Cables averiados.** El profesorado reparte cuatro cables con defectos. Para cada uno diagnostica qué le pasa: **hilo abierto** (un LED no se enciende), **cortocircuito** (dos LED a la vez), **pares invertidos** o **par separado** (*split pair*, que el comprobador básico no detecta).

3. **Lo que ve el equipo.** Conecta un cable bueno y uno malo a un PC Linux y compara lo que negocia la tarjeta:

    ```bash
    sudo ethtool enp0s3 | grep -E "Speed|Duplex|Link detected"
    ip -s link show enp0s3        # contadores de errores RX/TX
    ```

    Un cable con un par mal crimpado suele negociar **100 Mb/s** en lugar de 1000, porque Fast Ethernet solo usa dos pares.

4. **Certificar no es comprobar.** Busca qué mide un **certificador** de cableado (longitud, atenuación, NEXT, mapa de hilos) y por qué lo exige un instalador al entregar una obra.

{{% /steps %}}

#### Lista de comprobación

- [ ] Sabes leer la secuencia de LED de un directo y de un cruzado.
- [ ] Los cuatro cables averiados están diagnosticados.
- [ ] Has visto la diferencia de velocidad negociada con `ethtool`.
- [ ] Explicas la diferencia entre comprobar y certificar.

---

## Práctica 2.3 · Subredes IPv4 a mano

{{< practica num="2.3" tipo="Guiada" duracion="4 h" nivel="2" ra="RA2: d" entorno="Papel y lápiz · calculadora de la teoría para comprobar" entrega="p2_3.md" >}}

{{< teoria "2.3" >}}

#### Objetivo

Calcular sin ayuda la red, la difusión y el rango de hosts de cualquier dirección y dividir una red en subredes iguales.

#### Desarrollo

{{% steps %}}

1. **Binario.** Pasa a {{< g "binario" "binario" >}}: 172, 200, 15, 248. Pasa a decimal: `1110 0000`, `0011 1111`, `1010 1010`.

2. **¿Qué red?** Para cada dirección calcula red, difusión, primer y último host y número de hosts:

    | Dirección | Red | Difusión | Rango | Hosts |
    |---|---|---|---|--:|
    | `192.168.1.130/25` | | | | |
    | `10.20.0.77/26` | | | | |
    | `172.16.40.33/28` | | | | |
    | `10.0.0.5/30` | | | | |
    | `172.20.130.4/20` | | | | |

3. **¿Se ven?** Di si cada pareja puede comunicarse **sin {{< g "router" "router" >}}** y por qué: (a) `192.168.1.60/26` y `192.168.1.70/26`; (b) `10.1.1.10/24` y `10.1.1.200/24`; (c) `172.16.0.14/28` y `172.16.0.17/28`.

4. **Dividir.** Divide `192.168.50.0/24` en **8 subredes iguales**. Escribe el prefijo, la máscara, los hosts por subred y la tabla de las ocho subredes.

5. **Al revés.** Necesitas subredes de **al menos 25 hosts**. ¿Qué prefijo usarías? ¿Cuántas subredes salen de una /24?

6. **Comprueba** cada resultado con la [calculadora de la teoría](/ud02-integracion/ud02-teoria/#53-subredes) y corrige los errores **explicando** en qué te equivocaste.

{{% /steps %}}

#### Lista de comprobación

- [ ] Conversiones binario-decimal correctas.
- [ ] Las cinco direcciones del paso 2 bien calculadas.
- [ ] Las tres parejas bien razonadas.
- [ ] La tabla de 8 subredes es correcta.
- [ ] Has explicado tus errores, si los hubo.

---

## Práctica 2.4 · Adaptadores en Linux y Windows

{{< practica num="2.4" tipo="Guiada" duracion="4 h" nivel="2" ra="RA2: e" entorno="Debian 13 · Windows 11 · VirtualBox" entrega="p2_4.md + capturas" >}}

{{< teoria "2.4" >}}

#### Objetivo

Configurar adaptadores de red cableados e inalámbricos con dirección estática y dinámica en dos sistemas operativos, de forma temporal y permanente.

#### Contexto

Dos máquinas virtuales (Debian 13 y Windows 11) en la misma **red interna** de VirtualBox llamada `hortanova`, y una tercera Debian que hace de servidor {{< g "dhcp" "DHCP" >}}.

#### Desarrollo

{{% steps %}}

1. **El servidor DHCP.** En la tercera Debian, con IP fija `10.20.0.129/26`, instala y configura un servidor DHCP sencillo:

    ```bash
    sudo apt install -y dnsmasq
    sudo tee /etc/dnsmasq.d/hortanova.conf >/dev/null <<'EOF'
    interface=enp0s3
    dhcp-range=10.20.0.150,10.20.0.180,255.255.255.192,12h
    dhcp-option=option:router,10.20.0.129
    dhcp-option=option:dns-server,10.20.0.129
    EOF
    sudo systemctl restart dnsmasq
    ```

2. **Linux, temporal.** En la Debian cliente asigna `10.20.0.140/26` con `ip address add`, añade la ruta por defecto y haz `ping` al servidor. Reinicia: ¿sigue la IP?

3. **Linux, permanente.** Configura la misma IP en `/etc/network/interfaces` (o con `nmcli` si tienes escritorio), reinicia y comprueba. Después cámbiala a **DHCP** (`iface enp0s3 inet dhcp`) y comprueba qué IP te da dnsmasq:

    ```bash
    sudo ifdown enp0s3 && sudo ifup enp0s3
    ip -br a; ip route; cat /etc/resolv.conf
    ```

4. **Windows, gráfico y consola.** Pon `10.20.0.141/26` por el entorno gráfico. Luego vuelve a DHCP y usa `ipconfig /release`, `ipconfig /renew` e `ipconfig /all`. Anota la concesión (*lease*) que muestra.

5. **Windows, PowerShell.** Repite la IP estática con `New-NetIPAddress` y `Set-DnsClientServerAddress`. Explica qué ventaja tiene hacerlo con un comando frente al ratón.

6. **Inalámbrico.** En un portátil del aula (o en tu equipo) conéctate a la wifi de prácticas con `nmcli dev wifi connect` en Linux y con `netsh wlan show interfaces` en Windows para ver SSID, BSSID, canal, señal y cifrado.

7. **Reserva.** En dnsmasq añade una reserva para la {{< g "mac" "MAC" >}} del Windows (`dhcp-host=<MAC>,10.20.0.160`) y comprueba que siempre recibe esa IP.

{{% /steps %}}

#### Lista de comprobación

- [ ] Sabes la diferencia entre configuración temporal y permanente en Linux.
- [ ] Debian y Windows reciben IP por DHCP del servidor dnsmasq.
- [ ] Has configurado IP estática por entorno gráfico y por comando en Windows.
- [ ] Tienes los datos de la conexión inalámbrica en los dos sistemas.
- [ ] La reserva DHCP funciona.

---

## Práctica 2.5 · Una red inalámbrica segura

{{< practica num="2.5" tipo="Guiada" duracion="3 h" nivel="2" ra="RA2: a, f, g" entorno="Cisco Packet Tracer · punto de acceso del aula" entrega="p2_5.pkt + p2_5.md" >}}

{{< teoria "2.5" >}}

#### Objetivo

Integrar dispositivos en una red cableada e inalámbrica con WPA2/WPA3 y comprobar la conectividad entre clientes con distintas configuraciones.

#### Desarrollo

{{% steps %}}

1. **La red cableada.** En Packet Tracer coloca un {{< g "router" "router" >}} **1941**, un {{< g "conmutador" "switch" >}} **2960**, un servidor y dos PC. Configura el router como {{< g "gateway" "puerta de enlace" >}} `10.20.0.1/25` y activa en el **servidor** el servicio {{< g "dhcp" "DHCP" >}} (*Services* → *DHCP*) con el rango `10.20.0.10`-`10.20.0.120`, puerta `10.20.0.1`.

2. **El punto de acceso.** Añade un **AccessPoint-PT-AC** conectado al switch. En *Config* → *Port 1* pon SSID `Hortanova-Personal`, **WPA2-PSK** con una frase larga (`naranjos-en-flor-2027`) y cifrado **AES**.

3. **Clientes inalámbricos.** Añade un portátil, una tableta y un smartphone. Al portátil cámbiale la tarjeta por una inalámbrica (apágalo, arrastra *WPC300N* o la de 802.11ac). Configura en cada uno el SSID y la clave (*Config* → *Wireless*) y pide IP por DHCP.

4. **Comprueba.** Haz `ping` entre un cliente inalámbrico y un PC cableado, y entre dos inalámbricos. ¿Por qué se ven, si unos van por cable y otros por radio?

5. **Prueba errores.** Pon una clave equivocada en la tableta y después cambia su seguridad a WEP: ¿qué ocurre en cada caso? Documenta la diferencia entre **asociación** y **autenticación**.

6. **El AP real.** En el rack, entra por la web del punto de acceso del aula (dirección en su etiqueta), crea la misma red con **WPA3-Personal** (o WPA2/WPA3 mixto si algún móvil es antiguo), elige un canal libre en 5 GHz (usa lo que viste en la práctica 1.2) y conecta tu móvil.

{{% /steps %}}

#### Lista de comprobación

- [ ] Los clientes inalámbricos reciben IP por DHCP.
- [ ] Hay conectividad entre cableado e inalámbrico.
- [ ] Explicas qué pasa con una clave mala y con WEP.
- [ ] El AP real emite una red WPA3 en 5 GHz con un canal justificado.

---

## Práctica 2.6 · Comprobar la conectividad con método

{{< practica num="2.6" tipo="Guiada" duracion="3 h" nivel="2" ra="RA2: g" entorno="Debian 13 · Windows 11 · Wireshark" entrega="p2_6.md + capturas" >}}

{{< teoria "2.6" >}}

#### Objetivo

Seguir el método de comprobación de dentro hacia fuera y ver en Wireshark los mensajes {{< g "arp" "ARP" >}}, {{< g "icmp" "ICMP" >}} y {{< g "dhcp" "DHCP" >}} que lo hacen posible.

#### Desarrollo

{{% steps %}}

1. **Los seis pasos.** Desde la Debian cliente de la práctica 2.4 recorre la [tabla de comprobación](/ud02-integracion/ud02-teoria/#9-comprobar-la-conectividad) y guarda la salida de cada paso.

2. **DORA en directo.** Captura con Wireshark (filtro `dhcp`) mientras renuevas la IP (`sudo dhclient -r && sudo dhclient -v enp0s3`). Identifica los cuatro mensajes y en el OFFER busca las opciones de máscara, {{< g "router" "router" >}}, DNS y concesión.

3. **ARP en directo.** Vacía la caché (`sudo ip neigh flush all`), captura con filtro `arp or icmp` y haz `ping -c 3` a otro equipo. Explica por qué la petición ARP va a `ff:ff:ff:ff:ff:ff` y la respuesta no.

4. **traceroute.** Haz `traceroute -n 9.9.9.9` (o `tracert -d` en Windows) desde un equipo del aula con salida a Internet. Captura y explica cómo el TTL creciente provoca un *time exceeded* de cada router.

5. **Avería provocada.** Tu pareja te cambia, sin decirte qué, una de estas cosas: la máscara, la {{< g "gateway" "puerta de enlace" >}}, el DNS o desconecta el cable virtual. Encuentra la avería con el método y anota en qué paso se rompió.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tienes la salida de los seis pasos.
- [ ] Has identificado DISCOVER, OFFER, REQUEST y ACK.
- [ ] Explicas la difusión de ARP con la captura.
- [ ] Explicas traceroute con el TTL.
- [ ] Encontraste la avería y el paso en que falló.

---

## Práctica 2.7 · IPv6 en la red local

{{< practica num="2.7" tipo="Guiada" duracion="2 h" nivel="2" ra="RA2: d" entorno="Debian 13 · Windows 11 · Wireshark" entrega="p2_7.md" >}}

{{< teoria "2.7" >}}

#### Objetivo

Reconocer los tipos de dirección {{< g "ipv6" "IPv6" >}}, abreviarlas y ver la autoconfiguración en una red real.

#### Desarrollo

{{% steps %}}

1. **Abreviar y expandir.** Abrevia `2001:0db8:0020:0010:0000:0000:0000:0a01` y `fe80:0000:0000:0000:0211:22ff:fe33:4455`. Expande `2001:db8:20::1` y `ff02::1:ff33:4455`.

2. **Las que ya tienes.** Sin configurar nada, mira las direcciones IPv6 de tus máquinas (`ip -6 a`, `ipconfig`). ¿De qué tipo es la que empieza por `fe80`? Haz {{< g "icmp" "ping" >}} entre las dos máquinas usando esa dirección:

    ```bash
    ping -6 -c 3 fe80::a00:27ff:fe12:3456%enp0s3
    ```

3. **Anunciar un prefijo.** En la Debian servidor añade a dnsmasq anuncios de {{< g "router" "router" >}} (RA) para que los clientes se autoconfiguren en `2001:db8:20:10::/64`:

    ```bash
    sudo ip -6 address add 2001:db8:20:10::1/64 dev enp0s3
    echo 'dhcp-range=::,constructor:enp0s3,ra-only' | sudo tee -a /etc/dnsmasq.d/hortanova.conf
    echo 'enable-ra' | sudo tee -a /etc/dnsmasq.d/hortanova.conf
    sudo systemctl restart dnsmasq
    ```

4. **SLAAC.** En los clientes comprueba que aparece una dirección global `2001:db8:20:10::…`. Captura con el filtro `icmpv6` y localiza los mensajes **Router Solicitation**, **Router Advertisement** y **Neighbor Solicitation**.

5. **Compara** en una tabla {{< g "arp" "ARP" >}} con NDP y la difusión de {{< g "ipv4" "IPv4" >}} con la multidifusión de IPv6.

{{% /steps %}}

#### Lista de comprobación

- [ ] Las cuatro direcciones están bien abreviadas o expandidas.
- [ ] Has hecho ping por la dirección de enlace local.
- [ ] Los clientes obtienen una dirección global por SLAAC.
- [ ] Has identificado RS, RA y NS en la captura.

---

## Práctica 2.8 · El mapa físico y lógico

{{< practica num="2.8" tipo="Guiada" duracion="2 h" nivel="1" ra="RA2: h" entorno="diagrams.net · Nmap · Packet Tracer" entrega="Dos diagramas + p2_8.md" >}}

{{< teoria "2.8" >}}

#### Objetivo

Representar con aplicaciones el mapa físico y el lógico de la red del aula.

#### Desarrollo

{{% steps %}}

1. **Descubre.** Desde tu Debian lista los equipos vivos de tu red y sus fabricantes (Nmap lee el OUI de la {{< g "mac" "MAC" >}}):

    ```bash
    sudo nmap -sn 10.20.0.128/26
    ```

    > [!IMPORTANT]
    > Usa Nmap **solo en la red del aula** y con permiso. Explorar redes ajenas puede ser delito.

2. **Mapa físico.** Recorre el aula: armario, paneles de parcheo, {{< g "conmutador" "conmutadores" >}}, tomas. Dibuja en diagrams.net la planta del aula con cada mesa, su toma (`A-12`) y el puerto del conmutador al que llega.

3. **Mapa lógico.** Dibuja las redes, sus prefijos, la {{< g "gateway" "puerta de enlace" >}}, los servidores ({{< g "dhcp" "DHCP" >}}, DNS) y la salida a Internet. No dibujes cables: dibuja redes.

4. **En Packet Tracer.** Abre tu red de la práctica 2.5, pasa a la vista *Physical* y coloca los equipos en un edificio y un armario. Vuelve a *Logical*.

5. **Compara** qué preguntas responde cada mapa: «¿dónde está el cable de la mesa 7?» frente a «¿por qué la mesa 7 no llega al servidor?».

{{% /steps %}}

#### Lista de comprobación

- [ ] Tienes la lista de equipos descubiertos.
- [ ] El mapa físico permite encontrar cualquier toma.
- [ ] El mapa lógico tiene redes, prefijos y servicios.
- [ ] Sabes qué mapa usar en cada tipo de problema.

---

## Práctica 2.9 · Vigilar la red con SNMP

{{< practica num="2.9" tipo="Guiada" duracion="3 h" nivel="2" ra="RA2: i" entorno="Debian 13 · net-snmp · Packet Tracer" entrega="p2_9.md + capturas" >}}

{{< teoria "2.9" >}}

#### Objetivo

Consultar y recibir avisos de equipos de la red con {{< g "snmp" "SNMP" >}} desde una estación de gestión.

#### Desarrollo

{{% steps %}}

1. **El agente.** En la Debian servidor instala el agente SNMP y permite lecturas desde tu red con una comunidad de solo lectura:

    ```bash
    sudo apt install -y snmpd snmp snmp-mibs-downloader
    sudo sed -i 's/^agentaddress.*/agentaddress udp:161/' /etc/snmp/snmpd.conf
    echo 'rocommunity hortanova-lectura 10.20.0.128/26' | sudo tee -a /etc/snmp/snmpd.conf
    sudo systemctl restart snmpd
    ```

2. **Consultar.** Desde la Debian cliente (la estación de gestión):

    ```bash
    sudo apt install -y snmp snmp-mibs-downloader
    snmpget  -v2c -c hortanova-lectura 10.20.0.129 SNMPv2-MIB::sysName.0 SNMPv2-MIB::sysUpTime.0
    snmpwalk -v2c -c hortanova-lectura 10.20.0.129 IF-MIB::ifDescr
    snmpwalk -v2c -c hortanova-lectura 10.20.0.129 IF-MIB::ifHCInOctets
    ```

    Repite el último comando un minuto después y calcula los **bits por segundo** recibidos por la interfaz.

3. **Míralo en el cable.** Captura con el filtro `snmp`: ¿se ve la comunidad? ¿Qué conclusión sacas sobre SNMPv2c?

4. **Traps.** En la estación instala `snmptrapd`, permite la comunidad y envía un trap de prueba desde el servidor:

    ```bash
    # estación de gestión
    sudo apt install -y snmptrapd
    echo 'authCommunity log hortanova-avisos' | sudo tee -a /etc/snmp/snmptrapd.conf
    sudo systemctl restart snmptrapd
    # servidor
    snmptrap -v2c -c hortanova-avisos <IP estación> '' SNMPv2-MIB::coldStart
    # estación
    sudo journalctl -u snmptrapd -n 5
    ```

5. **En Packet Tracer.** Configura en el {{< g "router" "router" >}} de la práctica 2.5 `snmp-server community hortanova-lectura RO` y, desde un PC, usa *Desktop* → *MIB Browser* para leer el nombre y las interfaces del router.

6. **SNMPv3.** Crea en el agente un usuario v3 con autenticación SHA y cifrado AES (`sudo net-snmp-create-v3-user`) y consulta con `snmpget -v3 -l authPriv …`. Compara la captura con la del paso 3.

{{% /steps %}}

#### Lista de comprobación

- [ ] Consultas `sysName`, `sysUpTime` y las interfaces por SNMP.
- [ ] Has calculado el tráfico de una interfaz con dos lecturas.
- [ ] Has visto que la comunidad v2c viaja en claro.
- [ ] Recibes un trap en la estación de gestión.
- [ ] La consulta SNMPv3 funciona y va cifrada.

---

## Tarea del proyecto · Plan de direcciones de Hortanova

{{< practica etiqueta="Proyecto" num="UD02" tipo="Proyecto" duracion="1 h" nivel="2" ra="RA2: d, h" entorno="Hoja de cálculo · diagrams.net" entrega="hortanova_ud02 (hoja + diagramas)" >}}

Con los requisitos del [proyecto](/guia/proyecto-hortanova/):

1. Propón un **plan de direcciones {{< g "ipv4" "IPv4" >}}** para cada red de Alzira y Sueca a partir de `10.20.0.0/23`, con red, prefijo, {{< g "gateway" "puerta de enlace" >}}, rango para {{< g "dhcp" "DHCP" >}} y difusión. (Si aún no sabes {{< g "vlsm" "VLSM" >}}, usa subredes iguales y anota cuántas direcciones desperdicias: lo mejorarás en la UD06).
2. Asigna a cada red su **prefijo {{< g "ipv6" "IPv6" >}} /64** dentro de `2001:db8:20::/48`.
3. Dibuja el **mapa lógico** y actualiza el **mapa físico** de la UD01.
4. Compara tu plan con el [plan de referencia](/guia/proyecto-hortanova/#plan-de-referencia) y explica las diferencias.
