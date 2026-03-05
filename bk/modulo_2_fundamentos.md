# Módulo 2: Fundamentos de Linux y Python

## 1. La Terminal de Linux: Tu Nuevo Mejor Amigo

Aunque la Raspberry Pi tiene una interfaz gráfica de escritorio, su verdadero poder se desata en la **Terminal** (o línea de comandos). Es más rápida y permite automatizar tareas.

### Comandos Esenciales para Sobrevivir

| Comando | Descripción                                               | Ejemplo                                  |
| :------ | :-------------------------------------------------------- | :--------------------------------------- |
| `pwd`   | **P**rint **W**orking **D**irectory. Te dice dónde estás. | `pwd` -> `/home/pi`                      |
| `ls`    | **L**i**s**t. Muestra los archivos en la carpeta actual.  | `ls -la` (muestra todo, incluso ocultos) |
| `cd`    | **C**hange **D**irectory. Entra en una carpeta.           | `cd Documents`                           |
| `cd ..` | Sube un nivel (sale de la carpeta).                       | `cd ..`                                  |
| `mkdir` | **M**a**k**e **Dir**ectory. Crea una carpeta nueva.       | `mkdir Proyectos`                        |
| `cp`    | **C**o**p**y. Copia un archivo.                           | `cp archivo.txt copia.txt`               |
| `mv`    | **M**o**v**e. Mueve o renombra un archivo.                | `mv viejo.txt nuevo.txt`                 |
| `rm`    | **R**e**m**ove. Borra un archivo (¡Cuidado!).             | `rm archivo.txt`                         |
| `sudo`  | **S**uper**u**ser **Do**. Ejecuta como administrador.     | `sudo reboot`                            |

> [!WARNING]
> Ten mucho cuidado con `sudo rm -rf` ya que puede borrar todo tu sistema sin preguntar.

### Estructura de Directorios

```mermaid
graph TD
    Root["/"] --> Bin[bin/]
    Root --> Home[home/]
    Home --> PiUser[pi/]
    PiUser --> Docs[Documents/]
    PiUser --> Projects[Proyectos/]
    Projects --> PyScript[script.py]
    Root --> Etc[etc/]
```

## 2. Introducción a Python

Python es el lenguaje de programación preferido en Raspberry Pi por su sencillez y potencia. Ya viene instalado.

### Thonny IDE

Es el Entorno de Desarrollo Integrado (IDE) que viene por defecto.

1. Menú Inicio -> Programming -> Thonny IDE.
2. Escribe tu código en el panel superior.
3. Ejecuta con el botón "Run" (icono de Play) o F5.
4. Verás el resultado en el panel inferior (Shell).

### Sintaxis Básica: Tu Primer Script

Crea un archivo llamado `saludo.py`:

```python
nombre = "Maker"
edad = 25

print(f"Hola {nombre}, bienvenido a Raspberry Pi.")

if edad > 18:
    print("Eres mayor de edad, puedes usar el soldador con precaución.")
else:
    print("Pide ayuda a un adulto para soldar.")

# Bucle simple
for i in range(5):
    print(f"Contando: {i}")
```

## 3. Interacción con el Sistema (Librería `os`)

Python puede "hablar" con el sistema operativo Linux.

```python
import os
import time

print("Comprobando la temperatura del procesador...")
time.sleep(1) # Pausa de 1 segundo

# Ejecutar un comando de sistema desde Python
os.system("vcgencmd measure_temp")
```

## Recursos Adicionales

- **[Simulador de Terminal Linux](simulacion_mod2_terminal.html)** - Practica comandos sin miedo a romper nada.
- [Guía de Configuración](documents/3.%20Configuration%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Archivo config.txt](documents/4.%20config.txt%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Acceso Remoto (SSH/VNC)](documents/6.%20Remote%20access%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Instalación de Software](documents/13.%20Software%20sources%20-%20Raspberry%20Pi%20Documentation.pdf)
- [Módulo Kiosko (Caso práctico de config)](tutorials/How%20to%20use%20a%20Raspberry%20Pi%20in%20kiosk%20mode%20-%20Raspberry%20Pi.pdf)

---

**Ejercicio Práctico:** Crea una carpeta llamada "python_tests" usando la terminal, entra en ella, y crea un script que imprima la fecha y hora actual (pista: investiga `import datetime`).
