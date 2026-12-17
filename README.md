# Planificación y administración de redes (0370) · Apuntes

Apuntes y prácticas del módulo **0370 · Planificación y administración de redes** (192 h, 1.º ASIR), según el [Real Decreto 1629/2009](https://www.boe.es/eli/es/rd/2009/10/30/1629) y la [Orden 36/2012](https://dogv.gva.es/datos/2012/07/06/pdf/2012_6644.pdf) de la Comunitat Valenciana. Curso 2026/27. Sitio estático con [Hugo](https://gohugo.io/) y el tema [hugo-book](https://github.com/alex-shpak/hugo-book), con la misma estructura que el resto de asignaturas de la red de FP.

## Estructura

```text
content.es/
├── _index.md                 portada: unidades, RA y horas
├── guia/                     RA/CE, temporalización, entorno, proyecto Hortanova, prácticas y evaluación
├── ud01-redes/               RA1 · tipos y topologías, medios, OSI y TCP/IP, dispositivos
├── ud02-integracion/         RA2 · Ethernet, wifi, cableado, IPv4 y subredes, IPv6, adaptadores, SNMP
├── ud03-conmutadores/        RA3 · IOS, archivos, tabla MAC, seguridad de puerto, STP
├── ud04-routers/             RA4 · arranque, rutas estáticas, DHCP, ACL
├── ud05-vlan/                RA5 · VLAN, troncales 802.1Q, enrutamiento entre VLAN, VTP
├── ud06-enrutamiento/        RA6 · VLSM, CIDR, RIP y OSPF
└── ud07-acceso-internet/     RA7 · NAT, PAT y tecnologías de acceso
data/curriculo.yaml           RA y CE literales del RD 1629/2009
data/fp_*.json                datos comunes de la red de FP (no editar a mano: los genera el repositorio FP)
layouts/_shortcodes/subred.html   calculadora de subredes IPv4 interactiva
```

## Uso local

```bash
git submodule update --init --recursive
hugo server
```

Se publica en GitHub Pages con la Action de `.github/workflows/hugo.yaml` (Settings → Pages → Source: GitHub Actions).
