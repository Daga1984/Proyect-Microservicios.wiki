![diagrama](https://github.com/user-attachments/assets/387c9fd9-9695-462e-9150-34efd7318114)


**Descripción del Diagrama:**

Clase Producto

*nombre

*código

*precio_unitario

*cantidad_disponible

*valor_total

**Servicios:**

*product-service (Node.js): maneja los productos

*calc-service (Python): realiza el cálculo del valor total

Flujo:

*El servicio de productos solicita al servicio de cálculo el valor total mediante una petición HTTP cuando se actualiza el precio o la cantidad.