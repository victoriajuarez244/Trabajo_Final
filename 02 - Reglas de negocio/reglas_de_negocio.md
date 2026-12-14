# Reglas de negocio – Camisetas Premium

Las reglas de negocio son las condiciones que el sistema debe respetar siempre, más allá de cómo esté programado.
Cada una indica el requerimiento (R) del que surge y el caso de uso (CU) donde se aplica.

## 1. Productos y catálogo

| ID | Regla | Requerimiento | Caso de uso |
|---|---|---|---|
| RN-01 | Solo se muestran los productos **activos**. Un producto dado de baja no aparece en el catálogo, ni en los destacados, ni en la búsqueda. | R3 | CU-01, CU-02, CU-03 |
| RN-02 | Cada producto pertenece a **una sola categoría**: Adultos, Niños u Otros. | R2 | CU-02 |
| RN-03 | En la página de inicio solo se muestran los productos marcados como **destacados**. | R1 | CU-01 |
| RN-04 | El catálogo y los destacados se muestran ordenados del producto **más nuevo al más antiguo**. | R1, R2 | CU-01, CU-02 |
| RN-05 | El **código** de cada producto es único: no puede haber dos productos con el mismo código. | R4 | CU-02 |
| RN-06 | Todo producto tiene nombre, código, categoría e imagen. El precio es un número mayor o igual a cero. | R4 | CU-01, CU-02 |
| RN-07 | Si un producto no tiene precio cargado, en lugar del importe se muestra **“Consultar”**. | R4 | CU-01, CU-02, CU-03 |

## 2. Búsqueda

| ID | Regla | Requerimiento | Caso de uso |
|---|---|---|---|
| RN-08 | La búsqueda solo se realiza con **2 caracteres o más** (sin contar espacios al inicio y al final). Con menos, no se busca y se ocultan los resultados. | R5 | CU-03 |
| RN-09 | La búsqueda es por **nombre**, con coincidencia parcial y sin distinguir mayúsculas de minúsculas. | R5 | CU-03 |
| RN-10 | Se muestran como máximo **6 resultados**. | R5 | CU-03 |
| RN-11 | El sistema espera **300 milisegundos** desde la última tecla antes de buscar, para evitar consultas innecesarias. | R19 | CU-03 |
| RN-12 | Al elegir un resultado, se abre la página de la **categoría** a la que pertenece el producto. | R5 | CU-03 |

## 3. Consulta por WhatsApp

| ID | Regla | Requerimiento | Caso de uso |
|---|---|---|---|
| RN-13 | Todo producto mostrado tiene un botón **“Consultar por WhatsApp”**. | R6 | CU-04 |
| RN-14 | El mensaje de consulta es: *Hola! Quiero consultar por {nombre} ({código})*. | R6 | CU-04 |
| RN-15 | Si la persona no tiene la aplicación de WhatsApp instalada, se abre **WhatsApp Web**. | R6, R11 | CU-04, CU-09 |
| RN-16 | Las consultas y los pedidos se envían siempre al **mismo número de contacto** del comercio: +54 9 341 300-5198. | R6, R11 | CU-04, CU-09 |

## 4. Pedido

| ID | Regla | Requerimiento | Caso de uso |
|---|---|---|---|
| RN-17 | Un pedido puede tener **todos los productos que el cliente quiera**, pero **al menos uno**. | R7, R9 | CU-06, CU-07 |
| RN-18 | Cada producto del pedido lleva un **talle** y una **cantidad**. | R8 | CU-07 |
| RN-19 | Los talles disponibles son: XS, S, M, L, XL, XXL y Único. El talle por defecto es M. | R8 | CU-07 |
| RN-20 | La cantidad mínima es **1** (valor por defecto). | R8 | CU-07 |
| RN-21 | La primera fila del pedido **no puede quitarse**: siempre debe quedar al menos un producto. | R9 | CU-07 |
| RN-22 | Además de los productos del catálogo, el cliente puede elegir **“Otro”** y especificar el producto en los comentarios. | R7 | CU-07 |
| RN-23 | Datos **obligatorios** del cliente: nombre completo, teléfono, provincia/ciudad y dirección. Los comentarios son opcionales (si se dejan vacíos se informa “Ninguno”). | R10 | CU-08 |
| RN-24 | Si falta algún dato obligatorio, **no se envía el pedido** y se solicita completarlo. | R10 | CU-08 |
| RN-25 | Si no se eligió ningún producto, **no se envía el pedido** y se avisa: “Seleccioná al menos un producto.”. | R10 | CU-08 |
| RN-26 | El pedido se envía únicamente como **mensaje de WhatsApp**: el sistema no guarda los datos del cliente ni los pedidos. | R11 | CU-09 |
| RN-27 | El mensaje del pedido incluye el título “NUEVO PEDIDO - Camisetas Premium”, los datos del cliente, la lista de productos con talle y cantidad, y los comentarios. | R11 | CU-09 |

## 5. Información y mensajes del sistema

| ID | Regla | Requerimiento | Caso de uso |
|---|---|---|---|
| RN-28 | Mientras se cargan los productos se muestra **“Cargando productos...”**; durante una búsqueda, **“Buscando...”**. | R14 | CU-01, CU-02, CU-03 |
| RN-29 | Si no hay productos se informa: **“No hay productos destacados.”** (inicio), **“No hay productos disponibles.”** (categoría) o **“No se encontraron productos”** (búsqueda). | R14 | CU-01, CU-02, CU-03 |
| RN-30 | Si ocurre un error se informa: **“Error al cargar productos.”** (inicio y categorías) o **“Error al buscar”** (búsqueda). | R14 | CU-01, CU-02, CU-03 |
| RN-31 | La sección de contacto ofrece WhatsApp, Instagram e información de envíos. Los envíos llegan a **todo el país** por correo certificado. | R12 | CU-05 |
| RN-32 | El menú de navegación tiene siempre las mismas opciones: Inicio, Adultos, Niños, Otros y Contacto. | R13 | CU-02, CU-05 |

## Trazabilidad: requerimiento → reglas de negocio

| Requerimiento | Reglas |
|---|---|
| R1 | RN-03, RN-04 |
| R2 | RN-02, RN-04 |
| R3 | RN-01 |
| R4 | RN-05, RN-06, RN-07 |
| R5 | RN-08, RN-09, RN-10, RN-12 |
| R6 | RN-13, RN-14, RN-15, RN-16 |
| R7 | RN-17, RN-22 |
| R8 | RN-18, RN-19, RN-20 |
| R9 | RN-17, RN-21 |
| R10 | RN-23, RN-24, RN-25 |
| R11 | RN-15, RN-16, RN-26, RN-27 |
| R12 | RN-31 |
| R13 | RN-32 |
| R14 | RN-28, RN-29, RN-30 |
| R19 | RN-11 |
