**Servicios desarrollados:**

**product-service (Node.js)**

   index.js, products.js, products.json

   Endpoints: POST /producto, GET /productos, PUT /producto/:id
   
   Invoca el microservicio Python vía HTTP para actualizar valor_total

**calc-service (Python)**

   main.py
   
   Endpoint: POST /calcular (recibe precio y cantidad, retorna el valor total)