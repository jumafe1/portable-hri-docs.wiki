[← Portada](Home) · Siguiente: [Contratos, nodos y tópicos →](Contratos-nodos-y-tópicos)

## La idea central

Una aplicación que sigue a una persona necesita tres cosas: saber dónde está la persona, mover la base y, si el robot puede, hablar y escuchar. Si la aplicación llama directamente a la cámara, al micrófono o a los motores de un robot concreto, llevarla a otro robot obliga a reescribirla.

La arquitectura evita ese acoplamiento con una regla: **la aplicación solo conoce contratos comunes**. Un contrato dice qué se pide y qué se recibe (por ejemplo, «dame las personas que ves» o «muévete a esta velocidad»), sin decir cómo lo hace cada robot. Cada robot aporta **proveedores** que cumplen esos contratos con sus propios recursos, y un **perfil** que declara cuáles usar.

## Capas

```mermaid
flowchart TB
    APP["<b>Aplicación HRI</b><br/>Python · máquina de estados YASMIN<br/>Seguimiento, pausa por voz, parada"]
    CON["<b>Contratos comunes</b> /hri/*<br/>DetectPeople · MoveVelocity · TranscribeSpeech · Speak<br/>MoveRelative · OrientCamera"]
    CAP["<b>Capabilities2</b><br/>Registra contratos y proveedores<br/>Inicia, vigila y libera cada proveedor"]
    PER["<b>Perfil del robot</b> (YAML)<br/>Cámara, proveedores, recursos ROS, límites"]
    PRO["<b>Proveedores</b><br/>NAOqi · YOLO · Vosk · Whisper"]
    DRV["<b>Controlador del robot</b><br/>Cámara, micrófono, base, voz"]
    ROB(["Robot físico"])

    APP --> CON --> CAP --> PRO --> DRV --> ROB
    PER -. selecciona .-> CAP
    PER -. configura .-> APP
```

| Capa | Responsabilidad | Qué **no** sabe |
|---|---|---|
| Aplicación | Decidir cuándo seguir, girar, avanzar, pausar o detenerse | Nombres de tópicos, servicios o APIs de un robot |
| Contratos | Definir entradas, salidas y estados de cada capacidad | Quién los implementa |
| Capabilities2 | Iniciar el proveedor pedido, comprobar el vínculo con la aplicación y liberarlo | Qué hace la aplicación con la capacidad |
| Proveedores | Traducir un contrato a los recursos reales del robot o de un motor (YOLO, Vosk) | La lógica de interacción |
| Perfil | Declarar qué puede hacer el robot y con qué recursos | Cómo se decide el movimiento |
| Controlador | Exponer sensores y actuadores en ROS 2 | Que existe esta arquitectura |

## Conceptos

**Capacidad.** Una función que la aplicación puede pedir: detectar personas, moverse a una velocidad, hablar, transcribir voz.

**Contrato.** La definición común de una capacidad: mensajes, servicios y tópicos bajo `/hri/`. Vive en `portable-hri-interfaces`.

**Proveedor.** La implementación de un contrato para un robot o un motor. Vive en `portable-hri-providers`. Un mismo proveedor puede servir a varios robots cuando sus recursos se comportan igual: el proveedor de voz de NAO se usó en Pepper indicándole otro servicio de destino, y el proveedor de velocidad escrito para NAOqi mueve también la base del MentorPi.

**Perfil.** Un archivo YAML por robot. Declara el tamaño de la imagen, los proveedores, los tópicos propios del robot, los límites de velocidad y si tiene voz. La arquitectura no detecta la morfología del robot: el perfil la declara.

**Capabilities2.** Gestor de capacidades para ROS 2. La aplicación le pide una capacidad con un proveedor concreto; el servidor lo inicia, mantiene un vínculo con la aplicación y lo libera al terminar.

**YASMIN.** Biblioteca de máquinas de estados para ROS 2. Organiza el comportamiento en estados: establecer el vínculo, adquirir capacidades, seguir, detenerse y liberar.

## Recorrido de un dato

Así viaja la información durante el seguimiento. Los nombres de la izquierda cambian con el robot; los de `/hri/` son siempre los mismos.

```mermaid
flowchart LR
    CAM["Cámara del robot<br/><i>tópico del controlador</i>"] --> YOLO["yolo_node<br/>/yolo/detections"]
    YOLO --> DP["Proveedor<br/>YoloDetectPeople"]
    DP -- "/hri/people" --> APP["Aplicación<br/>regla de seguimiento"]
    APP -- "/hri/cmd_vel" --> MV["Proveedor<br/>MoveVelocity"]
    MV -- "tópico de la base" --> BASE["Base del robot"]
    MV -- "/hri/move_velocity/status" --> APP
```

1. El controlador publica la imagen.
2. `yolo_node` detecta objetos y publica en `/yolo/detections`.
3. `YoloDetectPeople` filtra las personas, conserva la marca de tiempo de la imagen y publica en `/hri/people`.
4. La aplicación decide una consigna de avance y giro y la publica en `/hri/cmd_vel`.
5. El proveedor de velocidad la limita, la vigila y la reenvía a la base.

## Regla de seguimiento

La regla usa solo la caja que rodea a la persona en la imagen:

- **Giro.** Proporcional a cuánto se aparta la persona del centro de la imagen.
- **Avance.** Proporcional a cuán pequeña se ve la persona. La cercanía se estima con el **ancho de la caja dividido por el ancho de la imagen** (`target_width_ratio`). Es una referencia visual, no una distancia en metros.
- **Avance mientras gira.** Si la persona está descentrada, el robot sigue avanzando más despacio (hasta un tercio) mientras corrige el rumbo.
- **Límites.** El avance y el giro máximos se declaran en el perfil de cada robot.

| Parámetro | NAO | Hiwonder MentorPi |
|---|---|---|
| Imagen | 320×240 | 160×120 |
| Ancho objetivo (`target_width_ratio`) | 0,33 | 0,25 |
| Avance máximo | 0,10 m/s | 0,30 m/s |
| Giro máximo | 0,10 rad/s | 0,40 rad/s |

## Comportamiento seguro

La base solo se mueve cuando hay información reciente y sin ambigüedad. En cualquier otro caso recibe velocidad cero.

| Situación | Respuesta |
|---|---|
| No hay persona en la imagen | Velocidad cero y espera. Reanuda sola cuando vuelve a verla |
| Hay más de una persona elegible | Velocidad cero y espera |
| La imagen tiene más de 0,75 s de antigüedad | Velocidad cero y espera imágenes recientes |
| La caja toca un borde lateral de la imagen | Velocidad cero |
| Para empezar o reanudar | Exige tres observaciones nuevas y válidas de una sola persona |
| Orden de voz de pausa | Pausa hasta una nueva orden de seguir |
| El proveedor de velocidad deja de recibir órdenes (300 ms) | Detiene la base |
| Se pierde el controlador de la base o hay otro emisor de velocidad | La aplicación solicita parada y termina |
| `Ctrl+C` | Solicita parada, libera las capacidades y termina |

Antes de habilitar el movimiento, la aplicación envía una orden cero y espera que el proveedor la confirme.

## Máquina de estados

```mermaid
stateDiagram-v2
    [*] --> Vinculo: establecer vínculo con Capabilities2
    Vinculo --> Saludo: si el perfil declara voz
    Vinculo --> Deteccion
    Saludo --> Deteccion: adquirir DetectPeople
    Deteccion --> Escucha: si el perfil declara micrófono
    Deteccion --> Movimiento
    Escucha --> Movimiento: adquirir MoveVelocity y confirmar orden cero
    Movimiento --> Seguimiento
    Seguimiento --> Seguimiento: seguir · esperar · pausar por voz
    Seguimiento --> Parada: Ctrl+C o fallo
    Parada --> Liberacion: velocidad cero confirmada
    Liberacion --> [*]
```

Un robot sin voz ni micrófono omite los estados de saludo y escucha: el seguimiento comienza cuando ve a una persona.

## Decisiones de diseño

| Decisión | Alternativa descartada | Motivo |
|---|---|---|
| Contratos y perfil por robot | Llamadas directas al controlador | La aplicación usa nombres comunes; el perfil y los proveedores resuelven lo específico |
| Máquina de estados YASMIN | Árbol de comportamiento | Los estados hacen explícita la prioridad de la pausa y dejan rastro de adquisición y liberación |
| Flujo continuo de detecciones | Consulta puntual | Cada mensaje dice de qué imagen proviene; un cuadro vacío se distingue de una interrupción |
| Velocidad continua | Encadenar desplazamientos relativos | Permite corregir la dirección con cada observación y enviar cero cuando falta información |
| Vosk con vocabulario acotado | Whisper para transcripción libre | Menor carga de CPU junto al detector; acepta solo órdenes completas |
| Ancho relativo de la caja | Altura relativa | Con una cámara baja, la cabeza o los pies salen del encuadre y la altura deja de indicar distancia |
| Límites de velocidad en el perfil | Un límite fijo para todos | Un humanoide que camina y una base de ruedas no admiten el mismo tope |
