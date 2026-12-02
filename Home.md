# Arquitectura modular basada en capacidades para la portabilidad de aplicaciones HRI sobre ROS 2

Documentación del proyecto de grado de **Julián Mauricio Ferreira Velásquez**, Ingeniería de Sistemas y Computación, Universidad de los Andes. Asesor: Mario Fernando De la Rosa Rosero.

Una aplicación de interacción humano-robot (HRI) suele quedar ligada al robot para el que se escribe. Esta arquitectura separa la lógica de la aplicación de los controladores del robot mediante **contratos comunes de capacidades**. La misma aplicación de seguimiento de personas se ejecutó en un humanoide **NAO** y en un vehículo **Hiwonder MentorPi**, cambiando el perfil del robot y no la lógica de seguimiento.

<p align="center">
  <img src="https://raw.githubusercontent.com/jumafe1/portable-hri-docs/main/imagenes/nao.jpg" alt="Robot NAO" height="260">
  &nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/jumafe1/portable-hri-docs/main/imagenes/hiwonder_mentorpi.jpg" alt="Hiwonder MentorPi M1" height="260">
</p>

## Empezar por aquí

| Si quieres… | Lee |
|---|---|
| Entender cómo está construido el sistema | [Arquitectura](Arquitectura) |
| Saber qué nodos, tópicos y servicios existen | [Contratos, nodos y tópicos](Contratos-nodos-y-tópicos) |
| Preparar un computador para ejecutarlo | [Instalación](Instalación) |
| Ejecutar la aplicación en NAO | [Uso en NAO](Uso-en-NAO) |
| Ejecutarla en el vehículo | [Uso en Hiwonder MentorPi](Uso-en-Hiwonder-MentorPi) |
| **Probar la arquitectura con otro robot** | [Agregar un robot](Agregar-un-robot) |
| Ver qué se probó y con qué resultado | [Pruebas y resultados](Pruebas-y-resultados) |
| Resolver un fallo al ejecutar | [Solución de problemas](Solución-de-problemas) |
| Conocer lo que falta | [Limitaciones y trabajo futuro](Limitaciones-y-trabajo-futuro) |

## Resultados en una mirada

| Plataforma | Qué se ejecutó | Resultado |
|---|---|---|
| NAO (humanoide bípedo) | Aplicación completa: visión, voz y movimiento con cuatro capacidades | Siguió a una persona tras «NAO, sígueme» y pasó a pausa tras «NAO, detente» en la misma sesión |
| Pepper (humanoide con base de ruedas) | Voz, detección de personas y desplazamiento relativo por separado | Las tres funciones se ejecutaron con los mismos contratos que en NAO |
| Hiwonder MentorPi M1 (vehículo de ruedas mecanum, sin voz) | La misma aplicación de seguimiento, con un perfil propio | Siguió a una persona sin modificar la lógica de seguimiento |

El detalle, las cifras y los registros están en [Pruebas y resultados](Pruebas-y-resultados).

## Estructura de este repositorio

```text
portable-hri-docs/
├── README.md        Esta portada
├── wiki/            Guía del proyecto: arquitectura, instalación, uso y extensión
├── imagenes/        Fotografías de los robots
├── bitacora/        Notas de trabajo y pruebas semanales (registro histórico)
└── herramientas/    Scripts de apoyo para inspeccionar y preparar un robot
```

- **`wiki/`** describe el sistema tal como quedó al cierre del proyecto. Es el punto de entrada recomendado.
- **`bitacora/`** conserva las notas escritas durante el desarrollo. Reflejan lo que se sabía en cada fecha y pueden contradecir el estado final. Su índice está en [bitacora/README.md](https://github.com/jumafe1/portable-hri-docs/blob/main/bitacora/README.md).

## Repositorios del proyecto

El código está separado por responsabilidad. La versión validada vive en la rama `perf/whisper-follow-cpu` de los tres repositorios de código.

| Repositorio | Contenido |
|---|---|
| [portable-hri-interfaces](https://github.com/jumafe1/portable-hri-interfaces) | Contratos de capacidades: mensajes, servicios y su descripción para Capabilities2 |
| [portable-hri-providers](https://github.com/jumafe1/portable-hri-providers) | Proveedores que implementan los contratos: NAOqi, YOLO, Vosk y Whisper |
| [portable-hri-reference-system](https://github.com/jumafe1/portable-hri-reference-system) | Aplicación de referencia, perfiles de robot, pruebas y registros de resultados |
| portable-hri-docs | Este repositorio |

## Cómo citar

J. M. Ferreira Velásquez, «Arquitectura modular basada en capacidades para la portabilidad de aplicaciones de interacción humano-robot sobre ROS 2», proyecto de grado, Departamento de Ingeniería de Sistemas y Computación, Universidad de los Andes, Bogotá, 2026.
