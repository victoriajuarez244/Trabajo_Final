# Diagramas de actividad

## Ver productos destacados

```plantuml
@startuml
title Ver productos destacados
start
:Ingresar al sitio (index.html);
:Mostrar "Cargando productos...";
:GET /api/productos?destacado=true;
if (¿La API responde correctamente?) then (sí)
  if (¿Hay productos?) then (sí)
    :Mostrar tarjetas: imagen, nombre, código,\nprecio y botón "Consultar por WhatsApp";
  else (no)
    :Mostrar "No hay productos destacados.";
  endif
else (no)
  :Mostrar "Error al cargar productos.";
endif
stop
@enduml
```

![Ver productos destacados](actividad_destacados.png)

## Navegar catálogo y buscar

```plantuml
@startuml
title Navegar catálogo y buscar producto
start
:Ingresar al sitio;
if (¿Qué desea hacer?) then (elegir categoría)
  :Seleccionar Adultos / Niños / Otros;
  :Mostrar "Cargando productos...";
  :GET /api/productos?categoria=...;
  if (¿La API responde correctamente?) then (sí)
    if (¿Hay productos?) then (sí)
      :Mostrar imagen, nombre, código, precio\ny botón "Consultar por WhatsApp";
    else (no)
      :Mostrar "No hay productos disponibles.";
    endif
  else (no)
    :Mostrar "Error al cargar productos.";
  endif
else (buscar)
  :Seleccionar el ícono de búsqueda;
  :Escribir el nombre del producto;
  if (¿2 o más caracteres?) then (sí)
    :Esperar 300 ms;
    :Mostrar "Buscando...";
    :GET /api/productos/buscar?q=...;
    if (¿La API responde correctamente?) then (sí)
      if (¿Hay coincidencias?) then (sí)
        :Mostrar hasta 6 resultados;
        :Elegir un resultado;
        :Abrir la página de la categoría del producto;
      else (no)
        :Mostrar "No se encontraron productos";
      endif
    else (no)
      :Mostrar "Error al buscar";
    endif
  else (no)
    :Ocultar resultados (no buscar);
  endif
endif
stop
@enduml
```

![Navegar catálogo y buscar](actividad_navegacion_busqueda.png)

## Consultar producto por WhatsApp

```plantuml
@startuml
title Consultar producto por WhatsApp
start
:Seleccionar "Consultar por WhatsApp" en un producto;
:Abrir wa.me con el mensaje\n"Hola! Quiero consultar por {nombre} ({código})";
if (¿Tiene la aplicación instalada?) then (sí)
  :Abrir aplicación WhatsApp;
else (no)
  :Abrir WhatsApp Web;
endif
:Enviar la consulta;
stop
@enduml
```

![Consultar producto por WhatsApp](actividad_consulta_whatsapp.png)

## Ver información de contacto

```plantuml
@startuml
title Ver información de contacto
start
:Seleccionar "Contacto" en el menú;
:Mostrar tarjetas de WhatsApp, Instagram y Envíos seguros;
:Mostrar el formulario "Hacer un pedido";
if (¿Selecciona "Hacer pedido" en Envíos seguros?) then (sí)
  :Desplazar la página hasta el formulario;
endif
stop
@enduml
```

![Ver información de contacto](actividad_contacto.png)

## Hacer pedido por WhatsApp

```plantuml
@startuml
title Hacer pedido por WhatsApp
|Cliente|
start
:Ir a "Contacto";
|Sistema|
:Cargar opciones de producto desde la API;
:Mostrar la primera fila de producto;
|Cliente|
:Completar nombre, teléfono, ciudad, dirección y comentarios;
repeat
  :Elegir producto, talle y cantidad;
  if (¿Agregar otro producto?) then (sí)
    |Sistema|
    :Agregar nueva fila;
    |Cliente|
  endif
  if (¿Quitar un producto? (filas 2 en adelante)) then (sí)
    |Sistema|
    :Eliminar la fila;
    |Cliente|
  endif
repeat while (¿Seguir editando productos?) is (sí) not (no)
:Seleccionar "Enviar pedido por WhatsApp";
|Sistema|
:Validar datos;
if (¿Datos obligatorios completos?) then (sí)
  if (¿Eligió al menos un producto?) then (sí)
    :Armar el mensaje del pedido;
    :Abrir wa.me con el mensaje;
    if (¿Tiene la aplicación instalada?) then (sí)
      :Abrir WhatsApp;
    else (no)
      :Abrir WhatsApp Web;
    endif
    |Cliente|
    :Enviar el pedido;
    |WhatsApp|
    :Recibir el pedido;
  else (no)
    |Sistema|
    :Alerta "Seleccioná al menos un producto.";
  endif
else (no)
  |Sistema|
  :No enviar el pedido;
endif
stop
@enduml
```

![Hacer pedido por WhatsApp](actividad_pedido.png)

