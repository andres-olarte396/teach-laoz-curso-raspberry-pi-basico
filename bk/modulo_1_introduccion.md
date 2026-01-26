# Módulo 1: Introducción al Ecosistema Raspberry Pi

## 1. ¿Qué es Raspberry Pi?

La **Raspberry Pi** es una serie de ordenadores de placa reducida (SBC, Single Board Computer) de bajo coste desarrollados en el Reino Unido por la Raspberry Pi Foundation. Su objetivo original era promover la enseñanza de la informática en las escuelas, pero su popularidad se extendió rápidamente al mundo de los _makers_, la industria y los aficionados a la tecnología.

A diferencia de un ordenador tradicional, todos los componentes necesarios (procesador, memoria RAM, puertos USB, salida de video) están integrados en una sola placa del tamaño de una tarjeta de crédito.

### Modelos Principales

- **Raspberry Pi 4 / 5:** Los modelos más potentes, ideales para usar como ordenador de escritorio, servidor multimedia o proyectos de visión artificial.
- **Raspberry Pi Zero 2 W:** Una versión ultra compacta y barata, perfecta para proyectos IoT (Internet de las Cosas) donde el espacio es limitado.
- **Raspberry Pi Pico:** No es un ordenador, sino un _microcontrolador_ (como un Arduino). Ideal para tareas de control en tiempo real de muy bajo consumo.

## 2. Hardware y Accesorios Necesarios

Para poner en marcha tu Raspberry Pi (modelo 4 o 5), necesitarás al menos:

1. **La Placa Raspberry Pi.**
2. **Fuente de Alimentación:** USB-C oficial (recomendada) para asegurar voltaje y amperaje estables.
3. **Tarjeta MicroSD:** Mínimo 16GB, clase 10. Aquí se almacenará el Sistema Operativo.
4. **Cable Micro-HDMI a HDMI:** Para conectar al monitor.
5. **Teclado y Ratón USB.**

### Diagrama de Conexión

```mermaid
graph TD
    Power[Fuente USB-C] -->|Alimentación| Pi(Raspberry Pi 4/5)
    SD[Tarjeta MicroSD] -->|SO y Datos| Pi
    Pi -->|MicroHDMI| Monitor
    Pi -->|USB| Teclado
    Pi -->|USB| Mouse
```

## 3. Preparación de la Tarjeta SD

El sistema operativo no viene preinstalado. Debemos grabarlo en la tarjeta SD. La herramienta oficial y más sencilla es **Raspberry Pi Imager**.

### Pasos

1. Descarga e instala [Raspberry Pi Imager](https://www.raspberrypi.com/software/) en tu ordenador principal (Windows/Mac/Linux).
2. Inserta la tarjeta MicroSD en tu ordenador.
3. Abre el Imager.
4. **Elegir SO:** Selecciona "Raspberry Pi OS (32-bit)" (recomendado para empezar).
5. **Elegir Almacenamiento:** Selecciona tu tarjeta SD.
6. **Configuración Avanzada (Opcional pero recomendada):** Pulsa el icono de engranaje (o Ctrl+Shift+X) para pre-configurar:
   - Nombre de host (ej: `raspberrypi`).
   - Activar SSH (para control remoto).
   - Configurar usuario y contraseña.
   - Configurar tu red WiFi.
7. Haz clic en **ESCRIBIR**.

## 4. Primer Arranque

1. Inserta la SD grabada en la Raspberry Pi.
2. Conecta teclado, ratón y monitor.
3. Conecta la alimentación USB-C al final.
4. Verás el logo de Raspberry Pi y el proceso de inicio. Si no configuraste el usuario en el Imager, se abrirá un asistente de bienvenida para configurar idioma, red y contraseña.

## 5. Acceso Remoto: SSH y VNC

A menudo querrás usar la Raspberry Pi "sin cabeza" (Headless), es decir, sin monitor ni teclado, controlándola desde tu PC.

### SSH (Secure Shell) - Terminal Remota

Si lo activaste en el Imager, ya está listo. Si no:

1. Abre una terminal en la Pi.
2. Ejecuta `sudo raspi-config`.
3. Ve a `Interface Options` -> `SSH` -> `Yes`.

Para conectarte desde tu PC:

- **Windows:** Usa PowerShell: `ssh usuario@raspberrypi.local` (o la IP de la Pi).
- **Mac/Linux:** Usa la terminal con el mismo comando.

### VNC (Virtual Network Computing) - Escritorio Remoto

Para ver la interfaz gráfica completa desde tu PC:

1. En la Pi: `sudo raspi-config` -> `Interface Options` -> `VNC` -> `Yes`.
2. En tu PC: Instala "VNC Viewer".
3. Conéctate usando la IP de la Raspberry Pi.

## Recursos Adicionales

- [Primeros pasos (Getting Started)](documents/1.%20Getting%20started%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Sistema Operativo Raspberry Pi OS](documents/2.%20Raspberry%20Pi%20OS%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Sobre Tarjetas SD](documents/15.%20SD%20Cards%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Configuración de Monitores](documents/20.%20Monitor%20-%20Raspberry%20Pi%20Documentation.pdf)

---

**Siguiente paso:** En el próximo módulo, dejaremos el ratón y nos sumergiremos en la terminal de Linux y la programación con Python.
