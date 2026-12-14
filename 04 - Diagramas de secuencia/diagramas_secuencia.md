# Diagramas de secuencia

## CU-01 Ver productos destacados

```plantuml
@startuml
title CU-01 Ver productos destacados
actor Cliente
participant "Navegador\n(index.html + index.js)" as Web
participant "API\n(routes/productos.js)" as API
database "MongoDB" as DB

Cliente -> Web : Ingresa al sitio
Web -> Web : DOMContentLoaded → cargarDestacados()
Web --> Cliente : "Cargando productos..."
Web -> API : GET /api/productos?destacado=true
alt la API responde
  API -> DB : Producto.find({activo: true, destacado})\nordenado por fecha (más nuevos primero)
  DB --> API : productos
  API --> Web : JSON
  alt hay productos
    Web --> Cliente : Tarjetas con imagen (carga diferida),\nnombre, código, precio y botón "Consultar por WhatsApp"
  else no hay productos
    Web --> Cliente : "No hay productos destacados."
  end
else error / la API no responde
  Web --> Cliente : "Error al cargar productos."
end
@enduml
```

![CU-01 Ver productos destacados](secuencia_cu_01_ver_productos_destacados.png)

## CU-02 Ver catálogo por categoría

```plantuml
@startuml
title CU-02 Ver catálogo por categoría
actor Cliente
participant "Navegador\n(adultos / niños / otros .html + .js)" as Web
participant "API\n(routes/productos.js)" as API
database "MongoDB" as DB

Cliente -> Web : Selecciona "Adultos", "Niños" u "Otros" en el menú
Web -> Web : DOMContentLoaded → cargarProductos()
Web --> Cliente : "Cargando productos..."
Web -> API : GET /api/productos?categoria=adultos | ninos | otros
alt la API responde
  API -> DB : Producto.find({activo: true, categoria})\nordenado por fecha
  DB --> API : productos
  API --> Web : JSON
  alt hay productos
    Web --> Cliente : Tarjetas con imagen (carga diferida),\nnombre, código, precio y botón "Consultar por WhatsApp"
  else categoría vacía
    Web --> Cliente : "No hay productos disponibles."
  end
else error / la API no responde
  Web --> Cliente : "Error al cargar productos."
end
@enduml
```

![CU-02 Ver catálogo por categoría](secuencia_cu_02_ver_catalogo_categoria.png)

## CU-03 Buscar producto

```plantuml
@startuml
title CU-03 Buscar producto
actor Cliente
participant "Navegador\n(script.js)" as Web
participant "API\n(routes/productos.js)" as API
database "MongoDB" as DB

Cliente -> Web : Clic en el ícono de búsqueda
Web -> Web : abrirBuscador()
Cliente -> Web : Escribe el nombre del producto
Web -> Web : clearTimeout; q = texto.trim()
alt q tiene menos de 2 caracteres
  Web --> Cliente : Oculta los resultados (no busca)
else q tiene 2 o más caracteres
  Web -> Web : esperar 300 ms → buscar(q)
  Web --> Cliente : "Buscando..."
  Web -> API : GET /api/productos/buscar?q=...
  alt la API responde
    API -> DB : Producto.find({activo: true,\nnombre ~ q (sin distinguir mayúsculas)}).limit(6)
    DB --> API : coincidencias
    API --> Web : JSON
    alt hay coincidencias
      Web --> Cliente : Hasta 6 resultados (imagen, nombre, precio · código)
      Cliente -> Web : Elige un resultado
      Web --> Cliente : Abre la página de la categoría del producto
    else sin coincidencias
      Web --> Cliente : "No se encontraron productos"
    end
  else error
    Web --> Cliente : "Error al buscar"
  end
end
@enduml
```

![CU-03 Buscar producto](secuencia_cu_03_buscar_producto.png)

## CU-04 Consultar producto por WhatsApp

```plantuml
@startuml
title CU-04 Consultar producto por WhatsApp
actor Cliente
participant "Navegador" as Web
participant "WhatsApp\n(wa.me)" as WA

note over Web
  Al mostrar cada tarjeta, el enlace se arma con
  encodeURIComponent(nombre) y el código del producto
end note
Cliente -> Web : Clic en "Consultar por WhatsApp"
Web -> WA : Abre wa.me/543413005198?text=\n"Hola! Quiero consultar por {nombre} ({código})"
alt tiene la aplicación instalada
  WA --> Cliente : Abre WhatsApp con el mensaje prearmado
else sin aplicación
  WA --> Cliente : Abre WhatsApp Web con el mensaje prearmado
end
Cliente -> WA : Envía la consulta
@enduml
```

![CU-04 Consultar producto por WhatsApp](secuencia_cu_04_consultar_producto_whatsapp.png)

## CU-05 Ver información de contacto

```plantuml
@startuml
title CU-05 Ver información de contacto
actor Cliente
participant "Navegador\n(contacto.html)" as Web

Cliente -> Web : Selecciona "Contacto" en el menú
Web --> Cliente : Muestra "ATENCIÓN PERSONALIZADA" y 3 tarjetas:\nWhatsApp (Escribinos), Instagram (@camisetaspremium)\ny Envíos Seguros (Hacer pedido)
Web --> Cliente : Muestra el formulario "Hacer un pedido"
opt Clic en "Hacer pedido"
  Cliente -> Web : Enlace a #formulario
  Web --> Cliente : Desplaza la página hasta el formulario
end
@enduml
```

![CU-05 Ver información de contacto](secuencia_cu_05_ver_informacion_contacto.png)

## CU-06 Hacer pedido

```plantuml
@startuml
title CU-06 Hacer pedido
actor Cliente
participant "Navegador\n(contacto.html + contacto.js)" as Web
participant "API de productos" as API
participant "WhatsApp\n(wa.me)" as WA

== Al abrir el formulario ==
Web -> Web : DOMContentLoaded
Web -> API : GET /api/productos (cargarOpcionesProductos)
alt la API responde
  API --> Web : lista de productos activos
else error
  Web -> Web : productos = [] (solo queda la opción "Otro")
end
Web -> Web : agregarProducto() — primera fila

== Armado del pedido ==
Cliente -> Web : Completa nombre, teléfono, ciudad, dirección y comentarios
loop por cada producto
  Cliente -> Web : Selecciona producto, talle y cantidad
  opt agregar otro
    Cliente -> Web : Clic en "Agregar producto"
    Web -> Web : agregarProducto() — nueva fila
  end
  opt quitar (solo filas 2 en adelante)
    Cliente -> Web : Clic en el ícono de eliminar
    Web -> Web : quitarProducto(id)
  end
end

== Envío ==
Cliente -> Web : Clic en "Enviar pedido por WhatsApp"
Web -> Web : enviarPedido(e) — validar datos
alt faltan datos obligatorios
  Web --> Cliente : No envía el pedido
else no eligió ningún producto
  Web --> Cliente : Alerta "Seleccioná al menos un producto."
else datos válidos
  Web -> Web : Arma el mensaje (cliente, productos con talle y cantidad, comentarios)
  Web -> WA : window.open(wa.me/5493413005198?text=mensaje)
  WA --> Cliente : Abre WhatsApp (app o WhatsApp Web)
  Cliente -> WA : Envía el pedido
end
@enduml
```

![CU-06 Hacer pedido](secuencia_cu_06_hacer_pedido.png)

