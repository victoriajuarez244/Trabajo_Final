# Diagramas de secuencia

Cada caso de uso se presenta en dos niveles:

- **Secuencia de sistema:** muestra solo al actor y al sistema como una caja negra. No incluye eventos del navegador, rutas ni nombres de archivos. Cada respuesta del sistema indica el tipo de dato que devuelve.
- **Secuencia de diseño:** muestra los objetos que colaboran dentro del sistema, con las clases y los métodos de los [diagramas de clases](../05%20-%20Diagramas%20de%20clases/diagrama_clases.md).

**Tipos de dato de las respuestas** (los de producto y pedido son los del [diccionario de datos](../07%20-%20Diccionario%20de%20datos/diccionario_de_datos.md)):

| Tipo | Significado |
|---|---|
| `Texto` | Mensaje o cadena de caracteres |
| `Pantalla` | Vista que el sistema muestra al actor |
| `Lista<Producto>` | Productos activos devueltos para mostrar |
| `Categoria`, `Talle` | Valores permitidos de las enumeraciones |
| `ItemPedido`, `Pedido` | Una fila del pedido y el pedido completo |
| `Entero` | Número entero (cantidad) |

Los casos de uso CU-07 (Agregar producto al pedido), CU-08 (Validar datos del pedido) y CU-09 (Enviar pedido por WhatsApp) son `include` de CU-06 y se muestran dentro de sus diagramas, en las etapas de armado, validación y envío.

## CU-01 Ver productos destacados

### Secuencia de sistema

```plantuml
@startuml
title CU-01 Ver productos destacados – Secuencia de sistema
actor Cliente
participant "Sistema\nCamisetas Premium" as Sistema

Cliente -> Sistema ++ : Ingresa al sitio
activate Cliente
Sistema --> Cliente : Cargando productos... : Texto
alt se obtienen los productos
  alt hay productos destacados
    Sistema --> Cliente : Productos destacados y activos (más nuevos primero) con imagen,\nnombre, código, precio y botón Consultar por WhatsApp : Lista<Producto>
  else no hay productos destacados
    Sistema --> Cliente : No hay productos destacados. : Texto
  end
else error / no se pueden obtener los productos
  Sistema --> Cliente : Error al cargar productos. : Texto
end
deactivate Sistema
deactivate Cliente
@enduml
```

![CU-01 Ver productos destacados – Secuencia de sistema](secuencia_sistema_cu_01_ver_productos_destacados.png)

### Secuencia de diseño

```plantuml
@startuml
title CU-01 Ver productos destacados – Secuencia de diseño
actor Cliente
participant ":PaginaInicio" as PI
participant ":ApiProductos" as API
participant ":ProductosRouter" as RT
participant ":ProductoModel" as PM
database "MongoDB" as DB
participant ":Producto" as P
participant ":WhatsAppService" as WS

Cliente -> PI ++ : cargarDestacados()
PI -> PI ++ : mostrarMensaje(Cargando productos...)
deactivate PI
PI -> API ++ : obtenerDestacados()
alt la API responde
  API -> RT ++ : listar(categoria = null, destacado = true)
  RT -> PM ++ : buscarActivos(categoria = null, destacado = true)
  PM -> DB ++ : buscar productos activos y destacados\n(más nuevos primero)
  DB --> PM : productos
  deactivate DB
  PM --> RT : List<Producto>
  deactivate PM
  RT --> API : List<Producto>
  deactivate RT
  API --> PI : List<Producto>
  deactivate API
  alt hay productos
    PI -> PI ++ : mostrarProductos(productos)
    deactivate PI
    loop por cada producto
      PI -> P ++ : getPrecioFormateado()
      P --> PI : String
      deactivate P
      PI -> WS ++ : armarMensajeConsulta(producto)
      WS --> PI : String
      deactivate WS
    end
  else no hay productos
    PI -> PI ++ : mostrarMensaje(No hay productos destacados.)
    deactivate PI
  end
else error / la API no responde
  PI -> PI ++ : mostrarMensaje(Error al cargar productos.)
  deactivate PI
end
deactivate PI
@enduml
```

![CU-01 Ver productos destacados – Secuencia de diseño](secuencia_diseno_cu_01_ver_productos_destacados.png)

## CU-02 Ver catálogo por categoría

### Secuencia de sistema

```plantuml
@startuml
title CU-02 Ver catálogo por categoría – Secuencia de sistema
actor Cliente
participant "Sistema\nCamisetas Premium" as Sistema

Cliente -> Sistema ++ : Selecciona Adultos, Niños u Otros en el menú (categoría : Categoria)
activate Cliente
Sistema --> Cliente : Cargando productos... : Texto
alt se obtienen los productos
  alt hay productos en la categoría
    Sistema --> Cliente : Productos activos de la categoría con imagen, nombre,\ncódigo, precio y botón Consultar por WhatsApp : Lista<Producto>
  else la categoría está vacía
    Sistema --> Cliente : No hay productos disponibles. : Texto
  end
else error / no se pueden obtener los productos
  Sistema --> Cliente : Error al cargar productos. : Texto
end
deactivate Sistema
deactivate Cliente
@enduml
```

![CU-02 Ver catálogo por categoría – Secuencia de sistema](secuencia_sistema_cu_02_ver_catalogo_categoria.png)

### Secuencia de diseño

```plantuml
@startuml
title CU-02 Ver catálogo por categoría – Secuencia de diseño
actor Cliente
participant ":PaginaCatalogo" as PC
participant ":ApiProductos" as API
participant ":ProductosRouter" as RT
participant ":ProductoModel" as PM
database "MongoDB" as DB
participant ":Producto" as P
participant ":WhatsAppService" as WS

Cliente -> PC ++ : cargarProductos()
PC -> PC ++ : mostrarMensaje(Cargando productos...)
deactivate PC
PC -> API ++ : obtenerPorCategoria(categoria)
alt la API responde
  API -> RT ++ : listar(categoria, destacado = null)
  RT -> PM ++ : buscarActivos(categoria, destacado = null)
  PM -> DB ++ : buscar productos activos de la categoría\n(más nuevos primero)
  DB --> PM : productos
  deactivate DB
  PM --> RT : List<Producto>
  deactivate PM
  RT --> API : List<Producto>
  deactivate RT
  API --> PC : List<Producto>
  deactivate API
  alt hay productos
    PC -> PC ++ : mostrarProductos(productos)
    deactivate PC
    loop por cada producto
      PC -> P ++ : getPrecioFormateado()
      P --> PC : String
      deactivate P
      PC -> WS ++ : armarMensajeConsulta(producto)
      WS --> PC : String
      deactivate WS
    end
  else categoría vacía
    PC -> PC ++ : mostrarMensaje(No hay productos disponibles.)
    deactivate PC
  end
else error / la API no responde
  PC -> PC ++ : mostrarMensaje(Error al cargar productos.)
  deactivate PC
end
deactivate PC
@enduml
```

![CU-02 Ver catálogo por categoría – Secuencia de diseño](secuencia_diseno_cu_02_ver_catalogo_categoria.png)

## CU-03 Buscar producto

### Secuencia de sistema

```plantuml
@startuml
title CU-03 Buscar producto – Secuencia de sistema
actor Cliente
participant "Sistema\nCamisetas Premium" as Sistema

Cliente -> Sistema ++ : Selecciona el ícono de búsqueda
activate Cliente
Sistema --> Cliente : Buscador abierto : Pantalla
deactivate Sistema
deactivate Cliente
Cliente -> Sistema ++ : Escribe el nombre del producto (texto : Texto)
activate Cliente
alt el texto tiene menos de 2 caracteres
  Sistema --> Cliente : Resultados ocultos (no busca) : Pantalla
else el texto tiene 2 o más caracteres
  note over Sistema : Espera 300 ms desde la última tecla
  Sistema --> Cliente : Buscando... : Texto
  alt se obtienen los resultados
    alt hay coincidencias
      Sistema --> Cliente : Hasta 6 productos activos (imagen, nombre, precio · código) : Lista<Producto>
      Cliente -> Sistema ++ : Elige un resultado
      activate Cliente
      Sistema --> Cliente : Página de la categoría del producto : Pantalla
      deactivate Sistema
      deactivate Cliente
    else sin coincidencias
      Sistema --> Cliente : No se encontraron productos : Texto
    end
  else error
    Sistema --> Cliente : Error al buscar : Texto
  end
end
deactivate Sistema
deactivate Cliente
@enduml
```

![CU-03 Buscar producto – Secuencia de sistema](secuencia_sistema_cu_03_buscar_producto.png)

### Secuencia de diseño

```plantuml
@startuml
title CU-03 Buscar producto – Secuencia de diseño
actor Cliente
participant ":Buscador" as B
participant ":ApiProductos" as API
participant ":ProductosRouter" as RT
participant ":ProductoModel" as PM
database "MongoDB" as DB
participant ":Producto" as P

Cliente -> B ++ : abrirBuscador()
deactivate B
Cliente -> B ++ : alEscribir(texto)
B -> B ++ : q = texto sin espacios al inicio y al final\n(reinicia la espera anterior)
deactivate B
alt q tiene menos de minimoCaracteres (2)
  B -> B ++ : mostrarResultados([])
  deactivate B
  note right of B : oculta los resultados; no busca
else q tiene 2 o más caracteres
  B -> B ++ : espera esperaMs (300 ms)
  deactivate B
  B -> B ++ : buscar(q)
  B -> B ++ : mostrarMensaje(Buscando...)
  deactivate B
  B -> API ++ : buscar(q)
  alt la API responde
    API -> RT ++ : buscar(q)
    RT -> PM ++ : buscarPorNombre(q, limiteBusqueda = 6)
    PM -> DB ++ : buscar productos activos cuyo nombre contiene q\n(sin distinguir mayúsculas), máximo 6
    DB --> PM : coincidencias
    deactivate DB
    PM --> RT : List<Producto>
    deactivate PM
    RT --> API : List<Producto>
    deactivate RT
    API --> B : List<Producto>
    deactivate API
    alt hay coincidencias
      B -> B ++ : mostrarResultados(productos)
      deactivate B
      loop por cada resultado
        B -> P ++ : getPrecioFormateado()
        P --> B : String
        deactivate P
      end
      Cliente -> B ++ : elige un resultado
      activate Cliente
      B --> Cliente : abre la página de la categoría del producto
      deactivate B
      deactivate Cliente
    else sin coincidencias
      B -> B ++ : mostrarMensaje(No se encontraron productos)
      deactivate B
    end
  else error
    B -> B ++ : mostrarMensaje(Error al buscar)
    deactivate B
  end
  deactivate B
end
deactivate B
@enduml
```

![CU-03 Buscar producto – Secuencia de diseño](secuencia_diseno_cu_03_buscar_producto.png)

## CU-04 Consultar producto por WhatsApp

### Secuencia de sistema

```plantuml
@startuml
title CU-04 Consultar producto por WhatsApp – Secuencia de sistema
actor Cliente
participant "Sistema\nCamisetas Premium" as Sistema
actor WhatsApp

Cliente -> Sistema ++ : Selecciona Consultar por WhatsApp en un producto
activate Cliente
Sistema -> WhatsApp ++ : Mensaje de consulta\nHola! Quiero consultar por {nombre} ({código}) : Texto
alt el cliente tiene la aplicación instalada
  WhatsApp --> Cliente : Chat abierto en la aplicación con el mensaje prearmado : Pantalla
else el cliente no tiene la aplicación
  WhatsApp --> Cliente : Chat abierto en WhatsApp Web con el mensaje prearmado : Pantalla
end
deactivate WhatsApp
deactivate Sistema
deactivate Cliente
Cliente -> WhatsApp ++ : Envía la consulta (mensaje : Texto)
deactivate WhatsApp
@enduml
```

![CU-04 Consultar producto por WhatsApp – Secuencia de sistema](secuencia_sistema_cu_04_consultar_producto_whatsapp.png)

### Secuencia de diseño

```plantuml
@startuml
title CU-04 Consultar producto por WhatsApp – Secuencia de diseño
actor Cliente
participant ":PaginaInicio /\n:PaginaCatalogo" as PG
participant ":WhatsAppService" as WS
participant ":Producto" as P
actor "WhatsApp\n(wa.me)" as WA

Cliente -> PG ++ : selecciona Consultar por WhatsApp en un producto
activate Cliente
PG -> WS ++ : armarMensajeConsulta(producto)
WS -> P ++ : getDescripcion()
P --> WS : String
deactivate P
note right of P : {nombre} ({código})
WS --> PG : String
deactivate WS
PG -> WS ++ : abrirChat(mensaje)
WS -> WA ++ : abre wa.me/5493413005198?text=mensaje\nHola! Quiero consultar por {nombre} ({código})
alt tiene la aplicación instalada
  WA --> Cliente : abre WhatsApp con el mensaje prearmado
else sin aplicación
  WA --> Cliente : abre WhatsApp Web con el mensaje prearmado
end
deactivate WA
deactivate WS
deactivate PG
deactivate Cliente
Cliente -> WA ++ : envía la consulta
deactivate WA
@enduml
```

![CU-04 Consultar producto por WhatsApp – Secuencia de diseño](secuencia_diseno_cu_04_consultar_producto_whatsapp.png)

## CU-05 Ver información de contacto

### Secuencia de sistema

```plantuml
@startuml
title CU-05 Ver información de contacto – Secuencia de sistema
actor Cliente
participant "Sistema\nCamisetas Premium" as Sistema

Cliente -> Sistema ++ : Selecciona Contacto en el menú
activate Cliente
Sistema --> Cliente : Tarjetas de WhatsApp, Instagram y Envíos seguros : Pantalla
Sistema --> Cliente : Formulario Hacer un pedido : Pantalla
deactivate Sistema
deactivate Cliente
opt el cliente selecciona Hacer pedido en Envíos seguros
  Cliente -> Sistema ++ : Selecciona Hacer pedido
  activate Cliente
  Sistema --> Cliente : Página desplazada hasta el formulario : Pantalla
  deactivate Sistema
  deactivate Cliente
end
@enduml
```

![CU-05 Ver información de contacto – Secuencia de sistema](secuencia_sistema_cu_05_ver_informacion_contacto.png)

### Secuencia de diseño

```plantuml
@startuml
title CU-05 Ver información de contacto – Secuencia de diseño
actor Cliente
participant ":MenuNavegacion" as M
participant ":FormularioPedido\n(página Contacto)" as F

opt pantalla chica (menú lateral)
  Cliente -> M ++ : abrirMenu()
  deactivate M
end
Cliente -> M ++ : selecciona Contacto
activate Cliente
opt pantalla chica (menú lateral)
  M -> M ++ : cerrarMenu()
  deactivate M
end
M -> F ++ : abre la página Contacto
deactivate M
F --> Cliente : muestra ATENCIÓN PERSONALIZADA y las tarjetas\nde WhatsApp, Instagram y Envíos seguros
F --> Cliente : muestra el formulario Hacer un pedido
deactivate F
deactivate Cliente
opt selecciona Hacer pedido en Envíos seguros
  Cliente -> F ++ : enlace al formulario
  activate Cliente
  F --> Cliente : desplaza la página hasta el formulario
  deactivate F
  deactivate Cliente
end
@enduml
```

![CU-05 Ver información de contacto – Secuencia de diseño](secuencia_diseno_cu_05_ver_informacion_contacto.png)

## CU-06 Hacer pedido

### Secuencia de sistema

```plantuml
@startuml
title CU-06 Hacer pedido – Secuencia de sistema
actor Cliente
participant "Sistema\nCamisetas Premium" as Sistema
actor WhatsApp

== Al abrir el formulario ==
Cliente -> Sistema ++ : Abre la sección Contacto
activate Cliente
alt se obtienen los productos del catálogo
  Sistema --> Cliente : Formulario con una fila de producto y la lista de productos activos : Pantalla
else error
  Sistema --> Cliente : Formulario con una fila de producto (solo la opción Otro) : Pantalla
end
deactivate Sistema
deactivate Cliente

== Armado del pedido ==
Cliente -> Sistema ++ : Completa nombre, teléfono, ciudad, dirección y comentarios (datos : Texto)
deactivate Sistema
loop por cada producto
  Cliente -> Sistema ++ : Elige producto, talle y cantidad (producto : Texto, talle : Talle, cantidad : Entero)
  activate Cliente
  Sistema --> Cliente : Fila del pedido actualizada : ItemPedido
  deactivate Sistema
  deactivate Cliente
  opt agregar otro producto
    Cliente -> Sistema ++ : Selecciona Agregar producto
    activate Cliente
    Sistema --> Cliente : Nueva fila de producto : ItemPedido
    deactivate Sistema
    deactivate Cliente
  end
  opt quitar un producto (solo desde la fila 2)
    Cliente -> Sistema ++ : Selecciona el ícono de eliminar
    activate Cliente
    Sistema --> Cliente : Pedido sin esa fila : Pedido
    deactivate Sistema
    deactivate Cliente
  end
end

== Envío ==
Cliente -> Sistema ++ : Selecciona Enviar pedido por WhatsApp
activate Cliente
alt faltan datos obligatorios
  Sistema --> Cliente : Pedido no enviado; solicita completar los datos : Texto
else no eligió ningún producto
  Sistema --> Cliente : Seleccioná al menos un producto. : Texto
else datos válidos
  Sistema -> WhatsApp ++ : Mensaje del pedido (cliente, productos con talle y cantidad, comentarios) : Texto
  alt el cliente tiene la aplicación instalada
    WhatsApp --> Cliente : Chat abierto en la aplicación con el mensaje prearmado : Pantalla
  else el cliente no tiene la aplicación
    WhatsApp --> Cliente : Chat abierto en WhatsApp Web con el mensaje prearmado : Pantalla
  end
  deactivate WhatsApp
  deactivate Cliente
  Cliente -> WhatsApp ++ : Envía el pedido (mensaje : Texto)
  deactivate WhatsApp
end
deactivate Sistema
@enduml
```

![CU-06 Hacer pedido – Secuencia de sistema](secuencia_sistema_cu_06_hacer_pedido.png)

### Secuencia de diseño

```plantuml
@startuml
title CU-06 Hacer pedido – Secuencia de diseño
actor Cliente
participant ":FormularioPedido" as F
participant ":Pedido" as PE
participant ":ItemPedido" as IT
participant ":WhatsAppService" as WS
participant ":ApiProductos" as API
participant ":ProductosRouter" as RT
participant ":ProductoModel" as PM
database "MongoDB" as DB
actor "WhatsApp\n(wa.me)" as WA

== Al abrir el formulario ==
Cliente -> F ++ : abre la página Contacto
F -> F ++ : cargarOpcionesProductos()
F -> API ++ : obtenerTodos()
alt la API responde
  API -> RT ++ : listar(categoria = null, destacado = null)
  RT -> PM ++ : buscarActivos(categoria = null, destacado = null)
  PM -> DB ++ : buscar productos activos
  DB --> PM : productos
  deactivate DB
  PM --> RT : List<Producto>
  deactivate PM
  RT --> API : List<Producto>
  deactivate RT
  API --> F : List<Producto> (productosDisponibles)
  deactivate API
else error
  F -> F ++ : productosDisponibles = [] (solo queda la opción Otro)
  deactivate F
end
deactivate F
F -> F ++ : agregarProducto()
deactivate F
note right of F : primera fila
deactivate F

== Armado del pedido ==
Cliente -> F ++ : completa nombre, teléfono, ciudad,\ndirección y comentarios
deactivate F
loop por cada producto
  Cliente -> F ++ : elige producto, talle y cantidad
  deactivate F
  opt agregar otro
    Cliente -> F ++ : Agregar producto
    F -> F ++ : agregarProducto()
    deactivate F
    deactivate F
  end
  opt quitar (solo filas 2 en adelante)
    Cliente -> F ++ : ícono de eliminar
    F -> F ++ : quitarProducto(id)
    deactivate F
    deactivate F
  end
end

== Envío ==
Cliente -> F ++ : Enviar pedido por WhatsApp
activate Cliente
F -> F ++ : enviarPedido()
F -> F ++ : pedido = leerFormulario()
deactivate F
loop por cada fila del formulario
  F -> PE ++ : agregarItem(item)
  deactivate PE
end
F -> PE ++ : validar()
PE -> PE ++ : datosCompletos()
deactivate PE
PE -> PE ++ : tieneProductos()
loop por cada item
  PE -> IT ++ : tieneProducto()
  IT --> PE : boolean
  deactivate IT
end
deactivate PE
PE --> F : boolean
deactivate PE
alt faltan datos obligatorios (datosCompletos() = false)
  F --> Cliente : no envía el pedido; solicita completar los datos
else no eligió ningún producto (tieneProductos() = false)
  F -> F ++ : mostrarAlerta(Seleccioná al menos un producto.)
  deactivate F
else datos válidos
  F -> WS ++ : armarMensajePedido(pedido)
  WS -> PE ++ : getComentarios()
  PE --> WS : String (Ninguno si está vacío)
  deactivate PE
  loop por cada item
    WS -> IT ++ : getDescripcion()
    IT --> WS : String
    deactivate IT
  end
  WS --> F : String (mensaje)
  deactivate WS
  F -> WS ++ : abrirChat(mensaje)
  WS -> WA ++ : abre wa.me/5493413005198?text=mensaje
  alt tiene la aplicación instalada
    WA --> Cliente : abre WhatsApp con el mensaje prearmado
  else sin aplicación
    WA --> Cliente : abre WhatsApp Web con el mensaje prearmado
  end
  deactivate Cliente
  deactivate WA
  deactivate WS
  Cliente -> WA ++ : envía el pedido
  deactivate WA
end
deactivate F
deactivate F
@enduml
```

![CU-06 Hacer pedido – Secuencia de diseño](secuencia_diseno_cu_06_hacer_pedido.png)
