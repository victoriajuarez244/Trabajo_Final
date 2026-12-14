# Especificación técnica

## 1. Arquitectura

El sistema se divide en dos aplicaciones publicadas en Render:

| Parte | Descripción | Dirección |
|---|---|---|
| Frontend | Sitio estático (HTML, CSS y JavaScript) | https://camisetaspremium.onrender.com |
| Backend | API REST con Node.js y Express | https://camisetaspremium-api.onrender.com |
| Base de datos | MongoDB, accedida con Mongoose | — |
| Imágenes | Cloudinary (la base guarda la URL) | — |
| Mensajería | WhatsApp (`wa.me`) para consultas y pedidos | — |

## 2. Tecnologías

| Capa | Tecnologías |
|---|---|
| Frontend | HTML5, CSS3, JavaScript, Material Symbols (íconos) |
| Backend | Node.js, Express 4, Mongoose 8, CORS, dotenv |
| Imágenes | Cloudinary, Multer, multer-storage-cloudinary |
| Desarrollo | Nodemon |
| Despliegue | Render |

## 3. Estructura del frontend

| Archivo | Función |
|---|---|
| `index.html` / `js/index.js` | Página de inicio y productos destacados |
| `htmls/adultos.html` / `js/adultos.js` | Catálogo de adultos |
| `htmls/niños.html` / `js/niños.js` | Catálogo de niños |
| `htmls/otros.html` / `js/otros.js` | Catálogo de otros productos |
| `htmls/contacto.html` / `js/contacto.js` | Contacto y formulario de pedido |
| `js/script.js` | Menú lateral, buscador y dirección de la API (común a todas las páginas) |

## 4. Endpoints de la API

| Método | Ruta | Parámetros | Respuesta |
|---|---|---|---|
| GET | `/api/productos` | `categoria` (opcional: `adultos`, `ninos`, `otros`), `destacado` (opcional) | Lista de productos activos, del más nuevo al más antiguo |
| GET | `/api/productos/buscar` | `q` (texto, mínimo 2 caracteres) | Hasta 6 productos activos cuyo nombre contiene `q` (sin distinguir mayúsculas). Si `q` es más corto, devuelve lista vacía |
| GET | `/health` | — | `{ "status": "ok" }` para verificar que el servidor está activo |

**Errores:** si falla la consulta, la API responde con código 500 y un mensaje de error.

**CORS:** solo se aceptan peticiones `GET` desde el sitio publicado y desde los orígenes de desarrollo local.

## 5. Modelo de datos: Producto

El detalle completo de los datos está en el [diccionario de datos](../07%20-%20Diccionario%20de%20datos/diccionario_de_datos.md).

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `nombre` | Texto | Sí | Nombre del producto |
| `codigo` | Texto | Sí, único | Código del producto |
| `categoria` | Texto | Sí | `adultos`, `ninos` u `otros` |
| `precio` | Número | No | Precio en pesos argentinos (mayor o igual a 0). Si falta, se muestra “Consultar” |
| `imagenUrl` | Texto | Sí | URL de la imagen en Cloudinary |
| `imagenPublicId` | Texto | No | Identificador de la imagen en Cloudinary |
| `destacado` | Booleano | No (por defecto `false`) | Si aparece en el inicio |
| `activo` | Booleano | No (por defecto `true`) | Si está dado de alta; los inactivos no se muestran |
| `createdAt`, `updatedAt` | Fecha | Automático | Fechas de creación y modificación |

## 6. Variables de entorno

Las claves y direcciones de conexión se guardan fuera del código (archivo `.env`):

| Variable | Uso |
|---|---|
| `PORT` | Puerto del servidor (por defecto 3000) |
| `MONGODB_URI` | Dirección de conexión a MongoDB |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Credenciales de Cloudinary |

## 7. Formato del mensaje de WhatsApp

**Consulta de producto:** `Hola! Quiero consultar por {nombre} ({código})`

**Pedido:** mensaje con el título “NUEVO PEDIDO - Camisetas Premium”, los datos del cliente (nombre, teléfono, ciudad, dirección), la lista de productos con talle y cantidad, y los comentarios.
