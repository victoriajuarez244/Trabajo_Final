## Caso de uso general

![Diagrama del caso de uso](../Diagramas/Caso_de_uso_general.png)

| **ACTORES:** CLIENTE, WHATSAPP | |
|----------------------|-|
| **PRECONDICIONES:** Acceder al sitio web de Camisetas Premium | |
| **REQUERIMIENTOS:** R1, R2, R3, R4, R5, R6, R7, R8, R9, R10, R11, R12, R13, R14 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El actor ingresa al sitio y el sistema muestra la página de inicio con los productos destacados. | 1a. Si no hay productos destacados, el sistema muestra “No hay productos destacados.”. Si la API no responde, muestra “Error al cargar productos.”. |
| 2. El actor selecciona una opción del menú de navegación: “Adultos”, “Niños”, “Otros” o “Contacto”. | |
| 3. Si elige una categoría, el sistema muestra el catálogo de productos activos con imagen, nombre, código y precio. | 3a. Si la categoría no tiene productos, el sistema muestra “No hay productos disponibles.”. |
| 4. El actor puede seleccionar el ícono de búsqueda, escribir el nombre de un producto y elegir un resultado. | 4a. Si escribe menos de 2 caracteres, el sistema no realiza la búsqueda. Si no hay coincidencias, muestra “No se encontraron productos”. |
| 5. El actor puede seleccionar “Consultar por WhatsApp” en un producto y el sistema abre WhatsApp con un mensaje prearmado con el nombre y el código del producto. | 5a. Si el actor no tiene la aplicación instalada, se abre WhatsApp Web. |
| 6. Si elige “Contacto”, el sistema muestra los medios de contacto y el formulario de pedido. | |
| 7. El actor completa sus datos, agrega los productos con su talle y cantidad, y selecciona “Enviar pedido por WhatsApp”. | 7a. Si el actor quita un producto, el sistema elimina esa fila (siempre debe quedar al menos una). |
| 8. El sistema valida los datos, arma el mensaje del pedido y abre WhatsApp para que el actor lo envíe. | 8a. Si falta el nombre, el teléfono, la provincia/ciudad, la dirección o no se eligió ningún producto, el sistema no envía el pedido y solicita completarlos. |

**POSTCONDICIONES:** Consulta o pedido enviado por WhatsApp
