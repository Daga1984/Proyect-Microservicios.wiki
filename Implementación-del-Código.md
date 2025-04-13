_Servicios desarrollados:_

_*product-service (Node.js)_

   index.js, products.js, products.json

   Endpoints: POST /producto, GET /productos, PUT /producto/:id
   
   Invoca el microservicio Python vía HTTP para actualizar valor_total

_*calc-service (Python)_

   main.py
   
   Endpoint: POST /calcular (recibe precio y cantidad, retorna el valor total)