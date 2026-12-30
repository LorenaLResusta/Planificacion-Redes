---
title: "UD07 · Teoría"
weight: 1
bookToc: true
---

# UD07 · Conectar con redes públicas

## Resumen del tema

Las redes de Hortanova usan direcciones **privadas** (`10.20.0.0/23`), que no existen en Internet: ningún {{< g "router" "router" >}} público sabe volver a ellas. Para salir, el router de la frontera **traduce** las {{< g "privada" "direcciones privadas" >}} por públicas con **{{< g "nat" "NAT" >}}**. En esta unidad ves por qué existen las direcciones privadas, las ventajas e inconvenientes de NAT, sus variantes (estática, dinámica y **PAT**), cómo publicar un servidor interno con la **redirección de puertos** y, por último, las **tecnologías de acceso** con las que una empresa llega a su operador: de las históricas (Frame Relay, RDSI, ADSL) a la fibra, el wifi, WiMAX y las redes móviles.

{{< ra "RA7" >}}

> [!TIP]
> **Desde cero.** NAT funciona como la centralita de una empresa: desde fuera todos ven **un único número de teléfono** (la IP pública) y la centralita sabe a qué extensión interna (IP privada) pasar cada llamada de vuelta.

### Objetivos de aprendizaje

- Distinguir direcciones privadas y públicas y explicar por qué hace falta NAT.
- Describir las ventajas e inconvenientes de NAT.
- Configurar NAT estática, NAT dinámica y PAT, y la redirección de puertos.
- Diagnosticar la traducción de direcciones.
- Describir las tecnologías Frame Relay, RDSI, ADSL, wifi, WiMAX, UMTS y HSDPA, y sus sucesoras.

---

## 1. Direcciones privadas y públicas

{{< g "ipv4" "IPv4" >}} tiene unos 4300 millones de direcciones y **se agotaron**: la IANA entregó sus últimos bloques a los registros regionales en 2011, y el registro europeo (RIPE NCC) se quedó sin direcciones libres en 2019. Para seguir conectando equipos se combinaron tres soluciones:

1. **Direcciones privadas** (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12` y `192.168.0.0/16`. Cualquiera puede usarlas dentro de su red; **no se enrutan en Internet**.
2. **NAT**: muchas direcciones privadas salen a Internet con **pocas públicas** (o una sola).
3. **{{< g "ipv6" "IPv6" >}}**, la solución definitiva, con direcciones públicas de sobra para todos.

Las direcciones **públicas** las reparten los registros regionales a los operadores, y estos a sus clientes. Hortanova tiene de su operador el bloque `203.0.113.8/29` (8 direcciones, 6 utilizables).

## 2. NAT: cómo funciona

El router que hace NAT distingue interfaces **interiores** (*inside*, hacia la red privada) y **exteriores** (*outside*, hacia Internet), y maneja cuatro tipos de dirección:

| Término | Qué es | En Hortanova |
|---|---|---|
| **Interior local** | La IP privada real del equipo interno | `10.20.0.140` |
| **Interior global** | Cómo se ve ese equipo desde fuera | `203.0.113.9` |
| **Exterior global** | La IP real del equipo de Internet | `192.0.2.10` |
| **Exterior local** | Cómo se ve el equipo externo desde dentro (normalmente, igual que la global) | `192.0.2.10` |

```mermaid
sequenceDiagram
    participant PC as PC 10.20.0.140
    participant R as R-ALZ (NAT)
    participant S as Servidor 192.0.2.10
    PC->>R: origen 10.20.0.140:50123 → 192.0.2.10:443
    Note over R: Traduce y apunta en la tabla NAT
    R->>S: origen 203.0.113.9:50123 → 192.0.2.10:443
    S->>R: 192.0.2.10:443 → 203.0.113.9:50123
    Note over R: Busca en la tabla y deshace la traducción
    R->>PC: 192.0.2.10:443 → 10.20.0.140:50123
```

### 2.1 Tipos de NAT

| Tipo | Traducción | Uso |
|---|---|---|
| **NAT estática** | **1 a 1 fija**: una privada siempre con la misma pública | Servidores que deben ser accesibles desde fuera |
| **NAT dinámica** | De un **conjunto** (*pool*) de públicas, asignadas por orden mientras duran | Cuando hay tantas públicas como equipos que salen a la vez (poco común hoy) |
| **PAT** o **NAT con sobrecarga** (*overload*), también NAPT | **Muchas a una**: todas las privadas con **una** pública, distinguidas por el **puerto** de origen | Lo normal en cualquier empresa y en todos los routers domésticos |
| **Redirección de puertos** (*port forwarding*), NAT de destino | Una pública y un puerto concretos hacia una privada y un puerto | Publicar un servicio (web, VPN) sin dedicarle una pública entera |

{{< ilustra id="ud07-tipos-nat" alt="NAT estática: 10.20.1.10 siempre sale como 203.0.113.10. NAT dinámica: dos equipos salen con dos direcciones de un conjunto. PAT: tres equipos salen con la misma dirección 203.0.113.9 y puertos distintos, 50123, 50124 y 49800." pie="Cuenta las direcciones públicas de la derecha: en PAT basta con una, porque cambia el puerto." >}}

También se distingue por qué dirección cambia: **NAT de origen** (SNAT: lo que sale cambia su origen; PAT es SNAT) y **NAT de destino** (DNAT: lo que entra cambia su destino; la redirección de puertos es DNAT).

{{< animacion titulo="NAT con sobrecarga (PAT): muchos equipos, una IP pública" alto="250" >}}
nodos:
  - {id: p1, x: 70, y: 60, t: "PC 1", sub: "192.168.1.10", forma: pc, w: 110, h: 62, c: 1}
  - {id: p2, x: 70, y: 160, t: "PC 2", sub: "192.168.1.11", forma: pc, w: 110, h: 62, c: 2}
  - {id: r, x: 300, y: 110, t: "Router NAT", sub: "IP pública 203.0.113.5", w: 190, h: 64, c: 5}
  - {id: web, x: 560, y: 110, t: "Servidor web", sub: "198.51.100.7:80", w: 150, h: 60, c: 3}
  - {id: tab, x: 300, y: 215, t: "", forma: texto, w: 600, h: 20}
flechas:
  - {id: f1, de: p1, a: r, sin: true}
  - {id: f2, de: p2, a: r, sin: true}
  - {id: f3, de: r, a: web, sin: true}
pasos:
  - texto: "Los equipos usan direcciones **privadas** (no se enrutan en Internet). El router tiene **una sola IP pública**."
    mostrar: [p1, p2, r, web, f1, f2, f3, tab]
  - texto: "PC 1 pide una web. Sale con IP origen `192.168.1.10:51000`."
    cambiar: {tab: "Tabla NAT: (vacía)"}
    viaje: [{de: p1, a: r, t: "192.168.1.10:51000", c: 1, dur: 1000}]
  - texto: "El router **traduce** el origen a su IP pública con un puerto propio, y **apunta la correspondencia** en la tabla NAT."
    cambiar: {tab: "192.168.1.10:51000 ⇄ 203.0.113.5:40001"}
    resaltar: [r]
    viaje: [{de: r, a: web, t: "203.0.113.5:40001", c: 5, dur: 1000}]
  - texto: "PC 2 hace lo mismo a la vez: misma IP pública, **otro puerto**. Así el router distingue a cada equipo."
    cambiar: {tab: "…:51000 ⇄ 203.0.113.5:40001 · 192.168.1.11:52000 ⇄ 203.0.113.5:40002"}
    viaje: [{de: p2, a: r, t: ":52000", c: 2, dur: 700}, {de: r, a: web, t: ":40002", c: 5, tras: 750, dur: 900}]
  - texto: "La respuesta llega a `…:40001`. Consultando su tabla, el router la **devuelve al PC 1**. Un tráfico que nadie pidió, sin entrada en la tabla, no entra: NAT actúa también como un cortafuegos básico."
    resaltar: [p1]
    viaje: [{de: web, a: r, t: "→ :40001", c: 3, dur: 900}, {de: r, a: p1, t: "→ 192.168.1.10", c: 1, tras: 950, dur: 900}]
{{< /animacion >}}

{{< practicas "ud07-acceso-internet/ud07-teoria#2" >}}

## 3. Ventajas e inconvenientes de NAT

| Ventajas | Inconvenientes |
|---|---|
| **Ahorra direcciones públicas**: una sola para toda la empresa | **Rompe el modelo extremo a extremo**: desde fuera no se puede iniciar una conexión a un equipo interno sin configurar nada |
| **Flexibilidad**: cambiar de operador no obliga a renumerar la red interna | Algunos protocolos llevan IP dentro de los datos (FTP activo, SIP, IPsec) y necesitan ayudas (ALG, NAT-T) |
| **Oculta la red interna**: desde fuera no se ve cuántos equipos hay ni sus direcciones | **No es seguridad**: oculta, pero no filtra. Hace falta un cortafuegos |
| Permite **solapes**: dos empresas con la misma red privada pueden unirse con NAT | **Más trabajo** para el router (tabla de traducciones) y algo más de retardo |
| | Complica la **trazabilidad**: desde fuera todo viene de la misma IP |
| | Con **CGNAT** (el operador hace un segundo NAT) el cliente ni siquiera tiene una pública propia |

> [!WARNING]
> **Error típico:** pensar que con NAT ya no hace falta cortafuegos. NAT oculta direcciones, pero no revisa lo que entra por un puerto redirigido ni lo que descarga un equipo de dentro.

## 4. Configuración en el IOS

### 4.1 Interfaces interior y exterior

```text
R-ALZ(config)# interface g0/2
R-ALZ(config-if)# ip nat inside              ! hacia SW-CORE (red interna)
R-ALZ(config)# interface s0/0/1
R-ALZ(config-if)# ip nat inside              ! hacia Sueca (sus paquetes también salen por aquí)
R-ALZ(config)# interface g0/1
R-ALZ(config-if)# ip address 198.51.100.2 255.255.255.252
R-ALZ(config-if)# ip nat outside             ! hacia el operador
```

### 4.2 NAT estática

```text
R-ALZ(config)# ip nat inside source static 10.20.1.10 203.0.113.10
```

El servidor de pedidos sale siempre como `203.0.113.10` y es **accesible desde Internet** en esa dirección (para todos sus puertos: por eso, cuidado, hay que filtrar con una {{< g "acl" "ACL" >}} o un cortafuegos).

### 4.3 NAT dinámica

```text
R-ALZ(config)# ip nat pool HORTANOVA 203.0.113.11 203.0.113.14 netmask 255.255.255.248
R-ALZ(config)# access-list 1 permit 10.20.0.0 0.0.1.255          ! quién se traduce
R-ALZ(config)# ip nat inside source list 1 pool HORTANOVA
```

Con cuatro públicas en el pool, solo **cuatro equipos** pueden salir a la vez: el quinto recibe un error hasta que se libere una traducción (caducan tras un tiempo sin tráfico).

### 4.4 PAT (sobrecarga)

```text
R-ALZ(config)# ip nat inside source list 1 interface g0/1 overload       ! con la IP de la interfaz exterior
! o con un pool:
R-ALZ(config)# ip nat inside source list 1 pool HORTANOVA overload
```

Con `overload` el router distingue las conversaciones por el **puerto de origen**: una sola pública admite miles de conexiones simultáneas.

### 4.5 Redirección de puertos

```text
R-ALZ(config)# ip nat inside source static tcp 10.20.1.10 443 203.0.113.9 443
R-ALZ(config)# ip nat inside source static tcp 10.20.1.11 22 203.0.113.9 2222
```

Quien se conecte a `203.0.113.9:443` llega al servidor de pedidos; a `203.0.113.9:2222`, al SSH del servidor `10.20.1.11`. El resto de puertos de esa pública siguen sirviendo para la PAT.

### 4.6 Diagnóstico

| Comando | Qué muestra |
|---|---|
| `show ip nat translations` | La tabla: interior global, interior local, exterior local y exterior global (con puertos en PAT) |
| `show ip nat statistics` | Interfaces inside/outside, traducciones activas, aciertos y fallos, uso del pool |
| `clear ip nat translation *` | Vacía las traducciones dinámicas |
| `debug ip nat` | Cada traducción en tiempo real |

Fallos típicos: falta `ip nat inside` o `outside` en alguna interfaz (o están al revés), la ACL no incluye la red de los equipos, el pool está agotado sin `overload`, o el router del operador no tiene ruta hacia el bloque público.

> [!NOTE]
> **NAT en Linux.** El mismo trabajo lo hace un servidor Linux con **nftables**: `masquerade` es la PAT con la IP de la interfaz de salida y `dnat to` es la redirección de puertos. Lo verás en **Seguridad y alta disponibilidad**.

> [!TIP]
> **Tres piezas y ninguna sobra.** Para que PAT funcione hacen falta `ip nat inside` en la interfaz interna, `ip nat outside` en la externa y la regla con su ACL. Si no traduce, comprueba las tres en ese orden.

{{< practicas "ud07-acceso-internet/ud07-teoria#4" >}}

## 5. Tecnologías de acceso a redes públicas

### 5.1 Tecnologías WAN clásicas

| Tecnología | Qué era | Velocidad típica | Hoy |
|---|---|---|---|
| **RDSI** (Red Digital de Servicios Integrados, ISDN) | Línea telefónica **digital** de **conmutación de circuitos**: se «marca» y se reserva un circuito. Acceso básico **2B+D**: dos canales B de 64 kb/s para voz o datos y un canal D de 16 kb/s de señalización. Acceso primario en Europa, 30B+D (2 Mb/s) | 64-128 kb/s (básico) | Retirada; quedan primarios en centralitas antiguas |
| **Frame Relay** | Red de operador de **conmutación de paquetes** con **circuitos virtuales** permanentes (PVC) identificados por un **DLCI**. Unía sedes de una empresa compartiendo la red del operador, con una velocidad garantizada (CIR) y ráfagas por encima | 64 kb/s - 2 Mb/s (hasta 45 Mb/s) | Sustituida por MPLS, Metro Ethernet y VPN sobre Internet |
| **ADSL** (Asymmetric Digital Subscriber Line) | Datos de alta frecuencia sobre el **par de cobre telefónico** a la vez que la voz (con un **microfiltro** o *splitter*). **Asimétrica**: más bajada que subida. Su velocidad cae con la **distancia a la central** | ADSL2+: hasta 24 Mb/s bajada / 1 Mb/s subida, a menos de 1-2 km | En retirada: las centrales de cobre se están cerrando y sustituyendo por fibra |

### 5.2 Tecnologías de acceso actuales

| Tecnología | Medio | Velocidades típicas | Comentario |
|---|---|---|---|
| **VDSL2** | Cobre (tramos cortos) | 50-100 Mb/s | Para edificios con fibra hasta el armario |
| **FTTH** (fibra hasta el hogar, GPON / XGS-PON) | Fibra hasta la casa o la empresa, terminada en una **ONT** | 300 Mb/s - 10 Gb/s, simétrica | La tecnología de acceso fijo dominante en España |
| **Cable (HFC, DOCSIS 3.1)** | Fibra + coaxial | Hasta 1-10 Gb/s | Redes de cable de televisión |
| **Metro Ethernet / MPLS** | Fibra del operador | 10 Mb/s - 100 Gb/s | Empresas: une sedes como si fuera una LAN, con calidad garantizada |
| **Satélite** (geoestacionario y órbita baja) | Radio | 20-300 Mb/s | Zonas sin fibra; la órbita baja reduce mucho el retardo |

{{< ilustra id="ud07-acceso" alt="Cómo llega Internet según la tecnología. ADSL: par de cobre desde la central. HFC: fibra hasta un nodo y coaxial hasta la casa. FTTH: fibra hasta la casa. 4G y 5G: radio desde una estación base. Satélite: radio desde la órbita, con más retardo." pie="Fíjate en el último tramo, el que llega a la casa: es el que suele limitar la velocidad." >}}

### 5.3 Wifi frente a WiMAX

| | **Wifi** (IEEE 802.11) | **WiMAX** (IEEE 802.16) |
|---|---|---|
| Tipo de red | **WLAN**: red local inalámbrica | **WMAN**: red metropolitana inalámbrica |
| Alcance | Decenas de metros | Kilómetros (hasta ~50 km con visión directa) |
| Espectro | Bandas libres (2,4, 5 y 6 GHz) | Bandas con licencia (y alguna libre) |
| Acceso al medio | **Contienda** (CSMA/CA): todos compiten | **Planificado** por la estación base: calidad de servicio garantizada |
| Uso | Dentro de casas, oficinas, campus | Llevar Internet a zonas rurales sin cable (bucle local inalámbrico) |
| Analogías | Los dos son estándares IEEE inalámbricos, usan modulaciones OFDM, cifran el tráfico y pueden dar acceso a Internet | |
| Hoy | Omnipresente | Prácticamente sustituido por **LTE/5G** y por redes wifi de largo alcance |

### 5.4 Redes móviles: UMTS y HSDPA

| Generación | Tecnología | Velocidad de bajada | Rasgos |
|---|---|---|---|
| 2G | GSM, GPRS, EDGE | 9,6 kb/s - ~200 kb/s | Voz por circuitos; GPRS añadió paquetes |
| **3G** | **UMTS** (W-CDMA) | 384 kb/s - 2 Mb/s | Primera red móvil pensada para datos. Varios usuarios comparten la misma banda separados por **códigos** (CDMA) |
| **3,5G** | **HSDPA** (y HSUPA, juntas **HSPA**) | 3,6 - 14,4 Mb/s (HSPA+ hasta 42 Mb/s) | Mejora del **enlace descendente** de UMTS: modulación adaptativa, planificación rápida en la estación base y retransmisiones más rápidas (HARQ) |
| 4G | **LTE** | 100 Mb/s - 1 Gb/s | Todo IP, OFDMA |
| 5G | NR | 1-10 Gb/s | Baja latencia, muchos dispositivos (IoT), redes privadas para industria |

En España las redes **3G (UMTS/HSPA)** se están apagando para reutilizar sus frecuencias en 4G y 5G, igual que se cierran las centrales de cobre del ADSL: entender estas tecnologías sirve para comprender cómo se ha llegado a las actuales y para mantener equipos que aún las usan (alarmas, datáfonos, telemetría).

{{< practicas "ud07-acceso-internet/ud07-teoria#5" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué variante de NAT permite que 200 equipos salgan a Internet a la vez con una sola dirección pública?"
  options: ["NAT estática", "NAT dinámica sin sobrecarga", "PAT (overload)", "Ninguna: hacen falta 200 públicas"]
  answer: 2
  explain: "PAT distingue las conexiones por el puerto de origen, así que una pública admite miles de conexiones."
- q: "En la tabla NAT, ¿qué es la dirección «interior local»?"
  options: ["La IP pública del router", "La IP privada real del equipo interno", "La IP del servidor de Internet", "La IP del DNS"]
  answer: 1
  explain: "Interior local es la dirección real del equipo de dentro; interior global, cómo se le ve desde fuera."
- q: "Configuras NAT pero nada se traduce. ¿Qué es lo primero que revisas?"
  options: ["El cable de consola", "Que las interfaces tengan ip nat inside y ip nat outside correctamente", "La VLAN nativa", "El coste OSPF"]
  answer: 1
  explain: "Sin las interfaces marcadas (y en el sentido correcto) el router no traduce."
- q: "¿Por qué NAT no sustituye a un cortafuegos?"
  options: ["Porque es más lento", "Porque oculta direcciones pero no decide qué tráfico se permite", "Porque solo funciona con IPv6", "Porque necesita RIP"]
  answer: 1
  explain: "NAT traduce; filtrar es otra función. Una NAT estática, por ejemplo, expone todos los puertos del servidor."
- q: "¿Qué tecnología usaba circuitos virtuales identificados por un DLCI?"
  options: ["ADSL", "RDSI", "Frame Relay", "HSDPA"]
  answer: 2
  explain: "Frame Relay identificaba cada circuito virtual con un DLCI local."
- q: "¿Qué diferencia principal hay entre wifi y WiMAX?"
  options: ["Wifi es inalámbrico y WiMAX no", "Wifi es una red local con acceso por contienda; WiMAX, metropolitana con acceso planificado por la estación base", "WiMAX solo funciona en 2,4 GHz", "No hay diferencias"]
  answer: 1
  explain: "Wifi (802.11) cubre metros con CSMA/CA; WiMAX (802.16) cubre kilómetros y la estación base reparte el medio."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud07-acceso-internet/ud07-juego/): quiz, parejas y caza de errores.
