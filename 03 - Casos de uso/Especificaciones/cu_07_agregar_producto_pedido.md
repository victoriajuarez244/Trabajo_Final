## CU-07 Agregar producto al pedido

![Diagrama del caso de uso](../Diagramas/cu_07_agregar_producto_pedido.png)

| **ACTORES:** CLIENTE | |
|----------------------|-|
| **PRECONDICIONES:** Estar en la sección “Contacto” con el formulario de pedido visible | |
| **REQUERIMIENTOS:** R7, R8, R9 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El actor selecciona “Agregar producto”. | |
| 2. El sistema agrega una nueva fila al pedido. | |
| 3. El actor elige el producto, el talle y la cantidad. | 3a. Si el actor quita un producto, el sistema elimina esa fila. Si es la única fila, el sistema no la elimina (siempre debe quedar al menos una). |
| 4. El actor puede repetir los pasos 1 a 3 con todos los productos que quiera. | |

**POSTCONDICIONES:** Pedido con uno o más productos, cada uno con su talle y cantidad
