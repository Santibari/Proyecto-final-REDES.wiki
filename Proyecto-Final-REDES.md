## Configuración de Red IPv4 con OSPFv2 Internet

## Topología General del internet

### Routers

- `ISP_NET` (anteriormente llamado ISP)
- `ISP_BOG`
- `ISP_FL`
- `ISP_ESP`

---

## Conexiones e Interfaces

| Enlace                          | Subred        | Direcciones IP asignadas           |
|-------------------------------|---------------|------------------------------------|
| ISP_NET (Se0/3/0) ↔ ISP_BOG (Se0/3/0) | `86.106.80.0/30`  | `86.106.80.1` ↔ `86.106.80.2`       |
| ISP_BOG (Se0/3/1) ↔ ISP_FL (Se0/3/1)  | `86.106.80.4/30`  | `86.106.80.5` ↔ `86.106.80.6`       |
| ISP_FL (Se0/3/0) ↔ ISP_ESP (Se0/3/0)  | `86.106.80.8/30`  | `86.106.80.9` ↔ `86.106.80.10`      |
| ISP_ESP (Se0/3/1) ↔ ISP_NET (Se0/3/1) | `86.106.80.12/30` | `86.106.80.13` ↔ `86.106.80.14`     |
| ISP_FL (Se0/2/0) ↔ ISP_NET (Se0/2/0)  | `86.106.80.16/30` | `86.106.80.17` ↔ `86.106.80.18`     |

## Configuracion Router ISP_NET

![image](https://github.com/user-attachments/assets/bdf7bc4b-5561-4c91-ad57-fd1e92a87fa5)

## Prueba de ping del Internet

![image](https://github.com/user-attachments/assets/2a04c928-3ec7-4bb1-973d-7c1d06911931)

