[← Uso en NAO](Uso-en-NAO) · [Portada](Home) · Siguiente: [Agregar un robot →](Agregar-un-robot)

El Hiwonder MentorPi M1 es un vehículo con cuatro ruedas mecanum, una Raspberry Pi 5, un lidar y una cámara de profundidad. No pertenece al ecosistema NAOqi y no tiene voz ni micrófono. La aplicación es la misma que en NAO; cambia el perfil (`mentorpi.yaml`). Como el perfil no declara voz, el vehículo empieza a seguir en cuanto ve a una persona.

> **Seguridad.** El vehículo es más rápido que NAO (hasta 0,30 m/s). La primera ejecución de cada sesión debe hacerse con las ruedas en el aire. No se ha comprobado que el vehículo se detenga solo si pierde por completo la comunicación con el computador.

## Qué corre en cada equipo

| Equipo | Qué ejecuta |
|---|---|
| Vehículo (Raspberry Pi) | Su controlador ROS 2 Jazzy, dentro de un contenedor: cámara, base y sensores |
| Computador | La aplicación, Capabilities2 y YOLO |

Los dos se comunican por la red Wi-Fi que crea el propio vehículo.

## Paso a paso

### 1. Encender el vehículo

Encenderlo y esperar unos dos minutos. Para la primera prueba, apoyarlo sobre una caja con las ruedas en el aire.

### 2. Conectar el computador a la red del vehículo

El vehículo crea su propia red Wi-Fi (su nombre empieza por `HW-`). La contraseña es la de la guía del fabricante. Con esta red el computador queda sin internet.

### 3. Iniciar el controlador en el vehículo

Desde una terminal del computador:

```bash
ssh pi@192.168.149.1
docker exec -it sinfonia-jazzy-dev bash
bash launch_bringup.sh
```

La última terminal queda ocupada mostrando mensajes. Debe permanecer abierta durante toda la sesión.

Con este controlador la cámara publica una imagen de color de 160×120 píxeles, lo bastante liviana para cruzar el Wi-Fi sin compresión.

### 4. Poner el reloj en hora y comprobar la conexión

En otra terminal del computador, desde la raíz de este repositorio:

```bash
bash herramientas/preparar_carro.sh
```

El script está en la carpeta [`herramientas/`](https://github.com/jumafe1/portable-hri-docs/blob/main/herramientas) de este repositorio. Hace dos cosas:

- Iguala el reloj del vehículo con el del computador. El vehículo no conserva la hora al apagarse, y la aplicación descarta las imágenes que parecen antiguas.
- Mide durante diez segundos cómo llega la imagen.

Debe terminar con `OK: reloj e imagen sirven para probar`, con unas 12 imágenes por segundo. Si avisa «Conexión débil», acercar el computador al vehículo y repetir antes de continuar.

El reloj hay que ponerlo cada vez que se enciende el vehículo. La comprobación de conexión conviene hacerla antes de cada lanzamiento.

### 5. Lanzar la aplicación

Primero sin movimiento, para comprobar que detecta a la persona:

```bash
ros2 launch hri_reference_app aplicacion_hri.launch.py robot:=mentorpi \
  enable_motion:=false record_diagnostics:=true
```

Después con movimiento:

```bash
ros2 launch hri_reference_app aplicacion_hri.launch.py robot:=mentorpi record_diagnostics:=true
```

Qué comprobar, con las ruedas en el aire:

1. Persona lejos y al centro: las ruedas giran hacia adelante.
2. Persona a un lado: el vehículo gira hacia ella.
3. Persona cerca o fuera de la imagen: las ruedas se detienen.
4. `Ctrl+C` con las ruedas girando: se detienen.

### 6. Terminar

1. `Ctrl+C` en la aplicación.
2. `Ctrl+C` en la terminal del controlador del vehículo.
3. `exit` dos veces para salir del contenedor y de la sesión `ssh`.
4. Volver a la red Wi-Fi habitual.

## Perfil del vehículo

```yaml
robot: mentorpi
application:
  image_width: 160
  image_height: 120
  expected_frame: ascamera_color_0
  minimum_confidence: 0.65
  target_height_ratio: 0.75
  target_width_ratio: 0.25
  max_forward_speed: 0.30
  max_turn_speed: 0.40
  people_provider: hri_yolo_providers/YoloDetectPeople
  motion_provider: hri_naoqi_providers/NaoqiMoveVelocity
  detections_topic: /yolo/detections
  backend_remappings: [["/nao/cmd_vel", "/cmd_vel"]]
yolo:
  model: yolov8n.pt
  device: cpu
  input_image_topic: /ascamera/camera_publisher/rgb0/image
  image_reliability: 2
  namespace: yolo
  imgsz_height: 320
  imgsz_width: 320
```

Tres diferencias con el perfil de NAO resumen la adaptación:

- **No hay claves de voz ni de escucha.** La aplicación omite el saludo, la transcripción y las órdenes de voz.
- **`backend_remappings` dirige la velocidad al tópico `/cmd_vel` del vehículo.** El proveedor de velocidad es el mismo que en NAO.
- **Los límites de velocidad son los de una base de ruedas.**

La explicación de cada clave está en [Agregar un robot](Agregar-un-robot).

## Si la imagen del robot es demasiado grande para el Wi-Fi

Con el software de fábrica del vehículo la cámara publica a 640×480. Esa imagen, sin comprimir, no llegó a tiempo por el Wi-Fi: 0,3 imágenes por segundo y dos segundos de retraso. Hay dos soluciones:

- Usar un controlador que publique una imagen más pequeña, como el de este procedimiento.
- Comprimir la imagen en el robot y declarar `compressed_image_topic` en el bloque `yolo` del perfil. El lanzamiento la descomprime en el computador conservando la marca de tiempo. El repositorio `portable-hri-reference-system` incluye `scripts/comprimir_camara_robot.py` para el lado del robot.
