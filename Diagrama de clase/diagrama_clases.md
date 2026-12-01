# Diagramas de clases

## Backend (API)

```plantuml
@startuml
title Diagrama de clases – Backend (API)
skinparam classAttributeIconSize 0

class Producto <<modelo Mongoose>> {
  - nombre : String
  - codigo : String {unique}
  - categoria : String
  - imagenUrl : String
  - imagenPublicId : String
  - destacado : boolean = false
  - activo : boolean = true
  - createdAt : Date
  - updatedAt : Date
}

class ProductosRouter <<ruta /api/productos>> {
  + listar(categoria, destacado) : List<Producto>
  + buscar(q) : List<Producto>
}

class Server <<Express>> {
  - PORT : int
  + health() : estado
  + conectarMongoDB()
}

class CloudinaryUpload <<configuración>> {
  - folder : "camisetas-premium"
  - formatos : jpg, jpeg, png, webp
}

note right of Producto
  categoria: adultos | ninos | otros
end note

Server --> ProductosRouter : monta en /api/productos
ProductosRouter ..> Producto : consulta (solo activos)
Producto ..> CloudinaryUpload : imagenUrl apunta a imagen alojada
@enduml
```

![Backend (API)](diagrama_clases_backend.png)

## Frontend (módulos JavaScript)

```plantuml
@startuml
title Diagrama de clases – Frontend (módulos JavaScript)
skinparam classAttributeIconSize 0

class "script.js" as Script <<módulo común>> {
  - API_URL : String
  + abrirMenu()
  + cerrarMenu()
  + iniciarBuscador()
  + abrirBuscador()
  + cerrarBuscador()
  + buscar(q : String)
}

class "index.js" as Index <<módulo>> {
  + cargarDestacados()
}

class "adultos.js / niños.js / otros.js" as Catalogo <<módulo>> {
  + cargarProductos()
}

class "contacto.js" as Contacto <<módulo>> {
  - API_WA : String
  - productos : List
  - contadorItems : int
  + cargarOpcionesProductos()
  + agregarProducto()
  + quitarProducto(id : int)
  + enviarPedido(e : Event)
}

class "API de productos" as API <<Render>> {
  GET /api/productos
  GET /api/productos/buscar
}

class WhatsApp <<wa.me>>

Index ..> Script
Catalogo ..> Script
Contacto ..> Script
Script ..> API : GET buscar
Index ..> API : GET
Catalogo ..> API : GET
Contacto ..> API : GET
Index ..> WhatsApp : consulta
Catalogo ..> WhatsApp : consulta
Contacto ..> WhatsApp : enviarPedido()
@enduml
```

![Frontend (módulos JavaScript)](diagrama_clases_frontend.png)

