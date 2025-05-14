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

A continuación se detalla la topología lógica y funcional de la red, dividida por zonas:

### Zona Azul – Intranet Bogotá (IPv6)
Esta zona representa la red interna local de la sede Bogotá. Está completamente direccionada bajo IPv6 (2001:1200:FA13::/48) y segmentada mediante VLANs para separar roles de usuario y servicios:

#### Segmentación por VLAN:
- VLAN 10 (Guest): PCs PC0 y PC2. Son dispositivos de visitantes o invitados. Solo tienen acceso limitado a servicios básicos, como navegación HTTP hacia el servidor Web (bloqueados para HTTPS).

- VLAN 30 (Internal): PCs PC1, PC3 y PC4. Están asociados a usuarios internos con acceso autorizado a servicios internos, servidores, y tráfico seguro (HTTPS).

- VLAN 50 (Servidor e impresoras): Contiene el servidor DHCPv6 y las impresoras Printer0 y Printer1.

- VLAN 90: VLAN nativa utilizada en enlaces troncales para el transporte de múltiples VLANs entre switches.

### Servicios y componentes:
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

