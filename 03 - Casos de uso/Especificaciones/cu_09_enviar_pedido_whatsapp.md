## CU-09 Enviar pedido por WhatsApp

![Diagrama del caso de uso](../Diagramas/cu_09_enviar_pedido_whatsapp.png)

| **ACTORES:** CLIENTE, WHATSAPP | |
|----------------------|-|
| **PRECONDICIONES:** Datos del pedido validados | |
| **REQUERIMIENTOS:** R11 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El sistema arma un mensaje con los datos del cliente y los productos del pedido (talle y cantidad). | |
| 2. El sistema abre WhatsApp con el mensaje prearmado. | 2a. Si el actor no tiene la aplicación instalada, se abre WhatsApp Web. |
| 3. El actor envía el mensaje por WhatsApp. | |

**POSTCONDICIONES:** Pedido enviado por WhatsApp
