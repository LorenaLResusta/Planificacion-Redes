---
title: "UD04 · Prácticas"
weight: 2
bookToc: true
---

# UD04 · Prácticas

{{< ra "RA4" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [4.1 El router por fuera y su arranque](#práctica-41--el-router-por-fuera-y-su-arranque) | Guiada | ●○○ | 2 | RA4: a, b, c |
| [4.2 Configuración básica del router](#práctica-42--configuración-básica-del-router) | Guiada | ●○○ | 2,5 | RA4: b, d |
| [4.3 Archivos y recuperación de la contraseña](#práctica-43--archivos-y-recuperación-de-la-contraseña) | Guiada | ●●○ | 2,5 | RA4: e |
| [4.4 Rutas estáticas entre tres sedes](#práctica-44--rutas-estáticas-entre-tres-sedes) | Guiada | ●●○ | 4 | RA4: f |
| [4.5 Ruta por defecto y ruta flotante](#práctica-45--ruta-por-defecto-y-ruta-flotante) | Guiada | ●●○ | 2 | RA4: f |
| [4.6 ¿Dónde se pierde el paquete?](#práctica-46--dónde-se-pierde-el-paquete) | Autónoma | ●●○ | 2 | RA4: g |
| [4.7 El router reparte direcciones](#práctica-47--el-router-reparte-direcciones) | Guiada | ●●○ | 2,5 | RA4: h |
| [4.8 Listas de control de acceso](#práctica-48--listas-de-control-de-acceso) | Guiada | ●●● | 3 | RA4: i, j |
| [Tarea del proyecto · El router de Alzira](#tarea-del-proyecto--el-router-de-alzira) | Proyecto | ●●○ | 0,5 | RA4: d, f, h, j |
| **Total** | | | **21 h** | |

---

## Práctica 4.1 · El router por fuera y su arranque

{{< practica num="4.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA4: a, b, c" entorno="Rack del aula · router Cisco ISR" entrega="p4_1.md" >}}

{{< teoria "4.1" >}}

#### Objetivo

Reconocer las interfaces y los LED del {{< g "router" "router" >}} e identificar cada etapa de su arranque.

#### Desarrollo

{{< ilustra id="ud04-trasera" alt="Trasera de un router Cisco: alimentación a la izquierda, módulo serie HWIC-2T, ranura libre para más módulos, puertos LAN G0/0 y G0/1, puertos de consola y auxiliar, USB, tarjeta CompactFlash con la imagen del IOS y ventilación." pie="Úsalo de guía para tu foto y anota qué está en otro sitio en el router del aula." >}}

{{% steps %}}

1. **Por fuera.** Fotografía el frontal y la trasera del router del rack. Señala en la foto: consola, AUX, interfaces LAN, interfaz serie o WAN, ranuras de módulos, USB y alimentación.
2. **Consola y arranque.** Conecta por consola (9600 8N1) **antes** de encender. Enciende y guarda en un archivo **todo** lo que aparece. En la salida, marca dónde se ve: el POST, el *bootstrap*, la descompresión del {{< g "ios" "IOS" >}} desde la flash, la detección de interfaces y memorias, y la carga de la configuración (o el diálogo inicial si no hay).
3. **LED.** Mientras arranca, anota el comportamiento de SYS, ACT y de los LED de las interfaces. Conecta un cable a G0/0 y mira el LED de enlace.
4. **show version.** Anota el modelo, la versión del IOS, la memoria RAM y flash, el número de interfaces, el tiempo encendido y el **registro de configuración**.
5. **Otros accesos.** Pon IP a G0/0 y prueba el acceso por **SSH** desde un PC (repasa la [práctica 3.2](/ud03-conmutadores/ud03-practicas/)).

{{% /steps %}}

#### Lista de comprobación

- [ ] Foto con las interfaces señaladas.
- [ ] Salida del arranque con las etapas marcadas.
- [ ] Tabla de LED.
- [ ] Datos de `show version` y valor del registro de configuración.
- [ ] Acceso por SSH al router.

---

## Práctica 4.2 · Configuración básica del router

{{< practica num="4.2" tipo="Guiada" duracion="2,5 h" nivel="1" ra="RA4: b, d" entorno="Packet Tracer" entrega="p4_2.pkt" >}}

{{< teoria "4.2" >}}

#### Objetivo

Dejar un {{< g "router" "router" >}} con configuración básica segura, interfaces LAN y serie en {{< g "ipv4" "IPv4" >}} e {{< g "ipv6" "IPv6" >}} y comprobar la conectividad directa.

#### Desarrollo

{{% steps %}}

1. **Topología.** Dos routers **1941** (R-ALZ y R-SUE) unidos por un cable **serie DCE** (añade el módulo **HWIC-2T** con el router apagado). Cada uno con un {{< g "conmutador" "switch" >}} y un PC en su LAN.
2. **Básico.** En los dos: nombre, `enable secret`, contraseñas de consola, `service password-encryption`, banner, `no ip domain-lookup` y SSH con usuario local.
3. **Interfaces.** Usa el [plan de referencia](/guia/proyecto-hortanova/#plan-de-referencia): R-ALZ G0/0 `10.20.0.129/26`, R-SUE G0/0 `10.20.0.225/27`, enlace serie `10.20.1.49` y `.50 /30`. Pon `description` en cada interfaz y `clock rate 64000` en el extremo DCE (`show controllers s0/0/0` te dice cuál es).
4. **IPv6.** `ipv6 unicast-routing` y las direcciones `2001:db8:20:10::1/64` (Alzira), `2001:db8:20:100::1/64` (Sueca) y `2001:db8:20:f1::1` y `::2 /64` en el enlace serie.
5. **Comprueba.** `show ip interface brief`, `show ipv6 interface brief`, `show ip route`. Desde R-ALZ haz {{< g "icmp" "ping" >}} a R-SUE por el enlace. Desde PC-ALZ, ping a su {{< g "gateway" "puerta de enlace" >}} y a la puerta de Sueca: ¿por qué falla lo segundo?

{{% /steps %}}

#### Lista de comprobación

- [ ] Configuración básica segura en los dos routers.
- [ ] Todas las interfaces *up/up* con su descripción.
- [ ] IPv4 e IPv6 configurados.
- [ ] Explicas por qué PC-ALZ no llega a la LAN de Sueca (todavía).

---

## Práctica 4.3 · Archivos y recuperación de la contraseña

{{< practica num="4.3" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA4: e" entorno="Packet Tracer · rack del aula" entrega="p4_3.md + capturas" >}}

{{< teoria "4.3" >}}

#### Objetivo

Gestionar los archivos de configuración del {{< g "router" "router" >}} con comandos y recuperar el acceso cuando se ha perdido la contraseña.

#### Desarrollo

{{% steps %}}

1. **Archivos.** Guarda la configuración, cópiala a un servidor TFTP (`10.20.1.25`) y configura `archive` para que cada `write memory` deje una copia con fecha. Comprueba con `show archive`.
2. **Comparar.** Cambia algo y compara la configuración activa con la guardada: `show archive config differences nvram:startup-config system:running-config`.
3. **La contraseña perdida.** Tu pareja cambia el `enable secret` por uno que no te dice y guarda. Recupera el acceso siguiendo el [procedimiento de la teoría](/ud04-routers/ud04-teoria/#41-recuperar-la-contraseña). En Packet Tracer, la interrupción es *Ctrl+C* durante el arranque (en el equipo real, *Break*).
4. **Interfaces apagadas.** Tras recuperar, comprueba con `show ip interface brief` que las interfaces han quedado *administratively down* y actívalas.
5. **Seguridad física.** Explica en dos líneas por qué este procedimiento obliga a tener los routers en un armario cerrado con llave, y qué hace `no service password-recovery`.

{{% /steps %}}

#### Lista de comprobación

- [ ] Copia en TFTP y archivo automático funcionando.
- [ ] Sabes comparar dos configuraciones.
- [ ] Has recuperado el acceso y vuelto al registro `0x2102`.
- [ ] Las interfaces están de nuevo activas.

---

## Práctica 4.4 · Rutas estáticas entre tres sedes

{{< practica num="4.4" tipo="Guiada" duracion="4 h" nivel="2" ra="RA4: f" entorno="Packet Tracer" entrega="p4_4.pkt + tablas de rutas" >}}

{{< teoria "4.4" >}}

#### Objetivo

Conseguir conectividad total entre tres redes con {{< g "rutaestatica" "rutas estáticas" >}}, en {{< g "ipv4" "IPv4" >}} e {{< g "ipv6" "IPv6" >}}, y entender por qué hacen falta en los dos sentidos.

#### Desarrollo

{{< ilustra id="ud04-sedes" alt="Triángulo de tres routers. R-ALZ, en Alzira, con la LAN 10.20.0.128/26; R-SUE, en Sueca, con la LAN 10.20.0.224/27; y R-VAL, en València, con la LAN 10.20.1.32/28. Enlaces: Alzira-Sueca 10.20.1.48/30, Alzira-València 10.20.1.52/30 y Sueca-València 10.20.1.56/30." pie="El triángulo que vas a montar. Para cada router, señala las redes que no toca con ningún cable: esas necesitan ruta." >}}

{{% steps %}}

1. **Amplía** la red de la 4.2 con un tercer {{< g "router" "router" >}}, **R-VAL** (tienda de València, LAN `10.20.1.32/28`), unido a R-ALZ por `10.20.1.52/30` y a R-SUE por `10.20.1.56/30`. Ahora hay un triángulo.
2. **Tabla de diseño.** Antes de configurar, rellena para cada router qué redes conoce directamente y cuáles necesita por ruta estática (con siguiente salto).
3. **Solo en un sentido.** Configura en R-ALZ la ruta hacia la LAN de Sueca. Haz {{< g "icmp" "ping" >}} de PC-ALZ a PC-SUE **en modo simulación**: ¿llega la petición? ¿y la respuesta? ¿dónde se descarta y por qué?
4. **Completa** las rutas de los tres routers para que todas las LAN se vean. Usa siguiente salto en las LAN y prueba la forma con interfaz de salida en un enlace serie.
5. **IPv6.** Añade las rutas estáticas IPv6 equivalentes (`ipv6 route`).
6. **Comprueba** desde cada PC con `ping` y `tracert`, y guarda `show ip route static` de cada router.

{{% /steps %}}

#### Lista de comprobación

- [ ] La tabla de diseño coincide con lo configurado.
- [ ] Explicas, con la simulación, el fallo de la ruta en un solo sentido.
- [ ] Las tres LAN se ven en IPv4 y en IPv6.
- [ ] `tracert` muestra el camino esperado.

---

## Práctica 4.5 · Ruta por defecto y ruta flotante

{{< practica num="4.5" tipo="Guiada" duracion="2 h" nivel="2" ra="RA4: f" entorno="Packet Tracer" entrega="p4_5.pkt + p4_5.md" >}}

{{< teoria "4.5" >}}

#### Objetivo

Simplificar las tablas con rutas por defecto y dar redundancia con rutas flotantes.

#### Desarrollo

{{% steps %}}

1. **El operador.** Añade un {{< g "router" "router" >}} **ISP** unido a R-ALZ por `198.51.100.0/30` (ISP `.1`, R-ALZ `.2`), con un servidor «de Internet» en `192.0.2.10/24`.
2. **Ruta por defecto.** En R-ALZ: `ip route 0.0.0.0 0.0.0.0 198.51.100.1`. En R-SUE y R-VAL, **sustituye** sus rutas por una sola ruta por defecto hacia R-ALZ. ¿Sigue funcionando todo? Mira el *Gateway of last resort*.
3. **El ISP no sabe volver.** El ISP necesita una ruta hacia `10.20.0.0/23` para responder. (En la realidad no la tendrá: las privadas no se enrutan en Internet. Lo arreglarás con {{< g "nat" "NAT" >}} en la UD07. Por ahora, ponla.)
4. **Flotante.** En R-SUE, la ruta a la LAN de Alzira debe ir por el enlace directo y, si cae, por R-VAL. Configura la principal y una flotante con AD 10. Apaga el enlace R-ALZ–R-SUE y comprueba que la flotante entra en la tabla y que el {{< g "icmp" "ping" >}} sigue (tras unos segundos).
5. **Coincidencia más larga.** Explica con `show ip route 10.20.0.140` qué ruta usa R-SUE en cada momento.

{{% /steps %}}

#### Lista de comprobación

- [ ] R-SUE y R-VAL funcionan con una sola ruta por defecto.
- [ ] Se llega al servidor de Internet desde las tres sedes.
- [ ] La ruta flotante entra al caer el enlace principal.

---

## Práctica 4.6 · ¿Dónde se pierde el paquete?

{{< practica num="4.6" tipo="Autónoma" duracion="2 h" nivel="2" ra="RA4: g" entorno="Packet Tracer · archivo p4_6_averias.pkt" entrega="p4_6.md" >}}

{{< teoria "4.6" >}}

#### Objetivo

Usar los comandos de diagnóstico del {{< g "router" "router" >}} para localizar fallos de encaminamiento.

#### Enunciado

La red del archivo tiene las tres sedes y **cinco averías**: una interfaz apagada, una máscara mal escrita en un enlace, un `clock rate` que falta, una {{< g "rutaestatica" "ruta estática" >}} con el siguiente salto equivocado y una ruta que falta en el sentido de vuelta. Encuéntralas usando **solo comandos** (no abras la pestaña *Config*). Para cada una, documenta el síntoma, los comandos usados con la línea delatora, la solución y la comprobación.

#### Pistas

- Empieza siempre por `show ip interface brief` en cada router.
- El **{{< g "icmp" "ping" >}} extendido** desde R-ALZ con origen en su LAN (`source g0/0`) simula lo que hace un PC.
- Un `U` en el ping significa que algún router **sabe** que no tiene ruta; un `.`, que nadie contesta.
- `traceroute` te dice el último router que respondió.

#### Lista de comprobación

- [ ] Cinco averías encontradas solo con comandos.
- [ ] Cinco soluciones comprobadas.

---

## Práctica 4.7 · El router reparte direcciones

{{< practica num="4.7" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA4: h" entorno="Packet Tracer" entrega="p4_7.pkt + p4_7.md" >}}

{{< teoria "4.7" >}}

#### Objetivo

Configurar el {{< g "router" "router" >}} como servidor {{< g "dhcp" "DHCP" >}} para su LAN y como agente de retransmisión para una sede remota.

#### Desarrollo

{{% steps %}}

1. **Pool local.** En R-ALZ crea el pool `ADMINISTRACION` para `10.20.0.128/26`, excluyendo `.129`-`.139`, con {{< g "gateway" "puerta de enlace" >}}, DNS `10.20.1.2`, dominio `hortanova.local` y concesión de 1 día.
2. **Clientes.** Pon tres PC de Alzira en DHCP. Comprueba la IP recibida en cada PC y en el router con `show ip dhcp binding`.
3. **Captura.** En modo simulación, con el filtro DHCP, sigue los cuatro mensajes DORA.
4. **DHCP centralizado.** Crea en R-ALZ un segundo pool, `SUECA`, para `10.20.0.224/27`. Pon los PC de Sueca en DHCP: ¿reciben IP? ¿Por qué no?
5. **Relay.** Configura `ip helper-address 10.20.0.129` en la G0/0 de R-SUE. Repite. Mira en la simulación cómo R-SUE convierte la difusión en un paquete **unidifusión** hacia R-ALZ.
6. **Conflicto.** Pon a mano en un PC una IP del rango del pool. ¿Qué detecta el router (`show ip dhcp conflict`)?

{{% /steps %}}

#### Lista de comprobación

- [ ] Los PC de Alzira reciben IP del router.
- [ ] Has identificado DORA en la simulación.
- [ ] Los PC de Sueca reciben IP gracias al relay.
- [ ] Explicas cómo el router detecta conflictos.

---

## Práctica 4.8 · Listas de control de acceso

{{< practica num="4.8" tipo="Guiada" duracion="3 h" nivel="3" ra="RA4: i, j" entorno="Packet Tracer" entrega="p4_8.pkt + p4_8.md" >}}

{{< teoria "4.8" >}}

#### Objetivo

Filtrar tráfico con {{< g "acl" "ACL" >}} estándar y extendidas, colocarlas en el sitio correcto y comprobar sus contadores.

#### Desarrollo

{{% steps %}}

1. **Preparación.** Sobre la red de la 4.5, añade en Alzira un servidor de pedidos `10.20.1.10` (HTTP y HTTPS activos) en una nueva interfaz G0/1 de R-ALZ (`10.20.1.1/28`) y una red de gestión `10.20.1.16/28` en G0/2 (R-ALZ `10.20.1.17`) con un PC en `10.20.1.21`.
2. **Diseño primero.** Escribe en lenguaje natural las tres políticas siguientes y, para cada una, el tipo de ACL, el {{< g "router" "router" >}}, la interfaz y el sentido donde la pondrás:
   - (a) Solo la red de gestión puede entrar por SSH a los routers.
   - (b) Desde Sueca solo se puede acceder al servidor de pedidos por HTTPS; el resto del tráfico de Sueca hacia los servidores, bloqueado, y todo lo demás permitido.
   - (c) La red de la tienda de València no puede llegar a la red de gestión.
3. **(a) Estándar en VTY.** Configura `GESTION-SSH` y aplícala con `access-class` en las líneas VTY de los tres routers. Prueba SSH desde gestión y desde un PC de administración.
4. **(b) Extendida cerca del origen.** En R-SUE:

    ```text
    R-SUE(config)# ip access-list extended SUECA-SERVIDORES
    R-SUE(config-ext-nacl)# permit tcp 10.20.0.224 0.0.0.31 host 10.20.1.10 eq 443
    R-SUE(config-ext-nacl)# deny   ip  10.20.0.224 0.0.0.31 10.20.1.0 0.0.0.15
    R-SUE(config-ext-nacl)# permit ip any any
    R-SUE(config)# interface g0/0
    R-SUE(config-if)# ip access-group SUECA-SERVIDORES in
    ```

    Prueba desde PC-SUE la web por `https://10.20.1.10` (*Web Browser*), por `http://` y un ping. Mira los contadores con `show access-lists`.
5. **(c) Estándar cerca del destino.** Configúrala tú. Después ponla, a propósito, cerca del **origen** (en la LAN de R-VAL, `in`) y explica qué más se bloquea sin querer.
6. **Editar.** Inserta en `SUECA-SERVIDORES`, **antes** del deny, una regla que permita el {{< g "icmp" "ping" >}} al servidor (usa un número de secuencia), sin borrar la lista.

{{% /steps %}}

#### Lista de comprobación

- [ ] Las tres políticas tienen diseño escrito (tipo, router, interfaz, sentido).
- [ ] Solo gestión entra por SSH.
- [ ] Sueca solo llega al servidor por HTTPS y el resto sigue funcionando.
- [ ] Explicas el problema de la estándar mal colocada.
- [ ] Has insertado una regla por número de secuencia.

---

## Tarea del proyecto · El router de Alzira

{{< practica etiqueta="Proyecto" num="UD04" tipo="Proyecto" duracion="0,5 h" nivel="2" ra="RA4: d, f, h, j" entorno="Packet Tracer" entrega="hortanova_ud04.pkt + configuraciones" >}}

Añade a tu red del proyecto (UD03) el {{< g "router" "router" >}} **R-ALZ** con la configuración básica segura, el enlace al operador con la **ruta por defecto**, el **servidor {{< g "dhcp" "DHCP" >}}** para las redes de Alzira y una **{{< g "acl" "ACL" >}}** que solo permita administrar routers y {{< g "conmutador" "conmutadores" >}} desde la red de gestión. Por ahora, todas las redes de Alzira cuelgan del mismo conmutador (las separarás con {{< g "vlan" "VLAN" >}} en la UD05): usa una sola LAN, la de administración.
