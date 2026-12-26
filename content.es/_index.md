---
title: "Planificación y administración de redes"
weight: 1
bookToc: true
---

# Planificación y administración de redes

Apuntes y prácticas del módulo **0370 · Planificación y administración de redes**, de **1.º del ciclo de grado superior de Administración de Sistemas Informáticos en Red (ASIR)**. Currículo del [Real Decreto 1629/2009](https://www.boe.es/eli/es/rd/2009/10/30/1629) y, en la Comunitat Valenciana, de la [Orden 36/2012](https://dogv.gva.es/datos/2012/07/06/pdf/2012_6644.pdf). Curso **2026/27**.

Una red es lo que hace que un portátil, una impresora, un servidor y un móvil se entiendan. En este módulo aprendes **cómo está hecha una red por dentro** (medios, protocolos, direcciones), a **montarla y conectarle equipos**, a **configurar los conmutadores y los routers** que la sostienen, a **dividirla en VLAN**, a **encaminar el tráfico** entre muchas redes con rutas estáticas y dinámicas y, por último, a **sacarla a Internet** con NAT.

| Característica | Valor |
|---|---|
| **Duración** | **192 horas** (6 h semanales) · ≈ 60 h de teoría y 132 h de prácticas |
| **Resultados de aprendizaje** | 7 (RA1 a RA7). Consulta la [guía](/guia/ra-ce/) |
| **Curso** | 1.º ASIR |
| **Entorno de laboratorio** | Cisco Packet Tracer · Wireshark · Debian 13 y Windows 11 · conmutadores y routers Cisco del aula · comprobador de cables |
| **Proyecto común** | [La red de la cooperativa Hortanova](/guia/proyecto-hortanova/), que crece unidad a unidad |

> [!NOTE]
> Lo que aprendes aquí lo vuelves a usar en todo el ciclo: en **Seguridad y alta disponibilidad** (2.º) pondrás cortafuegos y VPN sobre estas redes, en **Implantación de aplicaciones web** publicarás servicios detrás de un NAT y en los cursos de especialización conectarás contenedores con redes virtuales. El [portal de FP](https://lorenalresusta.github.io/FP/) reúne todas las asignaturas.

## El hilo del módulo

```mermaid
flowchart LR
    A[Cómo es una red<br/>medios, modelos<br/>y protocolos · UD01] --> B[Conectar equipos<br/>cable, wifi<br/>y direcciones IP · UD02]
    B --> C[Conmutadores<br/>MAC, seguridad<br/>y STP · UD03]
    C --> D[Routers<br/>rutas estáticas,<br/>DHCP y ACL · UD04]
    D --> E[VLAN<br/>troncales y<br/>router-on-a-stick · UD05]
    E --> F[Enrutamiento<br/>dinámico<br/>VLSM, RIP, OSPF · UD06]
    F --> G[Salir a Internet<br/>NAT, PAT y<br/>tecnologías WAN · UD07]
```

## Unidades didácticas

<div class="sad-cards">
  <div class="sad-card"><span class="sad-card-ra">RA1 · 20 h</span><h3>UD01 · Redes de datos: estructura y modelos</h3><p>Tipos y topologías, medios de transmisión, modelos OSI y TCP/IP, protocolos, encapsulamiento y dispositivos por capa.</p><div class="sad-card-links"><a href="ud01-redes/ud01-teoria/">Teoría</a> · <a href="ud01-redes/ud01-practicas/">Prácticas</a> · <a href="ud01-redes/ud01-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA2 · 40 h</span><h3>UD02 · Integrar equipos en la red</h3><p>Ethernet y wifi, cableado estructurado, cables directos, cruzados y de consola, IPv4, subredes, IPv6, DHCP, mapas de red y SNMP.</p><div class="sad-card-links"><a href="ud02-integracion/ud02-teoria/">Teoría</a> · <a href="ud02-integracion/ud02-practicas/">Prácticas</a> · <a href="ud02-integracion/ud02-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA3 · 26 h</span><h3>UD03 · Conmutadores</h3><p>Dominios de colisión y difusión, acceso y configuración, tabla MAC, seguridad de puerto, actualización del IOS y Spanning Tree.</p><div class="sad-card-links"><a href="ud03-conmutadores/ud03-teoria/">Teoría</a> · <a href="ud03-conmutadores/ud03-practicas/">Prácticas</a> · <a href="ud03-conmutadores/ud03-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA4 · 30 h</span><h3>UD04 · Routers: funciones básicas</h3><p>Componentes y arranque, archivos de configuración, rutas estáticas y por defecto, el router como servidor DHCP y listas de control de acceso.</p><div class="sad-card-links"><a href="ud04-routers/ud04-teoria/">Teoría</a> · <a href="ud04-routers/ud04-practicas/">Prácticas</a> · <a href="ud04-routers/ud04-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA5 · 24 h</span><h3>UD05 · Redes locales virtuales (VLAN)</h3><p>Para qué sirven, VLAN por puerto, enlaces troncales 802.1Q, enrutamiento entre VLAN, VTP y diagnóstico.</p><div class="sad-card-links"><a href="ud05-vlan/ud05-teoria/">Teoría</a> · <a href="ud05-vlan/ud05-practicas/">Prácticas</a> · <a href="ud05-vlan/ud05-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA6 · 32 h</span><h3>UD06 · Enrutamiento dinámico</h3><p>VLSM y CIDR, vector distancia y estado de enlace, RIPv1 y RIPv2, OSPF de área única y propagación de la ruta por defecto.</p><div class="sad-card-links"><a href="ud06-enrutamiento/ud06-teoria/">Teoría</a> · <a href="ud06-enrutamiento/ud06-practicas/">Prácticas</a> · <a href="ud06-enrutamiento/ud06-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA7 · 20 h</span><h3>UD07 · Conectar con redes públicas</h3><p>Direcciones privadas y públicas, NAT estática, dinámica y PAT, redirección de puertos y tecnologías de acceso: Frame Relay, RDSI, ADSL, fibra, wifi, WiMAX y móviles.</p><div class="sad-card-links"><a href="ud07-acceso-internet/ud07-teoria/">Teoría</a> · <a href="ud07-acceso-internet/ud07-practicas/">Prácticas</a> · <a href="ud07-acceso-internet/ud07-juego/">Juego</a></div></div>
</div>

## Tu progreso

Cada unidad tiene un **juego** con tres retos: quiz, parejas y caza de errores. Complétalos para ganar su medalla y subir de nivel. Las marcas se guardan solo en este navegador.

{{< progreso >}}

## Relación entre unidades y resultados de aprendizaje

| Unidad | RA1 | RA2 | RA3 | RA4 | RA5 | RA6 | RA7 | Horas |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|--:|
| UD01 Redes de datos: estructura y modelos | ● | ○ | | | | | | 20 |
| UD02 Integrar equipos en la red | ○ | ● | | | | ○ | | 40 |
| UD03 Conmutadores | | ○ | ● | | | | | 26 |
| UD04 Routers: funciones básicas | | | | ● | | | | 30 |
| UD05 Redes locales virtuales (VLAN) | | | ○ | ○ | ● | | | 24 |
| UD06 Enrutamiento dinámico | | | | ○ | | ● | | 32 |
| UD07 Conectar con redes públicas | | | | ○ | | | ● | 20 |
| **Total** | | | | | | | | **192** |

● contribución principal · ○ contribución secundaria. El detalle por criterio está en [Resultados de aprendizaje y criterios de evaluación](/guia/ra-ce/).
