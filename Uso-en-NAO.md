[← Instalación](Instalación) · [Portada](Home) · Siguiente: [Uso en Hiwonder MentorPi →](Uso-en-Hiwonder-MentorPi)

En NAO la aplicación usa las cuatro capacidades: detecta a la persona, escucha órdenes, responde con voz y mueve la base.

> **Seguridad.** El robot camina. Ejecutar siempre con una persona supervisando, con espacio libre alrededor y lista para sostener el robot. Las órdenes de voz son un control de interacción, no un paro de emergencia.

## Antes de empezar

1. NAO encendido y en la misma red que el computador.
2. El controlador del robot corriendo en su propia terminal, con su procedimiento habitual. La aplicación no lo inicia ni lo modifica.
3. Una terminal nueva con el entorno cargado ([Instalación, paso 6](Instalación#6-cargar-el-entorno-en-cada-terminal)).
4. Ninguna otra aplicación HRI ni otro detector corriendo en el mismo dominio ROS.

## Ejecutar

```bash
ros2 launch hri_reference_app aplicacion_hri.launch.py record_diagnostics:=true
```

Un solo comando inicia la aplicación, Capabilities2, YOLO, Vosk y el observador de diagnóstico. La aplicación arranca **en pausa**.

1. Párate frente a la cámara, a un par de metros.
2. Di **«NAO, sígueme»**. El robot responde y empieza a seguirte.
3. Camina despacio. Si te apartas del centro, el robot gira hacia ti mientras avanza.
4. Di **«NAO, detente»**. El robot responde y queda en pausa.
5. Termina con `Ctrl+C`.

## Órdenes de voz

Cada orden debe empezar con la palabra de activación «NAO» y ser una frase completa de la lista.

| Para | Frases aceptadas |
|---|---|
| Seguir | «NAO, sígueme», «NAO, ven conmigo», «NAO, vuelve a seguirme» |
| Pausar | «NAO, detente», «NAO, para», «NAO, quédate quieto», «NAO, no me sigas», «NAO, no vengas conmigo», «NAO, no te muevas», «NAO, no sigas» |

- Una pausa por voz se mantiene hasta que se dé otra orden de seguir, aunque la persona siga a la vista.
- El robot no escucha mientras habla ni durante un segundo después, para no reconocer su propia voz.
- El vocabulario, las respuestas y la pausa inicial se cambian en `hri_reference_app/config/voice_commands.yaml`.

## Variantes

| Qué quieres | Comando |
|---|---|
| Comprobar visión y voz **sin mover el robot** | `ros2 launch hri_reference_app aplicacion_hri.launch.py enable_motion:=false` |
| Seguir **sin voz** (empieza a seguir al ver a la persona) | `ros2 launch hri_reference_app aplicacion_hri.launch.py transcribe_speech:=false` |
| Solo observar, sin voz ni movimiento | `ros2 launch hri_reference_app aplicacion_hri.launch.py transcribe_speech:=false enable_motion:=false` |
| Transcripción libre con Whisper, sin órdenes | `ros2 launch hri_reference_app aplicacion_hri.launch.py speech_backend:=whisper voice_commands:=false` |
| Ver todos los argumentos | `ros2 launch hri_reference_app aplicacion_hri.launch.py --show-args` |

Argumentos útiles:

| Argumento | Efecto |
|---|---|
| `record_diagnostics:=true` | Guarda tiempos, decisiones y carga del sistema en archivos |
| `target_width_ratio:=0.33` | Cercanía a la que deja de avanzar. Un valor mayor acerca más el robot |
| `max_forward_speed:=0.1`, `max_turn_speed:=0.1` | Topes de avance (m/s) y de giro (rad/s). No pueden superar 0,30 y 0,40 |
| `log_level:=info` | Muestra los mensajes informativos, ocultos por defecto |
| `greet:=true` | Activa un saludo inicial |

## Qué hace el robot en cada situación

| Situación | Comportamiento |
|---|---|
| Persona centrada y lejos | Avanza |
| Persona descentrada | Gira hacia ella y avanza más despacio |
| Persona cerca | Deja de avanzar; puede seguir girando para centrarla |
| La persona sale de la imagen | Se detiene y espera. Reanuda solo al volver a verla |
| Entra una segunda persona | Se detiene hasta que quede una sola |
| Las imágenes llegan con retraso | Se detiene hasta recibir imágenes recientes |

## Revisar una sesión

Con `record_diagnostics:=true`, al arrancar se imprime la ruta del registro:

```text
Diagnóstico HRI en archivo: ~/.ros/log/<fecha>/hri_diagnostics/summary.json
```

- `summary.json`: frecuencia de detección, antigüedad de las imágenes, segundos en cada estado y uso de CPU.
- `events.jsonl`: cada decisión del seguimiento y cada cambio de estado, con su hora.

Estados más frecuentes en el registro:

| Estado | Significado |
|---|---|
| `preview_following` | Siguiendo a la persona |
| `paused_by_voice` | En pausa por orden de voz |
| `person_missing` | No ve a nadie |
| `ambiguous_people` | Ve a más de una persona |
| `waiting_fresh_images` | Las imágenes llegan con más de 0,75 s |
| `target_too_close_visual` | La persona está cerca; no avanza |
| `reacquiring_person` | Reuniendo tres observaciones válidas para reanudar |

## Terminar

`Ctrl+C` en la terminal de la aplicación. La aplicación solicita la parada, libera las capacidades y cierra sus procesos. El controlador del robot sigue abierto.

Al cancelar, la salida puede mostrar `cancelled_or_ros_shutdown` y código 1. Es el cierre normal por teclado, no un fallo de parada.

## Modos individuales

El lanzamiento `hri_app.launch.py` ejecuta una sola capacidad. Sirve para comprobar un robot por partes antes de componerlas.

```bash
# Voz
ros2 launch hri_reference_app hri_app.launch.py mode:=speak robot:=nao text:="Hola"

# Detección de personas (requiere yolo_ros iniciado aparte sobre la cámara del robot)
ros2 launch hri_reference_app hri_app.launch.py mode:=detect_people robot:=nao

# Desplazamiento relativo de 10 cm hacia adelante, contrastado con la odometría
ros2 launch hri_reference_app hri_app.launch.py mode:=move_relative robot:=nao \
  x:=0.1 y:=0.0 theta:=0.0 confirm:=MOVER
```

Para Pepper se sustituye `robot:=nao` por `robot:=pepper`. Los modos disponibles son `speak`, `detect_people`, `move_relative`, `move_velocity`, `transcribe_speech` y `follow_person`; los argumentos de cada uno se consultan con `--show-args`. Los tres primeros se ejecutaron en NAO y en Pepper.
