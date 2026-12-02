[← Uso en Hiwonder MentorPi](Uso-en-Hiwonder-MentorPi) · [Portada](Home) · Siguiente: [Pruebas y resultados →](Pruebas-y-resultados)

Esta guía explica cómo probar la arquitectura con un robot nuevo. El caso de referencia es el Hiwonder MentorPi: se incorporó con un perfil y sin escribir proveedores nuevos.

## Resumen

```mermaid
flowchart LR
    A["1 · Inventariar<br/>el robot"] --> B["2 · Decidir<br/>proveedores"]
    B --> C["3 · Escribir<br/>el perfil"]
    C --> D["4 · Probar sin<br/>movimiento"]
    D --> E["5 · Probar con<br/>movimiento"]
    E --> F["6 · Calibrar y<br/>documentar"]
```

La regla que guía todo el proceso: **la aplicación no se toca**. Lo específico del robot va en el perfil. Solo si el robot ofrece una interfaz que ningún proveedor existente entiende, se escribe un proveedor.

## Qué debe ofrecer el robot

| Para | El robot necesita | ¿Obligatorio? |
|---|---|---|
| Detectar personas | Una cámara que publique `sensor_msgs/Image` con marca de tiempo y `frame_id`, accesible desde el computador | Sí |
| Seguir | Una base que acepte `geometry_msgs/Twist` (avance en `linear.x`, giro en `angular.z`) | Sí, para moverse |
| Hablar | Un servicio de síntesis de voz | No |
| Escuchar | Un micrófono publicado como audio con marca de tiempo | No |

Un robot sin voz ni micrófono es válido: la aplicación se limita al seguimiento visual.

## 1. Inventariar el robot

Con el controlador del robot corriendo y el computador en su misma red:

```bash
bash herramientas/inspeccionar_carro.sh
```

El script [`inspeccionar_carro.sh`](https://github.com/jumafe1/portable-hri-docs/blob/main/herramientas/inspeccionar_carro.sh) solo lee. Guarda en un archivo los tópicos visibles con su tipo, el tamaño y el `frame_id` de cada cámara, su frecuencia real y quién publica y escucha los tópicos de velocidad. Aunque su nombre viene del vehículo, sirve para cualquier robot.

De ese inventario salen los datos del perfil:

| Dato | Dónde se ve | Clave del perfil |
|---|---|---|
| Tópico de la imagen de color | Lista de tópicos | `yolo.input_image_topic` |
| Ancho y alto de la imagen | `camera_info` o la propia imagen | `image_width`, `image_height` |
| `frame_id` de la imagen | Cabecera de la imagen | `expected_frame` |
| Tópico que escucha la base | Tópicos de tipo `Twist` con un suscriptor | `backend_remappings` |

Comprobar además dos condiciones que la aplicación exige:

- **Reloj sincronizado.** La aplicación descarta imágenes con más de 0,75 s. Si el reloj del robot está desfasado, todas parecen antiguas (o futuras).
- **La imagen llega a tiempo.** Medir frecuencia y retraso reales por la red. Una imagen grande sin comprimir puede no cruzar un enlace Wi-Fi.

## 2. Decidir los proveedores

Para cada capacidad, revisar si un proveedor existente sirve.

| Capacidad | Proveedor existente | Sirve si… | Si no sirve |
|---|---|---|---|
| `DetectPeople` | `hri_yolo_providers/YoloDetectPeople` | El robot publica una imagen que YOLO puede leer | Escribir un proveedor para otro detector |
| `MoveVelocity` | `hri_naoqi_providers/NaoqiMoveVelocity` | La base acepta `Twist` en un tópico. Pese a su nombre, no depende de NAOqi: basta remapear `/nao/cmd_vel` al tópico de la base | Escribir un proveedor para la interfaz de la base |
| `Speak` | `hri_naoqi_providers/NaoSpeak` | El robot ofrece el servicio de voz de NAOqi | Escribir un proveedor para su síntesis de voz, u omitir la capacidad |
| `TranscribeSpeech` | `VoskTranscribeSpeech`, `WhisperTranscribeSpeech` | El audio llega como PCM mono de 16 kHz con marca de tiempo | Adaptar el audio a ese formato, escribir otro proveedor u omitir la capacidad |

## 3. Escribir el perfil

Copiar un perfil existente a `hri_reference_app/config/<robot>.yaml` y ajustarlo. Para un robot sin voz, partir de `mentorpi.yaml`; con voz, de `nao.yaml`.

```yaml
robot: mirobot                      # debe coincidir con robot:=mirobot al lanzar
application:
  # --- Cámara ---
  image_width: 640                  # tamaño real de la imagen
  image_height: 480
  expected_frame: camera_color      # frame_id exacto de la imagen
  # --- Seguimiento ---
  minimum_confidence: 0.65          # confianza mínima de una detección
  target_width_ratio: 0.25          # ancho de la persona / ancho de la imagen al que deja de avanzar
  target_height_ratio: 0.75         # se usa solo si target_width_ratio es 0
  max_forward_speed: 0.10           # m/s; techo absoluto 0,30
  max_turn_speed: 0.10              # rad/s; techo absoluto 0,40
  # --- Proveedores ---
  people_provider: hri_yolo_providers/YoloDetectPeople
  motion_provider: hri_naoqi_providers/NaoqiMoveVelocity
  detections_topic: /yolo/detections
  backend_remappings: [["/nao/cmd_vel", "/cmd_vel"]]   # nombre interno del proveedor -> tópico real
  # --- Voz (opcional: las tres claves o ninguna) ---
  # speak_provider: hri_naoqi_providers/NaoSpeak
  # speak_language: Spanish
  # startup_text: "Hola, vamos a interactuar."
  # --- Escucha (opcional: las cinco claves o ninguna) ---
  # speech_provider: hri_vosk_providers/VoskTranscribeSpeech
  # speech_language: es
  # audio_input_format: naoqi_pcm_s16le
  # audio_topic: /mirobot/mic_stamped
  # audio_info_topic: /mirobot/mic_info
yolo:
  model: yolov8n.pt
  device: cpu
  input_image_topic: /mirobot/camera/image_raw
  image_reliability: 2              # 2 = BEST_EFFORT, recomendado por Wi-Fi
  namespace: yolo
  imgsz_height: 320
  imgsz_width: 320
  # compressed_image_topic: /mirobot/camera/image_raw/compressed   # opcional
```

Reglas que valida el lanzamiento:

- Las claves de `application` deben ser exactamente las de la plantilla. Los grupos de voz y de escucha son opcionales, pero cada uno va completo o no va.
- Las órdenes de voz necesitan los dos grupos: escuchar la orden y responderla.
- Un perfil con escucha necesita además, fuera de `application`, el bloque `vosk` (y `whisper_model` si se usa Whisper), como en `nao.yaml`.
- `max_forward_speed` y `max_turn_speed` no pueden superar 0,30 m/s y 0,40 rad/s. Empezar con los valores de NAO (0,10 y 0,10) y subirlos después de las pruebas.

Para usar el perfil hay dos opciones:

```bash
# Instalarlo con el paquete
colcon build --symlink-install --packages-select hri_reference_app
ros2 launch hri_reference_app aplicacion_hri.launch.py robot:=mirobot

# O indicarlo por su ruta, sin compilar
ros2 launch hri_reference_app aplicacion_hri.launch.py robot:=mirobot profile:=/ruta/mirobot.yaml
```

## 4. Probar sin movimiento

```bash
ros2 launch hri_reference_app aplicacion_hri.launch.py robot:=mirobot \
  enable_motion:=false record_diagnostics:=true
```

Pararse frente a la cámara lejos, a media distancia y cerca, y revisar `summary.json`:

| Qué revisar | Valor sano | Si no |
|---|---|---|
| `streams.people.samples` | Crece durante la sesión | La imagen no llega: revisar tópico, controlador y red |
| `streams.people.recent_hz` | 5 Hz o más | Poca capacidad de cómputo o de red |
| `streams.people.source_age_p95_s` | Menos de 0,5 s | Reloj desfasado o red lenta |
| Segundos en `preview_following` | Mayoría del tiempo con una persona delante | Revisar confianza mínima y encuadre |
| Segundos en `waiting_fresh_images` | Cerca de cero | Imágenes antiguas: reloj o red |

En `events.jsonl` queda el ancho de la caja de la persona en cada imagen. Anotar cuánto vale a la distancia a la que se quiere que el robot se detenga: ese es el `target_width_ratio`.

## 5. Probar con movimiento

Seguir este orden. No pasar al siguiente punto si el anterior falla.

1. **Base sin contacto con el suelo** (ruedas en el aire o robot sostenido) y límites de NAO.
2. Persona lejos y centrada: la base avanza **hacia adelante**. Si retrocede, el eje de la base está invertido.
3. Persona a un lado: la base gira **hacia la persona**. Si gira al contrario, el signo del giro está invertido.
4. Persona cerca, y persona fuera de la imagen: la base se detiene.
5. `Ctrl+C` con la base en movimiento: se detiene.
6. Cortar la comunicación con la base en movimiento: comprobar si el robot se detiene solo. La arquitectura detiene el envío de órdenes, pero no puede garantizar lo que hace el robot si deja de recibirlas.
7. En el suelo, con espacio libre y supervisión.

## 6. Calibrar y documentar

- Subir `max_forward_speed` y `max_turn_speed` solo si la base lo admite y las paradas del paso anterior funcionaron.
- Ajustar `target_width_ratio` hasta que el robot se detenga a la distancia deseada.
- Guardar el registro de la sesión y anotar qué se reutilizó, qué se adaptó y qué no está disponible. Un ejemplo es el [registro del MentorPi](https://github.com/jumafe1/portable-hri-reference-system/blob/36d15ae19070a4dab487089e9ee80399f8a9a398/results/follow_mentorpi_20261125.json).

## Cuándo y cómo escribir un proveedor

Hace falta un proveedor nuevo cuando el robot ofrece una interfaz que ninguno de los existentes traduce: por ejemplo, una base que no recibe `Twist`, o una voz que no es la de NAOqi.

Un proveedor de Capabilities2 tiene tres partes. `hri_naoqi_providers` sirve de modelo.

| Parte | Archivo de ejemplo | Contenido |
|---|---|---|
| Descripción | `capability_providers/NaoqiMoveVelocity.yaml` | Nombre del proveedor, contrato que implementa (`implements`) y clase que lo ejecuta (`runner`) |
| Ejecutor | `src/naoqi_move_velocity_runner.cpp` | Clase que hereda de `capabilities2_runner::RunnerBase`. Crea los tópicos o servicios del contrato y los traduce al robot |
| Registro | `plugins.xml`, `CMakeLists.txt`, `package.xml` | Exportan el ejecutor como complemento y la descripción como proveedor |

```yaml
# capability_providers/MiRobotMoveVelocity.yaml
name: MiRobotMoveVelocity
spec_version: 1.1
spec_type: provider
description: "Velocidad plana acotada para la base de MiRobot."
implements: hri_capability_interfaces/MoveVelocity
runner: mirobot_providers::MiRobotMoveVelocityRunner
```

El contrato obliga a más que reenviar mensajes. Un proveedor de `MoveVelocity` debe:

- Rechazar órdenes fuera de los límites o con valores no finitos.
- Detener la base si pasan 300 ms sin recibir una orden.
- Publicar su estado en `/hri/move_velocity/status` y confirmar cada orden cero.
- Aceptar un único emisor de órdenes y detenerse si aparece otro.
- Informar `backend_unavailable` si la base no está escuchando.
- Enviar cero al liberarse.

Las pruebas `tests/capabilities_naoqi_move_velocity_probe.py` del sistema de referencia comprueban estas condiciones con una base simulada, y sirven de lista de verificación para un proveedor nuevo.

Una vez instalado, el proveedor se selecciona desde el perfil:

```yaml
motion_provider: mirobot_providers/MiRobotMoveVelocity
```

## Caso de referencia: Hiwonder MentorPi

| Elemento | Qué se hizo |
|---|---|
| Lógica de seguimiento | Sin cambios |
| Contratos | Sin cambios |
| Proveedor de detección | Reutilizado (`YoloDetectPeople`) |
| Proveedor de velocidad | Reutilizado (`NaoqiMoveVelocity`), con remapeo a `/cmd_vel` |
| Perfil | Nuevo: cámara de 160×120, base, límites y sin voz |
| Código común | Dos generalizaciones: los grupos de voz y escucha pasaron a ser opcionales, y los límites de velocidad pasaron al perfil |
| Voz y órdenes | No aplican: el vehículo no tiene altavoz ni micrófono |

La primera sesión en la que el vehículo siguió a una persona usó los límites de NAO y solo requirió el perfil. Los límites por robot se añadieron después, porque a 0,10 m/s el vehículo resultaba demasiado lento.

## Lista de verificación

- [ ] El computador ve los tópicos del robot y los dos usan el mismo middleware y dominio.
- [ ] Los relojes del robot y del computador están sincronizados.
- [ ] La imagen llega con menos de 0,5 s de retraso.
- [ ] El perfil declara el tamaño y el `frame_id` reales de la imagen.
- [ ] El tópico de la base tiene un suscriptor y ningún otro programa publica en él.
- [ ] La sesión sin movimiento detecta a la persona y permanece en `preview_following`.
- [ ] Con la base sin contacto con el suelo: avanza, gira hacia la persona y se detiene.
- [ ] Se comprobó qué hace el robot al perder la comunicación.
- [ ] Los límites de velocidad y el ancho objetivo quedaron calibrados y registrados.
