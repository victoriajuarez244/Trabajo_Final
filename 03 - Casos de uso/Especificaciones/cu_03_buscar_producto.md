## CU-03 Buscar producto

![Diagrama del caso de uso](../Diagramas/cu_03_buscar_producto.png)

| **ACTORES:** CLIENTE | |
|----------------------|-|
| **PRECONDICIONES:** Acceder al sitio web de Camisetas Premium | |
| **REQUERIMIENTOS:** R3, R4, R5, R14 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El actor selecciona el ícono de búsqueda. | |
| 2. El actor escribe el nombre de un producto. | 2a. Si escribe menos de 2 caracteres, el sistema no realiza la búsqueda. |
| 3. El sistema muestra “Buscando...”, espera 300 ms, consulta la API y muestra hasta 6 resultados de productos activos. | 3a. Si no hay coincidencias, muestra “No se encontraron productos”. |
| 4. El actor elige un resultado y el sistema abre la página de la categoría del producto. | 4a. Si la API no responde, el sistema muestra “Error al buscar”. |

**POSTCONDICIONES:** Producto seleccionado visible
