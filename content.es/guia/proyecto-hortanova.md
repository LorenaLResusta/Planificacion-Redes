---
title: "Proyecto: la red de Hortanova"
weight: 5
bookToc: true
---

# Proyecto transversal: la red de Hortanova

**Hortanova** es una cooperativa agrícola (inventada) de la Ribera que vende cítricos y caqui a supermercados y a particulares. Tiene la **sede y el almacén en Alzira**, una **oficina en Sueca** y, a mitad de curso, abre una **tienda en València**. Tu pareja es la empresa que le monta y le mantiene la red. Cada unidad termina con una **tarea del proyecto** y, al final del curso, entregas y defiendes la red completa.

## Lo que pide la cooperativa

| Lugar | Quién está | Equipos |
|---|---|---|
| **Alzira · oficinas** | Administración, contabilidad y comercial | 40 PC, 3 impresoras de red, teléfonos IP |
| **Alzira · almacén** | Básculas, lectores de códigos de barras, PC de expedición | 20 equipos |
| **Alzira · CPD** | Servidor de ficheros, servidor de la aplicación de pedidos, NAS de copias | 6 servidores y equipos de red |
| **Alzira · wifi** | Personal con portátil y socios que traen su móvil a las asambleas | Hasta 100 dispositivos a la vez |
| **Sueca · oficina** | Atención a socios | 15 PC y una impresora |
| **València · tienda** (desde la UD06) | Caja y dos PC | 8 equipos |

Además: los equipos de red se gestionan desde una **red de gestión** separada, la cooperativa contrata **una línea de fibra** con un bloque pequeño de **direcciones públicas fijas**, y el servidor de pedidos debe ser accesible desde Internet.

## Cómo crece la red

```mermaid
flowchart LR
    subgraph UD01-UD02
      A[Inventario,<br/>topología y<br/>plan de direcciones]
    end
    subgraph UD03-UD05
      B[Conmutadores de<br/>Alzira con STP]
      C[Router de Alzira<br/>DHCP y ACL]
      D[VLAN por<br/>departamento]
    end
    subgraph UD06-UD07
      E[Sueca y València<br/>con OSPF]
      F[Salida a Internet<br/>con PAT y NAT<br/>estática]
    end
    A --> B --> C --> D --> E --> F
```

| Unidad | Tarea del proyecto | Qué entregas |
|---|---|---|
| UD01 | Inventario de equipos y topología física inicial | Diagrama y tabla de equipos |
| UD02 | Plan de direccionamiento IPv4 e IPv6 y mapas físico y lógico | Hoja de direcciones y dos diagramas |
| UD03 | Conmutadores de Alzira: acceso por SSH, seguridad de puerto y STP con raíz elegida | `.pkt` y configuraciones |
| UD04 | Router de Alzira: rutas, DHCP y ACL que protege la red de gestión | `.pkt` y configuraciones |
| UD05 | VLAN por departamento, troncales y enrutamiento entre VLAN | `.pkt` y tabla de VLAN |
| UD06 | Sueca y València conectadas con OSPF y ruta por defecto propagada | `.pkt` y tablas de rutas |
| UD07 | Salida a Internet con PAT, servidor de pedidos publicado con NAT estática y defensa | `.pkt` final, memoria y presentación |

## Plan de referencia

A partir de la UD03 **toda la clase usa este plan**, para que las redes se puedan comparar y corregir. En la UD02 lo deduces tú y luego lo comparas con este.

**Bloque privado de la cooperativa:** `10.20.0.0/23`, repartido con VLSM de mayor a menor.

| Red | VLAN | Hosts pedidos | Prefijo | Dirección de red | Puerta de enlace | Difusión |
|---|--:|--:|---|---|---|---|
| Alzira · wifi | 40 | 100 | /25 | `10.20.0.0` | `10.20.0.1` | `10.20.0.127` |
| Alzira · administración | 10 | 50 | /26 | `10.20.0.128` | `10.20.0.129` | `10.20.0.191` |
| Alzira · almacén | 20 | 25 | /27 | `10.20.0.192` | `10.20.0.193` | `10.20.0.223` |
| Sueca · oficina | — | 20 | /27 | `10.20.0.224` | `10.20.0.225` | `10.20.0.255` |
| Alzira · servidores | 30 | 10 | /28 | `10.20.1.0` | `10.20.1.1` | `10.20.1.15` |
| Alzira · gestión | 99 | 10 | /28 | `10.20.1.16` | `10.20.1.17` | `10.20.1.31` |
| València · tienda | — | 10 | /28 | `10.20.1.32` | `10.20.1.33` | `10.20.1.47` |
| Enlace Alzira-Sueca | — | 2 | /30 | `10.20.1.48` | R-ALZ `.49` · R-SUE `.50` | `10.20.1.51` |
| Enlace Alzira-València | — | 2 | /30 | `10.20.1.52` | R-ALZ `.53` · R-VAL `.54` | `10.20.1.55` |
| Enlace Sueca-València | — | 2 | /30 | `10.20.1.56` | R-SUE `.57` · R-VAL `.58` | `10.20.1.59` |
| Enlace R-ALZ-SW-CORE (desde la UD05) | — | 2 | /30 | `10.20.1.60` | R-ALZ `.61` · SW-CORE `.62` | `10.20.1.63` |

- **VLAN nativa** de los troncales: 999 (sin equipos). Puertos que no se usan: VLAN 666 y apagados.
- **IPv6:** prefijo `2001:db8:20::/48` (de documentación). Cada VLAN usa la subred `/64` con su número: la VLAN 10 es `2001:db8:20:10::/64`; Sueca, `2001:db8:20:100::/64`; València, `2001:db8:20:200::/64`.
- **Internet:** el operador conecta R-ALZ por el enlace `198.51.100.0/30` (operador `.1`, R-ALZ `.2`) y le asigna el bloque público `203.0.113.8/29`. El servidor de pedidos (`10.20.1.10`) se publica como `203.0.113.10`.

```mermaid
flowchart TB
    ISP((Operador<br/>198.51.100.1)) --- RALZ
    subgraph Alzira
      RALZ[R-ALZ] --- SW1[SW-CORE<br/>multicapa]
      SW1 --- SW2[SW-OFI] & SW3[SW-ALM]
      SW2 --- SW3
      SW1 --- SRV[(Servidores<br/>VLAN 30)]
      SW2 --- AP[Punto de acceso<br/>VLAN 40]
    end
    RALZ ---|10.20.1.48/30| RSUE[R-SUE · Sueca]
    RALZ ---|10.20.1.52/30| RVAL[R-VAL · València]
    RSUE ---|10.20.1.56/30| RVAL
```

## Defensa final

En la última semana cada pareja **presenta su red en 10 minutos** y responde a una **avería que le provoca el profesorado** en directo (un puerto en otra VLAN, una ACL mal puesta, una ruta que falta…). Se valora que la encuentres con método: de la capa física hacia arriba.
