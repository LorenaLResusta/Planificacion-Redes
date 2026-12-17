---
title: "Entorno de trabajo"
weight: 4
bookToc: true
---

# Entorno de trabajo

Casi todo el módulo se puede hacer **en el simulador**, en tu casa o en el aula. Las prácticas de cableado, de acceso por consola y de actualización del sistema operativo se hacen además **con los equipos reales** del rack del aula.

## Software

| Herramienta | Para qué | Dónde se consigue |
|---|---|---|
| **Cisco Packet Tracer** | Simular redes con conmutadores, routers, puntos de acceso y PC. Tiene un modo simulación que enseña cada paquete por dentro | Gratis con una cuenta de [Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer) (Windows, Linux y macOS) |
| **Wireshark** | Capturar y analizar tráfico real | [wireshark.org](https://www.wireshark.org/) · en Debian: `sudo apt install wireshark` |
| **Debian 13** | Equipo cliente y servidor Linux (adaptadores, SNMP, TFTP, FRRouting) | Máquina virtual en VirtualBox o en el Proxmox del aula |
| **Windows 11** | Equipo cliente Windows (adaptadores, `ipconfig`, `tracert`) | Máquina virtual del aula |
| **PuTTY** o `screen` / `minicom` | Terminal para la consola serie de conmutadores y routers | `sudo apt install minicom` · [putty.org](https://www.putty.org/) |
| **diagrams.net (draw.io)** | Dibujar los mapas físico y lógico | [app.diagrams.net](https://app.diagrams.net/) (sin cuenta) |
| **Nmap** | Descubrir equipos y servicios de una red | `sudo apt install nmap` |

> [!IMPORTANT]
> En el simulador, **guarda la práctica cada poco** (`Ctrl+S`) y entrega el archivo `.pkt` con tu nombre: `p4_4_apellido.pkt`. Los comandos que escribas en los equipos simulados son los mismos que en los equipos Cisco reales.

## Equipos del aula

Cada **mesa** (pareja) tiene en el rack:

- 2 conmutadores gestionables Cisco Catalyst de 24 puertos (uno de ellos multicapa).
- 2 routers Cisco ISR con dos interfaces Gigabit Ethernet y una serie.
- 1 punto de acceso inalámbrico gestionable.
- Cables de consola (RJ-45 a USB), latiguillos UTP categoría 6, bobina de cable, conectores RJ-45, crimpadora, peladora y un comprobador de cables.

Al terminar cada sesión **se borra la configuración** de los equipos reales (`write erase`, `delete vlan.dat` y `reload`) para que la siguiente pareja empiece de cero. Guarda antes tu configuración en un archivo de texto.

## Convenciones de estos apuntes

- Los comandos que empiezan por `Switch>`, `Router#` o `R-ALZ(config)#` se escriben en el **IOS de Cisco**; los que empiezan por `$` o `#` (sin nombre delante), en una **terminal de Linux**.
- Las direcciones públicas de los ejemplos son de los bloques **reservados para documentación** (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` y `2001:db8::/32`, RFC 5737 y RFC 3849): no pertenecen a nadie.
- Las contraseñas de los ejemplos (`clase`, `cisco`) son **solo para el laboratorio**: en una red real usa contraseñas largas y distintas.
