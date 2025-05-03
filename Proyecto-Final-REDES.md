## Configuración del SPACE INTERNET

## Topología General del internet

### Routers De la red

- `ISP_NET` 
- `ISP_BOG`
- `ISP_FL`
- `ISP_ESP`

### Routers Frontera

- `R1_BOG`
- `R2_ESP` 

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

# Tabla de Direccionamiento IPv4 para Topología Corregida

| Enlace (Conexión)      | Subred (IPv4)       | Direcciones IP Asignadas (IPv4)                                        |
|------------------------|---------------------|-------------------------------------------------------------------------|
| **R1_BOG ↔ ISP_BOG**   | IPv4: 86.106.80.0/24| R1_BOG Se0/0/0: 86.106.80.1, ISP_BOG Se0/0/0: 86.106.80.2               |
| **ISP_BOG ↔ ISP_NET**  | IPv4: 86.106.80.0/24| ISP_BOG Se0/3/0: 86.106.80.3, ISP_NET Se0/3/0: 86.106.80.4              |
| **ISP_BOG ↔ ISP_FL**   | IPv4: 86.106.80.0/24| ISP_BOG Se0/3/1: 86.106.80.5, ISP_FL Se0/3/1: 86.106.80.6               |
| **ISP_NET ↔ ISP_FL**   | IPv4: 86.106.80.0/24| ISP_NET Se0/0/1: 86.106.80.7, ISP_FL Se0/0/1: 86.106.80.8               |
| **ISP_NET ↔ ISP_ESP**  | IPv4: 86.106.80.0/24| ISP_NET Se0/3/1: 86.106.80.9, ISP_ESP Se0/3/1: 86.106.80.10             |
| **ISP_FL ↔ ISP_ESP**   | IPv4: 86.106.80.0/24| ISP_FL Se0/3/0: 86.106.80.11, ISP_ESP Se0/3/0: 86.106.80.12             |
| **ISP_ESP ↔ R2_ESP**   | IPv4: 86.106.80.0/24| ISP_ESP Se0/0/0: 86.106.80.13, R2_ESP Se0/0/0: 86.106.80.14             |


## Configuraciones


## Prueba de ping del Internet



