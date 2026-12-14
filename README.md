# Camisetas Premium – Trabajo Final

Documentación del sitio web **https://camisetaspremium.onrender.com/**

## Descripción

Camisetas Premium es un sitio de venta de camisetas deportivas y accesorios. El cliente
navega el catálogo por categoría (Adultos, Niños y Otros), busca productos por nombre,
consulta por WhatsApp un producto puntual o arma un pedido con varios productos
(talle y cantidad). **No hay carrito ni pago en línea:** la compra se concreta por WhatsApp
con el vendedor, y el envío se hace a todo el país por correo certificado.

## Alcance

| Incluye | No incluye |
|---|---|
| Catálogo y destacados, buscador, consulta y pedido por WhatsApp, información de contacto | Pago en línea, carrito persistente, cuentas de usuario, panel de administración |

## Actores

| Actor | Rol |
|---|---|
| Cliente | Navega, busca, consulta y arma pedidos |
| WhatsApp | Sistema externo que recibe consultas y pedidos |

## Tecnologías

HTML, CSS y JavaScript (frontend) · Node.js, Express y Mongoose (backend) · MongoDB ·
Cloudinary · Render. Detalle en [`08 - Especificación técnica`](08%20-%20Especificaci%C3%B3n%20t%C3%A9cnica/especificacion_tecnica.md).

## Contenido del repositorio

| Carpeta | Contenido |
|---|---|
| [`01 - Requerimientos`](01%20-%20Requerimientos) | Requerimientos funcionales (R1–R14) y no funcionales (R15–R23), con trazabilidad |
| [`02 - Reglas de negocio`](02%20-%20Reglas%20de%20negocio) | Reglas de negocio (RN-01 a RN-32) con su requerimiento y caso de uso |
| [`03 - Casos de uso`](03%20-%20Casos%20de%20uso) | Diagramas de casos de uso (general y uno por caso) y su especificación (CU-01 a CU-09) |
| [`04 - Diagramas de secuencia`](04%20-%20Diagramas%20de%20secuencia) | Diagramas de secuencia |
| [`05 - Diagrama de clases`](05%20-%20Diagrama%20de%20clases) | Diagramas de clases del backend y del frontend |
| [`06 - Diagramas de actividad`](06%20-%20Diagramas%20de%20actividad) | Diagramas de actividad |
| [`07 - Diccionario de datos`](07%20-%20Diccionario%20de%20datos) | Datos de Producto, Pedido e ItemPedido, dominios y respuestas de la API |
| [`08 - Especificación técnica`](08%20-%20Especificaci%C3%B3n%20t%C3%A9cnica) | Arquitectura, API, modelo de datos y configuración |

Los diagramas están hechos con **PlantUML**: cada carpeta tiene los archivos `.puml`,
las imágenes `.png` exportadas y un `.md` que las muestra.

## Cómo ver o regenerar los diagramas

- En VS Code, con la extensión *PlantUML*: abrir un `.puml` y presionar Alt+D.
- En línea: pegar el código en https://www.plantuml.com/plantuml
- Exportar a PNG: `java -jar plantuml.jar -tpng "04 - Diagramas de secuencia"/*.puml`
