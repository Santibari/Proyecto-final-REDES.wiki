## Configuración del SPACE INTERNET

## Topología General del internet

### Routers De la red
- IP ddress Space Internet 86.106.80.0/24
- `ISP_NET` 
- `ISP_BOG`
- `ISP_FL`
- `ISP_ESP`

### Routers Frontera

- `R1_BOG`
-  R1_BOG 2001:1200:FC13::/48
- `R2_ESP` 
-  R2_ESP 2001:1200"FD23::/48 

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





