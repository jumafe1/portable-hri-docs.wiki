[← Pruebas y resultados](Pruebas-y-resultados) · [Portada](Home) · Siguiente: [Limitaciones y trabajo futuro →](Limitaciones-y-trabajo-futuro)

Casi todos los fallos encontrados durante el proyecto vinieron de la red, del reloj o del controlador del robot, no de la lógica de la aplicación. Cuando la aplicación no tiene información reciente y confiable, **no mueve el robot**: ese es el comportamiento esperado.

## Primer diagnóstico

1. Lanzar con `record_diagnostics:=true`.
2. Abrir el `summary.json` de la sesión.
3. Mirar en qué estado pasó el tiempo (`reason_seconds_observed`) y cómo llegaron las imágenes (`streams.people`).

Al cerrar, la aplicación imprime además un resumen en JSON con el motivo (`message`), las imágenes recibidas (`frames_received`) y las órdenes enviadas (`commands_sent`).

## El robot no se mueve

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `frames_received: 0` | La imagen no llega: tópico equivocado en el perfil, controlador del robot apagado o robot en otra red | Comprobar `ros2 topic list` y `ros2 topic hz` sobre el tópico de imagen del perfil |
| Mucho tiempo en `waiting_fresh_images` | Las imágenes llegan con más de 0,75 s | Ver «Imágenes antiguas» más abajo |
| Mucho tiempo en `person_missing` | No hay nadie con confianza suficiente | Pararse de frente, con buena luz y dentro del encuadre |
| Tiempo en `ambiguous_people` | Hay más de una persona | Dejar una sola persona frente a la cámara |
| Tiempo en `target_too_close_visual` | La persona ya está a la distancia objetivo | Alejarse, o subir `target_width_ratio` |
| Tiempo en `paused_by_voice` | Arranca en pausa o recibió una orden de pausa | Decir «NAO, sígueme» |
| `cancelled_or_motion_provider_not_ready` | El proveedor de velocidad no encontró la base | Ver «La base no responde» |
| `motion_status_lost_or_faulted` | Se perdió la base durante la sesión | Revisar la red y el controlador del robot |

## Imágenes antiguas

| Síntoma | Causa | Qué hacer |
|---|---|---|
| Antigüedad alta y **constante** desde el inicio | El reloj del robot está desfasado | Sincronizar el reloj. En el MentorPi, `herramientas/preparar_carro.sh` |
| Antigüedad que **crece** durante la sesión | La red no alcanza a transportar la imagen | Acercar el computador al robot, reducir el tamaño de la imagen o comprimirla |
| Antigüedad negativa | El reloj del robot está adelantado | Sincronizar el reloj |
| Pocas imágenes por segundo con la red bien | El computador no da abasto | Cerrar otros procesos. Con Whisper activo la CPU se satura; usar Vosk |

El límite de 0,75 s es deliberado. Subirlo para «que funcione» haría que el robot se moviera con información vieja.

## La base no responde

| Estado del proveedor | Causa | Qué hacer |
|---|---|---|
| `backend_unavailable` | Nadie escucha el tópico de la base | Comprobar que el controlador del robot está corriendo y que `backend_remappings` apunta al tópico correcto |
| `multiple_velocity_publishers` | Otro programa publica en el tópico de la base | Cerrar el otro programa, o usar un tópico exclusivo |
| `velocity_source_changed` | Cambió el emisor de órdenes durante la sesión | Dejar una sola instancia de la aplicación |
| `command_timeout` | Pasaron 300 ms sin órdenes | Normal al cerrar. Si ocurre durante la sesión, revisar la carga del computador |
| `invalid_command` | Una orden supera los límites del proveedor | Revisar `max_forward_speed` y `max_turn_speed` del perfil |

Para ver quién publica y quién escucha un tópico:

```bash
ros2 topic info -v /cmd_vel
```

## Voz

| Síntoma | Causa | Qué hacer |
|---|---|---|
| `Vosk is not prepared` al lanzar | Falta el modelo o su entorno | Ejecutar `scripts/setup_vosk.sh` del sistema de referencia |
| El robot no reacciona a la orden | Falta la palabra «NAO», la frase no está en la lista o hay ruido | Decir la frase completa, cerca del robot |
| Deja de escuchar tras unos minutos | El audio dejó de llegar y la escucha agotó su espera | Relanzar la aplicación. La recuperación automática no está implementada |
| El robot se queda en pausa tras un fallo de voz | Comportamiento previsto: ante la duda, pausa | Relanzar |

## Red y descubrimiento

| Síntoma | Causa | Qué hacer |
|---|---|---|
| El computador no ve ningún tópico del robot | Redes distintas, middleware distinto o `ROS_DOMAIN_ID` distinto | Igualar `RMW_IMPLEMENTATION` y el dominio en los dos equipos |
| Los tópicos aparecen y desaparecen | Enlace Wi-Fi inestable | Acercar los equipos. Evitar cambiar de red durante la sesión |
| Avisos `Failed to parse type hash` | El robot corre otra versión de ROS 2 | Son avisos; la comunicación funciona |
| Dos aplicaciones interfieren | Los contratos `/hri/*` no están aislados por robot | Una sola aplicación HRI por dominio ROS |

## Al cerrar

| Síntoma | Explicación |
|---|---|
| Código de salida 1 y `cancelled_or_ros_shutdown` tras `Ctrl+C` | Cierre normal por teclado. Revisar `stop_acknowledged` |
| El servidor de capacidades tarda en cerrar | Se observó cuando se perdió la red durante la sesión |
| Avisos `NNPACK` de PyTorch | Opción de CPU no disponible; el lanzamiento integrado ya la desactiva |

## Defecto conocido de Capabilities2

La versión evaluada informa éxito al pedir un proveedor que no existe, aunque no lo inicia. Por eso la aplicación verifica el proveedor después de adquirirlo, en lugar de confiar solo en esa respuesta.
