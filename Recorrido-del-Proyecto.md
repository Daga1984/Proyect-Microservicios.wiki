Descripción
Este sistema está diseñado para gestionar productos y calcular automáticamente su valor total utilizando una arquitectura de microservicios.
## Tecnologías
- Node.js (servicio de productos)
- Python (servicio de cálculo)
- Docker y Docker Compose
- Archivos JSON como persistencia simulada
## Estructura
- **product-service/**: servicio Node.js para CRUD de productos
- **calc-service/**: servicio Python para cálculo del valor total
- **docker-compose.yml**: orquestación de ambos servicios
## Instalación y ejecución
```bash
docker compose up --build
Endpoints
product-service (http://localhost:3000)
POST /producto
GET /productos
PUT /producto/:codigo
calc-service (http://localhost:4000)
POST /calcular
Body: { "precio": 10, "cantidad": 5 }
Response: { "valor_total": 50 }
Ejemplo de prueba
curl -X POST http://localhost:3000/producto \
-H "Content-Type: application/json" \
-d '{"nombre":"Mouse", "codigo":"001", "precio":15, "cantidad":4}'