## Casos de uso: CONSULTAR PRODUCTO POR WHATSAPP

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
