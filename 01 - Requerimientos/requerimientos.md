# Requerimientos – Camisetas Premium

## Requerimientos funcionales

**Requerimiento 1 – “Mostrar productos destacados”**
La página de inicio muestra los productos marcados como destacados.

**Requerimiento 2 – “Listar productos por categoría”**
El sistema muestra el catálogo separado en adultos, niños y otros.

**Requerimiento 3 – “Mostrar solo productos activos”**
Los productos dados de baja no aparecen en el catálogo ni en la búsqueda.

**Requerimiento 4 – “Mostrar información del producto”**
Cada producto se presenta con imagen, nombre, código y precio.

**Requerimiento 5 – “Buscar productos por nombre”**
El cliente busca desde el buscador, desde 2 caracteres, y ve hasta 6 resultados.

**Requerimiento 6 – “Consultar producto por WhatsApp”**
Cada producto tiene un botón que abre WhatsApp con un mensaje preparado con su nombre y código.

**Requerimiento 7 – “Armar pedido con varios productos”**
El cliente puede agregar al formulario todos los productos que quiera.

**Requerimiento 8 – “Seleccionar talle y cantidad”**
Para cada producto del pedido se elige talle y cantidad.

**Requerimiento 9 – “Quitar productos del pedido”**
El cliente puede eliminar un producto agregado, siempre que quede al menos uno.

**Requerimiento 10 – “Validar datos del pedido”**
El sistema exige nombre, teléfono, provincia/ciudad, dirección y al menos un producto elegido antes de enviar.

**Requerimiento 11 – “Enviar pedido por WhatsApp”**
El sistema arma un mensaje con los datos del cliente y los productos, y abre WhatsApp para enviarlo.

**Requerimiento 12 – “Mostrar información de contacto”**
La sección de contacto ofrece WhatsApp, Instagram e información de envíos.

**Requerimiento 13 – “Navegar entre secciones”**
El sitio ofrece menú de navegación a inicio, adultos, niños, otros y contacto.

**Requerimiento 14 – “Informar estados de carga y error”**
El sistema muestra mensajes mientras carga los productos, cuando no hay resultados y cuando ocurre un error.

## Requerimientos no funcionales

**Requerimiento 15 – “Diseño adaptable (responsive)”**
El sitio se adapta a computadora y celular, con menú lateral en pantallas chicas.

**Requerimiento 16 – “Protección de credenciales”**
Las claves y direcciones de conexión se guardan en variables de entorno, fuera del código.

**Requerimiento 17 – “Control de orígenes de la API”**
La API solo acepta peticiones de navegador desde los sitios autorizados (CORS).

**Requerimiento 18 – “Monitoreo de disponibilidad”**
El servidor expone una ruta de chequeo de salud para verificar que está activo.

**Requerimiento 19 – “Rendimiento”**
Se usa carga diferida de imágenes y espera antes de buscar (300 ms) para evitar consultas innecesarias.

**Requerimiento 20 – “Persistencia de datos”**
Los productos se almacenan en una base de datos MongoDB.

**Requerimiento 21 – “Almacenamiento de imágenes en la nube”**
Las imágenes de los productos se alojan en un servicio externo (Cloudinary) y la base guarda su URL.

**Requerimiento 22 – “Despliegue en la nube”**
El frontend y el backend se publican en Render.

**Requerimiento 23 – “Compatibilidad con navegadores”**
El sitio funciona en las dos últimas versiones estables de Google Chrome, Mozilla Firefox, Microsoft Edge y Safari, en computadora y en celular (Android e iOS).

## Trazabilidad: casos de uso → requerimientos

| Caso de uso | Requerimientos |
|---|---|
| CU-01 Ver productos destacados | R1, R3, R4, R14 |
| CU-02 Ver catálogo por categoría | R2, R3, R4, R13, R14 |
| CU-03 Buscar producto | R3, R4, R5, R14 |
| CU-04 Consultar producto por WhatsApp | R6 |
| CU-05 Ver información de contacto | R12, R13 |
| CU-06 Hacer pedido | R7–R11 |
| CU-07 Agregar producto al pedido (include) | R7, R8, R9 |
| CU-08 Validar datos del pedido (include) | R10 |
| CU-09 Enviar pedido por WhatsApp (include) | R11 |

## Trazabilidad: requerimientos no funcionales

| Requerimiento | Dónde se refleja |
|---|---|
| R15, R23 | Características del sitio web (frontend) y navegadores compatibles |
| R19 | Diagramas de secuencia y actividad de CU-03 Buscar producto (espera de 300 ms) y de catálogo (carga diferida de imágenes) |
| R20, R21 | Diagramas de secuencia (API consulta MongoDB) y diagrama de clases (`imagenUrl` guarda la URL de Cloudinary) |
| R16, R17, R18, R22 | Aspectos de configuración y despliegue del backend; no requieren diagrama |

## Documentos relacionados

- Reglas de negocio: [`02 - Reglas de negocio`](../02%20-%20Reglas%20de%20negocio/reglas_de_negocio.md)
- Diccionario de datos: [`07 - Diccionario de datos`](../07%20-%20Diccionario%20de%20datos/diccionario_de_datos.md)
