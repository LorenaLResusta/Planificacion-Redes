---
title: "UD03 · Prácticas"
weight: 2
bookToc: true
---

# UD03 · Prácticas

{{< ra "RA3" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [3.1 Conectar conmutadores y leer sus LED](#práctica-31--conectar-conmutadores-y-leer-sus-led) | Guiada | ●○○ | 1,5 | RA3: a, b |
| [3.2 Acceso por consola y por SSH](#práctica-32--acceso-por-consola-y-por-ssh) | Guiada | ●○○ | 3 | RA3: c |
| [3.3 Guardar, copiar y restaurar la configuración](#práctica-33--guardar-copiar-y-restaurar-la-configuración) | Guiada | ●●○ | 2 | RA3: d |
| [3.4 La tabla MAC por dentro](#práctica-34--la-tabla-mac-por-dentro) | Guiada | ●○○ | 2 | RA3: e |
| [3.5 Seguridad de puerto](#práctica-35--seguridad-de-puerto) | Guiada | ●●○ | 2,5 | RA3: f |
| [3.6 Actualizar el sistema operativo](#práctica-36--actualizar-el-sistema-operativo) | Guiada | ●●○ | 1,5 | RA3: g |
| [3.7 Diagnóstico de incidencias](#práctica-37--diagnóstico-de-incidencias) | Autónoma | ●●○ | 1,5 | RA3: h |
| [3.8 Spanning Tree y el puente raíz](#práctica-38--spanning-tree-y-el-puente-raíz) | Guiada | ●●○ | 3 | RA3: i, j |
| [Tarea del proyecto · Los conmutadores de Alzira](#tarea-del-proyecto--los-conmutadores-de-alzira) | Proyecto | ●●○ | 1 | RA3: c, f, i, j |
| **Total** | | | **18 h** | |

## Preparación

Prácticas en **Packet Tracer** y, cuando se indica, en el **rack del aula** con los cables de la [práctica 2.1](/ud02-integracion/ud02-practicas/). Antes de empezar en el rack, borra lo que dejó la pareja anterior:

```text
Switch# erase startup-config
Switch# delete flash:vlan.dat
Switch# reload
```

---

## Práctica 3.1 · Conectar conmutadores y leer sus LED

{{< practica num="3.1" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA3: a, b" entorno="Rack del aula · Catalyst 2960" entrega="p3_1.md" >}}

{{< teoria "3.1" >}}

#### Objetivo

Conectar dos {{< g "conmutador" "conmutadores" >}} entre sí y con estaciones de trabajo, e interpretar sus LED.

#### Desarrollo

{{% steps %}}

1. **Arranque.** Enciende el conmutador y observa el LED **SYST** durante el arranque (unos 2-3 minutos). Anota los cambios de color.
2. **Estaciones.** Conecta dos PC con cable directo. Observa el LED de cada puerto: ¿de qué color se pone al principio y cuánto tarda en ponerse verde? (Pista: {{< g "stp" "STP" >}}, práctica 3.8.)
3. **Entre conmutadores.** Une los dos conmutadores con un latiguillo por los puertos de enlace ascendente. Haz `ping` entre un PC de cada conmutador (IP fijas `192.168.1.0/24`).
4. **Botón MODE.** Pulsa MODE y recorre STAT, SPEED y DUPLX. Rellena una tabla con lo que indica cada LED de los puertos ocupados.
5. **Un bucle a propósito.** Une los dos conmutadores con un **segundo** cable. ¿Qué LED se pone ámbar? ¿Por qué? Quita el cable.

{{% /steps %}}

#### Lista de comprobación

- [ ] Sabes qué indica SYST en cada fase del arranque.
- [ ] Los dos PC se comunican a través de dos conmutadores.
- [ ] Tabla de LED en los modos STAT, SPEED y DUPLX.
- [ ] Explicas el LED ámbar del segundo enlace.

---

## Práctica 3.2 · Acceso por consola y por SSH

{{< practica num="3.2" tipo="Guiada" duracion="3 h" nivel="1" ra="RA3: c" entorno="Packet Tracer · rack del aula · PuTTY o minicom" entrega="p3_2.pkt + configuración en .txt" >}}

{{< teoria "3.2" >}}

#### Objetivo

Acceder al conmutador por consola, por Telnet y por SSH, darle una configuración básica segura y comprobar que Telnet queda prohibido.

#### Desarrollo

{{% steps %}}

1. **Consola real.** Conecta el cable de consola al puerto *Console* y al USB del PC. En Linux:

    ```bash
    sudo dmesg | grep tty          # aparece /dev/ttyUSB0 o /dev/ttyACM0
    sudo screen /dev/ttyUSB0 9600  # o: sudo minicom -D /dev/ttyUSB0 -b 9600
    ```

    En Windows, PuTTY → *Serial*, el puerto COM del administrador de dispositivos, 9600. Si el conmutador pregunta por el diálogo de configuración inicial, contesta `no`.

2. **Modos del {{< g "ios" "IOS" >}}.** Recorre los modos usuario, privilegiado, configuración global y de interfaz. Practica `?`, Tab, abreviaturas, `do show` y `no`.

3. **Configuración básica.** Aplica la [configuración básica y segura](/ud03-conmutadores/ud03-teoria/#33-configuración-básica-y-segura) con `hostname SW-OFI`, contraseñas, banner, IP de gestión `10.20.1.18/28` en la {{< g "vlan" "VLAN" >}} 1 y puerta `10.20.1.17`.

4. **Telnet.** Activa temporalmente Telnet (`line vty 0 15`, `password cisco`, `login`, `transport input telnet`). Desde un PC de la red `10.20.1.16/28` entra por Telnet **mientras capturas con Wireshark** (o en modo simulación). ¿Ves la contraseña?

5. **SSH.** Configura SSH versión 2 con usuario local y `transport input ssh`. Entra desde Linux con `ssh admin@10.20.1.18` (en Packet Tracer: *Desktop* → *Command Prompt* → `ssh -l admin 10.20.1.18`). Intenta entrar por Telnet: debe rechazarse.

6. **Guarda y comprueba.** `copy running-config startup-config`, `reload` y comprueba que todo sigue.

{{% /steps %}}

> [!TIP]
> Si los equipos reales del aula tienen un IOS sin criptografía (la imagen no contiene `k9` en el nombre), el comando `crypto key` no existe: haz el paso 5 en Packet Tracer y anota la diferencia.

#### Lista de comprobación

- [ ] Has entrado por consola a un conmutador real.
- [ ] Contraseñas cifradas, banner y `exec-timeout` configurados.
- [ ] La gestión responde a {{< g "icmp" "ping" >}} en `10.20.1.18`.
- [ ] Has visto la contraseña de Telnet en claro.
- [ ] Solo se puede entrar por SSH.

---

## Práctica 3.3 · Guardar, copiar y restaurar la configuración

{{< practica num="3.3" tipo="Guiada" duracion="2 h" nivel="2" ra="RA3: d" entorno="Packet Tracer · servidor TFTP" entrega="p3_3.pkt + p3_3.md" >}}

{{< teoria "3.3" >}}

#### Objetivo

Identificar los archivos del conmutador y gestionar copias de seguridad de la configuración en un servidor TFTP.

#### Desarrollo

{{% steps %}}

1. **Inventario de archivos.** Ejecuta `show flash:`, `show version`, `show running-config` y `show startup-config`. Anota el nombre de la imagen del {{< g "ios" "IOS" >}}, el tamaño de la flash y qué pasa si pides la {{< g "runningconfig" "startup-config" >}} antes de guardar nada.
2. **Cambio sin guardar.** Cambia el nombre a `PRUEBA`, haz `reload` sin guardar (contesta `no` a *Save?*). ¿Qué nombre tiene al arrancar? ¿Por qué?
3. **Servidor TFTP.** Añade un **Server-PT** con IP `10.20.1.25/28` y el servicio TFTP activo.
4. **Copia de seguridad.** `copy running-config tftp:` con el nombre `SW-OFI-2027-01-15.cfg`. Comprueba en el servidor que aparece el archivo.
5. **Desastre y restauración.** `erase startup-config` y `reload`. Vuelve a poner solo la IP de gestión (sin ella no llegas al TFTP) y restaura con `copy tftp: running-config`. Guarda.
6. **Fusión.** Explica por qué restaurar sobre la running-config **fusiona** las configuraciones en vez de sustituirlas, y qué harías para evitar sorpresas (`copy tftp: startup-config` + `reload`).

{{% /steps %}}

#### Lista de comprobación

- [ ] Sabes dónde está cada archivo y qué contiene.
- [ ] Explicas por qué se perdió el nombre `PRUEBA`.
- [ ] La copia está en el servidor TFTP con fecha en el nombre.
- [ ] Has restaurado la configuración tras borrarla.

---

## Práctica 3.4 · La tabla MAC por dentro

{{< practica num="3.4" tipo="Guiada" duracion="2 h" nivel="1" ra="RA3: e" entorno="Packet Tracer" entrega="p3_4.pkt + p3_4.md" >}}

{{< teoria "3.4" >}}

#### Objetivo

Ver cómo se llena, caduca y se administra la {{< g "tablamac" "tabla de direcciones MAC" >}}.

#### Desarrollo

{{% steps %}}

1. **Red.** Dos {{< g "conmutador" "switch" >}} 2960 unidos por Gi0/1. Tres PC en el primero (Fa0/1-3) y dos en el segundo (Fa0/1-2), todos en `192.168.1.0/24`.
2. **Tabla vacía.** `clear mac address-table dynamic` en los dos y `show mac address-table`. Anota la {{< g "mac" "MAC" >}} de cada PC (`ipconfig /all` en el PC simulado).
3. **Se llena.** Haz {{< g "icmp" "ping" >}} de PC1 a PC4. Mira las dos tablas: ¿qué MAC han aprendido y por qué puerto? ¿Por qué el primer conmutador tiene a PC4 detrás de Gi0/1?
4. **Modo simulación.** Repite tras limpiar las tablas y sigue la primera trama: comprueba el **inundado** y luego el **reenvío** directo.
5. **Caducidad.** Baja el tiempo con `mac address-table aging-time 30`, espera sin tráfico y comprueba que las entradas desaparecen.
6. **Estática.** Fija la MAC del servidor (PC3) en Fa0/3. Mueve el cable de PC3 a Fa0/10: ¿llega el ping? Explica el comportamiento.

{{% /steps %}}

#### Lista de comprobación

- [ ] Explicas qué MAC aprende cada conmutador y por qué puerto.
- [ ] Has visto el inundado y el reenvío en modo simulación.
- [ ] Las entradas dinámicas caducan.
- [ ] Explicas el efecto de la entrada estática al mover el cable.

---

## Práctica 3.5 · Seguridad de puerto

{{< practica num="3.5" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA3: f" entorno="Packet Tracer" entrega="p3_5.pkt + p3_5.md" >}}

{{< teoria "3.5" >}}

#### Objetivo

Limitar las {{< g "mac" "MAC" >}} admitidas en los puertos de acceso y comprobar los tres modos de violación.

#### Desarrollo

{{% steps %}}

1. **Configura** en Fa0/1-20 {{< g "portsec" "seguridad de puerto" >}} con máximo 1 MAC, aprendizaje *sticky* y violación **shutdown**. Apaga los puertos Fa0/21-24.
2. **Aprende.** Haz {{< g "icmp" "ping" >}} desde cada PC. Mira `show port-security address` y `show running-config`: ¿cómo aparecen las MAC aprendidas con *sticky*?
3. **Intruso.** Desconecta PC1 de Fa0/1 y conecta en su lugar un portátil. Haz ping desde el portátil. Comprueba el estado con `show interfaces fa0/1 status` y `show port-security interface fa0/1`.
4. **Recupera** el puerto (`shutdown` / `no shutdown`) y vuelve a conectar PC1.
5. **Los otros modos.** Repite el intruso con el modo **restrict** en Fa0/2 y **protect** en Fa0/3. Rellena una tabla con lo que observas: ¿pasa el tráfico del PC legítimo?, ¿sube el contador de violaciones?, ¿se apaga el puerto?
6. **Recuperación automática.** Configura `errdisable recovery cause psecure-violation` y `errdisable recovery interval 60` y comprueba que el puerto vuelve solo.

{{% /steps %}}

#### Lista de comprobación

- [ ] Las MAC *sticky* aparecen en la configuración.
- [ ] El intruso deja Fa0/1 en err-disabled.
- [ ] Tabla con el comportamiento de protect, restrict y shutdown.
- [ ] La recuperación automática funciona.
- [ ] Los puertos sin uso están apagados.

---

## Práctica 3.6 · Actualizar el sistema operativo

{{< practica num="3.6" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA3: g" entorno="Packet Tracer · servidor TFTP" entrega="p3_6.md + capturas" >}}

{{< teoria "3.6" >}}

#### Objetivo

Copiar una nueva imagen del {{< g "ios" "IOS" >}} al conmutador y hacer que arranque con ella, con un plan de vuelta atrás.

#### Desarrollo

{{% steps %}}

1. **Antes.** `show version` (anota la imagen y su versión) y `show flash:` (espacio libre). Haz copia de la configuración al TFTP (práctica 3.3).
2. **La imagen.** El **Server-PT** de Packet Tracer trae en su TFTP varias imágenes de IOS. Elige una de la misma familia (`c2960-lanbasek9-mz…`) con versión mayor que la actual.
3. **Copia y verifica.** `copy tftp: flash:` y después `show flash:`. ¿Caben las dos imágenes?
4. **Arranque.** `configure terminal`, `boot system flash:<nueva imagen>`, guarda y `reload`. Comprueba la versión.
5. **Vuelta atrás.** Explica cómo volverías a la imagen anterior si la nueva fallara y qué harías si la flash solo admitiera una imagen.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tienes la versión anterior y la nueva documentadas.
- [ ] El conmutador arranca con la nueva imagen.
- [ ] Hay copia de la configuración antes de actualizar.
- [ ] El plan de vuelta atrás está explicado.

---

## Práctica 3.7 · Diagnóstico de incidencias

{{< practica num="3.7" tipo="Autónoma" duracion="1,5 h" nivel="2" ra="RA3: h" entorno="Packet Tracer · archivo p3_7_averias.pkt del aula virtual" entrega="p3_7.md" >}}

{{< teoria "3.7" >}}

#### Objetivo

Usar los comandos del {{< g "ios" "IOS" >}} para localizar incidencias en una red conmutada.

#### Enunciado

En el archivo hay dos {{< g "conmutador" "conmutadores" >}} y seis PC con **cuatro incidencias**: un puerto apagado por el administrador, un puerto con dúplex forzado distinto en cada extremo, un puerto en err-disabled por seguridad y un cable conectado en un puerto equivocado. Para cada una escribe:

1. El **síntoma** (qué no funciona).
2. Los **comandos** que has usado y la línea de la salida que delata el problema.
3. La **solución** aplicada y cómo compruebas que está resuelta.

#### Pistas

- Empieza con `show ip interface brief` y `show interfaces status`.
- `show interfaces` y sus contadores (*CRC*, *late collisions*) delatan problemas de dúplex.
- `show cdp neighbors` te dice qué hay realmente al otro lado de cada cable.
- `show logging` guarda la historia de lo que ha pasado.

#### Lista de comprobación

- [ ] Las cuatro incidencias encontradas, con su comando delator.
- [ ] Las cuatro resueltas y comprobadas.

---

## Práctica 3.8 · Spanning Tree y el puente raíz

{{< practica num="3.8" tipo="Guiada" duracion="3 h" nivel="2" ra="RA3: i, j" entorno="Packet Tracer · rack del aula" entrega="p3_8.pkt + p3_8.md" >}}

{{< teoria "3.8" >}}

#### Objetivo

Verificar cómo {{< g "stp" "STP" >}} elimina los bucles, predecir el árbol y cambiar la prioridad para elegir el puente raíz.

#### Desarrollo

{{% steps %}}

1. **Triángulo.** Tres {{< g "conmutador" "switch" >}} 2960 (SW-CORE, SW-OFI, SW-ALM) unidos en triángulo por sus puertos Gi0/1-2, y un PC en cada uno.
2. **Predice.** Con `show spanning-tree` obtén la prioridad y la {{< g "mac" "MAC" >}} de cada conmutador. **Antes de mirar más**, escribe cuál será la raíz, qué puertos serán raíz y designados y cuál quedará bloqueado. Comprueba tu predicción.
3. **Elige la raíz.** El núcleo debe ser SW-CORE. Configura `spanning-tree vlan 1 root primary` en SW-CORE y `root secondary` en SW-OFI. Comprueba la nueva prioridad (24576 + 1 y 28672 + 1: el «+1» es la {{< g "vlan" "VLAN" >}}) y el nuevo árbol.
4. **Falla un enlace.** Con un {{< g "icmp" "ping" >}} continuo de PC-ALM a PC-OFI (`ping -t`), apaga el enlace activo SW-CORE-SW-ALM. ¿Cuántos pings se pierden? Pasa a **Rapid PVST+** en los tres conmutadores y repite. Compara.
5. **PortFast y BPDU Guard.** Configúralos en los puertos de los PC. Conecta un cuarto conmutador en uno de esos puertos y comprueba que el puerto se apaga.
6. **En el rack.** Repite los pasos 2 y 3 con dos conmutadores reales unidos por dos cables. Identifica en el frontal el LED ámbar del puerto bloqueado.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tu predicción del árbol coincide (o explicas por qué no).
- [ ] SW-CORE es la raíz y SW-OFI la de reserva.
- [ ] Has medido la recuperación con STP y con Rapid PVST+.
- [ ] BPDU Guard apaga el puerto al conectar un conmutador.
- [ ] Has identificado el puerto bloqueado en un equipo real.

---

## Tarea del proyecto · Los conmutadores de Alzira

{{< practica etiqueta="Proyecto" num="UD03" tipo="Proyecto" duracion="1 h" nivel="2" ra="RA3: c, f, i, j" entorno="Packet Tracer" entrega="hortanova_ud03.pkt + configuraciones" >}}

Monta en Packet Tracer los tres {{< g "conmutador" "conmutadores" >}} de Alzira del [diagrama del proyecto](/guia/proyecto-hortanova/#plan-de-referencia) (SW-CORE, SW-OFI y SW-ALM en triángulo) y entrega:

1. Configuración básica segura en los tres, con acceso **solo por SSH** y la IP de gestión de la red `10.20.1.16/28` (SW-CORE `.18`, SW-OFI `.19`, SW-ALM `.20`).
2. Seguridad de puerto en los puertos de los PC (máximo 2 {{< g "mac" "MAC" >}}, *sticky*, *restrict*) y puertos sin uso apagados.
3. **Rapid PVST+** con SW-CORE como raíz primaria y SW-OFI como secundaria; PortFast y BPDU Guard en los puertos de acceso.
4. Copia de la configuración de cada conmutador en el servidor TFTP del CPD.
