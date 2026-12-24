# FakeMesh

## Introducción a FakeMesh

FakeMesh es una estructura de red formada por un `controlador (AC)` y uno o varios `AP cableados (Wired AP)` y `satélites (Agent)`. Es una red híbrida que combina los modos de red `Mesh inalámbrica` y `AC + AP`.

Los AP cableados se conectan al controlador mediante cable de red, mientras que los satélites se conectan mediante una conexión Wi-Fi en modo STA. Todos forman juntos una red con cobertura inalámbrica y cableada.

El despliegue de FakeMesh es relativamente sencillo: basta con conectar los dispositivos a la red adecuada y configurar el rol del nodo, el Mesh ID y los demás parámetros necesarios.

Al combinar los modos Mesh inalámbrica y AC + AP, permite realizar una agrupación híbrida muy conveniente, mejorar el alcance de la cobertura y aumentar la fiabilidad de la red.

Actualmente, [X-WRT](https://github.com/x-wrt/x-wrt) integra FakeMesh de forma predeterminada.

## Uso de FakeMesh

### Direcciones de acceso después de crear la red

**Dirección del controlador:**

- `http://controller.fakemesh/`
- `http://ac.fakemesh/`

**Dirección de los AP:**

- `http://{mac}.ap.fakemesh/`
- `http://N.ap.fakemesh/`

Donde:

- `{mac}` es la dirección MAC del AP. Por ejemplo: `{mac}=1122334455AB`.
- `N` es el número automático asignado al AP, por ejemplo `1`, `2`, `3`, etc.

Ejemplos:

```text
http://1.ap.fakemesh/
http://1122334455AB.ap.fakemesh/
```

### Solución de problemas

Si un AP permanece desconectado durante unos tres minutos, entrará en modo de recuperación. En este modo se activa una SSID predeterminada que permite conectarse al AP y volver a configurarlo.

SSID y contraseña predeterminadas del modo de recuperación:

```text
SSID: X-WRT_XXXX
PASSWD: 88888888
```

La dirección IP de administración del AP en modo de recuperación es la dirección del gateway DHCP. Por ejemplo, si un equipo obtiene una dirección IP `192.168.16.x`, la dirección de administración del AP será `192.168.16.1`.

## Componentes básicos de FakeMesh

La red está formada por un `controlador (Controller)` y uno o varios `AP`.

Los AP pueden ser:

- `Satélite (Agent)`
- `AP cableado (Wired AP)`

### Controlador (Controller)

Actúa como AC y router de salida:

- Proporciona el acceso a Internet.
- Gestiona de forma centralizada los satélites y AP cableados.
- Gestiona de forma centralizada la configuración inalámbrica.

### Satélite (Agent)

Es un AP que se incorpora a la red mediante una conexión Wi-Fi.

### AP cableado (Wired AP)

Es un AP que se incorpora a la red mediante un cable Ethernet.

## Parámetros de configuración de FakeMesh

### 1. Mesh ID

Identificador unificado de la red FakeMesh.

El controlador, los satélites y los AP cableados deben tener el mismo Mesh ID.

### 2. Clave (Key)

Clave unificada utilizada para cifrar la comunicación entre nodos.

Puede quedar vacía si no se desea utilizar cifrado.

### 3. Banda (Band)

Banda inalámbrica utilizada por la red.

Todos los nodos deben utilizar la misma configuración:

- 6G
- 5G
- 2.4G

### 4. Rol (Role)

Puede ser:

- Controlador
- Satélite
- AP cableado

### 5. Sincronización de configuración (Sync Config)

Determina si la configuración Wi-Fi se gestiona y sincroniza de forma centralizada desde el controlador.

### 6. Dirección IP de acceso (Access IP address)

Permite asignar al controlador una dirección IP específica para acceder a su interfaz de administración.

### 7. Desactivar Fronthaul (Fronthaul Disabled)

Impide que el nodo desactive su señal inalámbrica Fronthaul o impida que otros AP se conecten mediante esta interfaz.

### 8. Componente de asistencia para roaming (Band Steer Helper)

Permite seleccionar:

- [DAWN](https://github.com/fakemesh/dawn)
- [usteer](https://github.com/fakemesh/usteer)

## Administración inalámbrica (Wireless Management)

Desde la interfaz del controlador es posible administrar de forma centralizada la red inalámbrica:

- Añadir o eliminar SSID.
- Configurar los métodos de cifrado.
- Configurar el ancho de canal.

## Despliegue del controlador en modo puente

Si el controlador no actúa como gateway de salida ni proporciona servicios DHCP:

- Será necesario configurar manualmente la dirección IP LAN del controlador.
- También habrá que configurar su puerta de enlace y DNS.
- Normalmente, el puerto LAN del controlador actúa como cliente DHCP y obtiene una dirección IP y una puerta de enlace del gateway externo.
- Si se necesita una dirección IP estática, el controlador y el gateway externo deberán estar en la misma subred y comunicarse entre sí.

De lo contrario, no será posible sincronizar correctamente la configuración del controlador con los demás AP.

## Especificación de la visualización de la topología de red

FakeMesh proporciona una función de visualización de la topología completa de la red.

**Ruta web:** `Mesh` → `Topología de red` → `admin/mesh/topology`

Permite supervisar en tiempo real:

- Controladores.
- Nodos satélite inalámbricos y cableados.
- Nodos en cascada multinivel.
- Todos los equipos conectados.
- Relaciones de conexión.
- Calidad de los enlaces.

### 1. Características principales y arquitectura

#### Detección dinámica en tiempo real

- No utiliza `usteer`, `DAWN` ni ningún archivo estático de caché de topología.
- Cuando el usuario abre la página o el frontend realiza una consulta periódica, el controlador lee su propio estado y solicita de forma concurrente la información de los nodos mediante HTTP/ubus.
- Cada nodo usa la interfaz `luci.fakemesh get_node_info`.
- El tiempo máximo de recopilación remota es de dos segundos.
- Los nodos que excedan este límite se marcan como desconectados.
- Cada solicitud utiliza un archivo temporal anónimo independiente.
- Varias páginas pueden actualizarse simultáneamente.

El nodo Agent intenta primero descubrir el controlador mediante mDNS buscando una coincidencia con el mismo Mesh ID. Como alternativa, utiliza el gateway predeterminado.

Antes de utilizar un controlador descubierto, el sistema verifica:

- Que el dispositivo tenga el rol de controlador.
- Que el Mesh ID coincida.

El tiempo máximo total de descubrimiento y consulta remota es de cinco segundos.

Si la operación falla:

- Se informa de que el controlador no está disponible.
- Solo se muestran el nodo local, el enlace de retorno conocido y los terminales locales.

#### Resolución simétrica de la topología

**Controlador (AC):**

- Detecta automáticamente el gateway WAN superior.
- Compatible con conexiones PPPoE y DHCP WAN.

**Nodo satélite (Agent / Wired AP):**

Detecta automáticamente:

- El nodo padre mediante hostname o dirección IP.
- El tipo de conexión de retorno:
  - Mesh inalámbrico de 6G.
  - Mesh inalámbrico de 5G.
  - Mesh inalámbrico de 2.4G.
  - Ethernet cableado.
- El BSSID de la conexión de retorno.
- La intensidad de señal en dBm.
- Las velocidades físicas negociadas en ambos sentidos, en Mbps.
- La banda y el canal.

#### Topología multinivel

La red admite enlaces en cascada multinivel, por ejemplo:

```text
AC -> Agent 1 -> Agent 2
```

El algoritmo construye automáticamente el árbol de topología:

- Utiliza el BSSID/MAC del nodo superior.
- Construye el árbol de forma recursiva.
- Calcula el nivel de salto de cada nodo mediante `hop_count`.
- Incluye mecanismos de detección de bucles.

#### Resolución de conflictos y agregación de terminales entre nodos

**Pertenencia del terminal:**

Solo se muestran los equipos que estén asociados y autorizados.

Durante el roaming:

- Se compara el tiempo de inactividad obtenido mediante `iwinfo assoclist` (`inactive_ms`).
- Si no existen datos comparables, se utiliza la intensidad de señal y la velocidad negociada.
- Los equipos cableados se excluyen de los puertos de enlace superior.
- Los equipos se asignan al nodo descendente real.
- Las estadísticas NAT del controlador solo se utilizan para mostrar tráfico y detalles.

**Agregación de múltiples direcciones IP e IPv6:**

Para cada equipo identificado por su dirección MAC:

- Se recopilan todas sus direcciones IPv4.
- Se admiten equipos con varias direcciones IP.
- Se recopilan todas las direcciones IPv6 procedentes de la tabla de vecinos IPv6 del kernel.

**Complementación del hostname:**

Si un nodo descendente no obtiene el hostname del equipo:

- Utiliza como respaldo la base de datos DHCP del AC.
- También puede utilizar la base de datos de usuarios NAT del AC.

**Filtrado de nodos principales:**

El sistema identifica y elimina:

- Las direcciones MAC de los nodos que forman parte del enrutamiento Mesh.
- Las direcciones IP asociadas a esos nodos.

Así evita mostrar los propios routers como equipos finales.

#### Identificación del tipo de conexión

**Terminal inalámbrico:**

Se muestran:

- Banda: 6G, 5G o 2.4G.
- SSID.
- Intensidad de señal en dBm.
- Velocidad física negociada (PHY Rate).

**Terminal cableado:**

Se muestran:

- Puerto de conexión: WAN o LAN1 a LAN4.
- Velocidad negociada del puerto: 1000M o 2.5G.

**Cliente VPN:**

Se identifican los terminales conectados mediante interfaces virtuales de acceso o aceleración VPN, como `natcapudp`.

Los equipos VPN se marcan con un indicador correspondiente.

### 2. Especificaciones del frontend y interacción

| Escenario | Visualización |
| --- | --- |
| FakeMesh no está habilitado | Muestra el nodo local, la información WAN disponible, los terminales y las estadísticas de tráfico. Proporciona una entrada para abrir la configuración. Ignora el Mesh ID reservado, el rol y los archivos históricos de nodos. No inicia el descubrimiento remoto. |
| Solo existe el controlador | Muestra el controlador y sus terminales e indica que todavía no se han descubierto otros nodos de la red. |
| Existen varios nodos | Selecciona el nodo local de forma predeterminada. Permite elegir otros nodos para ver sus detalles y terminales, o cambiar a la vista expandida. El rol procede de la configuración y el tipo de enlace procede del enlace real. |
| El controlador no incluye al nodo local | Indica que el nodo local todavía no está registrado y muestra los datos proporcionados por el controlador. Cuando se reconoce el nodo local, lo selecciona automáticamente. |
| El controlador no está disponible | Muestra el nodo local y los terminales locales. No considera el gateway predeterminado como controlador. |
| El nodo está desconectado | Se identifica mediante una línea discontinua y el texto `Offline`. Se ocultan su enlace de administración, el número de terminales y cualquier enlace de retorno no confirmado. |
| Fallo durante la actualización | Conserva el último resultado correcto y su hora. Después de un fallo durante la carga inicial, intenta repetir la carga automáticamente. |

La topología utiliza líneas con sangrado en pantallas estrechas.

Permite seleccionar nodos y terminales mediante el teclado.

Al utilizar la búsqueda o el filtrado por banda:

- Cada nodo conectado muestra el número de coincidencias y el número total.

### Especificación de las tarjetas de terminales

Cada tarjeta puede mostrar:

- Icono del dispositivo.
- Nombre del dispositivo.
- Todas las direcciones IPv4.
- Dirección IPv6 completa o abreviada.
- Velocidad de descarga.
- Velocidad de carga.
- Calidad de la señal Wi-Fi.
- Tipo de dispositivo.

El icono se selecciona automáticamente según el nombre o el tipo de dispositivo:

- Teléfono.
- Tablet.
- Portátil.
- PC.
- Televisión.
- Dispositivo IoT.

**Dirección IPv4:**

Las direcciones IPv4 se muestran como insignias separadas en una fuente monoespaciada.

**Dirección IPv6:**

Las direcciones IPv6 se muestran abreviadas en las tarjetas si son demasiado largas. La ventana de detalles muestra la dirección completa.

**Información de red en tiempo real:**

Cada tarjeta puede mostrar:

- Velocidad de descarga actual: `↓ xx KB/s`
- Velocidad de carga actual: `↑ xx KB/s`
- Calidad de la señal inalámbrica.

**Detalles del terminal:**

Al hacer clic en una tarjeta se abre una ventana modal que muestra:

- Dirección IP principal.
- Lista de todas las direcciones IPv4.
- Lista de todas las direcciones IPv6.
- Dirección MAC.
- Tipo de conexión.
- Última actividad.
- Velocidad RX/TX negociada.
- Tráfico acumulado de descarga.
- Tráfico acumulado de carga.

### Barra de estado general

La barra superior muestra en tiempo real:

- Mesh ID.
- Tipo de enlace de retorno:
  - Mesh inalámbrico.
  - AP cableado.
  - Cascada multinivel.
- Número de nodos activos.
- Número total de terminales conectados.
- Distribución por banda:
  - 6G
  - 5G
  - 2.4G
  - Cableado
  - VPN
- Velocidad total de descarga.
- Velocidad total de carga.

### Actualización en tiempo real y conservación del estado

- La página se actualiza cada cinco segundos mediante `poll.add(..., 5)`.
- No requiere interacción del usuario.
- Durante la actualización se conservan:
  - El nodo seleccionado.
  - La palabra de búsqueda.
  - Los filtros activos.
- La interfaz permanece estable y no parpadea.

### Búsqueda y filtrado

Se permite realizar búsquedas difusas en tiempo real por:

- Hostname.
- Dirección IPv4.
- Dirección IPv6.
- Dirección MAC.

Los filtros disponibles son:

- Todos los terminales.
- 6G.
- 5G.
- 2.4G.
- Cableado.
- VPN.

## 3. Especificación de las interfaces RPCD

### Interfaz de página LuCI

Las páginas que hayan iniciado sesión y tengan permiso de lectura para `luci-app-fakemesh` pueden llamar a:

```sh
luci.fakemesh get_topology_view
```

El valor devuelto incluye:

- `enabled`: indica si FakeMesh está habilitado.
- `current_role`: describe el rol del dispositivo actual.
- `current_node_id`: describe el identificador del nodo actual.

Cuando FakeMesh está deshabilitado:

- El rol es `standalone`.
- El identificador del nodo es `local`.
- Las interfaces siguientes solo devuelven `{"enabled":false}`.

### (1) `luci.fakemesh get_topology`

Cuando FakeMesh está habilitado, los nodos Agent o AP cableados solicitan al controlador la topología completa y el resumen de los terminales.

**Comando de llamada:**

```sh
ubus call luci.fakemesh get_topology
```

**Estructura de respuesta:**

```json
{
  "mesh_id": "mesh-x-wrt-natcap",
  "timestamp": 1791569719,
  "summary": {
    "node_count": 2,
    "online_agents": 1,
    "offline_agents": 0,
    "client_count": 11,
    "wifi_5g": 6,
    "wifi_2g": 2,
    "wired": 2,
    "vpn": 1,
    "total_rx_speed": 1650,
    "total_tx_speed": 1091,
    "max_hops": 1,
    "wireless_nodes": 1,
    "wired_nodes": 0
  },
  "nodes": [
    {
      "id": "ac",
      "role": "controller",
      "hostname": "X-WRT",
      "ip": "192.168.16.1",
      "mac": "B8:60:61:7D:E9:B9",
      "model": "CMCC RAX3000M",
      "uptime": 65756,
      "online": true,
      "hop_count": 0,
      "parent_name": "100.73.112.26",
      "parent_ip": "100.73.112.26",
      "upstream": {
        "type": "root",
        "wan_ip": "100.73.112.26"
      },
      "downstream": {
        "total_count": 7,
        "wireless_count": 6,
        "wired_count": 0,
        "vpn_count": 1
      }
    },
    {
      "id": "node_50DA9E569A10",
      "role": "agent",
      "hostname": "MESH-AGENT_50DA9E569A10",
      "ip": "192.168.16.188",
      "mac": "50:DA:9E:56:9A:10",
      "model": "Tenda BE6L Pro",
      "online": true,
      "hop_count": 1,
      "parent_id": "ac",
      "parent_name": "X-WRT (192.168.16.1)",
      "parent_ip": "192.168.16.1",
      "upstream": {
        "type": "wireless",
        "band": "5G",
        "signal": -46,
        "rx_bitrate": 2401.9,
        "tx_bitrate": 1921.5,
        "parent_bssid": "B8:60:61:7D:E9:BB"
      },
      "downstream": {
        "total_count": 4,
        "wireless_count": 2,
        "wired_count": 2,
        "vpn_count": 0
      }
    }
  ],
  "clients": [
    {
      "mac": "70:1A:B8:C5:9D:D8",
      "hostname": "Cecilia-Laptop",
      "node_id": "ac",
      "ip": "192.168.16.197",
      "ips": [
        "192.168.16.197",
        "169.254.58.167"
      ],
      "ip6": [
        "fe80::e2ac:2f0b:1f7a:fcd8"
      ],
      "access_type": "wireless",
      "band": "5G",
      "ssid": "NATCAP_9D91",
      "signal": -62,
      "rx_speed": 196,
      "tx_speed": 519,
      "icon": "laptop"
    }
  ]
}
```

### (2) `luci.fakemesh get_node_info`

Esta interfaz es llamada por el controlador AC para consultar cada nodo descendiente. Devuelve:

- Especificaciones de hardware del nodo local.
- Estado de la conexión de retorno.
- Puertos Ethernet.
- Clientes conectados.

**Comando de llamada:**

```sh
ubus call luci.fakemesh get_node_info
```

**Permisos:**

- Está permitido en `/usr/share/rpcd/acl.d/luci-app-fakemesh.json`.
- Permite solicitudes RPC desde el AC hacia los demás nodos dentro de la red LAN.
