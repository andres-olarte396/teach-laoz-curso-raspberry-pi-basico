![Header Módulo](header.svg)

# Módulo 4: Sensores y Actuadores en Raspberry Pi

> **Fuentes transmutadas y ampliadas:** > `documents/21. Camera` > `documents/7. Camera software` > `tutorials/Plug-and-play Raspberry Pi USB webcam`

---

## 4.1 Sensores en Raspberry Pi: realidad técnica

La Raspberry Pi **no posee entradas analógicas nativas**.
Todos los GPIO trabajan con señales digitales (**0 / 1**).

👉 Esto implica:

- No puede leer directamente sensores analógicos (ej: potenciómetros)
- Requiere **conversión externa** (ADC) o sensores con salida digital

> **Error común heredado de Arduino**
> Asumir que “sensor = pin + lectura”.
> En Raspberry Pi, **el tipo de señal importa**.

---

## 4.2 Sensores digitales comunes

### Sensores DHT (Temperatura / Humedad)

- Protocolos digitales propietarios
- Temporización estricta
- Sensibles a latencia del sistema

👉 Por eso se usan librerías especializadas como:

- `adafruit-circuitpython-dht`

> **Advertencia técnica**
> Linux **no es tiempo real**.
> Lecturas pueden fallar bajo carga alta del sistema.

### Sensor PIR (Movimiento)

- Salida digital simple
- Ideal para GPIO
- No requiere temporización compleja

> **Buena práctica**
> Usar resistencias internas (`gpiozero`) antes que externas si el sensor lo permite.

---

## 4.3 Caso práctico: Estación meteorológica básica

Componentes típicos:

- DHT11 / DHT22
- Raspberry Pi
- Registro de datos (archivo o DB)

Conceptos clave:

- Muestreo periódico (no continuo)
- Manejo de errores de lectura
- Timestamp de datos

> **Error común**
> Leer sensores en bucles rápidos sin pausa.
> Esto **no mejora precisión** y sí degrada el sistema.

---

## 4.4 Visión por computadora: cámara oficial (CSI)

La Raspberry Pi incluye un **puerto CSI**, diseñado para:

- alta velocidad
- baja latencia
- bajo uso de CPU comparado con USB

### Ventajas frente a USB

| CSI                   | USB                    |
| --------------------- | ---------------------- |
| Acceso directo al SoC | Compite por bus        |
| Mejor rendimiento     | Mayor latencia         |
| Soporte nativo        | Dependiente del driver |

### Uso básico con `libcamera`

```bash
libcamera-still -o imagen.jpg
libcamera-vid -t 10000 -o video.h264
```

> **Nota técnica** > `libcamera` reemplaza herramientas antiguas (`raspistill`).
> Usar herramientas obsoletas es una mala práctica.

---

## 4.5 Webcams USB: flexibilidad vs rendimiento

Las webcams USB funcionan **sin configuración adicional** en la mayoría de los casos.

Instalación:

```bash
sudo apt install fswebcam
```

Captura:

```bash
fswebcam imagen.jpg
```

### Limitaciones reales

- Menor control de parámetros
- Mayor uso de CPU
- Dependen del chipset de la cámara

👉 Adecuadas para:

- prototipos rápidos
- capturas ocasionales

👉 No ideales para:

- visión en tiempo real
- análisis intensivo

---

## 4.6 Actuadores: controlando el mundo real (con riesgo)

### Relés: aislamiento y potencia

Los GPIO **NO pueden manejar cargas eléctricas**.
Los relés permiten:

- aislar la Raspberry Pi
- controlar AC/DC de alto voltaje

> [!CAUTION] > **220V AC puede matar.**
> Nunca trabajes con tensión de red sin:
>
> - módulos con aislamiento óptico
> - carcasa
> - desconexión física de la red

### Control correcto del relé

- GPIO → módulo de relé (lado lógico)
- Red eléctrica → contactos del relé (lado potencia)
- **Nunca compartir tierras** entre AC y Pi

> **Principio profesional**
> Si no estás seguro del aislamiento,
> **NO conectes la red eléctrica**.

---

## 4.7 Arquitectura sensor → decisión → actuación

Un sistema correcto sigue este flujo:

```plaintext
Sensor → Procesamiento → Decisión → Actuador
```

Ejemplo:

- Temperatura > X → encender ventilador
- Movimiento detectado → capturar imagen
- Hora programada → activar relé

> **Error común**
> Mezclar lectura de sensores y control de actuadores sin estructura.
> Esto genera código frágil y peligroso.

---

## 4.8 Buenas prácticas obligatorias

- Manejar excepciones en lecturas
- Separar lógica de hardware
- Probar sensores **sin actuadores primero**
- Usar registros (logs)
- Desconectar energía antes de modificar cableado

---

## Resultado esperado del módulo

Al finalizar este módulo, el estudiante debe ser capaz de:

- Diferenciar sensores digitales y analógicos
- Integrar sensores reales con Raspberry Pi
- Capturar imágenes y video correctamente
- Entender limitaciones de cámaras CSI vs USB
- Controlar actuadores de forma segura

---

## Relación con el siguiente módulo

Este módulo prepara directamente para:

- automatización
- IoT
- servidores de monitoreo
- proyectos integradores

> Sensores sin arquitectura son juguetes.
> Sensores con criterio son sistemas.

---

**Recursos Adicionales:**

- [Hardware de Cámara](../documents/21.%20Camera%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Software de Cámara](../documents/7.%20Camera%20software%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Cámara USB Guía](../tutorials/Plug-and-play%20Raspberry%20Pi%20USB%20webcam%20-%20Raspberry%20Pi.pdf)


## Diagramas Conceptuales

### Flujo de Automatización

```mermaid
flowchart LR
    Sensor[Sensor Fisico] -->|Digital Input| Script[Script Python]
    Script -->|Procesamiento| Logica{¿Umbral Superado?}
    Logica -->|Si| Actuador[Activar Rele/Alarma]
    Logica -->|No| Espera[Esperar Ciclo]
```
