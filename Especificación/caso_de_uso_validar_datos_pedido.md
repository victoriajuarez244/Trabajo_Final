## Casos de uso: VALIDAR DATOS DEL PEDIDO

| **ACTORES:** CLIENTE | |
|----------------------|-|
| **PRECONDICIONES:** El actor seleccionó “Enviar pedido por WhatsApp” | |
| **REQUERIMIENTOS:** R10 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El sistema verifica que el nombre esté completo. | 1a. Si falta el nombre, el sistema no envía el pedido y solicita completarlo. |
| 2. El sistema verifica que el teléfono esté completo. | 2a. Si falta el teléfono, el sistema no envía el pedido y solicita completarlo. |
| 3. El sistema verifica que se haya elegido al menos un producto. | 3a. Si no se eligió ningún producto, el sistema no envía el pedido y solicita elegirlo. |

**POSTCONDICIONES:** Datos del pedido validados

> Nota de implementación: además del nombre y el teléfono, el formulario también exige ciudad y dirección; si falta alguno, el pedido no se envía.
