# Camisetas Premium – Trabajo Final

Documentación del sitio web **https://camisetaspremium.onrender.com/**

**Autora:** Victoria Juarez · **Repositorio:** https://github.com/victoriajuarez244/Trabajo_Final

## Presentación

Camisetas Premium es un sitio web para un emprendimiento de venta de camisetas deportivas y accesorios. Nació de la necesidad de tener una vitrina en línea propia, sencilla de mantener y cómoda de usar desde el celular, que acompañe la atención personalizada que el negocio ya brinda por WhatsApp e Instagram.

En lugar de armar una tienda con carrito y pasarela de pagos, que implica costos y mayor complejidad, el sitio se concentra en lo esencial: mostrar cada producto con su imagen, nombre, código y precio, y facilitar el contacto. **No hay carrito ni pago en línea:** la compra se concreta por WhatsApp con el vendedor, y el envío se hace a todo el país por correo certificado.

Este repositorio documenta el sistema completo: qué debe hacer (requerimientos, reglas de negocio y casos de uso), cómo se comporta (diagramas de secuencia y de actividad) y cómo está construido (diagramas de clases, diccionario de datos y especificación técnica).

## Qué puede hacer el cliente

- Ver los productos destacados en la página de inicio.
- Recorrer el catálogo por categoría: Adultos, Niños y Otros.
- Buscar productos por nombre desde el buscador.
- Consultar por WhatsApp un producto puntual, con un mensaje ya preparado con su nombre y código.
- Armar un pedido con todos los productos que quiera, eligiendo talle y cantidad, y enviarlo por WhatsApp con un solo toque.
- Ver la información de contacto: WhatsApp, Instagram y envíos.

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

HTML, CSS y JavaScript (frontend) · Node.js, Express y Mongoose (backend) · MongoDB · Cloudinary (imágenes) · Render (despliegue). El sitio funciona en las dos últimas versiones estables de Chrome, Firefox, Edge y Safari, en computadora y en celular (Android e iOS). Detalle en [`08 - Especificación técnica`](08%20-%20Especificaci%C3%B3n%20t%C3%A9cnica/especificacion_tecnica.md).

## Contenido del repositorio

| Carpeta | Contenido |
|---|---|
| [`01 - Requerimientos`](01%20-%20Requerimientos) | Requerimientos funcionales (R1–R14) y no funcionales (R15–R23), con trazabilidad |
| [`02 - Reglas de negocio`](02%20-%20Reglas%20de%20negocio) | Reglas de negocio (RN-01 a RN-32) con su requerimiento y caso de uso |
| [`03 - Casos de uso`](03%20-%20Casos%20de%20uso) | Diagramas de casos de uso (general y uno por caso) y su especificación (CU-01 a CU-09) |
| [`04 - Diagramas de secuencia`](04%20-%20Diagramas%20de%20secuencia) | Diagramas de secuencia de sistema y de diseño |
| [`05 - Diagramas de clases`](05%20-%20Diagramas%20de%20clases) | Diagramas de clases del dominio, del backend y del frontend |
| [`06 - Diagramas de actividad`](06%20-%20Diagramas%20de%20actividad) | Diagramas de actividad |
| [`07 - Diccionario de datos`](07%20-%20Diccionario%20de%20datos) | Datos de Producto, Pedido e ItemPedido, dominios y respuestas de la API |
| [`08 - Especificación técnica`](08%20-%20Especificaci%C3%B3n%20t%C3%A9cnica) | Arquitectura, API, modelo de datos y configuración |

## Casos de uso

| Código | Caso de uso |
|---|---|
| CU-01 | Ver productos destacados |
| CU-02 | Ver catálogo por categoría |
| CU-03 | Buscar producto |
| CU-04 | Consultar producto por WhatsApp |
| CU-05 | Ver información de contacto |
| CU-06 | Hacer pedido |
| CU-07 | Agregar producto al pedido (include de CU-06) |
| CU-08 | Validar datos del pedido (include de CU-06) |
| CU-09 | Enviar pedido por WhatsApp (include de CU-06) |

## Cómo ver o regenerar los diagramas

Los diagramas están hechos con **PlantUML**: cada carpeta tiene los archivos `.puml`, las imágenes `.png` exportadas y un `.md` que las muestra.

- En VS Code, con la extensión *PlantUML*: abrir un `.puml` y presionar Alt+D.
- En línea: pegar el código en https://www.plantuml.com/plantuml
- Exportar a PNG: `java -jar plantuml.jar -tpng "04 - Diagramas de secuencia"/*.puml`
