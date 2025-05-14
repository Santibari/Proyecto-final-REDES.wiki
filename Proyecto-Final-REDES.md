# Proyecto Finaal Redes Lab3

## Grupo 3: Santiago Bazzani Roncón, Gabriela Bejarano, Cristian Castañeda

## 1. Introducción de Objetivos:

Este proyecto final de la asignatura Redes y Comunicación de Datos tiene como objetivo el diseño, configuración y simulación de una red empresarial utilizando Cisco Packet Tracer. La topología planteada integra tecnologías LAN y WAN, e involucra el direccionamiento dual IPv4 e IPv6, el uso de switches multicapa, la implementación de VLANs, enlaces troncales y protocolos de enrutamiento como OSPFv2 y EIGRPv6. Además, se incorporan servicios esenciales como DHCP, DNS, HTTPs, VPN IPsec y SNMP, con un enfoque en la segmentación, seguridad y administración eficiente del tráfico.

El proyecto también incluye la creación de una solución de rastreo de empleados basada en comunicaciones TCP y tecnologías Bluetooth simuladas, donde los datos generados por sensores se transmiten en tiempo real a través de diferentes segmentos de red. La red debe asegurar conectividad, interoperabilidad, filtrado por ACLs y control de acceso a servicios web según el tipo de usuario. Todo el proceso debe ser documentado técnica y estructuralmente, validando cada parte mediante pruebas funcionales dentro del simulador.

Objetivos:

1. Diseñar e implementar una topología de red empresarial que integre tecnologías LAN y WAN con direccionamiento dual IPv4/IPv6.

2. Configurar y validar servicios de red fundamentales como DHCP, DNS, HTTPs, VPN IPsec y mecanismos de migración a IPv6, garantizando la conectividad y seguridad entre las distintas intranets.

3. Aplicar filtros ACL que controlen el acceso a servicios web según el perfil de usuario y la ubicación dentro de la red.

4. Implementar y evaluar protocolos de enrutamiento dinámico (OSPF, EIGRP) y comunicación intra e inter VLAN mediante enlaces troncales IEEE 802.1q.

5. Desarrollar una solución de seguimiento remoto ("Employee Tracker") que permita visualizar en tiempo real la ubicación y nivel de actividad de los empleados, integrando comunicación de datos por sockets TCP.

6. Gestionar la red mediante SNMP, restringiendo el acceso a las VLAN autorizadas y validando la funcionalidad mediante simulaciones.

## 2. Topología De La RED:

### 1. Cableado estructurado y consideraciones físicas

Para garantizar una red organizada, segura y eficiente, se adoptó un esquema de cableado estructurado siguiendo las mejores prácticas de diseño físico. Este enfoque facilita el mantenimiento, escalabilidad y localización rápida de fallas.

Se utilizó un Gabinete Wall Mount de 8 unidades (U) como punto central de interconexión en cada zona local. Este tipo de gabinete es adecuado para entornos pequeños o medianos, como laboratorios o salas de telecomunicaciones de nivel intermedio, ya que permite:

- Acomodar Switches de acceso.

- Montar Patch Panels de 24 o más puertos.

- Gestionar el ordenado ingreso de cables provenientes de las salidas de usuario (Faceplates o cajas de red).

La elección del **Wall Mount 8** se basó en su diseño compacto y su capacidad para centralizar múltiples enlaces horizontales, manteniendo la ventilación y accesibilidad adecuadas.

### Conexión con Patch Panels

Desde los puntos de red en la pared (salidas **RJ-45** instaladas en puestos de trabajo, laboratorios o zonas de impresión), se tienden **cables horizontales UTP categoría 6** hasta el **Patch Panel** dentro del Wall Mount.

- Estos cables se conectan en el Patch Panel siguiendo el estándar de colores **TIA/EIA-568B**.
- A partir del Patch Panel, se utilizan **patch cords cortos** para interconectar con los puertos del switch correspondiente.

### Reglas del Cableado Estructurado Aplicadas

Distancia máxima del canal (100 metros)

El estándar **TIA/EIA** establece una longitud máxima de **100 metros por canal de red estructurado**:
- **90 metros** de cable horizontal (desde el patch panel al conector de usuario).
- **2 patch cords** de hasta **5 metros** cada uno (uno en el gabinete y otro en el puesto de trabajo).

En esta topología se garantiza que ningún dispositivo de acceso (PCs, impresoras, servidores locales) supere esta distancia desde el switch correspondiente dando una excepción a la intranet mad porque se encuentra en otro país y los planos no nos permitieron cumplir con las reglas del cableado en esta intranet.

![Captura de pantalla 2025-05-13 214157](https://github.com/user-attachments/assets/f69c7c66-c339-4b6e-8733-5a7afc0bf397)
![Captura de pantalla 2025-05-13 214211](https://github.com/user-attachments/assets/1889b9d9-a463-484f-816e-c7acab228b95)

## 2. División funcional de la topología por zonas 

A continuación se detalla la topología lógica y funcional de la red, dividida por zonas mostrada en la imagen:

![image](https://github.com/user-attachments/assets/5d7508c4-22c1-4ecf-b911-33d9dba41225)

### 🔵 Zona Azul – Intranet Bogotá (IPv6)
Esta zona representa la red interna local de la sede Bogotá. Está completamente direccionada bajo IPv6 (2001:1200:FA13::/48) y segmentada mediante VLANs para separar roles de usuario y servicios:

#### Segmentación por VLAN:
- VLAN 10 (Guest): PCs PC0 y PC2. Son dispositivos de visitantes o invitados. Solo tienen acceso limitado a servicios básicos, como navegación HTTP hacia el servidor Web (bloqueados para HTTPS).

- VLAN 30 (Internal): PCs PC1, PC3 y PC4. Están asociados a usuarios internos con acceso autorizado a servicios internos, servidores, y tráfico seguro (HTTPS).

- VLAN 50 (Servidor e impresoras): Contiene el servidor DHCPv6 y las impresoras Printer0 y Printer1.

- VLAN 90: VLAN nativa utilizada en enlaces troncales para el transporte de múltiples VLANs entre switches.

#### Servicios y componentes:
- Servidor DHCPv6 (Server-PT):

   - Asigna direcciones IPv6 a los equipos conectados de forma automática.

   - Configurado para dar soporte a las VLANs 10, 30 y 50 mediante pools segmentados.

   - Permite una administración centralizada y eficiente del direccionamiento.

- Aplicación Tracker App (PC4):

   - Detecta la señal simulada de un Beacon IoT a través de Bluetooth.

   - El beacon transmite cada segundo un paquete con el ID del dispositivo, posición (X, Y) simulada dentro del rango de 0 a 100 metros y un estado de actividad (reposo, movimiento o alta actividad).

   - Estos datos son enviados mediante un socket TCP al Tracker Server en la DMZ para su procesamiento y redirección.

- Beacon IoT0:

   - Dispositivo simulado que representa un beacon BLE (Bluetooth Low Energy).

   - Emite datos de identificación y localización que la Tracker App recoge constantemente.

   - Representa un sistema de monitoreo en tiempo real para ubicación de personas dentro del edificio.

### 🔷 Zona Azul Claro – DMZ (IPv6)
La DMZ es una zona perimetral que aloja servicios compartidos, accesibles desde múltiples segmentos de red. Utiliza el prefijo 2001:1200:FC13::/48.

#### Componentes y flujo:
- Web Server: Alojado con dirección IPv6 y dominio gestionado por el DNS interno. Los usuarios internos (VLAN 30 y 40) acceden vía HTTPS (puerto 443). Los invitados (VLAN 10 y 20) solo pueden acceder por HTTP (puerto 80). Los filtros se controlan mediante ACLs en los routers de borde.

- DNS Server: Resuelve los nombres de dominio locales (formato iniciales_nombres.net) para los clientes en ambas intranets. Facilita el acceso transparente a los servicios del Web Server.

- Tracker Server: Es el nodo central del sistema de rastreo. Recibe los datos emitidos por la Tracker App desde PC4 vía socket TCP y los reenvía al Tracker Dashboard (PC7) en la Intranet Madrid. Esto se hace mediante la aplicación Tracker Relay, implementada en el mismo servidor.

- SW_DMZ: Switch de acceso que conecta todos los servidores entre sí y con el router R1_BOG.

#### 🟡 Zona Amarilla – Backbone de Internet (IPv4)
Esta zona representa la red troncal (intermedia) que conecta las sedes Bogotá y Madrid. Está completamente direccionada en IPv4 (98.108.80.0/24) y simula el entorno de Internet.

Componentes y funciones:
- Routers ISP_NET, ISP_BOG, ISP_FL, ISP_ESP:

  - Enrutamiento dinámico con OSPFv2 y EIGRP según el segmento.

  - Establecen la conectividad física entre los routers R1_BOG y R2_ESP.

  - Transportan el tráfico IPv6 encapsulado en túneles IPsec sobre IPv4 para asegurar confidencialidad.

#### 🟣 Zona Morada – Intranet Madrid (IPv6)
Esta zona representa la red interna de la sede Madrid. Usa IPv6 (2001:1200:FB23::/48) y está segmentada por VLANs que se gestionan mediante un Multilayer Switch, que permite el enrutamiento local entre ellas.

- VLANs:
   - VLAN 20 (Guest): PCs PC5 y PC8 (acceso limitado solo HTTP).

   - VLAN 40 (Internal): PC6 y PC7.

   - VLAN 60 (Printer): Printer2 y Printer3.

   - VLAN 100: VLAN nativa para troncales.

- Componentes y flujo:
   - PC7 – Tracker Dashboard: Recibe y visualiza en tiempo real los datos enviados por la Tracker App y reenviados por el Tracker Server. Muestra ubicación, estado de actividad, y genera alertas si hay anomalías, como presencia prolongada en zonas restringidas.

   - Multilayer Switch: Permite comunicación entre VLANs sin necesidad de un router externo. Asegura la segmentación y tránsito de paquetes entre usuarios y servicios.

   - Switches SW4 y SW5: Proveen acceso a usuarios y dispositivos. SW5_Intranet está configurado como el switch prioritario en STP.

#### 🔁 Routers fuera de las zonas
Estos routers se ubican fuera de las zonas locales y gestionan la conexión entre ellas. También aplican políticas de seguridad y encapsulamiento de tráfico.

- R1_BOG:
Actúa como punto de enlace entre la Intranet Bogotá, la DMZ y la red troncal implementada sobre IPv4. Una de sus funciones más importantes es la configuración de un túnel IPsec que encapsula tráfico IPv6 en IPv4, garantizando la seguridad de los datos transmitidos entre sedes. Este router también se encarga de aplicar listas de control de acceso (ACLs), que permiten o restringen el acceso a servicios como HTTP y HTTPS de acuerdo con el tipo de usuario (invitado o interno) y la VLAN de origen. Adicionalmente, R1_BOG realiza redistribución de rutas entre los protocolos IPv6 utilizados en las zonas internas y el protocolo IPv4 utilizado en la red intermedia, asegurando que el tráfico pueda ser encaminado correctamente en ambos dominios.

- R2_ESP:
Conecta la Intranet Madrid con la red troncal IPv4 y actúa como nodo terminal del túnel IPsec iniciado en R1_BOG. Este router también se encarga de aplicar ACLs similares para restringir o permitir el tráfico hacia los servicios de la DMZ, especialmente el acceso al servidor web por parte de usuarios internos y externos. Además, R2_ESP funciona como servidor DHCPv6 para los dispositivos de la Intranet Madrid, facilitando la asignación automática de direcciones IPv6 conforme a las VLANs configuradas. Su papel es clave para mantener la segmentación de red, garantizar la seguridad de la comunicación intercedes y facilitar el enrutamiento entre las distintas zonas de la empresa.
 
## 3. Procedimiento y metodología: 

### 1. Diseño de red y topología

Se partió del análisis de requerimientos para una red empresarial distribuida entre dos sedes: Bogotá y Madrid. Se definieron zonas funcionales (Intranet, DMZ, Internet), segmentadas por VLANs y conectadas mediante una red troncal IPv4 con túneles GRE/IPsec para encapsular tráfico IPv6.

Se eligió una topología jerárquica en estrella, con switches de acceso, distribución y multilayer, así como routers de borde que realizan funciones de enrutamiento, ACL y encapsulamiento.

### 2. Plan de direccionamiento, Subneteo y asignación por VLAN

#### 2.1 Direccionamiento IPv6

#### Elección del prefijo /48 por zona

En IPv6, la asignación de direcciones sigue las recomendaciones del [RFC 4291](https://datatracker.ietf.org/doc/html/rfc4291) y el plan de direccionamiento jerárquico definido por IANA. Se eligió un prefijo /48 para cada zona principal de la topología (Bogotá, Madrid y la DMZ) por las siguientes razones:

- **Flexibilidad**: Un /48 ofrece 65,536 subredes /64 (2¹⁶), permitiendo crecimiento futuro sin necesidad de rediseñar la topología.
- **Compatibilidad con SLAAC**: El protocolo *Stateless Address Autoconfiguration (SLAAC)* y DHCPv6 requieren que las subredes tengan exactamente /64 para funcionar correctamente.
- **Separación lógica y administrativa**: Asignar un /48 por zona facilita la gestión, segmentación y seguridad del tráfico por sede.
- **Estándar en empresas**: En escenarios empresariales o ISP, se recomienda:
  - /48 por sitio
  - /56 para usuarios grandes
  - /64 para enlaces o dispositivos residenciales

---

#### Prefijos utilizados

| Zona     | Prefijo asignado          | Justificación técnica                                                                 |
|----------|---------------------------|----------------------------------------------------------------------------------------|
| Bogotá   | `2001:1200:FA13::/48`     | Asignado a todas las VLANs de la sede Bogotá                                          |
| DMZ      | `2001:1200:FC13::/48`     | Espacio reservado exclusivamente para los servidores públicos (Web, DNS, Tracker)     |
| Madrid   | `2001:1200:FB23::/48`     | Direccionamiento completo de VLANs internas en la sede Madrid                         |
| Trunk Madrid | `2001:1200:FD23::/64` | Subred específica para los enlaces de trunking entre el router R2_ESP y el MLS        |

---

#### Subneteo dentro del /48 → Asignación de /64 por VLAN

Una vez reservado un /48 por zona, cada VLAN se asigna a una subred única de /64, cumpliendo con:

- **[RFC 7421](https://datatracker.ietf.org/doc/html/rfc7421)**: Justifica el uso obligatorio de /64 en enlaces con SLAAC, ND, y otras funciones automáticas.
- **Simplicidad operativa**: Cada VLAN tiene espacio para `2⁶⁴` direcciones, más que suficiente, eliminando la necesidad de cálculos complejos como en IPv4.

#### Bogotá: `2001:1200:FA13::/48`

| VLAN     | Subred /64                    | Uso                                      |
|----------|-------------------------------|------------------------------------------|
| VLAN 10  | `2001:1200:FA13:10::/64`      | Invitados – PC0 y PC2                    |
| VLAN 30  | `2001:1200:FA13:30::/64`      | Usuarios internos – PC1, PC3, PC4        |
| VLAN 50  | `2001:1200:FA13:50::/64`      | Servidores internos – DHCP, impresoras   |
| VLAN 90  | `2001:1200:FA13:90::/64`      | VLAN nativa / Trunk y gestión            |

### 2.2 Direccionamiento IPv4

#### ¿Por qué se utiliza una subred /30?

En redes IPv4, las subredes `/30` son comúnmente utilizadas para **enlaces punto a punto entre routers**, debido a que:

- Solo se requieren **2 direcciones IP utilizables** (una por cada extremo del enlace).
- Una subred /30 proporciona 4 direcciones:
  - 1 para la red (ID de subred)
  - 2 hosts utilizables
  - 1 para broadcast
- Reduce el **desperdicio de direcciones** en comparación con subredes más grandes.

#### Cálculo:

- 2 bits para hosts → 2² = **4 direcciones**
- 4 - 2 (una para red, una para broadcast) = **2 hosts útiles**

---

#### Red base y diseño

Se parte de la red `86.106.80.0/24` para todo el **backbone (Internet)** y se divide en subredes /30 para cada enlace entre routers.

#### ¿Cuántas subredes caben en /24 usando /30?

- `/24` → 256 direcciones posibles  
- `/30` → 4 direcciones por subred  
- **256 / 4 = 64 subredes posibles**

---

#### Subneteo manual 

Cada subred /30 incrementa de 4 en 4:

| Subred # | Subred ID        | Rango de hosts                | Broadcast         | Uso previsto              |
|----------|------------------|-------------------------------|-------------------|---------------------------|
| 1        | 86.106.80.0/30   | 86.106.80.1 – 86.106.80.2     | 86.106.80.3       | Reservada                 |
| 2        | 86.106.80.4/30   | 86.106.80.5 – 86.106.80.6     | 86.106.80.7       | R1_BOG ↔ ISP_BOG          |
| 3        | 86.106.80.8/30   | 86.106.80.9 – 86.106.80.10    | 86.106.80.11      | ISP_BOG ↔ ISP_FL          |
| 4        | 86.106.80.12/30  | 86.106.80.13 – 86.106.80.14   | 86.106.80.15      | ISP_BOG ↔ ISP_NET         |
| 5        | 86.106.80.16/30  | 86.106.80.17 – 86.106.80.18   | 86.106.80.19      | ISP_NET ↔ ISP_ESP         |
| 6        | 86.106.80.20/30  | 86.106.80.21 – 86.106.80.22   | 86.106.80.23      | ISP_FL ↔ ISP_ESP          |
| 7        | 86.106.80.24/30  | 86.106.80.25 – 86.106.80.26   | 86.106.80.27      | ISP_ESP ↔ R2_ESP          |

#### 3. Configuración Intranet BOG

- **Router0 (`Fa0/1`)** conecta a `SW1_Intranet` (switch central de distribución)

`SW1_Intranet` interconecta con:

- **SW2_Intranet** (izquierda)
  - `PC0` (VLAN 10)
  - `PC1` (VLAN 30)
  - `DHCP Server` (VLAN 50)

- **SW3_Intranet** (derecha)
  - `PC2` (VLAN 10)
  - `PC3` (VLAN 30)
  - `Printer0` y `Printer1` (VLAN 50)
  - `Beacon IoT`

---

#####  Tabla de Subneteo IPv6 

| Zona / VLAN | Descripción | Prefijo Base IPv6 | Subred /64 sugerida | Dispositivos / Interfaces involucrados |
|-------------|-------------|-------------------|----------------------|----------------------------------------|
| **DMZ**     | Servidores públicos (Web, DNS, Tracker) | `2001:1200:FC13::/48` | `2001:1200:FC13:1::/64` | Web, DNS, Tracker Servers |
| **VLAN 10** | Invitados | `2001:1200:FA13::/48` | `2001:1200:FA13:10::/64` | PC0, PC2 |
| **VLAN 30** | Usuarios internos | `2001:1200:FA13::/48` | `2001:1200:FA13:30::/64` | PC1, PC3 |
| **VLAN 50** | Servidores internos e impresoras | `2001:1200:FA13::/48` | `2001:1200:FA13:50::/64` | DHCP Server, Printer0, Printer1 |
| **VLAN 90** | Nativa / administración | `2001:1200:FA13::/48` | `2001:1200:FA13:90::/64` | Trunks SW ↔ Router y entre switches |

---

#### Prefijos principales

- Intranet Bogotá: `2001:1200:FA13::/48`
- DMZ (Servidores): `2001:1200:FC13:1::/64`

---

#### Direccionamiento del Router (Router0)

| Interfaz         | VLAN / Zona        | Dirección IPv6                  | Descripción                    |
|------------------|--------------------|----------------------------------|--------------------------------|
| `fa0/1.10`       | VLAN 10 (Guest)    | `2001:1200:FA13:10::1/64`        | Gateway para invitados         |
| `fa0/1.30`       | VLAN 30 (Internos) | `2001:1200:FA13:30::1/64`        | Gateway para usuarios internos |
| `fa0/1.50`       | VLAN 50 (Servers)  | `2001:1200:FA13:50::1/64`        | Gateway para impresoras        |
| `fa0/1.90`       | VLAN 90 (Trunk)    | `2001:1200:FA13:90::1/64`        | Nativa / administración        |
| `fa0/0`          | DMZ                | `2001:1200:FC13:1::1/64`         | Gateway para servidores        |

---

#### Direccionamiento de Dispositivos Finales

| Dispositivo       | VLAN / Zona        | IPv6 esperado (`/64`)            | Método    | Observación                    |
|-------------------|--------------------|----------------------------------|-----------|-------------------------------|
| PC0               | VLAN 10 (Guest)    | `2001:1200:FA13:10::/64`         | DHCPv6    | Solo acceso HTTP              |
| PC2               | VLAN 10 (Guest)    | `2001:1200:FA13:10::/64`         | DHCPv6    | Solo acceso HTTP              |
| PC1               | VLAN 30 (Internos) | `2001:1200:FA13:30::/64`         | DHCPv6    | Solo acceso HTTPS             |
| PC3               | VLAN 30 (Internos) | `2001:1200:FA13:30::/64`         | DHCPv6    | Solo acceso HTTPS             |
| Printer0          | VLAN 50 (Servers)  | `2001:1200:FA13:50::/64`         | DHCPv6    | Solo acceso HTTPS             |
| Printer1          | VLAN 50 (Servers)  | `2001:1200:FA13:50::/64`         | DHCPv6    | Solo acceso HTTPS             |

---

#### Pools DHCPv6

| Pool              | Prefijo IPv6                | Asociado a        |
|------------------|-----------------------------|-------------------|
| `DHCPV6-POOL-10` | `2001:1200:FA13:10::/64`     | VLAN 10 (Guest)   |
| `DHCPV6-POOL-30` | `2001:1200:FA13:30::/64`     | VLAN 30 (Internos)|
| `DHCPV6-POOL`    | `2001:1200:FA13:50::/64`     | VLAN 50 (Printers)|

---

#### Notas

- Todas las interfaces del router tienen `ipv6 nd managed-config-flag` para activar DHCPv6 stateful.
- DNS Server responde a `www.sagacrestudiantes.net` desde la DMZ.
- Web Server es accesible por HTTPS (443) o HTTP (80) según control por ACLs.
- ACLs se aplican en subinterfaces de Router0 para filtrar acceso por VLAN y protocolo.


#### Protocolos y Servicios Usados

| Categoría          | Protocolo / Servicio         | Uso específico |
|--------------------|------------------------------|----------------|
| **VLAN / Capa 2**  | IEEE 802.1Q (Trunking)       | `SW1` como punto central, trunk con Router y otros SW |
| **Enrutamiento**   | Router-on-a-Stick (`Fa0/1.X`) | Subinterfaces para cada VLAN en Router0 |
| **DHCPv6**         | Stateful                     | Servidor DHCP en VLAN 50 asigna IPv6 |
| **DNS**            | Servidor en DMZ              | Resuelve nombre del Web Server |
| **Web**            | HTTP/HTTPS controlado por ACL| HTTP para VLAN 10, HTTPS para VLAN 30 y 50 |
| **SNMPv3**         | Seguridad de gestión         | VLAN 30 puede hacer SNMP |
| **ACLs IPv6**      | Control de tráfico por VLAN  | Configuradas en subinterfaces del router |
| **TCP Bluetooth Tracker** | Comunicación IoT     | `PC4` detecta y transmite datos a `Tracker Server` |

---

####  Pruebas de Funcionamiento
#### 1. Asignación por DHCPv6

A continuación se visualizan las direcciones asignadas a todos los dispositivos:

![image](https://github.com/user-attachments/assets/c6698200-a7d5-489f-aa45-306e35327739)

#### 2. Ping por VLAN

Desde el PC1:

![image](https://github.com/user-attachments/assets/818351b5-bf87-4e9d-957c-d8626f5ab100)

Desde el PC2: 

![image](https://github.com/user-attachments/assets/ff856b14-419b-4463-94e7-20ee48725643)

#### 3. Resolución DNS

![image](https://github.com/user-attachments/assets/e09cc840-edf6-46b9-a6c7-60893092342c)

#### 4. Pruebas HTTP y HTTPS por ACLs

Desde el PC1: 

![image](https://github.com/user-attachments/assets/04f8c141-fc41-4841-bf41-dc9f43fd7b66)


Desde el PC2:

![image](https://github.com/user-attachments/assets/f89f7431-eb4c-400a-808b-6636b0a2f946)

#### 5. Pruebas Vlans configuradas

SW1_Intranet

![image](https://github.com/user-attachments/assets/fd3af5d5-2921-41dc-aa5d-7d14d3e52ba6)

SW2_Intranet

![image](https://github.com/user-attachments/assets/05cb1d66-635e-459f-8bb6-fd178506f550)


SW3_Intranet

![image](https://github.com/user-attachments/assets/fbb779bc-22f5-4b7b-8ce8-6166555956e8)

#### 6. Prueba Trunk

Sw1_Intranet

![image](https://github.com/user-attachments/assets/b2c6b2ac-84cb-4375-b4c3-eff729e89d4d)


### 4. Configuración Intranet MAD
### Dirección y Segmentación de Red

Para cumplir con los requerimientos del proyecto, se utilizó direccionamiento **IPv6** bajo el prefijo `2001:1200:FB23::/48`, el cual fue segmentado en subredes `/64`, una por cada **VLAN** de la Intranet Madrid (MAD). Esta segmentación permite separar el tráfico de cada grupo de usuarios, mejorar la organización y facilitar la aplicación de políticas de red como las **ACL**. Cada VLAN cuenta con una **puerta de enlace** definida, que corresponde a la IP configurada en el router en cada subinterfaz.

### Tabla de VLANs, Subredes y Gateways

| VLAN | Subred                          | Gateway                           |
|------|----------------------------------|------------------------------------|
| 20   | 2001:1200:FB23:20::/64          | 2001:1200:FB23:20::1               |
| 40   | 2001:1200:FB23:40::/64          | 2001:1200:FB23:40::1               |
| 60   | 2001:1200:FB23:60::/64          | 2001:1200:FB23:60::1               |
| Trunk| 2001:1200:FD23::/64             | 2001:1200:FD23::1 (MLS) / ::2 (R2_ESP) |

Se asignaron direcciones adicionales para servicios:

- **DNS Server**: `2001:1200:FC13:1::2`
- **Web Server**: `2001:1200:FC13:1::3`

### Servicios y Protocolos Configurados

- **DHCPv6**: Configurado en el router con pools separados por VLAN. Se utilizó el flag `other-config-flag` para activar configuración mediante **DHCPv6 stateful** sin requerir SLAAC.
- **Enrutamiento inter-VLAN**: Implementado en el router `R2_ESP` mediante subinterfaces con encapsulación dot1Q. Cada subinterfaz posee una dirección IPv6 de su VLAN correspondiente.
- **STP (Spanning Tree Protocol)**: Activado para prevenir bucles. `SW5_Intranet` configurado con prioridad `4096` como **bridge raíz**. No se detectaron puertos bloqueados.
- **ACL IPv6**: Definida en el router para controlar acceso al servidor web:
  - VLAN 20 (Guest): acceso solo por **HTTP (puerto 80)**.
  - VLAN 40 y 60: acceso permitido por **HTTPS (puerto 443)**.

### Verificación de Configuraciones

#### Router R2_ESP
- `show ipv6 interface brief`

![image](https://github.com/user-attachments/assets/22a45516-f25d-4034-af9d-6eeb3ac225ce)


- `show running-config`

![image](https://github.com/user-attachments/assets/044f0376-d087-433b-a8a6-1d41153344fd)
![image](https://github.com/user-attachments/assets/3bf7b2fa-e508-43a3-9bc3-dfac04de7ccd)
![image](https://github.com/user-attachments/assets/1d286868-ef06-4ee0-8890-c0ee3d3803fd)
![image](https://github.com/user-attachments/assets/c47bb06e-1774-402e-a131-f8986e2f75dc)

- `show ipv6 dhcp pool`

![image](https://github.com/user-attachments/assets/48e7e249-abe3-4136-9d8f-8ab5d05f382b)

- `show access-lists`

![image](https://github.com/user-attachments/assets/2c233f81-c50e-4cc4-a282-4483dcbab7b5)

#### Multilayer Switch (MLS)
- `show interfaces trunk`
![image](https://github.com/user-attachments/assets/534e2944-b76d-4d43-bd4a-b1c9eab6d8a5)
- `show vlan brief`
![image](https://github.com/user-attachments/assets/99516600-db63-4e0c-872e-523c06e93f30)
- `show running-config`
![image](https://github.com/user-attachments/assets/1d326d5a-cdd3-4b3b-90ed-0eac7fa48352)

#### SW4_Intranet / SW5_Intranet
- `show vlan brief`
![image](https://github.com/user-attachments/assets/b273e68e-ce9b-4acd-8193-3656f40a5125)
![image](https://github.com/user-attachments/assets/65b23bc7-ba82-468f-8a24-49a9614d9a11)
- `show spanning-tree`
![image](https://github.com/user-attachments/assets/b7aee4e0-4237-4847-8e98-12188f0f60f7)
![image](https://github.com/user-attachments/assets/84d32f34-d4f4-4aff-85a5-932f3f1fe0da)
- `show interfaces trunk`
![image](https://github.com/user-attachments/assets/87a1c46f-d9ff-482d-bff2-26755c16a575)
![image](https://github.com/user-attachments/assets/9d81d60b-28bf-48d0-9b70-7a3c85397595)
- `show running-config`
![image](https://github.com/user-attachments/assets/dc82b2f9-c9fd-4b33-8f28-d5b56916c1f4)
![image](https://github.com/user-attachments/assets/3375940e-738a-423a-b857-c60962d772cc)

### Comprobaciones y Pruebas Realizadas

- **Asignación automática**: Hosts en VLANs 20, 40 y 60 obtuvieron correctamente direcciones IPv6 desde los pools DHCPv6. DNS y nombre de dominio verificados.

![image](https://github.com/user-attachments/assets/c12ace44-a7ff-4e90-8fbd-96839226bdc1)

- **Enrutamiento inter-VLAN**: Comunicación entre dispositivos de distintas VLANs (PC5 a Printer3) fue exitosa.

![image](https://github.com/user-attachments/assets/ab2e20c9-1297-4eea-b21a-a5371d98323e)

- **Prueba de ACL**:
  - Desde VLAN 20: acceso permitido por HTTP, bloqueado por HTTPS.
  - Desde VLAN 40 y 60: acceso por HTTPS permitido.



- **Estabilidad STP**: `SW5` fue correctamente establecido como bridge raíz. Todos los puertos en estado **forwarding**, En este caso no actua devido a que no hay un bluque que ocurra en este.

![image](https://github.com/user-attachments/assets/3a181da6-dcc8-4d29-b1b1-c6f91af22c43)

- **Verificación de trunking**: Confirmado que los enlaces entre switches y hacia el router operan como **trunk**, con VLAN nativa 100 y todas las VLANs permitidas.

---

Este diseño garantiza la escalabilidad, seguridad y segmentación lógica de la Intranet Madrid.


#### 5. Configuración DMZ

## Zona Desmilitarizada (DMZ) – Verificación y Funcionamiento

### Descripción general
En este proyecto, la DMZ aloja tres servidores clave:

- **DNS Server** (`2001:1200:FC13:1::2`) – Resuelve nombres de dominio para los clientes internos.
- **Web Server** (`2001:1200:FC13:1::3`) – Hospeda la página `sagacrestudiantes.net`.
- **Tracker Server** (`2001:1200:FC13:1::5`) – Recibe información desde la aplicación IoT de localización.

La DMZ está conectada al router principal mediante la interfaz `Fa0/0` y conmutada por el switch `SW_DMZ`.

![image](https://github.com/user-attachments/assets/e968116f-a4d3-4be3-9e05-19869c1bc4d2)


---

###  Comprobaciones funcionales de la DMZ

####  1. Conectividad IPv6 entre zonas
Ejecutar desde PCs internos: 

ping 2001:1200:FC13:1::2  #DNS

![image](https://github.com/user-attachments/assets/1a306faa-d687-4f97-a7e4-076f4bbe1cc9)

ping 2001:1200:FC13:1::3  # Web

![image](https://github.com/user-attachments/assets/ecbb554e-75db-43e8-856b-098079965049)

#### 2.Prueba Servicio DNS

![image](https://github.com/user-attachments/assets/1c9da3be-cd2a-4417-a191-5dcd6c4ccbc9)

![image](https://github.com/user-attachments/assets/4a73cda4-c3c3-4fff-b69d-a1d50aac1fda)

#### 3. Prueba WebService http y https 
![image](https://github.com/user-attachments/assets/fe8f9e58-59d9-4a9e-aa38-2058306ca920)

### 6. Configuración Internet

### Configuración de Enlaces IPv4 y Túnel GRE sobre IPv6

### Fundamento Teórico General

En entornos corporativos distribuidos, como el simulado en este proyecto, es indispensable diseñar una red robusta que garantice:

- Conectividad eficiente entre múltiples sedes (Intranet BOG y Intranet MAD).
- Seguridad en la transmisión de datos sensibles.
- Escalabilidad ante futuros crecimientos de infraestructura.
- Compatibilidad entre versiones de protocolos (IPv4 e IPv6).

Para lograr lo anterior, se emplean múltiples tecnologías y protocolos de enrutamiento que permiten tanto el transporte de datos a través de distintos dominios de red como la protección y administración del tráfico.

### Protocolos Utilizados y Justificación

### EIGRP (ASN 80)

- Tipo: Protocolo de enrutamiento vector-distancia mejorado (IGP).
- Uso: Se aplicó en los routers fronterizos (R1_BOG, R2_ESP) y en los ISPs intermedios (ISP_BOG, ISP_FL).
- Justificación: Permite un rápido cálculo de rutas y convergencia eficiente dentro de las redes locales IPv4. Además, facilita la redistribución con otros protocolos como OSPFv2.

### OSPFv2 (Área 0)

- Tipo: Protocolo de enrutamiento de estado de enlace.
- Uso: En los routers ISP (ISP_BOG, ISP_FL, ISP_NET, ISP_ESP) para gestionar la malla de interconexión.
- Justificación: OSPFv2 se adapta mejor a topologías jerárquicas, y su diseño basado en áreas mejora la estabilidad y escalabilidad de redes grandes.

### GRE (Túnel sobre IPv6 encapsulado en IPv4)

![image](https://github.com/user-attachments/assets/8c2dc8ca-b278-42df-a0b7-d5f9514ba6ad)

- Tipo: Protocolo de encapsulamiento.
- Uso: Entre ISP_BOG e ISP_ESP.
- Justificación: GRE permite encapsular tráfico IPv6 dentro de paquetes IPv4, facilitando el transporte de IPv6 a través de una infraestructura IPv4. Es ideal cuando el backbone (como Internet) aún no soporta IPv6 de forma nativa.

### IPsec (VPN)

- Tipo: Protocolo de seguridad para túneles.
- Uso: Entre R1_BOG y R2_ESP.
- Justificación: Asegura confidencialidad, integridad y autenticación del tráfico encapsulado en el túnel GRE.

### RIPng o OSPFv3 sobre el túnel

- Tipo: Protocolos de enrutamiento IPv6.
- Uso: Para enrutar redes IPv6 a través del túnel GRE.
- Justificación: Permiten la convergencia automática de rutas IPv6 a través del túnel.

### Diseño y Justificación del Túnel GRE

### ¿Por qué ISP_BOG ↔ ISP_ESP?

- Separación de responsabilidades: Los routers ISP se encargan de transportar el tráfico intersede, liberando a los routers fronterizos (R1_BOG, R2_ESP) para gestionar solo el acceso local.
- Topología centralizada: Esta ubicación aprovecha la arquitectura jerárquica del backbone ISP.
- Escalabilidad: Es más fácil añadir nuevas sedes sin tener que modificar los túneles en los bordes.

### ¿Por qué usar GRE?

- GRE permite encapsular tráfico IPv6 en una red IPv4.
- Soporta múltiples tipos de tráfico, incluso multicast, lo cual no es posible con túneles IPIP simples.
- Junto con IPsec, ofrece una solución segura y versátil.

### Configuración del Túnel GRE

### En ISP_BOG:

interface Tunnel0
 description TUNEL_IPv6_ISP_BOG_TO_ISP_ESP
 ipv6 address 3000::1/112
 tunnel source 86.106.80.5
 tunnel destination 86.106.80.18
 tunnel mode ipv6ip

### En ISP_ESP:
interface Tunnel0
 description TUNEL_IPv6_ISP_ESP_TO_ISP_BOG
 ipv6 address 3000::2/112
 tunnel source 86.106.80.18
 tunnel destination 86.106.80.5
 tunnel mode ipv6ip

### Verificación del Túnel

show ipv6 interface Tunnel30
show ipv6 route
show interface Tunnel30
ping ipv6 3000::2     # desde ISP_BOG
ping ipv6 3000::1     # desde ISP_ESP

### Enrutamiento sobre el túnel (RIPng)
ipv6 router rip RED_IPV6
 redistribute connected
!
interface Tunnel30
 ipv6 rip RED_IPV6 enable

## Evidencias y Verificacion de funcionamiento

### R1_BOG (IPv4, IPv6, GRE, IPsec, EIGRP, OSPFv3)

Interfaces:
![image](https://github.com/user-attachments/assets/dccc188a-8532-46d5-b9f2-9ace57f05f3a)

Enrrutamiento IVP4 (EIGRP):
![image](https://github.com/user-attachments/assets/d6a3b806-e302-4d93-827c-90999e93444a)

Enrrutamiento IPv6 (OSPF por tuner)
![image](https://github.com/user-attachments/assets/7a1f4493-7033-4af6-8e52-14678fcc85d5)

Tunel GRE:
![image](https://github.com/user-attachments/assets/2eef9715-ce2a-4a72-a4aa-956ec6d50a1d)

Pings:

### ISP_BOG (IPv4, EIGRP, OSPFv2)

Interfces:
![image](https://github.com/user-attachments/assets/651ab6ec-ad84-4802-841e-2d7122ea992a)

Enrrutamiento 
![image](https://github.com/user-attachments/assets/0a0cc152-c1f6-41e4-91b4-638c84f8044e)
![image](https://github.com/user-attachments/assets/b1b6c6ee-a5cb-4b89-bbf7-56cc9645a6f7)

Pings:

![image](https://github.com/user-attachments/assets/c6490067-e673-4d15-96aa-05991d6bac8d)

###  ISP_NET (IPv4, OSPFv2)

Interfaces:
![image](https://github.com/user-attachments/assets/5b10a88f-a146-49d0-9029-a9add52b18a9)

Enrrutamiento:
![image](https://github.com/user-attachments/assets/398d0fe5-a4db-4e16-a57c-35752b3edc47)

Pings:

![image](https://github.com/user-attachments/assets/a7748529-346d-4073-911c-3ca63aafd13b)

### ISP_FL (IPv4, EIGRP, OSPFv2)

interfaces:
![image](https://github.com/user-attachments/assets/b6aa46cd-45bd-44b4-a3fa-869252588930)

Enrrutamiento:
![image](https://github.com/user-attachments/assets/1cda1c1f-fbe4-49fa-ac66-72a4bd79df38)

Pings:

![image](https://github.com/user-attachments/assets/c3f2b8ec-ecdd-409c-9c2d-9d1972df5f06)

### ISP_ESP (IPv4, OSPFv2)

Interfaces: 
![image](https://github.com/user-attachments/assets/b1538339-2ea8-49fe-8b06-b39c29e1c590)

Enrrutamiento:
![image](https://github.com/user-attachments/assets/cda8ab74-88e9-4b96-b6fa-fdcea904b61a)

Pings:
![image](https://github.com/user-attachments/assets/d119b0ef-0a1f-4ee1-bd48-d1207bacc391)

### 7. Tracker App

##### Solución "Tracker App" – Seguimiento Remoto de Empleados

##### Descripción General

La solución Tracker App forma parte del sistema de localización y monitoreo remoto de empleados dentro del edificio corporativo. Se basa en el uso de comunicaciones Bluetooth (BLE) y sockets TCP para transportar mensajes de ubicación y actividad entre dispositivos distribuidos en distintas zonas de la red.

Este sistema permite a personal de seguridad o recursos humanos observar en tiempo real la posición de los empleados, así como generar alertas en caso de actividad física anormal o presencia en zonas restringidas.

#### Componentes Involucrados

| Dispositivo | Rol | Descripción |
|-------------|-----|-------------|
| PC4 (Intranet BOG) | Tracker App | Captura datos vía Bluetooth del beacon simulado del empleado y los envía al servidor en la DMZ vía TCP. |
| Tracker Server (DMZ) | Relay | Recibe los datos de PC4, los almacena temporalmente y los reenvía a PC7 en Intranet MAD vía TCP. |
| PC7 (Intranet MAD) | Tracker Dashboard | Recibe los datos reenviados por el servidor, mostrando en tiempo real la información recibida. |

#### Flujo de Datos

1. PC4 escucha una señal BLE proveniente del beacon del empleado.
2. Cuando se detecta un mensaje, PC4 lo envía al Tracker Server usando TCP (puerto 1234).
3. El Tracker Server, actuando como intermediario, reenvía el mensaje a PC7 (puerto 1235), el cual actúa como el Dashboard.
4. PC7 recibe el mensaje, lo imprime y puede generar una alerta o realizar una acción adicional.

#### Funcionalidad por Componente

#### PC4 – Tracker App (Bluetooth + TCP Client)

- Escucha continuamente el beacon BLE del empleado.
- Formatea el mensaje con MAC de origen y servicio detectado.
- Si la conexión TCP con el servidor está activa, envía el mensaje.
- Si no hay conexión, lo guarda en un buffer temporal.

**Código fuente (PC4):**
```python
from bluetooth import *
from tcp import *
from time import *

serverIP = "2001:1200:FC13::2"   # IP del Tracker Server
serverPort = 1234
dstService = "{00000000-0000-0000-0000-000000000001}"

client = TCPClient()
buffer = []

def onBluetoothReceive(srcMac, srcService, dstMac, dstService, data):
	msg = "From " + srcMac + " @ " + srcService + ": " + data
	print(msg)
	if client.connected():
		client.send(msg)
	else:
		print("TCP no conectado, almacenando...")
		buffer.append(msg)

def onTCPConnectionChange(state):
	print("Conexion a " + client.remoteIP() + " estado: " + str(state))
	if state == 1:
		for msg in buffer:
			client.send(msg)
		buffer[:] = []

def onTCPReceive(data):
	print("Respuesta del servidor: " + data)

def main():
	service = BluetoothService()
	service.onReceive(onBluetoothReceive)
	service.start(dstService)

	client.onConnectionChange(onTCPConnectionChange)
	client.onReceive(onTCPReceive)
	print(client.connect(serverIP, serverPort))

	while True:
		sleep(1)

if __name__ == "__main__":
	main()

#### Tracker Server – Relay (TCP Server + TCP Client)
Escucha en el puerto 1234 para recibir conexiones de PC4.

- Intenta conectarse al Dashboard (PC7) en la IP y puerto definidos.

- Si PC7 está conectado, reenvía el mensaje inmediatamente.

- Si no, guarda el mensaje en un buffer hasta que PC7 se conecte.
```

#### Código fuente (Tracker Server):

```python
from tcp import *
from time import *

relay_port = 1234
destination_ip = "2001:1200:FB23::3"   # IP de PC7 (Dashboard)
destination_port = 1235

server = TCPServer()
client_to_dashboard = TCPClient()
buffer = []

def onConnectionToDashboard(state):
    print("Conexion a Dashboard:", state)
    if state == 1:
        print("Dashboard conectado, reenviando mensajes...")
        for msg in buffer:
            client_to_dashboard.send(msg)
        buffer[:] = []

def onReceiveFromDashboard(data):
    print("Dashboard respondio:", data)

def onNewClientConnected(pc4_socket):
    def onReceive(data):
        print("Mensaje recibido de PC4:", data)
        if client_to_dashboard.connected():
            client_to_dashboard.send(data)
            print("Mensaje reenviado a PC7")
        else:
            print("PC7 no conectado, almacenando mensaje...")
            buffer.append(data)

    def onConnectionChange(state):
        print("Estado de conexion con PC4:", state)

    pc4_socket.onReceive(onReceive)
    pc4_socket.onConnectionChange(onConnectionChange)

def main():
    server.onNewClient(onNewClientConnected)
    print("Tracker Server escuchando en puerto", relay_port)
    server.listen(relay_port)

    client_to_dashboard.onConnectionChange(onConnectionToDashboard)
    client_to_dashboard.onReceive(onReceiveFromDashboard)
    print("Conectando a Dashboard en", destination_ip)
    client_to_dashboard.connect(destination_ip, destination_port)

    while True:
        sleep(1)

if __name__ == "__main__":
    main()
```

#### PC7 – Tracker Dashboard (TCP Server)
- Escucha conexiones TCP entrantes en el puerto 1235.

- Cuando recibe un mensaje, lo muestra en consola.

- Opcionalmente puede enviar una respuesta de confirmación.

#### Código fuente (PC7):

```python
from tcp import *
from time import *

port = 1235
server = TCPServer()

def onTCPNewClient(client):
	def onTCPConnectionChange(type):
		print("Conexión con " + client.remoteIP() + " estado: " + str(type))

	def onTCPReceive(data):
		print("Dato recibido: " + data)

	client.onConnectionChange(onTCPConnectionChange)
	client.onReceive(onTCPReceive)

def main():
	server.onNewClient(onTCPNewClient)
	print("Dashboard escuchando en puerto", port)
	server.listen(port)

	while True:
		sleep(3600)

if __name__ == "__main__":
	main()
```
#### Demostración de funcionalidad:

La siguiente imagen muestra la ejecución simultánea de los tres componentes del sistema Tracker App:

- **PC4 (izquierda)** ejecutando la Tracker App con Bluetooth y TCP Client.
- **Tracker Server (centro)** actuando como relay entre PC4 y PC7.
- **PC7 (derecha)** ejecutando el Tracker Dashboard (TCP Server).

![image](https://github.com/user-attachments/assets/223926fa-b9d9-402c-8db4-098d865f0aaa)

El sistema funcionó correctamente porque cada uno de los componentes cumplió su rol esperado en el flujo de comunicación: PC4 detectó datos del beacon a través de Bluetooth y los almacenó temporalmente cuando no había conexión TCP; una vez que el Tracker Server estableció conexión con el Dashboard (PC7), reenviaron los datos almacenados, lo que confirma que el buffer en ambos extremos funcionó adecuadamente. Además, el Dashboard escuchó exitosamente en el puerto TCP correspondiente y recibió los mensajes reenviados, demostrando que la arquitectura cliente-servidor basada en sockets TCP sobre IPv6 y la lógica de reintento de conexión fueron implementadas de forma eficaz.

## 4. Resultados y Análisis 
#### ¿Cuántas subredes se necesitan?
Se necesitan al menos **10 subredes**, distribuidas entre Intranet Bogotá, DMZ y la Intranet Madrid. Cada VLAN tiene su propia subred /64, además de una para la DMZ y una de trunking en Madrid.

#### ¿Cuántos dispositivos/hosts necesita cada subred?
- VLAN 10 (Bogotá - Guest): 2 PCs
- VLAN 30 (Bogotá - Internos): 2 PCs
- VLAN 50 (Bogotá - Servidores/Impresoras): 2 impresoras
- VLAN 90 (Bogotá - Trunk/Admin): enlaces de gestión
- DMZ: 3 servidores (DNS, Web, Tracker)
- VLAN 20 (Madrid - Guest): 2 PCs
- VLAN 40 (Madrid - Internos): 2 PCs
- VLAN 60 (Madrid - Impresoras): 2 impresoras
- VLAN 100 (Madrid - Trunk): enlaces de gestión

#### ¿Qué partes de la red usan direcciones privadas y cuáles públicas?
- En IPv6, todas las direcciones asignadas son **globales (públicas)** con prefijos `2001:`.
- No se utiliza direccionamiento privado como en IPv4 (NAT no es necesario en IPv6).

#### ¿Cómo se asignarán las direcciones a dispositivos/interfaz?

| Zona               | Método de asignación  | Detalles                                                    |
|--------------------|------------------------|-------------------------------------------------------------|
| PCs Bogotá         | DHCPv6 Stateful        | Asignadas desde Router0 por pool por VLAN                   |
| Impresoras Bogotá  | DHCPv6 Stateful        | Asignadas automáticamente desde Router0                     |
| Servidores en DMZ  | Manual                 | Configuradas estáticamente por el administrador             |
| Switches/Trunks    | Manual (estáticas)     | Para gestión y enlaces de distribución                      |
| PCs Madrid         | DHCPv6 Stateful        | Desde R2_ESP con pools para VLAN 20 y 40                    |
| Impresoras Madrid  | DHCPv6 Stateful        | Desde R2_ESP para VLAN 60                                   |
| Enlaces Trunk MAD  | Estáticas              | Asignadas manualmente entre R2_ESP y MLS/Switches          |

Flujo de datos y comunicación
![image](https://github.com/user-attachments/assets/76d6f120-85c8-4b1e-bc1e-385be759b387)
![image](https://github.com/user-attachments/assets/8a5628ed-a45c-433f-b96d-181a5c417ebc)
![image](https://github.com/user-attachments/assets/a84c31de-2a80-40eb-9d3b-57d322a3feb0)
![image](https://github.com/user-attachments/assets/11c9435d-46e9-4fe7-a0b5-dce3102ab078)
![image](https://github.com/user-attachments/assets/6e6f7e34-97eb-454c-afcb-cee6d078c5cc)

Flujo bidireccional de mensajes SNMP

Configuración de SNMP

Se habilitó **SNMPv2c** en los routers y switches de ambas intranets con las siguientes comunidades:

- `REDESRO`: Permisos de solo lectura.
- `REDESRW`: Permisos de lectura y escritura.

configuración aplicada en cada equipo

```bash
snmp-server community REDESRO RO
snmp-server community REDESRW RW
```
Control de acceso con ACL

Para restringir el uso de SNMP a usuarios autorizados, se creó y aplicó una ACL que bloquea todo tráfico UDP en el puerto 161 proveniente de VLANs no internas (por ejemplo, la VLAN 20 de invitados).

Definición de la ACL

```bash
ipv6 access-list BLOCK_SNMP
 deny udp any any eq 161
 permit ipv6 any any
```

Aplicación de la ACL en interfaces de acceso

```bash
interface FastEthernet0/x
 ipv6 traffic-filter BLOCK_SNMP in
```

## 5. Retos Presentados 
Durante el desarrollo del proyecto de red corporativa propuesto en la asignatura de Redes y Comunicación de Datos – 2025-1, se presentaron diversos retos técnicos y de implementación, especialmente en los componentes relacionados con la conexión a Internet, la Intranet MAD, los mecanismos de control de acceso (ACL), el monitoreo SNMP, y la aplicación de seguimiento remoto “Tracker”.

Uno de los principales desafíos fue lograr la comunicación entre las Intranets de Bogotá y Madrid utilizando una red backbone (Internet) basada exclusivamente en IPv4, mientras que las intranets y servicios internos operaban sobre IPv6. Para solventar esta incompatibilidad, se implementó un túnel GRE de tipo ipv6ip entre los routers ISP_BOG e ISP_ESP. Este túnel permitió encapsular paquetes IPv6 dentro de una red IPv4, garantizando el enrutamiento de extremo a extremo. Adicionalmente, se presentó un problema de direccionamiento al momento de configurar rutas estáticas con IPv6 sobre interfaces IPv4, lo cual fue corregido al emplear correctamente las rutas dentro del túnel y verificar el MTU para evitar fragmentación.

Durante la configuración del servicio DHCPv6 en el router, se detectó que los dispositivos de varias VLAN no estaban recibiendo direcciones IPv6 automáticamente. Aunque las subinterfaces del router estaban correctamente configuradas con ipv6 nd managed-config-flag y se hacía referencia a pools específicos, el problema radicaba en que los pools DHCPv6 para algunas VLAN (como DHCPV6-POOL-10 y DHCPV6-POOL-30) no se habían creado aún.

Al definir correctamente estos pools mediante el comando ipv6 dhcp pool y asociarlos a su prefijo IPv6 correspondiente, así como al servidor DNS y dominio, los dispositivos comenzaron a recibir sus configuraciones por DHCPv6 Stateful sin inconvenientes. Esto evidenció que el error no estaba en las interfaces o los flags, sino en la falta de existencia de los pools referenciados en la configuración de las subinterfaces.

La Intranet MAD enfrentó múltiples retos durante la segmentación por VLANs y la configuración de un Multilayer Switch (MLS). Inicialmente, la asignación de direcciones por DHCPv6 no funcionaba correctamente en todas las VLANs. Esto se debió a errores en la asignación de direcciones de enlace local, gateway por VLAN y puertos de trunking mal definidos. La solución incluyó la revisión completa de las subinterfaces en el router R2_ESP, la corrección del direccionamiento en el servidor DHCPv6 y la activación de ipv6 unicast-routing en todos los routers involucrados. Finalmente, se aplicaron pruebas con show vlan brief, ping entre VLANs y monitoreo en simulación para confirmar el éxito de la configuración.

El diseño requería un conjunto específico de reglas para controlar el acceso HTTP/HTTPS desde distintos segmentos. Se implementaron ACLs extendidas tanto en IPv4 como IPv6 para restringir el tráfico en función de la VLAN de origen y el puerto destino. Aunque las ACLs se aplicaron correctamente en las interfaces de entrada del router y el MLS, se observó que en algunos casos las reglas no surtían efecto. El problema radicó en la ubicación incorrecta de la ACL y en una jerarquía no adecuada de reglas. La solución fue reorganizar las reglas en orden de especificidad descendente, usar contadores de coincidencias con show access-lists y probar con comandos telnet desde PCs simulados para verificar acceso.

Se intentó habilitar SNMPv2c en routers y switches de ambas Intranets con las comunidades REDESRO (read-only) y REDESRW (read-write). Además, se configuraron ACLs para bloquear el acceso SNMP desde VLANs no autorizadas, como la VLAN 20 (invitados). Sin embargo, en la etapa de pruebas con el comando snmp-get y snmp-set desde la línea de comandos de los PCs, los resultados fueron insatisfactorios debido a la falta de compatibilidad de la herramienta de simulación (Cisco Packet Tracer) con comandos SNMP funcionales en modo CLI. Aunque la configuración fue correcta, las pruebas no pudieron validarse plenamente, por lo que el monitoreo SNMP no fue funcional en términos demostrables.

La aplicación "Employee Tracker" fue uno de los componentes más desafiantes del proyecto. Si bien se logró estructurar el flujo de datos desde la Tracker App en PC4 hacia el servidor Tracker (ubicado en la DMZ) y de ahí al Dashboard en PC7 en MAD, se presentaron errores de ejecución por incompatibilidad en el código de los scripts. Por ejemplo, el uso de clases no disponibles como TCPSocket o load("tcp") causaron errores de ejecución en Packet Tracer, lo cual impidió que los datos se transmitieran correctamente. Además, se intentó simular el comportamiento Bluetooth mediante eventos periódicos, pero no se lograron activar todos los nodos del flujo. El problema se mantuvo sin solución total, limitando la funcionalidad esperada del sistema de rastreo.

## 6. Concluciones

El desarrollo de este proyecto permitió integrar múltiples tecnologías y protocolos para el diseño, configuración y simulación de una red corporativa moderna en Cisco Packet Tracer, cumpliendo con un enfoque dual de direccionamiento IPv4/IPv6, segmentación lógica mediante VLANs y aplicación de servicios críticos como DHCPv6, DNS, HTTP/HTTPS, túneles GRE/IPsec, ACLs y SNMP.

En términos generales, los objetivos planteados fueron alcanzados en su mayoría. Se logró diseñar una topología robusta y escalable que conecta dos sedes geográficas (Bogotá y Madrid) a través de un backbone IPv4, garantizando la interoperabilidad con servicios locales basados en IPv6 gracias a la correcta implementación de un túnel GRE encapsulado con IPsec. La segmentación mediante VLANs, la asignación jerárquica de prefijos IPv6 /48 y su subdivisión en /64, así como la asignación automática de direcciones mediante DHCPv6 stateful, permitieron un control granular del direccionamiento y el tráfico en cada zona de la red.

Los protocolos de enrutamiento dinámico (OSPFv2 para IPv4 y RIPng para IPv6 sobre el túnel) funcionaron de forma complementaria, facilitando la convergencia entre redes disímiles. Las listas de control de acceso (ACLs), implementadas en ambos routers fronterizos, funcionaron correctamente para regular el tráfico HTTP/HTTPS según la VLAN de origen, asegurando una política de acceso coherente entre usuarios internos e invitados.

No obstante, dos componentes clave no lograron cumplir completamente su funcionalidad esperada: el sistema de monitoreo SNMP y la solución de rastreo remoto “Tracker App”. En el caso de SNMP, aunque la configuración se implementó adecuadamente con control de acceso mediante ACLs, la simulación en Cisco Packet Tracer presentó limitaciones que impidieron validar el flujo de mensajes SNMP (get/set) entre los nodos. En cuanto al Tracker, si bien se logró desarrollar la arquitectura lógica con TCP sockets y buffer de reintento, la ejecución en el entorno simulado se vio obstaculizada por restricciones del lenguaje y bibliotecas no soportadas, lo que impidió una demostración completa del flujo Bluetooth–TCP–Dashboard.

Este proyecto permitió consolidar habilidades prácticas en el diseño de redes complejas, resolución de problemas, aplicación de estándares y pruebas funcionales. A pesar de ciertas limitaciones técnicas inherentes al simulador, se cumplió satisfactoriamente con la mayoría de los objetivos del curso, demostrando un dominio integral de los conceptos de redes LAN/WAN, direccionamiento IPv6, seguridad en la comunicación, y gestión basada en políticas.

## 7. Referencias

[1] “▷ CCNA desde Cero » Aprende Redes Cisco CCNA 200-301”. CCNA desde Cero. Accedido el 14 de mayo de 2025. [En línea]. Disponible: https://ccnadesdecero.es/

[2] Jean De La Cruz. Como hacer un Diseño Físico de un cableado estructurado de Red en Packet Tracer. (18 de septiembre de 2023). Accedido el 14 de mayo de 2025. [Video en línea]. Disponible: https://www.youtube.com/watch?v=2E57EgdAGDs

[3] I. Administrator. “CCNA 2 v7.0 Curriculum: Module 4 - Inter-VLAN Routing”. ITExamAnswers.net. Accedido el 14 de mayo de 2025. [En línea]. Disponible: https://itexamanswers.net/ccna-2-v7-0-curriculum-module-4-inter-vlan-routing.html#google_vignette