## CU-06 Hacer pedido

![Diagrama del caso de uso](../Diagramas/cu_06_hacer_pedido.png)

| **ACTORES:** CLIENTE, WHATSAPP | |
|----------------------|-|
| **PRECONDICIONES:** Estar en la página “Contacto” | |
| **REQUERIMIENTOS:** R7, R8, R9, R10, R11 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El actor completa nombre, teléfono, provincia/ciudad, dirección y comentarios. | |
| 2. El actor agrega productos indicando talle y cantidad. | 2a. Si el actor quita un producto, el sistema elimina esa fila (siempre debe quedar al menos una). |
| 3. El actor selecciona “Enviar pedido por WhatsApp”. | |
| 4. El sistema valida los datos. | 4a. Si falta el nombre, el teléfono, la provincia/ciudad, la dirección o no se eligió ningún producto, el sistema no envía el pedido y solicita completarlos. |
| 5. El sistema arma el mensaje del pedido. | |
| 6. El sistema abre WhatsApp para que el actor lo envíe. | 6a. Si el actor no tiene la aplicación instalada, se abre WhatsApp Web. |

**POSTCONDICIONES:** Pedido enviado por WhatsApp
