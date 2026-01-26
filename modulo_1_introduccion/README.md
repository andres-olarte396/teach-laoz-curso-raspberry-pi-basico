![Header Módulo](header.svg)

# Módulo 1: Introducción al Ecosistema Raspberry Pi

> **Fuente transmutada y ampliada:** > `documents/1. Getting started - Raspberry Pi Documentation.pdf` > `documents/9. Raspberry Pi computer hardware`

---

## 1.1 ¿Qué es Raspberry Pi?

La **Raspberry Pi** es un _Single Board Computer (SBC)_: un computador completo integrado en una sola placa, capaz de ejecutar sistemas operativos basados en Linux. Fue diseñada inicialmente con fines educativos, pero hoy se utiliza en **IoT, automatización, edge computing, servidores ligeros y sistemas embebidos avanzados**.

A diferencia de un microcontrolador, una Raspberry Pi:

- Ejecuta un **sistema operativo multitarea**.
- Tiene **memoria, almacenamiento y red completos**.
- Está pensada para **software de propósito general**, no para control en tiempo real estricto.

### Modelos principales y su contexto técnico

- **Raspberry Pi 4 / 5**
  Pensadas como computadores de propósito general. Soportan escritorio, servidores, contenedores y procesamiento multimedia.

- **Raspberry Pi Zero 2 W**
  Versión compacta y de bajo consumo. Ideal para proyectos IoT, gateways y sistemas embebidos donde el espacio importa.

- **Raspberry Pi Pico**
  ⚠️ _No es una Raspberry Pi tradicional_.
  Es un **microcontrolador**, no ejecuta Linux y se programa en C o MicroPython.
  👉 **Este curso NO trabaja Pico**, salvo como referencia conceptual para diferenciar arquitecturas.

> **Nota técnica clave**
> SBC ≠ microcontrolador.
> Confundirlos lleva a errores de diseño graves (latencia, consumo, arquitectura de software).

---

## 1.2 Hardware esencial (con criterio técnico)

Para un entorno funcional y estable se requieren los siguientes componentes:

1. **Placa Raspberry Pi** (según el caso de uso).

2. **Fuente de alimentación USB-C regulada**

   - Recomendado: **5.1V – 3A o superior**

   - No usar cargadores genéricos de baja calidad.

   > ⚠️ Problema común
   > Una fuente deficiente causa:
   >
   > - reinicios aleatorios
   > - corrupción de la tarjeta SD
   > - errores intermitentes difíciles de diagnosticar
   >
   > Esto **NO es un problema de software**.

3. **Tarjeta MicroSD**

   - Clase 10 / UHS-I
   - Mínimo **16 GB** (32 GB recomendado)
   - Evitar marcas genéricas

4. **Periféricos iniciales**

   - Teclado y ratón USB
   - Monitor con MicroHDMI
   - (Opcional) carcasa con ventilación o disipador

> **Buena práctica**
> La estabilidad del sistema depende más de **energía y almacenamiento** que del CPU.

---

## 1.3 Preparación del Software: Raspberry Pi Imager

La Raspberry Pi no incluye sistema operativo preinstalado. Se utiliza **Raspberry Pi Imager** para preparar la tarjeta SD.

### Procedimiento recomendado

1. Descargar Raspberry Pi Imager desde la web oficial.
2. Seleccionar sistema operativo.
3. Seleccionar tarjeta SD.
4. Acceder a **Configuración Avanzada (icono de engranaje)**.

### Elección del sistema operativo (criterio técnico)

| Sistema                  | Cuándo usarlo                               |
| ------------------------ | ------------------------------------------- |
| Raspberry Pi OS (32-bit) | Máxima compatibilidad educativa y librerías |
| Raspberry Pi OS (64-bit) | Pi 4/5 con ≥4GB RAM, apps modernas          |
| Ubuntu Server            | Servidores, sin entorno gráfico             |

👉 Para este curso: **Raspberry Pi OS (32-bit)** por estabilidad y compatibilidad.

### Configuración avanzada recomendada

- Definir **hostname** (ej: `rpi-lab01`)
- Activar **SSH**
- Crear usuario y contraseña (no usar defaults)
- Configurar WiFi (si aplica)
- Ajustar zona horaria y teclado

---

## 1.4 Primer arranque y diagnóstico básico

Al conectar la alimentación:

- **LED rojo (POWER):** debe permanecer encendido.
- **LED verde (ACT):** debe parpadear (lectura de SD).

### Fallos comunes

| Síntoma               | Posible causa                  |
| --------------------- | ------------------------------ |
| LED verde no parpadea | SD mal grabada o dañada        |
| Reinicios constantes  | Fuente insuficiente            |
| Pantalla negra        | HDMI no detectado / resolución |

> **Regla práctica**
> Si el sistema no arranca, **no empieces depurando software**.
> Revisa energía, SD y HDMI primero.

---

## 1.5 Acceso remoto inicial (SSH)

Si SSH fue habilitado en el Imager, no se requiere monitor.

Desde tu computador:

```bash
ssh usuario@rpi-lab01.local
```

### Consideraciones de red importantes

- `.local` utiliza **mDNS**
- No todas las redes lo soportan (corporativas, educativas)

#### Alternativa si falla

1. Identificar la IP desde el router
2. Conectar por IP directa:

```bash
ssh usuario@192.168.1.50
```

> **Buena práctica profesional**
> Nunca dependas exclusivamente de `.local` en entornos reales.

---

## 1.6 Buenas prácticas desde el día 1

- Ejecutar actualización inicial:

  ```bash
  sudo apt update && sudo apt upgrade
  ```

- No desconectar energía sin apagar:

  ```bash
  sudo shutdown now
  ```

- Documentar:

  - hostname
  - usuario
  - IP

- Mantener backup de la SD en proyectos críticos

---

## Resultado esperado del módulo

Al finalizar este módulo, el estudiante debe ser capaz de:

- Diferenciar **SBC vs microcontrolador**
- Seleccionar hardware con criterio técnico
- Instalar y configurar correctamente Raspberry Pi OS
- Diagnosticar fallos básicos de arranque
- Acceder al sistema de forma local o remota

---

**Recursos Adicionales:**

- [Primeros Pasos (Getting Started)](../documents/1.%20Getting%20started%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Hardware Reference](../documents/9.%20Raspberry%20Pi%20computer%20hardware%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Monitor Configuration](../documents/20.%20Monitor%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Tarjetas SD](../documents/15.%20SD%20Cards%20-%20Raspberry%20Pi%20Documentation.pdf)

## Diagramas Conceptuales

### Flujo de Preparación

```mermaid
graph TD
    subgraph Preparacion_Software
        Imager[Raspberry Pi Imager] -->|Seleccionar OS| OS[Raspberry Pi OS 32-bit]
        Imager -->|Configuracion| Config[SSH / WiFi / Usuario]
        OS -->|Escribir| SD[Tarjeta MicroSD]
    end
    subgraph Hardware_Inicial
        Fuente[Fuente USB-C 3A] --> Pi[Raspberry Pi]
        SD --> Pi
        Pi -->|MicroHDMI| Monitor
    end
```
