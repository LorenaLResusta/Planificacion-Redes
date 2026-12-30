---
title: "UD07 · Prácticas"
weight: 2
bookToc: true
---

# UD07 · Prácticas

{{< ra "RA7" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [7.1 Publicar un servidor con NAT estática](#práctica-71--publicar-un-servidor-con-nat-estática) | Guiada | ●○○ | 2,5 | RA7: b |
| [7.2 NAT dinámica con un conjunto de direcciones](#práctica-72--nat-dinámica-con-un-conjunto-de-direcciones) | Guiada | ●●○ | 2 | RA7: c |
| [7.3 PAT y redirección de puertos](#práctica-73--pat-y-redirección-de-puertos) | Guiada | ●●○ | 2,5 | RA7: a, c |
| [7.4 Diagnóstico de NAT](#práctica-74--diagnóstico-de-nat) | Autónoma | ●●○ | 1,5 | RA7: a |
| [7.5 Ficha de tecnologías de acceso](#práctica-75--ficha-de-tecnologías-de-acceso) | Autónoma | ●○○ | 2,5 | RA7: d, e, f |
| [Proyecto final · Hortanova sale a Internet](#proyecto-final--hortanova-sale-a-internet) | Proyecto | ●●● | 2 | RA7: a, b, c |
| **Total** | | | **13 h** | |

## Preparación

Parte de la red de la [práctica 6.7](/ud06-enrutamiento/ud06-practicas/): R-ALZ, R-SUE y R-VAL con {{< g "ospf" "OSPF" >}} y la ruta por defecto propagada, y el {{< g "router" "router" >}} **ISP** con un servidor «de Internet» `192.0.2.10`. **Quita del ISP la ruta hacia `10.20.0.0/23`**: en Internet nadie sabe llegar a las redes privadas. Deja en el ISP solo una ruta hacia el bloque público de Hortanova:

```text
ISP(config)# no ip route 10.20.0.0 255.255.254.0 198.51.100.2
ISP(config)# ip route 203.0.113.8 255.255.255.248 198.51.100.2
```

Comprueba que, sin {{< g "nat" "NAT" >}}, los PC de Hortanova ya **no llegan** a `192.0.2.10`.

---

## Práctica 7.1 · Publicar un servidor con NAT estática

{{< practica num="7.1" tipo="Guiada" duracion="2,5 h" nivel="1" ra="RA7: b" entorno="Packet Tracer" entrega="p7_1.pkt + p7_1.md" >}}

{{< teoria "7.1" >}}

#### Objetivo

Hacer accesible desde Internet un servidor interno con una traducción estática y ver la tabla {{< g "nat" "NAT" >}}.

#### Desarrollo

{{% steps %}}

1. **Interfaces.** En R-ALZ marca como `ip nat inside` las interfaces hacia la red interna y hacia Sueca y València, y como `ip nat outside` la del ISP.
2. **Traducción.** `ip nat inside source static 10.20.1.10 203.0.113.10`.
3. **Desde Internet.** Añade un PC «de Internet» en la red del servidor externo (`192.0.2.20/24`, puerta `192.0.2.1`). Abre en su navegador `http://203.0.113.10`: debe aparecer la web del servidor de pedidos.
4. **La tabla.** `show ip nat translations`: identifica las cuatro direcciones (interior local, interior global, exterior local y exterior global). `show ip nat statistics`: ¿cuántos aciertos hay?
5. **Modo simulación.** Sigue un paquete de la petición web y compara la cabecera IP **antes** y **después** de pasar por R-ALZ.
6. **El riesgo.** Desde el PC de Internet haz `ping 203.0.113.10`: también responde. Explica por qué la NAT estática expone **todos** los puertos y qué {{< g "acl" "ACL" >}} pondrías en la interfaz exterior para dejar pasar solo HTTPS al servidor.

{{% /steps %}}

#### Lista de comprobación

- [ ] La web del servidor se ve desde Internet por `203.0.113.10`.
- [ ] Identificas las cuatro direcciones en la tabla NAT.
- [ ] Has visto el cambio de cabecera en la simulación.
- [ ] Propones (y pruebas) una ACL que limita lo expuesto.

---

## Práctica 7.2 · NAT dinámica con un conjunto de direcciones

{{< practica num="7.2" tipo="Guiada" duracion="2 h" nivel="2" ra="RA7: c" entorno="Packet Tracer" entrega="p7_2.pkt + p7_2.md" >}}

{{< teoria "7.2" >}}

#### Objetivo

Traducir dinámicamente las direcciones internas con un *pool* y comprobar qué pasa cuando se agota.

#### Desarrollo

{{% steps %}}

1. **El pool.** Crea el pool `HORTANOVA` con solo **dos** direcciones (`203.0.113.11` y `.12`) y una {{< g "acl" "ACL" >}} estándar que incluya `10.20.0.0/23`. Asocia ambos con `ip nat inside source list 1 pool HORTANOVA`.
2. **Dos equipos.** Desde dos PC distintos haz {{< g "icmp" "ping" >}} a `192.0.2.10`. Mira la tabla: ¿qué pública ha recibido cada uno?
3. **El tercero.** Haz ping desde un tercer PC. ¿Qué ocurre? Mira `show ip nat statistics` (*misses*, pool agotado).
4. **Liberar.** `clear ip nat translation *` y repite desde el tercer PC.
5. **Reflexiona.** ¿En qué casos tendría sentido hoy una {{< g "nat" "NAT" >}} dinámica sin sobrecarga? Escribe una ventaja y un inconveniente frente a la PAT.

{{% /steps %}}

#### Lista de comprobación

- [ ] Los dos primeros equipos salen con públicas distintas del pool.
- [ ] Has visto el fallo del tercer equipo y lo explicas con las estadísticas.
- [ ] Tras liberar las traducciones, el tercero sale.

---

## Práctica 7.3 · PAT y redirección de puertos

{{< practica num="7.3" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA7: a, c" entorno="Packet Tracer" entrega="p7_3.pkt + p7_3.md" >}}

{{< teoria "7.3" >}}

#### Objetivo

Dar salida a Internet a todas las sedes con una sola dirección pública y publicar servicios concretos con redirección de puertos.

#### Desarrollo

{{< ilustra id="ud07-redireccion" alt="Un PC de Internet llega a la dirección 203.0.113.9 de R-ALZ. Por el puerto 443 pasa al servidor de pedidos, 10.20.1.10:443. Por el puerto 2222 pasa al servidor Linux, 10.20.1.11:22." pie="Una sola dirección pública y dos servidores. ¿Qué pasará si se llama a otro puerto? Lo pruebas en el paso 4." >}}

{{% steps %}}

1. **{{< g "nat" "PAT" >}}.** Sustituye la NAT dinámica por `ip nat inside source list 1 interface g0/1 overload` (la IP de la interfaz exterior, `198.51.100.2`).
2. **Muchos equipos.** Desde varios PC de Alzira, Sueca y València navega a `http://192.0.2.10` y haz {{< g "icmp" "ping" >}}. Mira la tabla: ¿qué distingue a cada conversación si todas tienen la misma interior global?
3. **Redirección.** Publica, con la pública `203.0.113.9`, el puerto **443** hacia el servidor de pedidos (`10.20.1.10:443`) y el puerto **2222** hacia el SSH de un servidor Linux (`10.20.1.11:22`). Comprueba desde el PC de Internet.
4. **Lo que no se ve.** Desde el PC de Internet intenta llegar a un PC interno (`10.20.0.140` o cualquier pública del bloque sin traducción). ¿Por qué no se puede?
5. **Ventajas e inconvenientes.** Con lo que has visto en las prácticas 7.1 a 7.3, escribe tres ventajas y tres inconvenientes de NAT, cada uno con un ejemplo de esta red.

{{% /steps %}}

#### Lista de comprobación

- [ ] Las tres sedes salen a Internet con una sola pública.
- [ ] Explicas el papel del puerto en la tabla de PAT.
- [ ] Los puertos 443 y 2222 llegan a sus servidores.
- [ ] Tres ventajas y tres inconvenientes con ejemplos.

---

## Práctica 7.4 · Diagnóstico de NAT

{{< practica num="7.4" tipo="Autónoma" duracion="1,5 h" nivel="2" ra="RA7: a" entorno="Packet Tracer · archivo p7_4_averias.pkt" entrega="p7_4.md" >}}

{{< teoria "7.4" >}}

#### Objetivo

Encontrar fallos de {{< g "nat" "NAT" >}} con los comandos de diagnóstico.

#### Enunciado

En el archivo, Hortanova no sale a Internet por **cuatro motivos**: las interfaces `inside` y `outside` están intercambiadas en un {{< g "router" "router" >}}, la {{< g "acl" "ACL" >}} de NAT no incluye la red de Sueca, falta `overload` con un pool de una sola dirección y el ISP no tiene ruta hacia el bloque público. Para cada uno, documenta síntoma, comandos (`show ip nat statistics`, `show ip nat translations`, `debug ip nat`, `show access-lists`, `show ip route`), causa, solución y comprobación.

#### Pistas

- Si `show ip nat translations` está vacía mientras haces {{< g "icmp" "ping" >}}, la traducción ni siquiera empieza: interfaces o ACL.
- Si la traducción aparece pero la respuesta no vuelve, mira las rutas del otro lado.

#### Lista de comprobación

- [ ] Cuatro averías encontradas.
- [ ] Cuatro soluciones comprobadas.

---

## Práctica 7.5 · Ficha de tecnologías de acceso

{{< practica num="7.5" tipo="Autónoma" duracion="2,5 h" nivel="1" ra="RA7: d, e, f" entorno="Navegador" entrega="p7_5.md o PDF" >}}

{{< teoria "7.5" >}}

#### Objetivo

Describir y comparar las tecnologías de acceso a redes públicas, de las históricas a las actuales.

#### Enunciado

1. **Ficha de cada tecnología:** Frame Relay, RDSI, ADSL, Wifi, WiMAX, UMTS y HSDPA. Para cada una: tipo (conmutación de circuitos o de paquetes, fija o inalámbrica), medio, velocidades típicas, alcance, para qué se usaba y qué la ha sustituido.
2. **Wifi frente a WiMAX:** una tabla con **tres analogías** y **cinco diferencias**.
3. **UMTS frente a HSDPA:** qué mejora HSDPA sobre UMTS y por qué solo afecta a la bajada.
4. **Tu caso:** averigua qué tecnología de acceso tiene tu casa y el instituto (pregunta, mira el {{< g "router" "router" >}} o la factura) y mide la velocidad real de bajada, subida y latencia con un test de velocidad. Compárala con lo contratado.
5. **Recomendación para Hortanova:** la cooperativa duda entre fibra FTTH simétrica con IP fija, un enlace Metro {{< g "ethernet" "Ethernet" >}} del operador y un router 4G/5G de respaldo. Recomienda una combinación y justifícala en diez líneas.

#### Pistas

- La teoría tiene la base; amplía con fuentes fiables (normas, operadores, Wikipedia con sus referencias) y **cítalas**.
- No basta con copiar velocidades: explica qué limitaba a cada tecnología (distancia, espectro, compartición).

#### Lista de comprobación

- [ ] Siete fichas completas con fuentes.
- [ ] Tabla de wifi frente a WiMAX con analogías y diferencias.
- [ ] Explicas la mejora de HSDPA.
- [ ] Medida real de tu conexión comparada con lo contratado.
- [ ] Recomendación justificada para Hortanova.

---

## Proyecto final · Hortanova sale a Internet

{{< practica etiqueta="Proyecto" num="Final" tipo="Proyecto" duracion="2 h + defensa" nivel="3" ra="RA7: a, b, c" entorno="Packet Tracer" entrega="hortanova_final.pkt + memoria + presentación" >}}

Completa la red de la cooperativa con la salida a Internet y prepárate para la [defensa final](/guia/proyecto-hortanova/#defensa-final):

1. **{{< g "nat" "PAT" >}}** para todas las redes de las tres sedes con la IP de la interfaz exterior de R-ALZ.
2. El servidor de pedidos publicado con **NAT estática** (`203.0.113.10`) y una **{{< g "acl" "ACL" >}}** en la interfaz exterior que solo deje pasar HTTPS hacia él.
3. Comprobaciones: navegación desde cada sede, acceso al servidor de pedidos desde Internet, tabla NAT y estadísticas.
4. **Memoria final** (máximo 15 páginas): requisitos, mapas físico y lógico, plan de direcciones {{< g "ipv4" "IPv4" >}} e {{< g "ipv6" "IPv6" >}}, tabla de {{< g "vlan" "VLAN" >}}, configuración de cada equipo (como anexo), pruebas realizadas y mejoras que propondrías (redundancia, segunda salida, IPv6 hasta Internet).
5. **Presentación** de 10 minutos y resolución en directo de una avería.
