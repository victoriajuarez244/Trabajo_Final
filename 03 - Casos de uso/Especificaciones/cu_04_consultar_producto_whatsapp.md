## CU-04 Consultar producto por WhatsApp

![Diagrama del caso de uso](../Diagramas/cu_04_consultar_producto_whatsapp.png)

| **ACTORES:** CLIENTE, WHATSAPP | |
|----------------------|-|
| **PRECONDICIONES:** Haber un producto visible en el catálogo o en los resultados | |
| **REQUERIMIENTOS:** R6 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El actor selecciona “Consultar por WhatsApp” en un producto. | |
| 2. El sistema arma un mensaje con el nombre y el código del producto. | |
| 3. El sistema abre WhatsApp con el mensaje prearmado. | 3a. Si el actor no tiene la aplicación instalada, se abre WhatsApp Web. |

**POSTCONDICIONES:** Consulta enviada por WhatsApp
