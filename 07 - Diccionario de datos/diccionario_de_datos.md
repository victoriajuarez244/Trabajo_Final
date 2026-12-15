# Diccionario de datos – Camisetas Premium

Describe los datos que maneja el sistema: los que se guardan en la base (Producto), los que el cliente ingresa en el
formulario de pedido (Pedido e ItemPedido), los valores permitidos (dominios) y los datos que devuelve la API.
Los ejemplos son ilustrativos.

## 1. Producto (se guarda en MongoDB)

| Campo | Tipo | Obligatorio | Único | Valor por defecto | Descripción | Ejemplo |
|---|---|---|---|---|---|---|
| `_id` | Identificador (ObjectId) | Sí (automático) | Sí | — | Identificador interno del producto | `65f1c2a9e4b0a1b2c3d4e5f6` |
| `nombre` | Texto | Sí | No | — | Nombre del producto. Se guardan sin espacios al inicio y al final | `Camiseta Titular 2026` |
| `codigo` | Texto | Sí | **Sí** | — | Código del producto. Sin espacios al inicio y al final | `VX-A01` |
| `categoria` | Texto (lista cerrada) | Sí | No | — | Categoría del producto. Ver dominio “Categoría” | `adultos` |
| `precio` | Número decimal, mayor o igual a 0 | No | No | — | Precio en pesos argentinos. Si no tiene, se muestra “Consultar” | `45000` |
| `imagenUrl` | Texto (URL) | Sí | No | — | Dirección de la imagen alojada en Cloudinary | `https://res.cloudinary.com/.../camiseta.jpg` |
| `imagenPublicId` | Texto | No | No | — | Identificador de la imagen en Cloudinary | `camisetas-premium/abc123` |
| `destacado` | Booleano | No | No | `false` | Indica si aparece en la página de inicio | `true` |
| `activo` | Booleano | No | No | `true` | Indica si el producto está dado de alta. Los inactivos no se muestran | `true` |
| `createdAt` | Fecha y hora | Sí (automático) | No | Fecha de creación | Fecha en que se cargó el producto | `2026-03-10T14:30:00Z` |
| `updatedAt` | Fecha y hora | Sí (automático) | No | Fecha de creación | Fecha de la última modificación | `2026-03-12T09:05:00Z` |

## 2. Pedido (datos del formulario; no se guarda)

El pedido se arma en el formulario de “Contacto” y se envía por WhatsApp. El sistema no lo almacena.

| Campo | Tipo | Obligatorio | Descripción | Ejemplo |
|---|---|---|---|---|
| `nombre` | Texto | Sí | Nombre completo del cliente | `Ana Pérez` |
| `telefono` | Teléfono (texto) | Sí | WhatsApp o teléfono del cliente | `341 300-5198` |
| `ciudad` | Texto | Sí | Provincia y ciudad de entrega | `Rosario, Santa Fe` |
| `direccion` | Texto | Sí | Dirección de entrega | `Calle 123, piso 2` |
| `comentarios` | Texto largo | No | Aclaraciones del cliente. Si queda vacío se informa “Ninguno” | `Colores, dudas, combinaciones...` |
| `items` | Lista de ItemPedido | Sí (al menos 1) | Productos que se piden | — |

## 3. ItemPedido (una fila del pedido)

| Campo | Tipo | Obligatorio | Valores / formato | Valor por defecto | Descripción | Ejemplo |
|---|---|---|---|---|---|---|
| `producto` | Texto | Sí | `{nombre} ({código})` o `Otro` | — | Producto elegido de la lista del catálogo. “Otro” se especifica en los comentarios | `Camiseta Titular 2026 (VX-A01)` |
| `talle` | Texto (lista cerrada) | Sí | Ver dominio “Talle” | `M` | Talle pedido | `L` |
| `cantidad` | Número entero | Sí | Mayor o igual a 1 | `1` | Unidades pedidas | `2` |

## 4. Dominios (valores permitidos)

**Categoría**

| Valor guardado | Se muestra como | Página |
|---|---|---|
| `adultos` | Adultos | Adultos |
| `ninos` | Niños | Niños |
| `otros` | Otros | Otros |

**Talle:** `XS`, `S`, `M` (por defecto), `L`, `XL`, `XXL`, `Único`.

## 5. Datos que devuelve la API

| Respuesta | Tipo | Contenido | Cuándo |
|---|---|---|---|
| Lista de productos | `Lista<Producto>` | Productos activos (con todos los campos de Producto) | Consulta del catálogo, destacados y búsqueda |
| Lista vacía | `Lista<Producto>` (sin elementos) | `[]` | Búsqueda con menos de 2 caracteres |
| Estado del servidor | Objeto `{ status: Texto }` | `{ "status": "ok" }` | Chequeo de disponibilidad |
| Error | Objeto `{ error: Texto }` | Mensaje de error (código HTTP 500) | Falla la consulta |

**Parámetros de consulta**

| Parámetro | Tipo | Obligatorio | Valores | Usado en |
|---|---|---|---|---|
| `categoria` | Texto | No | `adultos`, `ninos`, `otros` | Listado de productos |
| `destacado` | Booleano (texto `true`) | No | `true` | Listado de productos |
| `q` | Texto | Sí (en la búsqueda) | 2 caracteres o más | Búsqueda por nombre |

## 6. Mensajes enviados por WhatsApp

| Mensaje | Parámetros | Formato |
|---|---|---|
| Consulta de producto | `nombre`, `codigo` | `Hola! Quiero consultar por {nombre} ({codigo})` |
| Pedido | `nombre`, `telefono`, `ciudad`, `direccion`, `items`, `comentarios` | Título “NUEVO PEDIDO - Camisetas Premium”, datos del cliente, lista numerada de productos (`{producto} \| Talle: {talle} \| Cantidad: {cantidad}`) y comentarios |

## 7. Datos de configuración (no se guardan en la base)

| Dato | Tipo | Descripción |
|---|---|---|
| `PORT` | Número | Puerto del servidor |
| `MONGODB_URI` | Texto | Dirección de conexión a MongoDB |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Texto | Credenciales de Cloudinary |
| `API_URL` | Texto (URL) | Dirección de la API que usa el sitio |
| Número de contacto | Texto | Número de WhatsApp del comercio |

## 8. Tipos auxiliares de los diagramas

Tipos que aparecen en los diagramas de clases y de secuencia y que no son datos propios del negocio.

| Tipo | Definición | Dónde se usa |
|---|---|---|
| `EstadoServidor` | Objeto `{ status: Texto }` (ver sección 5) | `Server.health()` |
| `Archivo` | Imagen a subir a Cloudinary (formatos jpg, jpeg, png o webp) | `CloudinaryUpload.subirImagen()` |
| `ImagenSubida` | Objeto `{ imagenUrl: Texto (URL), imagenPublicId: Texto }` | `CloudinaryUpload.subirImagen()` |
| `Lista<T>` | Secuencia de elementos de tipo `T` | Respuestas de la API y del sistema |
| `Pantalla` | Vista que el sistema muestra al cliente | Diagramas de secuencia de sistema |
| `Entero` | Número entero | Cantidad de `ItemPedido` |

**Nota:** el identificador `_id` de la base se representa como `id` en el diagrama de clases del dominio.
