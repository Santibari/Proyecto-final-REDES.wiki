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

## Topología De La RED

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

### 2. División funcional de la topología por zonas 

![image](https://github.com/user-attachments/assets/5d7508c4-22c1-4ecf-b911-33d9dba41225)




## Protocolos Configurados

| Protocolo     | Router(s)                              | Descripción                                                                 |
|---------------|----------------------------------------|-----------------------------------------------------------------------------|
| **EIGRP (80)** | R1_BOG, ISP_BOG, ISP_FL, R2_ESP       | Protocolo de enrutamiento para redes IPv4. Configurado en los routers frontera y los routers intermedios que usan IPv4. |
| **OSPFv2 (0)** | ISP_NET, ISP_BOG, ISP_FL, ISP_ESP     | Protocolo de enrutamiento de link-state para redes IPv4. Configurado en los routers de los ISPs para el enrutamiento IPv4. |
| **IPsec (VPN)** | R1_BOG, R2_ESP                       | Configuración de VPN para asegurar la comunicación entre redes IPv4 e IPv6, utilizando túneles cifrados. |
| **GRE (Túnel)** | R1_BOG, R2_ESP                       | Protocolo de encapsulamiento para permitir la comunicación entre redes IPv4 e IPv6, creando túneles entre los routers. |

## Resumen de la Configuración de Protocolos por Router

| Router       | Protocolos Configurados                                 |
|--------------|----------------------------------------------------------|
| **R1_BOG**   | EIGRP (80), OSPFv2 (0), IPsec, GRE                       |
| **ISP_BOG**  | EIGRP (80), OSPFv2 (0)                                   |
| **ISP_FL**   | EIGRP (80), OSPFv2 (0)                                   |
| **ISP_NET**  | OSPFv2 (0)                                               |
| **ISP_ESP**  | OSPFv2 (0), IPsec, GRE                                   |
| **R2_ESP**   | EIGRP (80), OSPFv2 (0), IPsec, GRE                       |

## Detalles Adicionales sobre la Configuración

- **EIGRP (80)**: Configurado en **R1_BOG**, **ISP_BOG**, **ISP_FL**, y **R2_ESP** para el enrutamiento en IPv4 dentro de la red.
  
- **OSPFv2 (0)**: Configurado en **ISP_NET**, **ISP_BOG**, **ISP_FL**, y **ISP_ESP** para manejar el enrutamiento en las redes de los ISPs utilizando IPv4.

- **IPsec (VPN)**: Configurado en **R1_BOG** y **R2_ESP** para asegurar el tráfico entre redes IPv4 e IPv6 a través de túneles encriptados.

- **GRE**: Utilizado entre **R1_BOG** y **R2_ESP** para permitir la interoperabilidad entre redes IPv4 e IPv6 mediante túneles.

### Tabla de Direccionamiento IPv4

# Tabla de Direccionamiento IPv4 NETWORK

| Enlace                         | Subred /30 (IPv4)   | IPs Asignadas                                                    |
|---------------------------------|---------------------|------------------------------------------------------------------|
| **R1_BOG ↔ ISP_BOG**           | 86.106.80.0/30      | R1_BOG: 86.106.80.1 / ISP_BOG: 86.106.80.2                       |
| **ISP_BOG ↔ ISP_NET**          | 86.106.80.4/30      | ISP_BOG: 86.106.80.5 / ISP_NET: 86.106.80.6                      |
| **ISP_BOG ↔ ISP_FL**           | 86.106.80.8/30      | ISP_BOG: 86.106.80.9 / ISP_FL: 86.106.80.10                      |
| **ISP_NET ↔ ISP_FL**           | 86.106.80.12/30     | ISP_NET: 86.106.80.13 / ISP_FL: 86.106.80.14                     |
| **ISP_NET ↔ ISP_ESP**          | 86.106.80.16/30     | ISP_NET: 86.106.80.17 / ISP_ESP: 86.106.80.18                    |
| **ISP_FL ↔ ISP_ESP**           | 86.106.80.20/30     | ISP_FL: 86.106.80.21 / ISP_ESP: 86.106.80.22                     |
| **ISP_ESP ↔ R2_ESP**           | 86.106.80.24/30     | ISP_ESP: 86.106.80.25 / R2_ESP: 86.106.80.26                     |
| **GRE Tunnel R1_BOG ↔ R2_ESP** | 10.10.10.0/30       | R1_BOG: 10.10.10.1 / R2_ESP: 10.10.10.2                          |


## Configuraciones y Verificacion de funcionamiento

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

### R2_ESP (IPv4, IPv6, GRE, IPsec, EIGRP, OSPFv3)

Inerfaces:

Enrrutamiento IVP4 (EIGRP):

Enrrutamiento IPv6 (OSPF por tuner)

Tunel GRE:


## Problemas encontrados

Falla el tuner GRE en el R2_BOG
![image](https://github.com/user-attachments/assets/2138fa61-9d6a-4a62-a48d-60da449bce4d)






# Topología – Intranet Bogotá y DMZ

##  DMZ

- Conectada a **Router0** (`Fa0/0`)
- **Switch:** `SW_DMZ`
- **Dispositivos:**
  - Web Server (`Fa0/2`)
  - DNS Server (`Fa0/3`)
  - Tracker Server (`Fa0/4`)

---

##  Intranet Bogotá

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

##  Tareas Específicas 

| Área          | Tarea Específica |
|---------------|------------------|
| **VLANs Bogotá** | Crear:<br>- VLAN 10 (Guest - PC0, PC2)<br>- VLAN 30 (Internal - PC1, PC3)<br>- VLAN 50 (Server, Printer)<br>- VLAN 90 (Native) |
| **Trunking**      | Configurar enlaces trunk:<br>- Router0 ↔ SW1_Intranet<br>- SW1 ↔ SW2 y SW3 |
| **Enrutamiento**  | Configurar Router-on-a-Stick en Router0:<br>- Subinterfaces `Fa0/1.10`, `.30`, `.50`, `.90` |
| **ACLs**          | Permitir:<br>- HTTPS (443) para VLAN 30 y 50<br>- HTTP (80) solo para VLAN 10 |
| **DHCPv6**        | Configurado en el servidor de la VLAN 50 (modo stateful) |
| **SNMP**          | Solo VLAN 30 con permisos SNMP |
| **Bluetooth + TCP** | `PC4 (Tracker App)` detecta beacons y los envía por socket TCP al `Tracker Server` en la DMZ |

---

##  Tabla de Subneteo IPv6 

| Zona / VLAN | Descripción | Prefijo Base IPv6 | Subred /64 sugerida | Dispositivos / Interfaces involucrados |
|-------------|-------------|-------------------|----------------------|----------------------------------------|
| **DMZ**     | Servidores públicos (Web, DNS, Tracker) | `2001:1200:FC13::/48` | `2001:1200:FC13:1::/64` | Web, DNS, Tracker Servers |
| **VLAN 10** | Invitados | `2001:1200:FA13::/48` | `2001:1200:FA13:10::/64` | PC0, PC2 |
| **VLAN 30** | Usuarios internos | `2001:1200:FA13::/48` | `2001:1200:FA13:30::/64` | PC1, PC3 |
| **VLAN 50** | Servidores internos e impresoras | `2001:1200:FA13::/48` | `2001:1200:FA13:50::/64` | DHCP Server, Printer0, Printer1 |
| **VLAN 90** | Nativa / administración | `2001:1200:FA13::/48` | `2001:1200:FA13:90::/64` | Trunks SW ↔ Router y entre switches |

---

# Plan de Direccionamiento IPv6 

## Prefijos principales

- Intranet Bogotá: `2001:1200:FA13::/48`
- DMZ (Servidores): `2001:1200:FC13:1::/64`

---

## Direccionamiento del Router (Router0)

| Interfaz         | VLAN / Zona        | Dirección IPv6                  | Descripción                    |
|------------------|--------------------|----------------------------------|--------------------------------|
| `fa0/1.10`       | VLAN 10 (Guest)    | `2001:1200:FA13:10::1/64`        | Gateway para invitados         |
| `fa0/1.30`       | VLAN 30 (Internos) | `2001:1200:FA13:30::1/64`        | Gateway para usuarios internos |
| `fa0/1.50`       | VLAN 50 (Servers)  | `2001:1200:FA13:50::1/64`        | Gateway para impresoras        |
| `fa0/1.90`       | VLAN 90 (Trunk)    | `2001:1200:FA13:90::1/64`        | Nativa / administración        |
| `fa0/0`          | DMZ                | `2001:1200:FC13:1::1/64`         | Gateway para servidores        |

---

## Direccionamiento de Dispositivos Finales

| Dispositivo       | VLAN / Zona        | IPv6 esperado (`/64`)            | Método    | Observación                    |
|-------------------|--------------------|----------------------------------|-----------|-------------------------------|
| PC0               | VLAN 10 (Guest)    | `2001:1200:FA13:10::/64`         | DHCPv6    | Solo acceso HTTP              |
| PC2               | VLAN 10 (Guest)    | `2001:1200:FA13:10::/64`         | DHCPv6    | Solo acceso HTTP              |
| PC1               | VLAN 30 (Internos) | `2001:1200:FA13:30::/64`         | DHCPv6    | Solo acceso HTTPS             |
| PC3               | VLAN 30 (Internos) | `2001:1200:FA13:30::/64`         | DHCPv6    | Solo acceso HTTPS             |
| Printer0          | VLAN 50 (Servers)  | `2001:1200:FA13:50::/64`         | DHCPv6    | Solo acceso HTTPS             |
| Printer1          | VLAN 50 (Servers)  | `2001:1200:FA13:50::/64`         | DHCPv6    | Solo acceso HTTPS             |

---

## Pools DHCPv6

| Pool              | Prefijo IPv6                | Asociado a        |
|------------------|-----------------------------|-------------------|
| `DHCPV6-POOL-10` | `2001:1200:FA13:10::/64`     | VLAN 10 (Guest)   |
| `DHCPV6-POOL-30` | `2001:1200:FA13:30::/64`     | VLAN 30 (Internos)|
| `DHCPV6-POOL`    | `2001:1200:FA13:50::/64`     | VLAN 50 (Printers)|

---

## Notas

- Todas las interfaces del router tienen `ipv6 nd managed-config-flag` para activar DHCPv6 stateful.
- DNS Server responde a `www.sagacrestudiantes.net` desde la DMZ.
- Web Server es accesible por HTTPS (443) o HTTP (80) según control por ACLs.
- ACLs se aplican en subinterfaces de Router0 para filtrar acceso por VLAN y protocolo.


## Protocolos y Servicios Usados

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

## Pruebas de Funcionamiento
### 1. Asignación por DHCPv6

A continuación se visualizan las direcciones asignadas a todos los dispositivos:
![image](https://github.com/user-attachments/assets/c6698200-a7d5-489f-aa45-306e35327739)

### 2. Ping por VLAN

Desde el PC0:

![image](https://github.com/user-attachments/assets/818351b5-bf87-4e9d-957c-d8626f5ab100)

Desde el PC1: 

![image](https://github.com/user-attachments/assets/ff856b14-419b-4463-94e7-20ee48725643)

### 3. Resolución DNS
![image](https://github.com/user-attachments/assets/e09cc840-edf6-46b9-a6c7-60893092342c)


# Intranet MAD (España)

## 1. Topología

La Intranet MAD está compuesta por:

- 1 Router R2_ESP (modelo 2811)
- 1 Multilayer Switch (MLS)
- 2 Switches de acceso (SW4_Intranet y SW5_Intranet, modelo 2960)
- Dispositivos finales: PC5 a PC8, Printer2 y Printer3

Los switches están conectados entre sí mediante enlaces trunk, al igual que con el MLS y el router. Las VLANs utilizadas son:

- VLAN 20: Guest (PC5, PC8)
- VLAN 40: Internal (PC6, PC7)
- VLAN 60: Server/Printer (Printer2, Printer3)
- VLAN 100: Native (trunk)

## 2. Espacio de direccionamiento IPv6

Prefijo base: `2001:1200:FB23::/48`

| VLAN  | Subred                        | Gateway                         |
|-------|-------------------------------|----------------------------------|
| 20    | 2001:1200:FB23:20::/64        | 2001:1200:FB23:20::1             |
| 40    | 2001:1200:FB23:40::/64        | 2001:1200:FB23:40::1             |
| 60    | 2001:1200:FB23:60::/64        | 2001:1200:FB23:60::1             |
| Trunk | 2001:1200:FD23::/64           | 2001:1200:FD23::1 (MLS) / ::2 (R2_ESP) |

DNS: `2001:1200:FC13:1::2`  
Servidor Web: `2001:1200:FC13:1::3`

## 3. Protocolos y servicios utilizados

- **IPv6**: direccionamiento principal
- **DHCPv6**: entregado desde el router para VLANs 20, 40 y 60
- **Spanning Tree Protocol (STP)**: para evitar bucles, SW5_Intranet es el switch prioritario
- **Encapsulación IEEE 802.1Q**: en todos los enlaces trunk
- **ACL (IPv6)**: aplicada en el router para controlar acceso HTTP/HTTPS al servidor Web

## 4. Justificación de decisiones

- Se eligió pasar el enrutamiento y DHCP al router debido a las limitaciones del MLS en Packet Tracer (no soporta `ipv6 unicast-routing`)
- STP se activó para asegurar redundancia y estabilidad en caso de enlaces redundantes

## 5. Problemas encontrados y soluciones

| Problema                                                 | Solución                                                                                     |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------|
| `ipv6 unicast-routing` no disponible en MLS              | Se trasladó el enrutamiento al router utilizando subinterfaces                               |
| Error al usar `switchport mode trunk` en MLS             | Se especificó primero `switchport trunk encapsulation dot1q`                                 |
| VLAN Native mismatch (error CDP / STP)                   | Se configuró `switchport trunk native vlan 100` en ambos extremos de cada enlace trunk       |
| STP no bloqueaba ningún puerto                          | Se comprobó que no existía bucle físico real; STP funcionaba correctamente                  |

## 6. Switch prioritario para STP

- SW5_Intranet tiene prioridad 4096
- SW4_Intranet tiene prioridad 8192

## 7. Comprobación de configuraciones realizadas

Para verificar que las configuraciones están activas y funcionando correctamente, se utilizaron los siguientes comandos en cada componente:

### Router R2_ESP:

show ipv6 interface brief
show running-config
show ipv6 dhcp pool
show access-lists

### Multilayer Switch (MLS):

show interfaces trunk
show vlan brief
show running-config

### SW4_Intranet / SW5_Intranet:

show vlan brief
show spanning-tree
show interfaces trunk
show running-config

# Resultados y Análisis 

## Diseño Estructurado

### ¿Cuántas subredes se necesitan?
Se necesitan al menos **10 subredes**, distribuidas entre Intranet Bogotá, DMZ y la Intranet Madrid. Cada VLAN tiene su propia subred /64, además de una para la DMZ y una de trunking en Madrid.

### ¿Cuántos dispositivos/hosts necesita cada subred?
- VLAN 10 (Bogotá - Guest): 2 PCs
- VLAN 30 (Bogotá - Internos): 2 PCs
- VLAN 50 (Bogotá - Servidores/Impresoras): 2 impresoras
- VLAN 90 (Bogotá - Trunk/Admin): enlaces de gestión
- DMZ: 3 servidores (DNS, Web, Tracker)
- VLAN 20 (Madrid - Guest): 2 PCs
- VLAN 40 (Madrid - Internos): 2 PCs
- VLAN 60 (Madrid - Impresoras): 2 impresoras
- VLAN 100 (Madrid - Trunk): enlaces de gestión

### ¿Qué partes de la red usan direcciones privadas y cuáles públicas?
- En IPv6, todas las direcciones asignadas son **globales (públicas)** con prefijos `2001:`.
- No se utiliza direccionamiento privado como en IPv4 (NAT no es necesario en IPv6).

### ¿Cómo se asignarán las direcciones a dispositivos/interfaz?

| Zona               | Método de asignación  | Detalles                                                    |
|--------------------|------------------------|-------------------------------------------------------------|
| PCs Bogotá         | DHCPv6 Stateful        | Asignadas desde Router0 por pool por VLAN                   |
| Impresoras Bogotá  | DHCPv6 Stateful        | Asignadas automáticamente desde Router0                     |
| Servidores en DMZ  | Manual                 | Configuradas estáticamente por el administrador             |
| Switches/Trunks    | Manual (estáticas)     | Para gestión y enlaces de distribución                      |
| PCs Madrid         | DHCPv6 Stateful        | Desde R2_ESP con pools para VLAN 20 y 40                    |
| Impresoras Madrid  | DHCPv6 Stateful        | Desde R2_ESP para VLAN 60                                   |
| Enlaces Trunk MAD  | Estáticas              | Asignadas manualmente entre R2_ESP y MLS/Switches          |


