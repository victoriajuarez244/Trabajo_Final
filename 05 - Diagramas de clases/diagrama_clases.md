# Diagramas de clases

El modelo se presenta en tres diagramas, uno por capa. Todas las clases tienen atributos y métodos; las únicas sin métodos son las dos enumeraciones (`Categoria` y `Talle`), que solo definen valores permitidos. Los tipos de datos son los del [diccionario de datos](../07%20-%20Diccionario%20de%20datos/diccionario_de_datos.md).

## 1. Dominio

Las entidades del negocio: el producto del catálogo y el pedido con sus filas.

```plantuml
@startuml
title Diagrama de clases – Dominio
skinparam classAttributeIconSize 0

class Producto {
  - id : String
  - nombre : String
  - codigo : String
  - categoria : Categoria
  - precio : Number
  - imagenUrl : String
  - imagenPublicId : String
  - destacado : boolean
  - activo : boolean
  - createdAt : Date
  - updatedAt : Date
  + estaActivo() : boolean
  + esDestacado() : boolean
  + tienePrecio() : boolean
  + getPrecioFormateado() : String
  + getDescripcion() : String
}

class Pedido {
  - nombre : String
  - telefono : String
  - ciudad : String
  - direccion : String
  - comentarios : String
  - items : List<ItemPedido>
  + agregarItem(item : ItemPedido) : void
  + quitarItem(indice : int) : void
  + cantidadItems() : int
  + tieneProductos() : boolean
  + datosCompletos() : boolean
  + validar() : boolean
  + getComentarios() : String
}

class ItemPedido {
  - producto : String
  - talle : Talle
  - cantidad : int
  + tieneProducto() : boolean
  + getDescripcion() : String
}

enum Categoria {
  adultos
  ninos
  otros
}

enum Talle {
  XS
  S
  M
  L
  XL
  XXL
  Único
}

Producto -down-> Categoria : pertenece a
Pedido "1" *-down- "1..*" ItemPedido : contiene
ItemPedido -down-> Talle
ItemPedido .left.> Producto : referencia\n(nombre y código)
Producto -[hidden]right-> Pedido
@enduml
```

![Dominio](diagrama_clases_dominio.png)

| Clase | Responsabilidad | Métodos principales |
|---|---|---|
| `Producto` | Artículo del catálogo | `estaActivo()`, `esDestacado()`, `tienePrecio()`, `getPrecioFormateado()` (devuelve “Consultar” si no hay precio), `getDescripcion()` (devuelve “{nombre} ({código})”) |
| `Pedido` | Pedido armado en el formulario (no se guarda) | `agregarItem()`, `quitarItem()`, `cantidadItems()`, `tieneProductos()`, `datosCompletos()`, `validar()`, `getComentarios()` (devuelve “Ninguno” si está vacío) |
| `ItemPedido` | Una fila del pedido: producto, talle y cantidad | `tieneProducto()`, `getDescripcion()` |
| `Categoria` | Enumeración: adultos, ninos, otros | — |
| `Talle` | Enumeración: XS, S, M, L, XL, XXL, Único | — |

## 2. Backend (API)

```plantuml
@startuml
title Diagrama de clases – Backend (API)
skinparam classAttributeIconSize 0

class Server <<Express>> {
  - puerto : int
  - origenesPermitidos : List<String>
  + iniciar() : void
  + configurarCors() : void
  + conectarMongoDB() : void
  + health() : EstadoServidor
}

class ProductosRouter <<ruta /api/productos>> {
  - ruta : String
  - limiteBusqueda : int
  + listar(categoria : String, destacado : String) : List<Producto>
  + buscar(q : String) : List<Producto>
}

class ProductoModel <<Mongoose>> {
  - coleccion : String
  + buscarActivos(categoria : String, destacado : boolean) : List<Producto>
  + buscarPorNombre(q : String, limite : int) : List<Producto>
}

class CloudinaryUpload <<configuración>> {
  - carpeta : String
  - formatosPermitidos : List<String>
  - anchoMaximo : int
  - altoMaximo : int
  + configurar() : void
  + subirImagen(archivo : Archivo) : ImagenSubida
}

note bottom of CloudinaryUpload
  Devuelve imagenUrl e imagenPublicId,
  que se guardan en Producto.
  Quedó preparada; ninguna ruta la usa todavía.
end note

note right of ProductoModel
  buscarActivos: solo productos activos,
  del más nuevo al más antiguo.
  buscarPorNombre: coincidencia parcial,
  sin distinguir mayúsculas, solo activos.
end note

Server --> ProductosRouter : monta en /api/productos
ProductosRouter --> ProductoModel : consulta
CloudinaryUpload ..up.> ProductoModel : imagenUrl e imagenPublicId\nse guardan en el producto
@enduml
```

![Backend (API)](diagrama_clases_backend.png)

| Clase | Archivo | Responsabilidad |
|---|---|---|
| `Server` | `server.js` | Inicia el servidor, configura CORS, conecta con MongoDB y expone `/health` |
| `ProductosRouter` | `routes/productos.js` | Atiende `GET /api/productos` (listar) y `GET /api/productos/buscar` (buscar) |
| `ProductoModel` | `models/Producto.js` | Modelo de Mongoose: consulta los productos en la base |
| `CloudinaryUpload` | `cloudinaryUpload.js` | Configuración para alojar imágenes en Cloudinary; deja preparada la subida |

## 3. Frontend

```plantuml
@startuml
title Diagrama de clases – Frontend
skinparam classAttributeIconSize 0
top to bottom direction

class PaginaInicio <<index.js>> {
  - productos : List<Producto>
  + cargarDestacados() : void
  + mostrarProductos(productos : List<Producto>) : void
  + mostrarMensaje(texto : String) : void
}

class PaginaCatalogo <<adultos.js, niños.js, otros.js>> {
  - categoria : Categoria
  + cargarProductos() : void
  + mostrarProductos(productos : List<Producto>) : void
  + mostrarMensaje(texto : String) : void
}

class FormularioPedido <<contacto.js>> {
  - pedido : Pedido
  - productosDisponibles : List<Producto>
  - contadorItems : int
  + cargarOpcionesProductos() : void
  + agregarProducto() : void
  + quitarProducto(id : int) : void
  + leerFormulario() : Pedido
  + enviarPedido() : void
  + mostrarAlerta(texto : String) : void
}

class WhatsAppService {
  - numeroContacto : String
  + armarMensajeConsulta(producto : Producto) : String
  + armarMensajePedido(pedido : Pedido) : String
  + abrirChat(mensaje : String) : void
}

class ApiProductos <<script.js>> {
  - urlBase : String
  + obtenerDestacados() : List<Producto>
  + obtenerPorCategoria(categoria : Categoria) : List<Producto>
  + obtenerTodos() : List<Producto>
  + buscar(q : String) : List<Producto>
}

class Buscador <<script.js>> {
  - textoBusqueda : String
  - minimoCaracteres : int
  - esperaMs : int
  - resultados : List<Producto>
  + abrirBuscador() : void
  + cerrarBuscador() : void
  + alEscribir(texto : String) : void
  + buscar(q : String) : void
  + mostrarResultados(productos : List<Producto>) : void
  + mostrarMensaje(texto : String) : void
}

class MenuNavegacion <<script.js>> {
  - abierto : boolean
  + abrirMenu() : void
  + cerrarMenu() : void
}

note bottom of Buscador
  Al elegir un resultado se abre
  la página de la categoría del producto.
end note

note bottom of WhatsAppService
  En el código, el enlace de consulta se arma al
  mostrar cada tarjeta y el pedido en contacto.js.
end note

PaginaInicio -down-> ApiProductos : obtenerDestacados()
PaginaCatalogo -down-> ApiProductos : obtenerPorCategoria()
FormularioPedido -down-> ApiProductos : obtenerTodos()
Buscador -up-> ApiProductos : buscar(q)
PaginaInicio ..> WhatsAppService : consulta
PaginaCatalogo ..> WhatsAppService : consulta
FormularioPedido ..> WhatsAppService : pedido
WhatsAppService -[hidden]right-> ApiProductos
Buscador -[hidden]right-> MenuNavegacion
@enduml
```

![Frontend](diagrama_clases_frontend.png)

| Clase | Archivo | Responsabilidad |
|---|---|---|
| `PaginaInicio` | `index.js` | Carga y muestra los productos destacados |
| `PaginaCatalogo` | `adultos.js`, `niños.js`, `otros.js` | Carga y muestra el catálogo de una categoría |
| `FormularioPedido` | `contacto.js` | Arma el pedido (agregar y quitar productos), lo valida y lo envía |
| `ApiProductos` | `script.js` (`API_URL`) | Consulta la API de productos |
| `Buscador` | `script.js` | Búsqueda por nombre con espera de 300 ms y mínimo de 2 caracteres |
| `MenuNavegacion` | `script.js` | Abre y cierra el menú lateral |
| `WhatsAppService` | (repartido en los módulos) | Arma los mensajes de consulta y de pedido y abre WhatsApp |

> Las clases de diseño agrupan funciones que en el código están dentro de cada archivo `.js`. `WhatsAppService` y `ApiProductos` reúnen lógica que hoy está repartida en los módulos de cada página.
