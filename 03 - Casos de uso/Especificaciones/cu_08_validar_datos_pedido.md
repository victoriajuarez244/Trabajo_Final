## CU-08 Validar datos del pedido

![Diagrama del caso de uso](../Diagramas/cu_08_validar_datos_pedido.png)

| **ACTORES:** CLIENTE | |
|----------------------|-|
| **PRECONDICIONES:** El actor seleccionó “Enviar pedido por WhatsApp” | |
| **REQUERIMIENTOS:** R10 | |

| **NORMAL** | **ALTERNATIVO** |
|------------|-----------------|
| 1. El sistema verifica que el nombre esté completo. | 1a. Si falta el nombre, el sistema no envía el pedido y solicita completarlo. |
| 2. El sistema verifica que el teléfono esté completo. | 2a. Si falta el teléfono, el sistema no envía el pedido y solicita completarlo. |
| 3. El sistema verifica que la provincia/ciudad esté completa. | 3a. Si falta la provincia/ciudad, el sistema no envía el pedido y solicita completarla. |
| 4. El sistema verifica que la dirección esté completa. | 4a. Si falta la dirección, el sistema no envía el pedido y solicita completarla. |
| 5. El sistema verifica que se haya elegido al menos un producto. | 5a. Si no se eligió ningún producto, el sistema no envía el pedido y solicita elegirlo. |

**POSTCONDICIONES:** Datos del pedido validados
