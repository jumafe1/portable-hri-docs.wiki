[← Solución de problemas](Solución-de-problemas) · [Portada](Home)

## Alcance de lo que se demostró

- La **misma aplicación de seguimiento** se ejecutó en dos robots de distinta morfología: un humanoide bípedo y un vehículo de ruedas mecanum.
- El **ciclo completo con órdenes de voz** se observó solo en NAO, porque el vehículo no tiene voz ni micrófono.
- Las **funciones individuales** (voz, detección, desplazamiento relativo) se ejecutaron en NAO y en Pepper.
- Cada resultado corresponde a sesiones concretas, supervisadas y con un solo operador.

## Limitaciones de la aplicación

| Limitación | Detalle |
|---|---|
| Una sola persona | La aplicación sigue a la única persona visible. No identifica quién es ni distingue a quien vuelve a entrar |
| Cercanía visual | La distancia se estima con el tamaño de la persona en la imagen. No es una medida en metros y depende de la cámara |
| Sin obstáculos | No planifica rutas ni evita obstáculos |
| Cámara fija | La orientación de la cámara es opcional y no se validó físicamente |
| Recuperación de la escucha | Si el audio deja de llegar, hay que relanzar la aplicación |
| Órdenes cerradas | Reconoce una lista fija de frases. No hay diálogo ni interpretación libre |
| Órdenes de voz como control | Son un control de interacción, no un paro de emergencia |

## Limitaciones de la arquitectura

| Limitación | Detalle |
|---|---|
| El perfil se escribe a mano | La arquitectura no descubre las capacidades ni la morfología del robot |
| Un robot por dominio | Los contratos `/hri/*` no están aislados por robot: una sola aplicación por dominio ROS |
| Parada ante pérdida de comunicación | El proveedor deja de enviar órdenes, pero corre en el computador. Si se corta la red, depende del robot detenerse |
| Nombre del proveedor de velocidad | `NaoqiMoveVelocity` ya se usa en una base que no es NAOqi; el nombre no refleja su alcance |
| Defecto de Capabilities2 | La versión evaluada informa éxito al iniciar un proveedor inexistente |
| Catálogo parcial | De la propuesta original quedaron sin implementar navegación con obstáculos, manipulación y gestos |

## Trabajo futuro

1. **Caracterizar el seguimiento en el Hiwonder MentorPi.** Calibrar su perfil visual, medir la distancia de parada y verificar su comportamiento ante una pérdida total de la comunicación, añadiendo una vigilancia en el propio robot si hace falta.
2. **Dar al proveedor de velocidad un nombre independiente de NAOqi.**
3. **Repetir el ciclo con voz en una segunda plataforma.** Añadir altavoz y micrófono al vehículo, o recuperar Pepper.
4. **Recuperación automática de la escucha** tras un corte de audio, y cierre limpio ante cancelación.
5. **Validar la orientación de cámara** con el estado articular del robot.
6. **Ampliar el catálogo de capacidades:** navegación con obstáculos, manipulación y gestos.
7. **Compatibilidad con ROS4HRI** para representar personas con una convención compartida.

## Cómo contribuir una extensión

- Un robot nuevo: seguir [Agregar un robot](Agregar-un-robot).
- Una capacidad nueva: definir primero el contrato en `portable-hri-interfaces`, después un proveedor en `portable-hri-providers` y, por último, usarla desde la aplicación a través de Capabilities2. La aplicación no debe llamar directamente a recursos de un robot.
- Un motor nuevo para una capacidad existente (otro detector, otro reconocedor de voz): escribir un proveedor que implemente el mismo contrato y seleccionarlo en el perfil.
