---
title: "UD06 · Prácticas"
weight: 2
bookToc: true
---

# UD06 · Prácticas

{{< ra "RA6" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [6.1 Un plan de direcciones con VLSM](#práctica-61--un-plan-de-direcciones-con-vlsm) | Guiada | ●●○ | 3 | RA6: d, e |
| [6.2 Agrupar redes con CIDR](#práctica-62--agrupar-redes-con-cidr) | Guiada | ●●○ | 2 | RA6: f |
| [6.3 RIPv1 y sus límites](#práctica-63--ripv1-y-sus-límites) | Guiada | ●○○ | 2,5 | RA6: a |
| [6.4 RIPv2](#práctica-64--ripv2) | Guiada | ●●○ | 3 | RA6: b |
| [6.5 Reto: averías en RIP](#práctica-65--reto-averías-en-rip) | Reto | ●●● | 2,5 | RA6: c |
| [6.6 OSPF de área única](#práctica-66--ospf-de-área-única) | Guiada | ●●○ | 4 | RA6: g |
| [6.7 La ruta por defecto en OSPF](#práctica-67--la-ruta-por-defecto-en-ospf) | Guiada | ●●○ | 2 | RA6: h |
| [6.8 OSPF en Linux con FRRouting](#práctica-68--ospf-en-linux-con-frrouting) | Autónoma | ●●● | 2 | RA6: g |
| [Tarea del proyecto · Las tres sedes con OSPF](#tarea-del-proyecto--las-tres-sedes-con-ospf) | Proyecto | ●●○ | 2 | RA6: e, g, h |
| **Total** | | | **23 h** | |

---

## Práctica 6.1 · Un plan de direcciones con VLSM

{{< practica num="6.1" tipo="Guiada" duracion="3 h" nivel="2" ra="RA6: d, e" entorno="Papel · hoja de cálculo · calculadora de la UD02" entrega="p6_1.md" >}}

{{< teoria "6.1" >}}

#### Objetivo

Valorar cuándo hace falta {{< g "vlsm" "VLSM" >}} y repartir un bloque en subredes de distintos tamaños sin solapes ni desperdicio innecesario.

#### Desarrollo

{{% steps %}}

1. **¿Hace falta?** Te dan `172.16.10.0/24` para: una LAN de 90 hosts, otra de 40, otra de 20, otra de 10 y tres enlaces punto a punto. Intenta repartirlo con **subredes iguales**: ¿qué prefijo necesitas para la mayor? ¿Cuántas subredes salen? ¿Cabe todo? Calcula las direcciones desperdiciadas.
2. **VLSM.** Ordena de mayor a menor, elige prefijos y asigna en orden. Rellena la tabla con red, prefijo, máscara, primer y último host, difusión y hosts sobrantes.
3. **Comprueba** que ninguna subred se solapa (la siguiente empieza justo después de la difusión de la anterior) y que todas empiezan en una frontera de su tamaño.
4. **Crecimiento.** La LAN de 40 hosts pasa a 70. ¿Puedes ampliarla sin renumerar las demás? Propón cómo habrías dejado hueco desde el principio.
5. **Otro caso.** Reparte `10.50.0.0/22` para cinco LAN de 300, 120, 60, 25 y 12 hosts y cuatro enlaces.

{{% /steps %}}

#### Lista de comprobación

- [ ] Justificas con números por qué las subredes iguales no bastan.
- [ ] Las dos tablas VLSM son correctas y sin solapes.
- [ ] Propones una solución razonada para el crecimiento.

---

## Práctica 6.2 · Agrupar redes con CIDR

{{< practica num="6.2" tipo="Guiada" duracion="2 h" nivel="2" ra="RA6: f" entorno="Papel · Packet Tracer" entrega="p6_2.md + p6_2.pkt" >}}

{{< teoria "6.2" >}}

#### Objetivo

Calcular rutas resumidas y comprobar su efecto en las tablas de rutas.

#### Desarrollo

{{% steps %}}

1. **Calcula** el resumen más ajustado de cada grupo: (a) `10.1.4.0/24` a `10.1.7.0/24`; (b) `192.168.16.0/24` a `192.168.23.0/24`; (c) `172.20.32.0/26`, `.64/26`, `.96/26` y `.128/26` (¿se pueden resumir todas en una sola ruta exacta?).
2. **Comprueba** con {{< g "binario" "binario" >}} cada resumen y di qué redes **de más** incluye, si alguna.
3. **En Packet Tracer.** Dos {{< g "router" "routers" >}}: R-A con ocho LAN *loopback* `192.168.16.1/24` a `192.168.23.1/24` (`interface loopback 0` … `7`) y R-B unido por un enlace. En R-B escribe primero **ocho** {{< g "rutaestatica" "rutas estáticas" >}}, y después sustitúyelas por **una** resumida. Compara `show ip route` en los dos casos.
4. **Hortanova.** Escribe la ruta que necesitaría el router del operador para llegar a todas las redes privadas de la cooperativa con una sola entrada (aunque en la realidad no se use, por ser privadas: UD07).

{{% /steps %}}

#### Lista de comprobación

- [ ] Los tres resúmenes calculados y comprobados en binario.
- [ ] Sabes qué redes de más incluye un resumen inexacto.
- [ ] R-B llega a las ocho redes con una sola ruta.

---

## Práctica 6.3 · RIPv1 y sus límites

{{< practica num="6.3" tipo="Guiada" duracion="2,5 h" nivel="1" ra="RA6: a" entorno="Packet Tracer" entrega="p6_3.pkt + p6_3.md" >}}

{{< teoria "6.3" >}}

#### Objetivo

Configurar {{< g "rip" "RIPv1" >}} y comprobar por qué no sirve para redes con {{< g "vlsm" "VLSM" >}} o discontinuas.

#### Desarrollo

{{% steps %}}

1. **Red con clase.** Tres {{< g "router" "routers" >}} en línea (R1-R2-R3) con LAN `192.168.1.0/24`, `192.168.2.0/24` y `192.168.3.0/24`, y enlaces `192.168.12.0/24` y `192.168.23.0/24`. Sin {{< g "rutaestatica" "rutas estáticas" >}}.
2. **RIPv1.** En cada router: `router rip`, `network` de cada red conectada. Comprueba con `show ip route` las rutas `R` y su {{< g "metrica" "métrica" >}} en saltos, y con `show ip protocols` la versión y los temporizadores.
3. **Mira los anuncios.** `debug ip rip` durante un minuto: ¿cada cuánto se envían? ¿a qué dirección? ¿Llevan máscara?
4. **Rompe con VLSM.** Cambia la red: LAN de R1 `10.1.1.0/24`, LAN de R3 `10.3.3.0/24` (red `10.0.0.0` **discontinua**, separada por los enlaces `192.168.x.0`). ¿Qué aprende R2? Haz {{< g "icmp" "ping" >}} desde R1 a la LAN de R3 y explica el resultado.
5. **Convergencia.** Con un ping continuo, apaga la LAN de R3 y cronometra cuánto tarda R1 en enterarse. Relaciónalo con los temporizadores de RIP.

{{% /steps %}}

#### Lista de comprobación

- [ ] RIPv1 funciona en la red con clase.
- [ ] Sabes cada cuánto y a qué dirección envía los anuncios.
- [ ] Explicas el fallo con la red discontinua.
- [ ] Has medido la convergencia.

---

## Práctica 6.4 · RIPv2

{{< practica num="6.4" tipo="Guiada" duracion="3 h" nivel="2" ra="RA6: b" entorno="Packet Tracer" entrega="p6_4.pkt + p6_4.md" >}}

{{< teoria "6.4" >}}

#### Objetivo

Configurar {{< g "rip" "RIPv2" >}} sin resumen automático en una red con {{< g "vlsm" "VLSM" >}} y con interfaces pasivas.

#### Desarrollo

{{% steps %}}

1. **Las tres sedes.** Parte de tu red de la [práctica 4.5](/ud04-routers/ud04-practicas/) (R-ALZ, R-SUE, R-VAL y el ISP) y **borra todas las {{< g "rutaestatica" "rutas estáticas" >}}** excepto la ruta por defecto de R-ALZ hacia el ISP.
2. **RIPv2.** En los tres {{< g "router" "routers" >}} de Hortanova: `version 2`, `no auto-summary`, `network 10.0.0.0` y `passive-interface` en las interfaces de las LAN.
3. **Comprueba** `show ip route rip`, `show ip protocols` y un {{< g "icmp" "ping" >}} entre todas las LAN. Con `debug ip rip` comprueba que ahora los anuncios llevan máscara y van a `224.0.0.9`.
4. **Ruta por defecto por RIP.** En R-ALZ, `default-information originate`. ¿Aparece en R-SUE y R-VAL?
5. **Caminos alternativos.** En el triángulo, apaga el enlace R-ALZ–R-SUE y observa cómo R-SUE aprende el camino por R-VAL ({{< g "metrica" "métrica" >}} 2). ¿Cuánto tarda?
6. **Pasivas.** Quita la interfaz pasiva de una LAN y captura en un PC de esa LAN: ¿qué recibe? ¿Por qué es mala idea?

{{% /steps %}}

#### Lista de comprobación

- [ ] Todas las LAN se ven sin rutas estáticas.
- [ ] Los anuncios llevan máscara y van por multidifusión.
- [ ] La ruta por defecto llega por RIP a las otras sedes.
- [ ] RIP encuentra el camino alternativo al caer un enlace.
- [ ] Explicas para qué sirve una interfaz pasiva.

---

## Práctica 6.5 · Reto: averías en RIP

{{< practica num="6.5" tipo="Reto" duracion="2,5 h" nivel="3" ra="RA6: c" entorno="Packet Tracer · archivo p6_5_reto.pkt" entrega="p6_5.md" >}}

{{< teoria "6.5" >}}

#### Objetivo

Diagnosticar fallos en una red con {{< g "rip" "RIP" >}} usando solo comandos.

#### Enunciado

Una red de cinco {{< g "router" "routers" >}} con RIP tiene **cinco averías**: un router en RIPv1 entre routers RIPv2, un `network` que no cubre una interfaz, una interfaz pasiva hacia un vecino, `auto-summary` activo con una red discontinua y una LAN que queda a **16 saltos**. Para cada una: síntoma, comandos (con la línea delatora), solución y comprobación. Tiempo: **2 horas**.

#### Pistas

- `show ip protocols` dice la versión que envía y recibe cada interfaz, las redes y las pasivas.
- `debug ip rip` muestra si llegan anuncios y si se ignoran («ignored v1 packet»).
- Una ruta con {{< g "metrica" "métrica" >}} 16 es una ruta inalcanzable.

#### Lista de comprobación

- [ ] Cinco averías encontradas con su comando delator.
- [ ] Cinco soluciones comprobadas.

---

## Práctica 6.6 · OSPF de área única

{{< practica num="6.6" tipo="Guiada" duracion="4 h" nivel="2" ra="RA6: g" entorno="Packet Tracer" entrega="p6_6.pkt + p6_6.md" >}}

{{< teoria "6.6" >}}

#### Objetivo

Sustituir {{< g "rip" "RIP" >}} por {{< g "ospf" "OSPF" >}} en las tres sedes, ajustar el coste y el {{< g "router" "router" >}} ID y comprobar las adyacencias y la convergencia.

#### Desarrollo

{{< ilustra id="ud06-ospf" alt="R-ALZ, con ID 1.1.1.1, R-SUE, con ID 2.2.2.2, y R-VAL, con ID 3.3.3.3, forman un triángulo dentro del área 0 y se envían paquetes Hello cada 10 segundos. Acaban con el mismo mapa y cada uno calcula el mejor camino." pie="A lo que tienes que llegar: tres vecinos en la misma área, cada uno con su router ID." >}}

{{% steps %}}

1. **Quita RIP** de los tres routers (`no router rip`).
2. **OSPF.** En cada router: `router ospf 1`, `router-id` (1.1.1.1, 2.2.2.2 y 3.3.3.3), `auto-cost reference-bandwidth 10000`, `network 10.20.0.0 0.0.1.255 area 0` y `passive-interface` en las LAN.
3. **Vecinos.** `show ip ospf neighbor` en cada router: anota el estado de cada vecino. Con `show ip ospf interface brief`, el coste de cada interfaz.
4. **Rutas.** `show ip route ospf`: ¿qué coste tiene cada ruta? En el triángulo, ¿por dónde va R-SUE a la LAN de València? Cambia el coste de un enlace (`ip ospf cost`) para forzar el otro camino y compruébalo con `tracert`.
5. **El Hello en la simulación.** En modo simulación, filtra **OSPF** y abre un Hello: busca el router ID, el área, los temporizadores y la lista de vecinos.
6. **Convergencia.** Con un {{< g "icmp" "ping" >}} continuo, apaga el enlace R-ALZ–R-SUE. Compara el tiempo de recuperación con el que mediste en RIP.
7. **Adyacencia rota.** Cambia el Hello de una interfaz (`ip ospf hello-interval 5`) en un solo extremo. ¿Qué pasa con el vecino? Diagnostícalo con `show ip ospf interface` y déjalo bien.

{{% /steps %}}

#### Lista de comprobación

- [ ] Los tres routers son vecinos en FULL.
- [ ] Todas las LAN se ven por OSPF.
- [ ] Has cambiado el camino ajustando el coste.
- [ ] OSPF converge más rápido que RIP.
- [ ] Sabes diagnosticar una adyacencia rota por temporizadores.

---

## Práctica 6.7 · La ruta por defecto en OSPF

{{< practica num="6.7" tipo="Guiada" duracion="2 h" nivel="2" ra="RA6: h" entorno="Packet Tracer" entrega="p6_7.pkt + p6_7.md" >}}

{{< teoria "6.7" >}}

#### Objetivo

Hacer que todas las sedes salgan a Internet por R-ALZ propagando la ruta por defecto con {{< g "ospf" "OSPF" >}}.

#### Desarrollo

{{% steps %}}

1. **Punto de partida.** R-ALZ tiene `ip route 0.0.0.0 0.0.0.0 198.51.100.1`. R-SUE y R-VAL no tienen ninguna {{< g "rutaestatica" "ruta estática" >}}. Desde PC-SUE, {{< g "icmp" "ping" >}} al servidor de Internet `192.0.2.10`: falla. ¿Por qué?
2. **Propaga.** En R-ALZ, `default-information originate` dentro de `router ospf 1`.
3. **Comprueba** en R-SUE y R-VAL la ruta `O*E2 0.0.0.0/0` y el *Gateway of last resort*. Repite el ping. (Recuerda que el ISP necesita la ruta de vuelta hasta la UD07.)
4. **Sin salida.** Apaga el enlace de R-ALZ con el ISP. ¿Sigue anunciándose la ruta por defecto? ¿Y si usas `default-information originate always`? Explica qué opción es mejor y por qué.
5. **Dos salidas.** Añade un segundo operador en R-VAL con su propia ruta por defecto y `default-information originate metric 50`. ¿Por dónde sale ahora cada sede? Apaga la salida principal y comprueba el cambio.

{{% /steps %}}

#### Lista de comprobación

- [ ] R-SUE y R-VAL aprenden la ruta por defecto por OSPF.
- [ ] Las tres sedes llegan al servidor de Internet.
- [ ] Explicas la diferencia con `always`.
- [ ] Con dos salidas, el tráfico cambia de salida al caer la principal.

---

## Práctica 6.8 · OSPF en Linux con FRRouting

{{< practica num="6.8" tipo="Autónoma" duracion="2 h" nivel="3" ra="RA6: g" entorno="Debian 13 · FRRouting · VirtualBox" entrega="p6_8.md + configuraciones" >}}

{{< teoria "6.8" >}}

#### Objetivo

Comprobar que {{< g "ospf" "OSPF" >}} es un estándar abierto: hacer que dos {{< g "router" "routers" >}} Linux con FRRouting formen adyacencia y se intercambien rutas.

#### Enunciado

Dos máquinas Debian 13 (R-LNX1 y R-LNX2) con dos interfaces cada una: una red interna común `10.20.1.64/30` y una LAN propia en cada una (`10.20.2.0/24` y `10.20.3.0/24`, con un cliente Debian detrás). Sigue estos pasos generales:

1. Instala FRRouting (`sudo apt install frr`), activa `ospfd=yes` en `/etc/frr/daemons` y el reenvío de paquetes (`net.ipv4.ip_forward=1` en `/etc/sysctl.d/`).
2. Configura OSPF con `vtysh` (la consola de FRR, con sintaxis tipo {{< g "ios" "IOS" >}}): router ID, las dos redes en el área 0 y la LAN como pasiva.
3. Comprueba con `vtysh -c "show ip ospf neighbor"` y `ip route` (las rutas aprendidas aparecen como `proto ospf`) y con {{< g "icmp" "ping" >}} entre los clientes.

#### Pistas

- La documentación oficial de OSPF en FRR está en [docs.frrouting.org](https://docs.frrouting.org/en/latest/ospfd.html).
- `write memory` en `vtysh` guarda en `/etc/frr/frr.conf`.
- Si no hay vecinos, mira que ningún cortafuegos bloquee el protocolo IP 89 (OSPF).

#### Lista de comprobación

- [ ] Los dos routers Linux están en FULL.
- [ ] Los clientes de las dos LAN se ven.
- [ ] Explicas qué tiene en común la configuración de FRR con la del IOS.

---

## Tarea del proyecto · Las tres sedes con OSPF

{{< practica etiqueta="Proyecto" num="UD06" tipo="Proyecto" duracion="2 h" nivel="2" ra="RA6: e, g, h" entorno="Packet Tracer" entrega="hortanova_ud06.pkt + tablas de rutas" >}}

Amplía la red del proyecto con **R-SUE** (oficina de Sueca) y **R-VAL** (tienda de València) unidos en triángulo con R-ALZ según el [plan de referencia](/guia/proyecto-hortanova/#plan-de-referencia), que ya está hecho con {{< g "vlsm" "VLSM" >}}. Entrega:

1. **{{< g "ospf" "OSPF" >}}** de área única en los tres {{< g "router" "routers" >}} y en SW-CORE, con router ID fijo, referencia de ancho de banda a 10 Gb/s e interfaces pasivas en las LAN.
2. La **ruta por defecto** propagada desde R-ALZ.
3. {{< g "dhcp" "DHCP" >}} para Sueca y València (centralizado en R-ALZ con relay o local, justifica tu elección).
4. Las salidas de `show ip ospf neighbor` y `show ip route` de cada router y una prueba de que, si cae un enlace del triángulo, todas las sedes siguen comunicadas.
