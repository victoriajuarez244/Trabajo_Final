# Diagramas de casos de uso

## Diagrama general

```plantuml
@startuml
left to right direction

actor Cliente
actor WhatsApp

rectangle "Sistema Camisetas Premium" {

    usecase "Ver productos destacados" as CU1
    usecase "Ver catálogo por categoría" as CU2
    usecase "Buscar producto" as CU3
    usecase "Consultar producto por WhatsApp" as CU4
    usecase "Hacer pedido" as CU5
    usecase "Ver información de contacto" as CU6

    usecase "Agregar producto al pedido" as CU5a
    usecase "Validar datos del pedido" as CU5b
    usecase "Enviar pedido por WhatsApp" as CU5c
}

Cliente --> CU1
Cliente --> CU2
Cliente --> CU3
Cliente --> CU4
Cliente --> CU5
Cliente --> CU6

CU5 ..> CU5a : include
CU5 ..> CU5b : include
CU5 ..> CU5c : include

CU4 --> WhatsApp
CU5c --> WhatsApp

@enduml
```

![Diagrama general](Caso_de_uso_general.png)

## CU-01 Ver productos destacados

```plantuml
@startuml
left to right direction
title CU-01 Ver productos destacados
actor Cliente
rectangle "Sistema Camisetas Premium" {
  usecase "Ver productos destacados" as UC
  usecase "Mostrar “No hay productos destacados.”" as A1
  usecase "Mostrar “Error al cargar productos.”" as A2
}
Cliente --> UC
A1 ..> UC : extend
A2 ..> UC : extend
@enduml
```

![CU-01 Ver productos destacados](cu_01_ver_productos_destacados.png)

## CU-02 Ver catálogo por categoría

```plantuml
@startuml
left to right direction
title CU-02 Ver catálogo por categoría
actor Cliente
rectangle "Sistema Camisetas Premium" {
  usecase "Ver catálogo por categoría" as UC
  usecase "Mostrar “No hay productos disponibles.”" as A1
  usecase "Mostrar “Error al cargar productos.”" as A2
}
Cliente --> UC
A1 ..> UC : extend
A2 ..> UC : extend
@enduml
```

![CU-02 Ver catálogo por categoría](cu_02_ver_catalogo_categoria.png)

## CU-03 Buscar producto

```plantuml
@startuml
left to right direction
title CU-03 Buscar producto
actor Cliente
rectangle "Sistema Camisetas Premium" {
  usecase "Buscar producto" as UC
  usecase "Mostrar “No se encontraron productos”" as A1
  usecase "Mostrar “Error al buscar”" as A2
}
Cliente --> UC
A1 ..> UC : extend
A2 ..> UC : extend
@enduml
```

![CU-03 Buscar producto](cu_03_buscar_producto.png)

## CU-04 Consultar producto por WhatsApp

```plantuml
@startuml
left to right direction
title CU-04 Consultar producto por WhatsApp
actor Cliente
actor WhatsApp
rectangle "Sistema Camisetas Premium" {
  usecase "Consultar producto por WhatsApp" as UC
  usecase "Abrir WhatsApp Web" as A1
}
Cliente --> UC
UC --> WhatsApp
A1 ..> UC : extend
@enduml
```

![CU-04 Consultar producto por WhatsApp](cu_04_consultar_producto_whatsapp.png)

## CU-05 Ver información de contacto

```plantuml
@startuml
left to right direction
title CU-05 Ver información de contacto
actor Cliente
rectangle "Sistema Camisetas Premium" {
  usecase "Ver información de contacto" as UC
  usecase "Ir al formulario de pedido" as A1
}
Cliente --> UC
A1 ..> UC : extend
@enduml
```

![CU-05 Ver información de contacto](cu_05_ver_informacion_contacto.png)

## CU-06 Hacer pedido

```plantuml
@startuml
left to right direction
title CU-06 Hacer pedido
actor Cliente
actor WhatsApp
rectangle "Sistema Camisetas Premium" {
  usecase "Hacer pedido" as UC
  usecase "Agregar producto al pedido" as I1
  usecase "Validar datos del pedido" as I2
  usecase "Enviar pedido por WhatsApp" as I3
}
Cliente --> UC
UC ..> I1 : include
UC ..> I2 : include
UC ..> I3 : include
I3 --> WhatsApp
@enduml
```

![CU-06 Hacer pedido](cu_06_hacer_pedido.png)

## CU-07 Agregar producto al pedido

```plantuml
@startuml
left to right direction
title CU-07 Agregar producto al pedido
actor Cliente
rectangle "Sistema Camisetas Premium" {
  usecase "Agregar producto al pedido" as UC
  usecase "Elegir producto, talle y cantidad" as I1
  usecase "Quitar producto del pedido" as A1
}
Cliente --> UC
UC ..> I1 : include
A1 ..> UC : extend
@enduml
```

![CU-07 Agregar producto al pedido](cu_07_agregar_producto_pedido.png)

## CU-08 Validar datos del pedido

```plantuml
@startuml
left to right direction
title CU-08 Validar datos del pedido
actor Cliente
rectangle "Sistema Camisetas Premium" {
  usecase "Validar datos del pedido" as UC
  usecase "No enviar y solicitar completar datos" as A1
  usecase "Alertar “Seleccioná al menos un producto.”" as A2
}
Cliente --> UC
A1 ..> UC : extend
A2 ..> UC : extend
@enduml
```

![CU-08 Validar datos del pedido](cu_08_validar_datos_pedido.png)

## CU-09 Enviar pedido por WhatsApp

```plantuml
@startuml
left to right direction
title CU-09 Enviar pedido por WhatsApp
actor Cliente
actor WhatsApp
rectangle "Sistema Camisetas Premium" {
  usecase "Enviar pedido por WhatsApp" as UC
  usecase "Armar mensaje del pedido" as I1
  usecase "Abrir WhatsApp Web" as A1
}
Cliente --> UC
UC ..> I1 : include
UC --> WhatsApp
A1 ..> UC : extend
@enduml
```

![CU-09 Enviar pedido por WhatsApp](cu_09_enviar_pedido_whatsapp.png)

