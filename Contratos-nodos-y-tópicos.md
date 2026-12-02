[← Arquitectura](Arquitectura) · [Portada](Home) · Siguiente: [Instalación →](Instalación)

Esta página es la referencia rápida de los elementos de ROS 2 del sistema. El detalle de cada mensaje y parámetro está en los repositorios de código.

## Contratos de capacidades

Seis contratos, definidos en el paquete `hri_capability_interfaces` del repositorio [portable-hri-interfaces](https://github.com/jumafe1/portable-hri-interfaces).

| Capacidad | Para qué sirve | Proveedores disponibles | Estado |
|---|---|---|---|
| `Speak` | Decir un texto en un idioma | `NaoSpeak` | Probado en NAO y Pepper |
| `DetectPeople` | Publicar las personas vistas en cada imagen | `YoloDetectPeople` | Probado en NAO, Pepper y MentorPi |
| `MoveRelative` | Desplazarse a un punto relativo y comprobarlo con la odometría | `NaoqiMoveRelative` | Probado en NAO y Pepper |
| `MoveVelocity` | Recibir consignas continuas de avance y giro | `NaoqiMoveVelocity` | Probado en NAO y MentorPi |
| `TranscribeSpeech` | Convertir audio del micrófono en texto | `VoskTranscribeSpeech`, `WhisperTranscribeSpeech` | Probado en NAO |
| `OrientCamera` | Orientar la cámara en elevación | `NaoqiOrientCamera` | Opcional. Verificado solo con interfaces simuladas |

## Recursos públicos (`/hri/*`)

Son los únicos nombres que usa la aplicación. No cambian de un robot a otro.

| Recurso | Clase | Tipo | Contenido |
|---|---|---|---|
| `/hri/speak` | Servicio | `srv/Speak` | Texto e idioma. Responde éxito, proveedor y mensaje |
| `/hri/people` | Tópico | `msg/PersonDetection2DArray` | Marca de tiempo de la imagen y, por persona, confianza, centro, ancho y alto de la caja |
| `/hri/detect_people` | Servicio | `srv/DetectPeople` | Consulta puntual con confianza mínima y antigüedad máxima |
| `/hri/move_relative` | Servicio | `srv/MoveRelative` | Objetivo (x, y, θ). Responde el desplazamiento alcanzado según la odometría |
| `/hri/cmd_vel` | Tópico | `geometry_msgs/msg/Twist` | Consigna continua de avance y giro |
| `/hri/move_velocity/status` | Tópico | `std_msgs/msg/String` | Estado del proveedor de velocidad (`ready`, `moving`, `stopped`, o el motivo de un fallo) |
| `/hri/speech/transcribe` | Servicio | `srv/TranscribeSpeech` | Inicio de una captura puntual o continua |
| `/hri/speech/transcript` | Tópico | `msg/SpeechTranscript` | Texto reconocido, idioma e indicador de resultado final |
| `/hri/speech/capture_status` | Tópico | `msg/SpeechCaptureStatus` | Estado de la captura y fragmentos en cola o descartados |
| `/hri/camera/orient` | Servicio | `srv/OrientCamera` | Elevación solicitada para la cámara |
| `/hri/camera/orientation` | Tópico | `msg/CameraOrientation` | Orientación medida y estado del movimiento |

Los tipos `srv/...` y `msg/...` pertenecen a `hri_capability_interfaces`.

Además, la aplicación publica `/hri/follow_person/preview` con la decisión tomada ante cada imagen. Es la fuente del observador de diagnóstico.

### Mensaje de personas

```text
PersonDetection2DArray
  std_msgs/Header header        # marca de tiempo y frame de la imagen original
  PersonDetection2D[] people    # lista vacía = imagen reciente sin personas
  string provider

PersonDetection2D
  float64 confidence
  string  tracking_id
  float64 center_x, center_y    # píxeles
  float64 width, height         # píxeles
```

Una lista vacía con una marca de tiempo reciente significa «hay imagen y no hay nadie». La ausencia de mensajes significa «no hay información». La aplicación trata los dos casos de forma distinta.

## Procesos que se ejecutan

El lanzamiento integrado `aplicacion_hri.launch.py` inicia estos procesos. El controlador del robot se inicia aparte.

| Proceso | Paquete | Función |
|---|---|---|
| `hri_app` | `hri_reference_app` | Aplicación. Ejecuta la máquina de estados, adquiere las capacidades, aplica la regla de seguimiento y la política de órdenes de voz |
| `capabilities2_server_node` | `capabilities2` | Registra contratos y proveedores, inicia y libera el ejecutor de cada proveedor y vigila el vínculo con la aplicación |
| Ejecutores de proveedores | `hri_naoqi_providers`, `hri_yolo_providers`, `hri_vosk_providers`, `hri_whisper_providers` | Complementos que el servidor carga al adquirir una capacidad. Traducen el contrato a los recursos del robot |
| `yolo_node` | `yolo_ros` | Detector. Procesa la imagen indicada en el perfil y publica `/yolo/detections` |
| `vosk_worker` o `whisper_worker` | `hri_vosk_providers`, `hri_whisper_providers` | Reconocedor de voz. Solo si el perfil declara micrófono |
| `hri_diagnostics` | `hri_reference_app` | Observador opcional (`record_diagnostics:=true`). Escribe `summary.json` y `events.jsonl` |

Servicios de Capabilities2 que usa la aplicación: `/capabilities/establish_bond`, `/capabilities/use_capability` y `/capabilities/free_capability`.

## Recursos propios de cada robot

La aplicación no los nombra. Aparecen solo en el perfil y en los proveedores.

| Función | NAO | Pepper | Hiwonder MentorPi |
|---|---|---|---|
| Imagen para el detector | `/nao/camera/front/image_raw` | `/pepper/camera/front/image_raw` | `/ascamera/camera_publisher/rgb0/image` |
| Audio | `/nao/mic_stamped`, `/nao/mic_info` | `/pepper/mic_stamped`, `/pepper/mic_info` | No tiene |
| Síntesis de voz | Servicio `/nao/say` | Servicio `/pepper/say` | No tiene |
| Desplazamiento relativo | `/nao/move_to`, `/nao/odom` | `/pepper/move_to`, `/pepper/odom` | No utilizado |
| Velocidad continua | `/nao/cmd_vel` | `/pepper/cmd_vel` | `/cmd_vel` |

En Pepper, los recursos de audio y de velocidad continua se inventariaron pero la aplicación no llegó a utilizarlos.

## Dónde está cada cosa en el código

| Responsabilidad | Archivo (repositorio `portable-hri-reference-system`) |
|---|---|
| Lanzamiento integrado y validación del perfil | `hri_reference_app/launch/aplicacion_hri.launch.py` |
| Lanzamiento de modos individuales | `hri_reference_app/launch/hri_app.launch.py` |
| Perfiles de robot | `hri_reference_app/config/nao.yaml`, `mentorpi.yaml` |
| Vocabulario y respuestas de voz | `hri_reference_app/config/voice_commands.yaml` |
| Máquina de estados | `hri_reference_app/scripts/follow_mode.py` |
| Regla de seguimiento (sin dependencias de ROS) | `hri_reference_app/scripts/follow_controller.py` |
| Sesión de seguimiento y recuperación | `hri_reference_app/scripts/follow_session.py` |
| Envío de velocidad por el contrato | `hri_reference_app/scripts/follow_motion.py` |
| Escucha y órdenes de voz | `follow_speech.py`, `voice_commands.py`, `voice_command_policy.py` |
| Observador de diagnóstico | `hri_reference_app/scripts/hri_diagnostics.py` |
| Pruebas | `tests/` |
| Registros de las pruebas físicas | `results/` |
