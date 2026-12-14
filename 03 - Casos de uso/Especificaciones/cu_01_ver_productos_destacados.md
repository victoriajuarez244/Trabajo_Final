## CU-01 Ver productos destacados

![Diagrama del caso de uso](../Diagramas/cu_01_ver_productos_destacados.png)

| **ACTORES:** CLIENTE | |
|----------------------|-|
| **PRECONDICIONES:** Acceder al sitio web de Camisetas Premium | |
| **REQUERIMIENTOS:** R1, R3, R4, R14 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El actor ingresa al sitio. | |
| 2. El sistema muestra un mensaje de carga y solicita los productos destacados a la API. | 2a. Si la API no responde, el sistema muestra “Error al cargar productos.”. |
| 3. El sistema muestra en la página de inicio los productos destacados y activos con imagen, nombre, código y precio. | 3a. Si no hay productos destacados, el sistema muestra “No hay productos destacados.”. |

**POSTCONDICIONES:** Productos destacados visibles en la página de inicio
