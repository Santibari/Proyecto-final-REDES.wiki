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

---

## Conexiones e Interfaces De INTERNET

| Enlace                                  | Subred         | Direcciones IP asignadas          |
|-----------------------------------------|----------------|-----------------------------------|
| R1_BOG (Se0/0/0) ↔ ISP_BOG (Se0/0/0)     | 86.106.80.0/30 | 86.106.80.1 ↔ 86.106.80.2         |
| ISP_BOG (Se0/3/0) ↔ ISP_NET (Se0/3/0)     | 86.106.80.4/30 | 86.106.80.5 ↔ 86.106.80.6         |
| ISP_BOG (Se0/3/1) ↔ ISP_FL (Se0/3/1)      | 86.106.80.8/30 | 86.106.80.9 ↔ 86.106.80.10        |
| ISP_NET (Se0/0/1) ↔ ISP_FL (Se0/0/1)      | 86.106.80.12/30| 86.106.80.13 ↔ 86.106.80.14       |
| ISP_NET (Se0/3/1) ↔ ISP_ESP (Se0/3/1)     | 86.106.80.16/30| 86.106.80.17 ↔ 86.106.80.18       |
| ISP_FL (Se0/3/0) ↔ ISP_ESP (Se0/3/0)      | 86.106.80.20/30| 86.106.80.21 ↔ 86.106.80.22       |
| ISP_ESP (Se0/0/0) ↔ R2_ESP (Se0/0/0)      | 86.106.80.24/30| 86.106.80.25 ↔ 86.106.80.26       |

## Configuraciones


## Prueba de ping del Internet



