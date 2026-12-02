[← Agregar un robot](Agregar-un-robot) · [Portada](Home) · Siguiente: [Solución de problemas →](Solución-de-problemas)

Esta página resume qué se probó, en qué robot y con qué resultado. Las notas de cada jornada están en la [bitácora](https://github.com/jumafe1/portable-hri-docs/blob/main/bitacora/README.md).

## Qué se validó en cada plataforma

| Función | NAO | Pepper | Hiwonder MentorPi |
|---|---|---|---|
| Voz, detección y desplazamiento relativo por separado | Confirmados | Confirmados | Detección confirmada. No tiene voz |
| Velocidad continua y seguimiento visual | Marcha, parada y recuperación observadas | Sin ensayo de seguimiento | Seguimiento físico observado |
| Seguimiento y pausa por voz en la misma sesión | Ciclo completo observado | Sin repetición | No aplica: no tiene voz |

Pepper quedó fuera de servicio tras un accidente durante el proyecto. Las pruebas hechas con él antes conservan su valor, pero no pudo repetirse en él la aplicación integrada.

## NAO: aplicación completa

El criterio fue completar en una sola sesión: inicio en pausa, orden de seguir, seguimiento observado, orden de detenerse y vuelta a pausa.

| Medida | Valor |
|---|---|
| Duración de la sesión | 179,8 s |
| Tiempo en estado de seguimiento | 129,5 s |
| Órdenes de voz aceptadas | 2 (de 3 transcripciones) |
| Frecuencia de percepción | 5,0 Hz |
| Mayor intervalo entre detecciones | 0,55 s |
| Recuperaciones de la persona | 6 |
| Esperas por imágenes antiguas | Ninguna |
| CPU media del computador | 64 % |

El operador confirmó que NAO siguió a la persona tras «NAO, sígueme» y se detuvo tras «NAO, detente».
[Registro de la sesión](https://github.com/jumafe1/portable-hri-reference-system/blob/36d15ae19070a4dab487089e9ee80399f8a9a398/results/follow_width_voice_20261117.json).

## Hiwonder MentorPi: la misma aplicación en otro robot

El criterio para una plataforma sin voz fue: empezar a seguir al ver a una persona, avanzar y girar hacia ella, y detenerse al perderla o al terminar la sesión.

| Medida | Primera sesión (límites de NAO) | Segunda sesión (límites del vehículo) |
|---|---|---|
| Duración | 73,6 s | 27,4 s |
| Tiempo en estado de seguimiento | 26,1 s | 10,5 s |
| Frecuencia de percepción | 9,9 Hz | 10,2 Hz |
| Antigüedad de las imágenes (percentil 95) | 0,24 s | 0,22 s |
| Avance ordenado, mediana / máximo | 0,047 / 0,084 m/s | 0,101 / 0,143 m/s |
| Giro máximo ordenado | 0,10 rad/s | 0,40 rad/s |
| Recuperaciones de la persona | 14 | 2 |

El operador confirmó que el vehículo avanzó hacia la persona, giró hacia el lado correcto y se detuvo al terminar la sesión.
[Registro de las sesiones](https://github.com/jumafe1/portable-hri-reference-system/blob/36d15ae19070a4dab487089e9ee80399f8a9a398/results/follow_mentorpi_20261125.json).

Entre las dos sesiones, tres intentos terminaron sin movimiento porque el computador estaba lejos del vehículo: las imágenes llegaron con más de 0,75 s de retraso y la aplicación retuvo la base. Al acercarlos funcionó. Es el comportamiento seguro previsto.

## NAO y Pepper: funciones individuales

| Prueba | Resultado |
|---|---|
| Voz en NAO y en Pepper con el mismo proveedor | Frase audible en los dos. En Pepper solo se indicó otro servicio de destino |
| Detección de personas | Confirmada en los dos |
| Desplazamiento relativo en NAO, objetivo 0,10 m | Diferencia de 0,05 m según la odometría, en el límite de la tolerancia |
| Desplazamiento relativo en Pepper, objetivo 0,50 m | Diferencia de 0,002 m según la odometría |

La comparación mide consistencia con la odometría del propio robot, no error respecto de una medición externa.

## Cronología

| Etapa | Qué se hizo |
|---|---|
| Semana 6 | Caracterización de capacidades. ROS 2 en Docker y evaluación de Capabilities2 con proveedores de prueba |
| Semana 7 | Conexión desde el laboratorio. Sensores y voz audible en NAO y Pepper |
| Semana 8 | Detección continua, desplazamiento relativo con odometría y los tres modos individuales |
| Octubre | Velocidad continua y primer seguimiento físico en NAO. Corrección de la identidad del emisor de velocidad |
| Inicio de noviembre | Parada y reanudación ante pérdidas de imagen y detecciones ambiguas. Comparación con y sin Whisper |
| Mediados de noviembre | Órdenes de voz con Vosk. Regla de cercanía por ancho. Ciclo completo en NAO |
| Final de noviembre | Seguimiento en el Hiwonder MentorPi. Límites de velocidad por robot |

## Hallazgos que cambiaron el diseño

| Observación | Decisión |
|---|---|
| El servicio de desplazamiento del controlador responde vacío | El proveedor comprueba el resultado con la odometría |
| Un hueco en las imágenes terminaba el seguimiento | Pausa recuperable: velocidad cero y reanudación con tres observaciones válidas |
| Con Whisper, la CPU rondó el 93 % y las imágenes envejecían | Vosk con vocabulario acotado para las órdenes |
| La cámara baja de NAO recorta cabeza o pies | La cercanía se estima con el ancho de la caja, no con la altura |
| La imagen de 640×480 no cruzaba el Wi-Fi del vehículo | Imagen más pequeña en origen, o compresión declarada en el perfil |
| A 0,10 m/s el vehículo resultaba demasiado lento | Límites de velocidad declarados en el perfil de cada robot |

## Pruebas de software

Antes de cada ensayo físico se ejecutaron pruebas sin robot.

| Conjunto | Pruebas |
|---|---|
| Regla de seguimiento | 63 |
| Sesión, lanzamiento, voz, cámara y diagnóstico | 229 |
| Proveedor de velocidad con base simulada | 24 comprobaciones, con los límites de NAO y con los del vehículo |

## Otros registros

El repositorio `portable-hri-reference-system` conserva en [`results/`](https://github.com/jumafe1/portable-hri-reference-system/tree/36d15ae19070a4dab487089e9ee80399f8a9a398/results) un archivo por ensayo. Entre ellos:

| Registro | Contenido |
|---|---|
| `follow_whisper_comparison_20261104.json` | Seguimiento con y sin Whisper en el mismo computador |
| `follow_person_wait_20261104.json` | Parada y reanudación del seguimiento |
| `vosk_voice_commands_20261111.json` | Órdenes de voz con audio sintético |
| `follow_stream_qos_comparison_20261111.json` | Recepción de imágenes con dos políticas de entrega |
| `velocity_source_identity_20261021.json` | Reproducción y corrección del fallo de identidad del emisor |
| `nao_move_relative_physical`, `pepper_move_relative_physical` | Desplazamientos relativos físicos |
| `nao_speak_physical`, `pepper_speak_via_nao_provider_physical` | Voz física en los dos humanoides |

## Qué no se midió

- La distancia entre la persona y el robot en metros, ni la distancia de frenado.
- La tasa de reconocimiento de voz con varios hablantes o con ruido.
- La precisión del detector sobre imágenes etiquetadas.
- El comportamiento del vehículo ante una pérdida total de la comunicación.

Las sesiones acreditan que cada secuencia ocurrió. Generalizar a otras personas, cámaras, redes y robots requiere nuevas repeticiones.
