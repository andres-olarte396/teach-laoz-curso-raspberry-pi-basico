![Header Módulo](header.svg)

# Módulo 2: Fundamentos de Linux y Python en Raspberry Pi

> **Fuentes transmutadas y ampliadas:** > `documents/2. Raspberry Pi OS` > `documents/5. The Linux kernel` > `documents/3. Configuration`

---

## 2.1 El corazón del sistema: Linux

**Raspberry Pi OS** es una distribución de Linux basada en **Debian**, adaptada al hardware de la Raspberry Pi.
Linux no es solo “el sistema operativo”: es el **entorno que gestiona procesos, memoria, dispositivos y seguridad**.

### Estructura del sistema de archivos

En Linux **no existen unidades** como `C:/` o `D:/`.
Todo el sistema cuelga de un único árbol cuya raíz es `/`.

Rutas clave que debes conocer:

| Ruta                | Función                        |
| ------------------- | ------------------------------ |
| `/`                 | Raíz del sistema               |
| `/home/usuario`     | Archivos del usuario           |
| `/etc`              | Configuración del sistema      |
| `/bin` / `/usr/bin` | Programas esenciales           |
| `/boot`             | Archivos de arranque (crítico) |

> **Error común de principiante**
> Editar archivos del sistema “a prueba y error”.
> 👉 En Linux, **entender la ubicación es parte de la seguridad**.

---

## 2.2 Terminal: herramienta principal (no opcional)

Aunque Raspberry Pi tenga entorno gráfico, **la terminal es el canal principal de control técnico**.
Ignorarla limita seriamente lo que puedes hacer con la plataforma.

### Comandos esenciales (con intención)

| Comando                      | Uso real                          |
| ---------------------------- | --------------------------------- |
| `ls -l`                      | Inspeccionar archivos y permisos  |
| `cd /home/usuario`           | Navegar entre directorios         |
| `pwd`                        | Saber dónde estás (evita errores) |
| `sudo apt update`            | Sincronizar repositorios          |
| `sudo apt upgrade`           | Aplicar actualizaciones           |
| `sudo apt install <paquete>` | Instalar software                 |
| `nano archivo.txt`           | Edición rápida de texto           |
| `cat archivo.txt`            | Ver contenido sin editar          |

> **Nota técnica** > `sudo` no es “modo administrador permanente”.
> Eleva privilegios **solo para ese comando**.
> Usarlo indiscriminadamente es una mala práctica.

---

## 2.3 Gestión básica del sistema

### `raspi-config`: configuración de bajo nivel

```bash
sudo raspi-config
```

Permite:

- Expandir sistema de archivos
- Activar interfaces (SSH, I2C, SPI)
- Ajustar GPU / memoria
- Configurar localización

> **Regla de oro**
> Si una opción existe en `raspi-config`, **úsala antes de editar archivos manualmente**.

---

## 2.4 Entorno de desarrollo: Thonny (con límites claros)

**Thonny** es el IDE preinstalado orientado al aprendizaje de Python.

Ventajas:

- Debug paso a paso
- Visualización de variables
- Ejecución simple

Limitaciones:

- No es ideal para proyectos grandes
- No reemplaza control de versiones ni CLI

👉 En este curso:

- Thonny se usa **para aprender**
- La terminal se usa **para operar**

---

## 2.5 Python como herramienta de control del sistema

En Raspberry Pi, Python no es solo un lenguaje académico:
es un **lenguaje de orquestación del sistema**.

### Ejemplo: interacción con el hardware vía sistema

```python
import subprocess

cmd = ["vcgencmd", "measure_temp"]
output = subprocess.check_output(cmd)
print(f"Temperatura CPU: {output.decode().strip()}")
```

### Conceptos importantes

- `subprocess` ejecuta comandos del sistema
- Python **no reemplaza Linux**, lo coordina
- Abusar de `shell=True` es un riesgo de seguridad

> **Buena práctica**
> Siempre que puedas, usa listas en lugar de strings para ejecutar comandos.

---

## 2.6 Procesos, permisos y realidad del sistema

Todo programa en Linux:

- se ejecuta como **proceso**
- pertenece a un **usuario**
- tiene **permisos**

Ejemplo práctico:

```bash
ps aux
```

Permite ver:

- qué se está ejecutando
- consumo de recursos
- posibles procesos colgados

> **Error común**
> “La Pi está lenta” no es diagnóstico.
> Ver procesos **sí lo es**.

---

## 2.7 El archivo `config.txt`: arranque y riesgo

Ubicado en `/boot/config.txt`, controla el comportamiento **antes de que Linux cargue**.

Puede definir:

- resolución de video
- overclock
- voltajes
- uso de GPU

> ⚠️ **Advertencia crítica**
> Un error en `config.txt` puede impedir el arranque del sistema.
> Siempre:
>
> - hacer backup
> - documentar cambios
> - modificar una variable a la vez

---

## 2.8 Buenas prácticas obligatorias

- Actualizar sistema regularmente
- Evitar ejecutar scripts como `root`
- Comentar scripts Python
- Entender comandos antes de copiarlos
- Preferir CLI sobre GUI para tareas técnicas

---

## Resultado esperado del módulo

Al finalizar este módulo, el estudiante debe ser capaz de:

- Comprender la estructura básica de Linux
- Operar la Raspberry Pi desde terminal
- Instalar y actualizar software correctamente
- Usar Python para interactuar con el sistema
- Entender riesgos de configuración y permisos

---

## Relación con el siguiente módulo

Este módulo es **fundamental** para:

- GPIO
- servicios
- automatización
- seguridad

> Sin dominio básico de Linux, **todo proyecto en Raspberry Pi se vuelve frágil**.

---

**Recursos Adicionales:**

- [Raspberry Pi OS](../documents/2.%20Raspberry%20Pi%20OS%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Configuración Avanzada](../documents/3.%20Configuration%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Kernel de Linux](../documents/5.%20The%20Linux%20kernel%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Archivo config.txt](../documents/4.%20config.txt%20-%20Raspberry%20Pi%20Documentation.pdf)


## Diagramas Conceptuales

### Ciclo de Ejecución Python/Linux

```mermaid
sequenceDiagram
    participant User
    participant Terminal
    participant Python
    participant Kernel
    User->>Terminal: python script.py
    Terminal->>Python: Interpretar Codigo
    Python->>Kernel: Syscall (ej: leer archivo)
    Kernel-->>Python: Datos del Hardware
    Python-->>Terminal: Print Resultado
```
