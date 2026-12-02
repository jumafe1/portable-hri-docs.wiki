[← Contratos, nodos y tópicos](Contratos-nodos-y-tópicos) · [Portada](Home) · Siguiente: [Uso en NAO →](Uso-en-NAO)

Estos pasos reproducen el espacio de trabajo usado en el laboratorio. El proyecto se desarrolló y probó sobre un espacio ya preparado; la instalación completa en una máquina vacía no se repitió de principio a fin, así que algún paso puede requerir ajustes.

## Requisitos

| Componente | Versión usada |
|---|---|
| Sistema operativo | Ubuntu 24.04, arquitectura x86_64 |
| ROS 2 | Jazzy |
| Middleware DDS | Cyclone DDS (`rmw_cyclonedds_cpp`) |
| Orquestación | YASMIN (`ros-jazzy-yasmin`, `ros-jazzy-yasmin-ros`) |
| Herramientas | `colcon`, `vcstool`, `rosdep` |
| Controlador del robot | El del robot que se vaya a usar. Para NAO y Pepper, el controlador SinfonIA/NAOqi del laboratorio, en su propio espacio de trabajo |

El computador usado tiene cuatro núcleos lógicos y no usa GPU: el detector corre en CPU.

## 1. Paquetes del sistema

```bash
sudo apt install ros-jazzy-rmw-cyclonedds-cpp ros-jazzy-yasmin ros-jazzy-yasmin-ros \
  python3-colcon-common-extensions python3-vcstool python3-rosdep
```

En el archivo de inicio de la terminal (o en cada terminal):

```bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

El robot y el computador deben usar el mismo middleware y el mismo `ROS_DOMAIN_ID`.

## 2. Código

```bash
mkdir -p ~/Documents/portable_hri_ws/src
cd ~/Documents/portable_hri_ws/src
git clone -b perf/whisper-follow-cpu https://github.com/jumafe1/portable-hri-reference-system.git
vcs import --skip-existing . < portable-hri-reference-system/portable_hri.repos
git -C portable-hri-interfaces switch perf/whisper-follow-cpu
git -C portable-hri-providers switch perf/whisper-follow-cpu
```

`portable_hri.repos` trae también las dependencias externas en versiones fijas: `capabilities2`, `naoqi_utilities_msgs` y `yolo_ros`.

La versión validada del proyecto está en la rama `perf/whisper-follow-cpu` de los tres repositorios propios.

| Repositorio | Versión validada |
|---|---|
| `portable-hri-interfaces` | `113dc97` |
| `portable-hri-providers` | `a620d69` |
| `portable-hri-reference-system` | `36d15ae` |

## 3. Ajuste de `yolo_ros`

El lanzamiento integrado usa dos opciones que se añaden con un parche incluido en el proyecto. Aplicarlo una sola vez sobre la copia recién descargada:

```bash
cd ~/Documents/portable_hri_ws
git -C src/yolo_ros apply --check ../portable-hri-reference-system/patches/yolo_ros-quiet-cpu.patch
git -C src/yolo_ros apply ../portable-hri-reference-system/patches/yolo_ros-quiet-cpu.patch
```

`yolo_ros` necesita además sus dependencias de Python (Ultralytics y PyTorch). Seguir las instrucciones de ese repositorio.

## 4. Compilación

Cargar primero ROS y, si se usa NAO o Pepper, el espacio de trabajo del controlador:

```bash
cd ~/Documents/portable_hri_ws
source /opt/ros/jazzy/setup.bash
source ~/Documents/naoqi/naoqi_ws/install/setup.bash    # solo con el controlador NAOqi
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Comprobación rápida:

```bash
ros2 pkg prefix hri_reference_app
ros2 launch hri_reference_app aplicacion_hri.launch.py --show-args
```

## 5. Modelos

Los modelos no se descargan al lanzar la aplicación. Deben estar en el disco antes.

| Modelo | Ubicación esperada | Cómo obtenerlo |
|---|---|---|
| YOLOv8n (`yolov8n.pt`) | Raíz del espacio de trabajo | Pesos publicados por Ultralytics |
| Vosk español pequeño | `models/vosk-model-small-es-0.42` en el espacio de trabajo | `bash src/portable-hri-reference-system/scripts/setup_vosk.sh` |
| Whisper `base.pt` (opcional) | `~/.cache/whisper/base.pt` | Solo para transcripción libre |

El script de Vosk crea además un entorno de Python propio en `.venvs/vosk`. Después de ejecutarlo:

```bash
colcon build --symlink-install --packages-select \
  hri_speech_providers hri_vosk_providers hri_whisper_providers hri_reference_app
source install/setup.bash
```

Un robot sin micrófono no necesita Vosk ni Whisper.

## 6. Cargar el entorno en cada terminal

```bash
cd ~/Documents/portable_hri_ws
source /opt/ros/jazzy/setup.bash
source ~/Documents/naoqi/naoqi_ws/install/setup.bash    # solo con el controlador NAOqi
source install/setup.bash
```

## Pruebas de software

No requieren robot. Desde `src/portable-hri-reference-system`, con el entorno cargado:

```bash
python3 tests/test_follow_controller.py
PYTHONPATH=tests:$PYTHONPATH python3 -m unittest \
  test_follow_motion test_follow_session test_follow_camera test_voice_commands \
  test_camera_geometry test_follow_launch test_integrated_hri test_follow_mode \
  test_follow_speech test_hri_diagnostics
```

En la versión validada pasan 63 pruebas del controlador y 229 de sesión, lanzamiento, voz y diagnóstico.

Las pruebas que inician nodos (archivos `*_probe.py`) deben ejecutarse en un dominio aislado, nunca junto a un robot:

```bash
ROS_DOMAIN_ID=171 ROS_LOCALHOST_ONLY=1 \
  python3 tests/capabilities_naoqi_move_velocity_probe.py --software-only
```

## Alternativa con Docker

El repositorio `portable-hri-reference-system` incluye una carpeta `docker/` con un contenedor de desarrollo y sus instrucciones. Se usó al inicio del proyecto para compilar y probar componentes sin robot.
