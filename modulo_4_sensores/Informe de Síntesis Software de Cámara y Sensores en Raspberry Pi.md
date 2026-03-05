# Informe de Síntesis: Software de Cámara y Sensores en Raspberry Pi

## Resumen Ejecutivo

Este informe sintetiza la documentación técnica sobre el ecosistema de software de cámara y el uso de sensores en dispositivos Raspberry Pi. La transición al stack de software moderno basado en `libcamera` y las aplicaciones `rpicam-apps` es un cambio fundamental que deja obsoleto el sistema heredado (`raspistill`, `raspivid`). `libcamera` proporciona una API robusta y de código abierto que minimiza el código propietario, mientras que `rpicam-apps` ofrece un conjunto de herramientas de línea de comandos exhaustivas para la captura de imágenes, grabación de video, streaming en red y procesamiento avanzado.

Existen dos vías principales para la visión por computadora: el puerto de cámara dedicado **CSI**, que ofrece alto rendimiento, baja latencia y mínimo uso de CPU; y las **webcams USB**, que brindan flexibilidad y facilidad de uso a costa de un mayor consumo de recursos y menor control. La elección depende de los requisitos del proyecto, siendo CSI la opción recomendada para aplicaciones de visión en tiempo real y análisis intensivo.

Más allá de las cámaras, la interacción con el mundo físico se logra a través de los pines GPIO. Una limitación clave de la Raspberry Pi es su carencia de entradas analógicas nativas, lo que exige el uso de sensores con salida digital o conversores analógico-digitales (ADC) externos. Para controlar actuadores de alta potencia, como los que operan con voltaje de red, es imperativo el uso de relés con aislamiento óptico, siguiendo estrictas prácticas de seguridad para prevenir riesgos eléctricos fatales. La arquitectura recomendada para sistemas integrados sigue un flujo lógico de **Sensor → Decisión → Actuación**, separando la lógica de hardware y manejando las excepciones de forma rigurosa.

---

## 1. Fundamentos del Ecosistema de Sensores y Cámaras

### 1.1 La Realidad Técnica de los GPIO: Digital vs. Analógico

A diferencia de plataformas como Arduino, la Raspberry Pi no posee entradas analógicas nativas. Todos sus pines GPIO operan exclusivamente con señales digitales (0 o 1). Esto tiene implicaciones directas en la selección de sensores:

- **Sensores Analógicos:** No pueden ser leídos directamente. Requieren un componente intermedio, como un conversor analógico-digital (ADC), para transformar la señal analógica en un valor digital que la Raspberry Pi pueda interpretar.
- **Sensores Digitales:** Se pueden conectar directamente a los pines GPIO. Estos sensores, como los de temperatura DHT o los de movimiento PIR, utilizan protocolos digitales para comunicar sus lecturas. Es un error común asumir que cualquier sensor puede conectarse a un pin y ser leído; en Raspberry Pi, el tipo de señal es crucial.

### 1.2 Arquitectura de Sistema: Sensor → Decisión → Actuación

Un sistema robusto y fiable sigue un flujo de trabajo estructurado que separa la captura de datos, el procesamiento lógico y la acción física.

1.  **Sensor:** Un componente (cámara, sensor de temperatura, etc.) captura datos del entorno.
2.  **Decisión:** El software en la Raspberry Pi procesa los datos recibidos y, basándose en una lógica predefinida, toma una decisión.
3.  **Actuación:** Si la decisión lo requiere, se activa un actuador (relé, motor, etc.) para interactuar con el mundo real.

**Ejemplos:**

- Sensor de Temperatura > X → Encender un ventilador a través de un relé.
- Sensor de Movimiento Detectado → Capturar una imagen con la cámara.

Mezclar la lectura de sensores y el control de actuadores sin una estructura definida conduce a un código frágil y potencialmente peligroso.

### 1.3 Cámaras: La Disyuntiva entre Rendimiento (CSI) y Flexibilidad (USB)

La Raspberry Pi ofrece dos métodos principales para la captura de imágenes y video, cada uno con sus propias ventajas y limitaciones.

| Característica  | Interfaz CSI (Cámara Oficial)               | Interfaz USB (Webcam)                                |
| :-------------- | :------------------------------------------ | :--------------------------------------------------- |
| **Acceso**      | Conexión directa al SoC (System on Chip)    | Compite por el bus USB con otros periféricos         |
| **Rendimiento** | Alta velocidad y mejor rendimiento general  | Mayor latencia y menor rendimiento                   |
| **Uso de CPU**  | Bajo, gracias al procesamiento en hardware  | Mayor uso de CPU para procesar la señal              |
| **Soporte**     | Nativo y optimizado a través de `libcamera` | Dependiente del controlador del kernel y del chipset |

- **Cámaras CSI:** Son ideales para aplicaciones de alto rendimiento como visión en tiempo real, análisis de video intensivo y streaming de baja latencia.
- **Webcams USB:** Son adecuadas para prototipado rápido, capturas ocasionales y proyectos donde el rendimiento no es crítico.

---

## 2. El Stack de Software Moderno: `libcamera` y `rpicam-apps`

La documentación oficial de Raspberry Pi ha estandarizado el uso de un nuevo stack de software, desaconsejando activamente las herramientas heredadas (`raspistill`, `raspivid`, `Picamera`) que están obsoletas, sin soporte y no son compatibles con los módulos de cámara más recientes.

### 2.1 Introducción a `libcamera`

`libcamera` es una biblioteca de software de código abierto diseñada para soportar sistemas de cámara directamente desde el sistema operativo Linux en procesadores Arm. Sus características clave son:

- **API en C++:** Proporciona una interfaz para configurar la cámara y solicitar fotogramas.
- **Código Abierto:** Minimiza el código propietario que se ejecuta en la GPU de Broadcom.
- **Control del Hardware:** Utiliza un controlador de canalización personalizado para gestionar el sensor y el Procesador de Señal de Imagen (ISP).
- **Algoritmos Integrados:** Contiene algoritmos de procesamiento de imagen (IPA) como control automático de exposición/ganancia (AEC/AGC), balance de blancos automático (AWB) y corrección de sombreado de lente (ALSC).

### 2.2 Las Aplicaciones `rpicam-apps`

Basadas en `libcamera`, las `rpicam-apps` son un conjunto de aplicaciones de línea de comandos preinstaladas en Raspberry Pi OS que permiten capturar imágenes y videos.

| Aplicación      | Función Principal                                                                               |
| :-------------- | :---------------------------------------------------------------------------------------------- |
| `rpicam-hello`  | Equivalente a un "hola mundo"; inicia una vista previa de la cámara en pantalla.                |
| `rpicam-still`  | Captura imágenes fijas con opciones avanzadas, emulando muchas características de `raspistill`. |
| `rpicam-jpeg`   | Aplicación más simple para capturar imágenes en formato JPEG.                                   |
| `rpicam-vid`    | Graba secuencias de video. Utiliza codificación por hardware H.264 cuando está disponible.      |
| `rpicam-raw`    | Captura fotogramas Bayer sin procesar directamente desde el sensor, sin procesamiento del ISP.  |
| `rpicam-detect` | Captura imágenes JPEG al detectar objetos específicos. Requiere TensorFlow Lite.                |

### 2.3 Análisis Detallado de las Aplicaciones `rpicam-apps`

#### `rpicam-hello`: Vista Previa y Diagnóstico

Esta herramienta es fundamental para verificar la conexión y el funcionamiento de la cámara.

- **Uso Básico:** `rpicam-hello` muestra una vista previa durante 5 segundos.
- **Vista Previa Indefinida:** `rpicam-hello --timeout 0` la mantiene activa hasta que se interrumpe manualmente.
- **Sin Vista Previa:** La bandera `-n` o `--nopreview` suprime la ventana de visualización.
- **Información en Pantalla:** La opción `--info-text` permite mostrar metadatos en tiempo real, como la ganancia de color (%rg, %bg).

#### `rpicam-still` y `rpicam-jpeg`: Captura de Imágenes Fijas

Ambas aplicaciones capturan imágenes, pero `rpicam-still` es más versátil.

- **Captura JPEG:** `rpicam-still -o test.jpg` o `rpicam-jpeg --output test.jpg`.
- **Múltiples Formatos:** `rpicam-still` puede guardar en PNG, BMP y formatos binarios RGB/YUV usando la opción `--encoding`.
- **Captura RAW:** `rpicam-still --raw -o test.jpg` guarda una imagen JPEG y un archivo DNG (Adobe Digital Negative) con los datos crudos del sensor.
- **Largas Exposiciones:** Es posible realizar exposiciones de varios segundos desactivando los algoritmos automáticos: `rpicam-still -o long.jpg --shutter 100000000 --gain 1 --awbgains 1,1 --immediate`.
- **Time-lapse:** La opción `--timelapse` permite capturar una secuencia de imágenes a intervalos definidos, que luego se pueden unir en un video con herramientas como ffmpeg.

#### `rpicam-vid`: Grabación de Vídeo

Esta aplicación genera un flujo de bits de video codificado.

- **Grabación Básica:** `rpicam-vid -t 10s -o test.h264` graba un video de 10 segundos.
- **Formato Contenedor:** En Raspberry Pi 5, se puede exportar directamente a MP4 (`-o test.mp4`). En modelos anteriores, se requiere el backend libav (`--codec libav -o test.mp4`).
- **Códecs:** Además de H.264, soporta MJPEG (`--codec mjpeg`) y YUV420 sin comprimir.
- **Segmentación:** La opción `--segment` permite dividir la grabación en archivos más pequeños, útil para crear secuencias de JPEGs a partir de un stream MJPEG.
- **Alta Velocidad de Cuadros:** Para capturar a más de 60 fps (ej. 120 fps), se recomienda usar la opción `--level 4.2`, desactivar la eliminación de ruido (`--denoise cdn_off`) y ajustar la resolución.

#### `rpicam-raw`: Captura de Fotogramas Bayer

Graba video como una secuencia de fotogramas RAW sin procesar.

- **Uso:** `rpicam-raw -t 2000 -o test.raw` graba un clip de 2 segundos.
- **Archivos por Fotograma:** La opción `--segment 1` guarda cada fotograma en un archivo individual.

---

## 3. Configuración y Opciones Avanzadas de la Cámara

Las aplicaciones `rpicam-apps` ofrecen un control granular a través de una amplia gama de opciones de línea de comandos.

### 3.1 Opciones Comunes de Configuración

- `--list-cameras`: Enumera todas las cámaras conectadas y sus modos de sensor disponibles.
- `--camera <index>`: Selecciona la cámara a utilizar por su índice.
- `--width <px>` y `--height <px>`: Establecen la resolución de la imagen o video capturado.
- `--timeout <ms>`: Define la duración de la vista previa o la grabación.
- `--preview <x,y,w,h>`: Define la posición y tamaño de la ventana de vista previa.
- `--rotation <0|180>`: Rota la imagen 180 grados.
- `--hflip` y `--vflip`: Invierten la imagen horizontal o verticalmente.
- `--roi <x,y,w,h>`: Define una región de interés (Region of Interest) para recortar la imagen del sensor. Los valores son proporcionales (0 a 1).

### 3.2 Control de Imagen y Algoritmos

Estas opciones ajustan el procesamiento de imagen realizado por el ISP.

- `--sharpness`, `--contrast`, `--brightness`, `--saturation`: Aceptan valores numéricos (generalmente alrededor de 1.0 para el valor por defecto) para ajustar estos parámetros.
- `--ev <valor>`: Ajusta la compensación del valor de exposición (EV).
- `--shutter <µs>`: Fija el tiempo de exposición en microsegundos.
- `--gain <valor>`: Establece la ganancia analógica y digital combinada.
- `--metering <mode>`: Cambia el modo de medición de exposición (centre, spot, average).
- `--awb <mode>`: Fija el modo de balance de blancos automático (auto, incandescent, daylight, etc.).
- `--awbgains <r,b>`: Desactiva el AWB y establece manualmente las ganancias de los canales rojo y azul.
- `--denoise <mode>`: Controla el algoritmo de eliminación de ruido (auto, off, cdn_off).
- `--tuning-file <path>`: Permite especificar un archivo de ajuste personalizado para controlar en detalle los algoritmos del ISP.

### 3.3 Uso de Múltiples Cámaras y Sincronización por Software

`libcamera` permite el uso de múltiples cámaras, ya sea en placas como el Compute Module o a través de multiplexores. Una característica avanzada es la sincronización de cámaras por software, que no requiere hardware adicional.

- **Funcionamiento:** Se designa una cámara como "servidor", que emite mensajes de temporización en la red. Las otras cámaras ("clientes") escuchan estos mensajes y ajustan ligeramente la duración de sus fotogramas para alinearse con el servidor.
- **Precisión:** Se espera una sincronización del inicio de los fotogramas del orden de "varias decenas de microsegundos" cuando se usan cámaras idénticas en el mismo dispositivo.
- **Implementación en `rpicam-vid`:** Se utiliza la opción `--sync`.
  - Cliente: `rpicam-vid --camera 1 --sync client ...`
  - Servidor: `rpicam-vid --camera 0 --sync server ...`

---

## 4. Capacidades Avanzadas y Casos de Uso

### 4.1 Streaming de Vídeo en Red

`rpicam-vid` es una herramienta potente para transmitir video en red, especialmente cuando se combina con el backend libav.

- **UDP:** Envía el stream a una dirección IP y puerto específicos. Es preferible encapsularlo en un Transport Stream (MPEG-TS) para mayor compatibilidad.
  - Comando Servidor: `rpicam-vid -t 0 -n --codec libav --libav-format mpegts -o udp://<ip-addr>:<port>`
- **TCP:** Permite que un cliente se conecte al servidor para recibir el stream.
  - Comando Servidor: `rpicam-vid -t 0 -n --codec libav --libav-format mpegts -o tcp://0.0.0.0:<port>?listen=1`
- **RTSP:** Se puede configurar un servidor RTSP utilizando herramientas como `vlc` que reciben el stream de `rpicam-vid`.
- **WebRTC (MediaMTX):** Para streaming a navegadores web, herramientas de terceros como MediaMTX simplifican enormemente el proceso, permitiendo configurar la cámara Raspberry Pi como fuente (source: rpiCamera).
- **Streaming con Audio:** La opción `--libav-audio` añade una pista de audio al stream cuando se usan formatos contenedores que lo soportan.

### 4.2 Post-procesamiento de Imágenes

El framework de post-procesamiento de `rpicam-apps` permite aplicar "etapas" de análisis o manipulación de imágenes en tiempo real mediante archivos de configuración JSON.

- **Etapas Integradas:**
  - `negate`: Invierte los colores de la imagen.
  - `hdr`: Aplica un efecto de Alto Rango Dinámico, combinando varios fotogramas o usando Compresión de Rango Dinámico (DRC) en uno solo para mejorar los detalles en zonas oscuras y claras.
  - `motion_detect`: Analiza el stream de baja resolución para detectar movimiento en una región de interés.
- **Etapas con OpenCV:** Requieren compilar `rpicam-apps` con soporte para OpenCV.
  - `sobel_cv`: Aplica un filtro Sobel para resaltar los bordes.
  - `face_detect_cv`: Detecta rostros usando clasificadores Haar.
  - `annotate_cv`: Dibuja texto superpuesto en la imagen, útil para mostrar metadatos como el número de fotograma o la exposición.
- **Etapas con TensorFlow Lite (TFLite):** Habilitan capacidades de IA, requiriendo TFLite y una recompilación.
  - `object_classify_tf`: Clasifica objetos en la imagen usando modelos como MobileNet.
  - `pose_estimation_tf`: Estima la pose de una persona.
  - `object_detect_tf`: Detecta y dibuja un cuadro delimitador alrededor de objetos reconocidos.
  - `segmentation_tf`: Realiza segmentación semántica, clasificando a qué categoría pertenece cada píxel.

---

## 5. Alternativas y Ecosistema de Desarrollo

### 5.1 Uso de Webcams USB con `fswebcam`

Para casos de uso más simples, una webcam USB es una alternativa viable. La herramienta `fswebcam` facilita su uso.

1.  **Instalación:** `sudo apt install fswebcam`
2.  **Permisos:** `sudo usermod -a -G video <username>`
3.  **Captura Básica:** `fswebcam image.jpg`
4.  **Opciones Clave:**
    - `-r 1280x720`: Establece la resolución.
    - `--no-banner`: Elimina el banner con la marca de tiempo que se añade por defecto.
5.  **Automatización:** Se pueden crear scripts Bash y programar su ejecución con `cron` para capturar imágenes a intervalos regulares, creando un sistema de time-lapse o vigilancia.

### 5.2 Acceso desde Python con `Picamera2`

Para los desarrolladores de Python, la biblioteca `Picamera2` es el reemplazo moderno y oficial de la antigua `Picamera`. Está basada en `libcamera` y proporciona una API Python fácil de usar. Viene preinstalada en las versiones recientes de Raspberry Pi OS.

### 5.3 Compilación desde Fuente y Bajo Nivel

Para usuarios avanzados, es posible compilar `libcamera` y `rpicam-apps` desde el código fuente. Esto permite:

- Acceder a las últimas características.
- Habilitar soporte para librerías opcionales como OpenCV y TFLite.
- Aplicar optimizaciones específicas para el hardware.
- Crear aplicaciones personalizadas basadas en el código de `rpicam-apps`.

A un nivel más bajo, la interacción con el hardware de la cámara se gestiona a través de controladores V4L2 y la interfaz Unicam. El controlador del kernel `bcm2835-unicam` interactúa con los subdispositivos para entregar fotogramas sin procesar al sistema.

---

## 6. Actuadores y Prácticas de Seguridad

### 6.1 Control de Cargas de Alta Potencia con Relés

Los pines GPIO de la Raspberry Pi no pueden manejar cargas eléctricas de alta potencia o alto voltaje. Intentar controlar directamente un dispositivo de 220V AC no solo dañará la Pi, sino que es extremadamente peligroso. La solución correcta es usar un módulo de relé.

- **Aislamiento:** El relé aísla eléctricamente el circuito de control de bajo voltaje (la Raspberry Pi) del circuito de potencia de alto voltaje (el dispositivo a controlar).
- **Conexión Segura:**
  1.  Un pin GPIO se conecta al lado lógico del módulo de relé.
  2.  La red eléctrica y el dispositivo se conectan a los contactos de potencia del relé.
  3.  Nunca se deben compartir las tierras entre el circuito de AC y la Raspberry Pi.

### 6.2 Prácticas de Seguridad Obligatorias

Trabajar con electricidad de red (ej. 220V AC) puede ser mortal. Es obligatorio seguir estas prácticas:

- Utilizar siempre módulos de relé con aislamiento óptico (optoacopladores).
- Alojar todos los componentes de alto voltaje en una carcasa protectora.
- Desconectar físicamente la alimentación de la red antes de modificar cualquier cableado.
- Probar la lógica del sensor y el control del GPIO sin conectar el actuador a la red eléctrica primero.
- Si no se tiene total certeza sobre el aislamiento y la seguridad del circuito, **NO** se debe conectar a la red eléctrica.
