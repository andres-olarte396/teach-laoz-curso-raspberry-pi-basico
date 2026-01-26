![Header Módulo](header.svg)

# Módulo 9: Automatización e IoT con Raspberry Pi

> **Fuentes transmutadas y ampliadas:** > `tutorials/How to control your 3D printer using OctoPrint...` > `tutorials/Build your own weather satellite receiving station...`

---

## 9.1 Qué es IoT (y qué no lo es)

**IoT no es “poner algo en WiFi”**.
IoT es una **arquitectura distribuida** donde dispositivos físicos:

- sensan el entorno,
- se comunican por red,
- toman decisiones locales o remotas,
- y pueden ser monitorizados y controlados.

Un sistema IoT bien diseñado tiene:

- desacoplamiento entre componentes
- tolerancia a fallos de red
- observabilidad (logs, estados)
- control remoto seguro

> **Error común**
> Un script con `while True` y WiFi
> **no es IoT**, es automatización frágil.

---

## 9.2 Caso real de IoT industrial/doméstico: OctoPrint

### Por qué OctoPrint es un gran ejemplo

OctoPrint convierte una impresora 3D conectada por USB en:

- un **dispositivo de red**
- con **API**
- con **interfaz web**
- y con **control remoto seguro**

Arquitectura simplificada:

```
Usuario → Web UI / API
              ↓
        Raspberry Pi
              ↓
        Impresora 3D (USB)
```

### Funcionalidades clave

- Subida de GCODE por red
- Control de impresión (start / pause / stop)
- Monitorización de temperatura
- Integración de cámara (Módulo 4)
- Sistema de plugins

> **Lección clave de arquitectura**
> La impresora no “es IoT”.
> **La Raspberry Pi la convierte en IoT**.

---

### Riesgos y buenas prácticas

- Una impresión fallida puede causar daño físico
- Cortes de energía o red deben considerarse
- Acceso remoto debe estar protegido

> **Principio profesional**
> En IoT, los errores de software
> **tienen consecuencias físicas**.

---

## 9.3 IoT científico: recepción de satélites meteorológicos

Este proyecto demuestra que IoT no es solo domótica.

### Arquitectura del sistema

- **Hardware**

  - Raspberry Pi
  - Receptor SDR (RTL-SDR)
  - Antena adecuada

- **Software**

  - Predicción de órbitas
  - Captura de señal RF
  - Decodificación a imágenes

Flujo general:

```
Satélite → Señal RF → SDR → Raspberry Pi
            ↓
       Procesamiento
            ↓
         Imagen
```

### Qué enseña este proyecto

- Automatización basada en eventos (paso del satélite)
- Procesamiento de señales
- Integración hardware + software + red
- Sistemas autónomos (funcionan sin usuario)

> **Valor formativo**
> Este proyecto muestra IoT como **instrumentación científica**,
> no solo gadgets domésticos.

---

## 9.4 Automatización: del sensor a la acción

Un sistema de automatización correcto sigue este patrón:

```
Evento → Evaluación → Decisión → Acción
```

Ejemplos:

- Temperatura supera umbral → activar ventilación
- Movimiento detectado → capturar imagen
- Mensaje MQTT recibido → activar relé

> **Error común**
> Mezclar lectura, lógica y acción en el mismo bloque de código.
> Eso no escala ni se mantiene.

---

## 9.5 Protocolos IoT: por qué MQTT

HTTP funciona, pero **no fue diseñado para IoT**.

### Ventajas de MQTT

- Ligero
- Bajo consumo de ancho de banda
- Funciona bien con conexiones inestables
- Modelo **publish / subscribe**

Arquitectura típica:

```
Sensor → MQTT Broker ← Dashboard / Actuador
```

Conceptos clave:

- Broker
- Topic
- Publisher
- Subscriber
- QoS

> **Criterio técnico**
> Para sensores y eventos: MQTT
> Para interfaces humanas: HTTP / Web

---

## 9.6 Fiabilidad y tolerancia a fallos

IoT real **asume fallos**.

Buenas prácticas:

- Reconexión automática
- Retención de mensajes
- Manejo de estados desconocidos
- Logs persistentes

> **Error común**
> Diseñar como si la red nunca fallara.
> En IoT, **la red siempre falla**.

---

## 9.7 Seguridad en IoT (mínimo obligatorio)

Todo sistema IoT introduce riesgos:

- Dispositivos expuestos
- Control remoto
- Datos sensibles

Buenas prácticas mínimas:

- Autenticación en brokers MQTT
- No exponer servicios innecesarios
- Separar red IoT de red de usuarios
- Actualizar regularmente

> **Regla básica**
> Si se puede controlar algo físico,
> **debe estar protegido**.

---

## Resultado esperado del módulo

Al finalizar este módulo, el estudiante debe ser capaz de:

- Comprender IoT como arquitectura, no como gadget
- Analizar proyectos IoT reales (OctoPrint, SDR)
- Diseñar flujos de automatización robustos
- Usar MQTT como protocolo IoT
- Identificar riesgos físicos y de seguridad
- Pensar en tolerancia a fallos desde el diseño

---

## Relación con el siguiente módulo

Este módulo prepara directamente para:

- proyectos integradores
- despliegues reales
- sistemas autónomos
- evaluación técnica final

> IoT no es conectar cosas.
> IoT es **diseñar sistemas que sobrevivan al mundo real**.

---

**Recursos Adicionales:**

- [OctoPrint (Impresión 3D)](../tutorials/How%20to%20control%20your%203D%20printer%20using%20OctoPrint%20and%20Raspberry%20Pi%20-%20Raspberry%20Pi.pdf)
- [Satélite Meteorológico](../tutorials/Build%20your%20own%20weather%20satellite%20receiving%20station%20-%20Raspberry%20Pi.pdf)

## Diagramas Conceptuales

### Arquitectura MQTT

```mermaid
graph LR
    Sensor[Sensor Temp] -->|Publish: casa/sala/temp| Broker[MQTT Broker (Pi)]
    Broker -->|Subscribe: casa/#| Dashboard[Home Assistant]
    Broker -->|Subscribe: casa/sala/temp| Ventilador[Script Control Clima]
```
