---
title: "UD05 · Prácticas"
weight: 2
bookToc: true
---

# UD05 · Prácticas

{{< ra "RA5" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [5.1 Crear VLAN y asignar puertos](#práctica-51--crear-vlan-y-asignar-puertos) | Guiada | ●○○ | 3 | RA5: a, b |
| [5.2 Enlaces troncales](#práctica-52--enlaces-troncales) | Guiada | ●●○ | 3 | RA5: d |
| [5.3 Router-on-a-stick](#práctica-53--router-on-a-stick) | Guiada | ●●○ | 3 | RA5: e |
| [5.4 Enrutar con un conmutador multicapa](#práctica-54--enrutar-con-un-conmutador-multicapa) | Guiada | ●●○ | 2 | RA5: e |
| [5.5 VLAN centralizadas con VTP](#práctica-55--vlan-centralizadas-con-vtp) | Guiada | ●●○ | 2,5 | RA5: f, g |
| [5.6 Reto: averías en las VLAN](#práctica-56--reto-averías-en-las-vlan) | Reto | ●●● | 2 | RA5: c |
| [Tarea del proyecto · Las VLAN de Hortanova](#tarea-del-proyecto--las-vlan-de-hortanova) | Proyecto | ●●○ | 1,5 | RA5: b, d, e, g |
| **Total** | | | **17 h** | |

---

## Práctica 5.1 · Crear VLAN y asignar puertos

{{< practica num="5.1" tipo="Guiada" duracion="3 h" nivel="1" ra="RA5: a, b" entorno="Packet Tracer" entrega="p5_1.pkt + p5_1.md" >}}

{{< teoria "5.1" >}}

#### Objetivo

Separar en {{< g "vlan" "VLAN" >}} los equipos de un conmutador y comprobar que cada VLAN es un {{< g "colision" "dominio de difusión" >}} independiente.

#### Desarrollo

{{% steps %}}

1. **Sin VLAN.** Un {{< g "conmutador" "switch" >}} 2960 con seis PC: dos de administración (`10.20.0.130`, `.131 /26`), dos del almacén (`10.20.0.194`, `.195 /27`) y dos de la wifi (`10.20.0.10`, `.11 /25`). En modo simulación, haz un {{< g "icmp" "ping" >}} de un PC de administración a otro y mira **a quién llega el {{< g "arp" "ARP" >}}**.
2. **Crea las VLAN** 10, 20, 40, 99, 666 y 999 con su nombre (tabla del [proyecto](/guia/proyecto-hortanova/#plan-de-referencia)).
3. **Asigna** los puertos: Fa0/1-8 a la VLAN 10, Fa0/9-16 a la 20, Fa0/17-20 a la 40, y Fa0/21-24 a la 666, apagados. Conecta cada PC a un puerto de su VLAN.
4. **Con VLAN.** Repite el ping del paso 1: ¿a quién llega el ARP ahora? Prueba un ping entre un PC de administración y uno del almacén (cambia temporalmente el del almacén a una IP de la red de administración): ¿por qué no funciona aunque estén en la misma red IP?
5. **Gestión.** Pasa la IP de gestión del conmutador a la SVI de la VLAN 99 y apaga la VLAN 1.
6. **Ventajas.** Escribe cuatro ventajas de las VLAN con lo que has visto en esta red.

{{% /steps %}}

#### Lista de comprobación

- [ ] `show vlan brief` muestra las seis VLAN con sus puertos.
- [ ] Has comprobado que el ARP ya no llega a otras VLAN.
- [ ] Explicas por qué dos VLAN no se ven aunque compartan red IP.
- [ ] La gestión está en la VLAN 99.

---

## Práctica 5.2 · Enlaces troncales

{{< practica num="5.2" tipo="Guiada" duracion="3 h" nivel="2" ra="RA5: d" entorno="Packet Tracer · rack del aula" entrega="p5_2.pkt + p5_2.md" >}}

{{< teoria "5.2" >}}

#### Objetivo

Extender las {{< g "vlan" "VLAN" >}} a varios {{< g "conmutador" "conmutadores" >}} mediante troncales {{< g "troncal" "802.1Q" >}} seguros.

#### Desarrollo

{{% steps %}}

1. **Dos conmutadores.** Añade SW-ALM con las mismas VLAN y PC de las VLAN 10 y 20. Une SW-OFI y SW-ALM por Gi0/1 **sin configurar nada** en ese enlace. ¿Se ven los PC de la VLAN 10 de los dos conmutadores? Mira `show interfaces g0/1 switchport`: ¿en qué modo ha quedado el puerto?
2. **Troncal.** Configura Gi0/1 en los dos como `trunk`, nativa 999, VLAN permitidas `10,20,40,99` y `nonegotiate`. Comprueba con `show interfaces trunk`.
3. **La etiqueta.** En modo simulación sigue un {{< g "icmp" "ping" >}} de la VLAN 20 entre conmutadores y abre la PDU en el troncal: localiza la cabecera 802.1Q y el VID.
4. **Nativa distinta.** Cambia la nativa de un solo extremo a la 1. ¿Qué aviso aparece? ¿Qué puede pasar con el tráfico? Déjala bien.
5. **VLAN no permitida.** Quita la VLAN 20 de las permitidas en un extremo y comprueba qué deja de funcionar.
6. **En el rack.** Monta el troncal entre los dos conmutadores reales y comprueba en una captura de Wireshark, con un puerto en *SPAN* (`monitor session 1 source interface g0/1` y `monitor session 1 destination interface fa0/24 encapsulation replicate`), las tramas etiquetadas. Sin `encapsulation replicate`, el puerto *SPAN* envía las tramas sin etiqueta. Si aun así no la ves, puede que la quite la tarjeta de red del PC.

{{% /steps %}}

#### Lista de comprobación

- [ ] Explicas qué pasa con el enlace sin configurar.
- [ ] El troncal transporta solo las VLAN permitidas con nativa 999.
- [ ] Has localizado la etiqueta 802.1Q en la simulación.
- [ ] Sabes reconocer una nativa distinta y una VLAN no permitida.

---

## Práctica 5.3 · Router-on-a-stick

{{< practica num="5.3" tipo="Guiada" duracion="3 h" nivel="2" ra="RA5: e" entorno="Packet Tracer" entrega="p5_3.pkt + p5_3.md" >}}

{{< teoria "5.3" >}}

#### Objetivo

Comunicar las {{< g "vlan" "VLAN" >}} entre sí con un {{< g "router" "router" >}} y un solo enlace troncal.

#### Desarrollo

{{% steps %}}

1. **El router.** Conecta R-ALZ por G0/0 a un puerto de SW-OFI configurado como **troncal**.
2. **Subinterfaces.** Crea las subinterfaces `.10`, `.20`, `.40` y `.99` con su `encapsulation dot1Q` y la IP de {{< g "gateway" "puerta de enlace" >}} de cada VLAN, y la `.999` como nativa ([teoría](/ud05-vlan/ud05-teoria/#41-router-on-a-stick)). Activa la interfaz física.
3. **Puertas de enlace.** Pon en cada PC la puerta de su VLAN. Haz {{< g "icmp" "ping" >}} entre todas las VLAN.
4. **Sigue el paquete.** En modo simulación, sigue un ping de la VLAN 10 a la 20: cuenta **cuántas veces** pasa el paquete por el cable troncal y qué etiqueta lleva cada vez.
5. **{{< g "dhcp" "DHCP" >}} por VLAN.** Crea en R-ALZ un pool por VLAN (como en la [práctica 4.7](/ud04-routers/ud04-practicas/)) y pasa los PC a DHCP. ¿Cómo sabe el router de qué pool dar la dirección?
6. **{{< g "acl" "ACL" >}} entre VLAN.** Aplica en la subinterfaz `.40` la ACL `WIFI-SOCIOS` de la [teoría de la UD04](/ud04-routers/ud04-teoria/#94-ejemplos-para-hortanova) y comprueba que la wifi navega pero no llega a la VLAN 10. Renueva también la IP de un PC de la wifi: la primera regla de la ACL es la que deja pasar el DHCP.

{{% /steps %}}

#### Lista de comprobación

- [ ] Todas las VLAN se comunican a través del router.
- [ ] Explicas el doble paso por el troncal y las etiquetas.
- [ ] Cada VLAN recibe IP de su pool.
- [ ] La wifi queda filtrada por la ACL.

---

## Práctica 5.4 · Enrutar con un conmutador multicapa

{{< practica num="5.4" tipo="Guiada" duracion="2 h" nivel="2" ra="RA5: e" entorno="Packet Tracer" entrega="p5_4.pkt + p5_4.md" >}}

{{< teoria "5.4" >}}

#### Objetivo

Sustituir el {{< g "router" "router" >}}-on-a-stick por un conmutador multicapa con SVI y comparar las dos soluciones.

#### Desarrollo

{{% steps %}}

1. **El núcleo.** Añade un {{< g "conmutador" "switch" >}} multicapa **3560** (SW-CORE), con las mismas {{< g "vlan" "VLAN" >}}, y une SW-OFI y SW-ALM a él con troncales. En el 3560 escribe `switchport trunk encapsulation dot1q` antes de `switchport mode trunk`: si no, rechaza el modo troncal. En el 2960 ese comando no existe, porque solo usa 802.1Q.
2. **SVI.** Activa `ip routing`, crea las SVI de las VLAN 10, 20, 40 y 99 con las IP de {{< g "gateway" "puerta de enlace" >}} y **quita** esas IP de las subinterfaces de R-ALZ (deja una sola en el router).
3. **Hacia el router.** Configura en SW-CORE un puerto enrutado (`no switchport`) hacia R-ALZ (`10.20.1.60/30`: R-ALZ `.61`, SW-CORE `.62`), una ruta por defecto hacia R-ALZ y, en R-ALZ, una ruta hacia `10.20.0.0/23` por `10.20.1.62`.
4. **Comprueba** que las VLAN se ven y que salen hacia el router. Mira `show ip route` en SW-CORE: ¿qué redes son conectadas?
5. **{{< g "dhcp" "DHCP" >}}.** Los pools siguen en R-ALZ: configura `ip helper-address 10.20.1.61` en cada SVI.
6. **Compara** en una tabla las dos soluciones (rendimiento, coste, configuración, punto único de fallo).

{{% /steps %}}

#### Lista de comprobación

- [ ] SW-CORE enruta entre todas las VLAN.
- [ ] Las VLAN salen al router por el puerto enrutado.
- [ ] Los PC reciben IP por DHCP a través del relay.
- [ ] Tabla comparativa razonada.

---

## Práctica 5.5 · VLAN centralizadas con VTP

{{< practica num="5.5" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA5: f, g" entorno="Packet Tracer" entrega="p5_5.pkt + p5_5.md" >}}

{{< teoria "5.5" >}}

#### Objetivo

Configurar {{< g "vtp" "VTP" >}} para administrar las {{< g "vlan" "VLAN" >}} desde un único conmutador y comprobar sus riesgos.

#### Desarrollo

{{% steps %}}

1. **Empieza de cero.** En SW-OFI y SW-ALM borra las VLAN (`delete flash:vlan.dat` y `reload`). Deja los troncales con SW-CORE.
2. **Servidor y clientes.** SW-CORE en modo **servidor**, dominio `HORTANOVA`, contraseña y versión 2. SW-OFI y SW-ALM en modo **cliente** con el mismo dominio y contraseña.
3. **Propagación.** Crea las VLAN solo en SW-CORE. Comprueba con `show vlan brief` y `show vtp status` (número de revisión) que llegan a los clientes. Intenta crear una VLAN en un cliente: ¿qué ocurre?
4. **Transparente.** Pon SW-ALM en modo transparente y crea en él una VLAN 50 local. ¿Llega a SW-OFI? ¿Sigue recibiendo SW-ALM las VLAN nuevas del servidor?
5. **El desastre controlado.** En un archivo aparte, añade un conmutador de laboratorio en modo servidor, mismo dominio y contraseña, con solo la VLAN 1 y **más revisión** (crea y borra VLAN varias veces). Conéctalo por un troncal y observa qué pasa con las VLAN de toda la red. Explica cómo se evita.
6. **Ventajas e inconvenientes.** Escribe un párrafo con las ventajas de la administración centralizada y cuándo preferirías el modo transparente.

{{% /steps %}}

#### Lista de comprobación

- [ ] Las VLAN creadas en el servidor aparecen en los clientes.
- [ ] Explicas el comportamiento del modo transparente.
- [ ] Has provocado y explicado el borrado por revisión mayor.
- [ ] Sabes cómo preparar un conmutador antes de conectarlo.

---

## Práctica 5.6 · Reto: averías en las VLAN

{{< practica num="5.6" tipo="Reto" duracion="2 h" nivel="3" ra="RA5: c" entorno="Packet Tracer · archivo p5_6_reto.pkt" entrega="p5_6.md" >}}

{{< teoria "5.6" >}}

#### Objetivo

Diagnosticar y resolver, contra reloj, averías típicas en una red con {{< g "vlan" "VLAN" >}}.

#### Enunciado

El archivo reproduce la red de Alzira con **seis averías** escondidas. Los síntomas que reportan los usuarios son:

1. «Desde un PC de administración no puedo imprimir en la impresora de la planta, y antes sí».
2. «Los del almacén de la nave 2 no ven el servidor, pero los de la nave 1 sí».
3. «Desde la wifi no hay Internet».
4. «Me sale un aviso raro en la consola del SW-ALM».
5. «Un PC del almacén recibe una IP de la red de administración».
6. «No puedo entrar por SSH al SW-OFI».

Para cada uno: la causa real, los comandos que la han delatado (con la línea de salida), la solución y la comprobación. Tienes **90 minutos**.

#### Pistas

- No toques la configuración hasta tener una hipótesis.
- `show vlan brief`, `show interfaces trunk` y `show ip interface brief` resuelven la mayoría.
- Un aviso en consola que se repite suele ser de CDP o de {{< g "portsec" "seguridad de puerto" >}}.

#### Lista de comprobación

- [ ] Seis causas identificadas con su comando delator.
- [ ] Seis soluciones comprobadas.
- [ ] Terminado en el tiempo.

---

## Tarea del proyecto · Las VLAN de Hortanova

{{< practica etiqueta="Proyecto" num="UD05" tipo="Proyecto" duracion="1,5 h" nivel="2" ra="RA5: b, d, e, g" entorno="Packet Tracer" entrega="hortanova_ud05.pkt + tabla de VLAN" >}}

Sobre tu red de la UD04, implanta las {{< g "vlan" "VLAN" >}} del [plan de referencia](/guia/proyecto-hortanova/#plan-de-referencia):

1. {{< g "vtp" "VTP" >}} con SW-CORE como servidor y SW-OFI y SW-ALM como clientes, y todas las VLAN con su nombre.
2. Puertos de acceso en su VLAN, puertos sin uso en la 666 y apagados, troncales con nativa 999 y solo las VLAN necesarias.
3. Enrutamiento entre VLAN en SW-CORE (multicapa), con un enlace enrutado hacia R-ALZ.
4. {{< g "dhcp" "DHCP" >}} por VLAN (en R-ALZ con relay en las SVI) y la {{< g "acl" "ACL" >}} de la wifi de socios.
5. Una **tabla** con cada VLAN, su red, su {{< g "gateway" "puerta de enlace" >}}, sus puertos y los {{< g "conmutador" "conmutadores" >}} por los que pasa.
