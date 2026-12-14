## CU-02 Ver catálogo por categoría

![Diagrama del caso de uso](../Diagramas/cu_02_ver_catalogo_categoria.png)

| **ACTORES:** CLIENTE | |
|----------------------|-|
| **PRECONDICIONES:** Acceder al sitio web de Camisetas Premium | |
| **REQUERIMIENTOS:** R2, R3, R4, R13, R14 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El actor selecciona “Adultos”, “Niños” u “Otros” en el menú. | |
| 2. El sistema muestra un mensaje de carga y solicita los productos de la categoría a la API. | 2a. Si la API no responde, el sistema muestra “Error al cargar productos.”. |
| 3. El sistema muestra los productos activos con imagen, nombre, código y precio. | 3a. Si la categoría no tiene productos, muestra “No hay productos disponibles.”. |

**POSTCONDICIONES:** Catálogo de la categoría visible
