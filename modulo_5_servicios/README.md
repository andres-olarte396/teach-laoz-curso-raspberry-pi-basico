![Header Módulo](header.svg)

# Módulo 5: Servicios, Servidores y Multimedia en Raspberry Pi

> **Fuentes transmutadas y ampliadas:** > `tutorials/How to build a Raspberry Pi NAS` > `tutorials/How to use a Raspberry Pi in kiosk mode`

---

## 5.1 Raspberry Pi como servidor: expectativas realistas

La Raspberry Pi es un **servidor Linux completo**, pero **no es un servidor de datacenter**.

Características reales:

- CPU ARM de bajo consumo
- I/O limitado
- Memoria compartida con GPU
- Excelente para **servicios ligeros y edge**

👉 Ideal para:

- prototipos
- servicios locales
- automatización
- dashboards

👉 No ideal para:

- alta concurrencia
- cargas intensivas
- producción crítica sin redundancia

> **Principio técnico**
> La Pi enseña arquitectura de servicios,
> no reemplaza infraestructura profesional.

---

## 5.2 Servidor Web con Flask (correctamente entendido)

Flask permite crear **servicios web simples** y APIs ligeras, ideales para:

- visualizar sensores
- exponer endpoints locales
- dashboards internos

### Ejemplo mínimo funcional

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "<h1>Raspberry Pi en red</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### Consideraciones técnicas importantes

- El servidor de Flask **NO es para producción**
- Solo acepta pocas conexiones simultáneas
- Es bloqueante por defecto

> **Buena práctica**
> Flask aquí se usa como **capa de aplicación**,
> no como servidor web robusto.

(En niveles avanzados: Gunicorn + Nginx).

---

## 5.3 Servicios persistentes: no todo es `python app.py`

Ejecutar un servicio “a mano” **no es arquitectura**.

Para servicios reales se requiere:

- arranque automático
- reinicio ante fallos
- ejecución sin sesión activa

👉 Esto se logra con **systemd** (ver módulo siguiente).

> **Error común**
> “Funciona mientras tengo la terminal abierta”.
> Eso no es un servicio.

---

## 5.4 Almacenamiento en red (NAS): límites claros

La Raspberry Pi puede funcionar como **NAS doméstico o de laboratorio**, con limitaciones.

### Arquitectura típica

- Raspberry Pi
- Disco USB externo **con alimentación propia**
- Protocolo **Samba (SMB)**

> ⚠️ Advertencia eléctrica
> Nunca alimentes discos mecánicos desde el USB de la Pi.

### Qué sí y qué no

| Uso                       | ¿Recomendado? |
| ------------------------- | ------------- |
| Backups ligeros           | ✔️            |
| Compartir archivos en LAN | ✔️            |
| NAS empresarial           | ❌            |
| RAID crítico              | ❌            |

> **Cuello de botella real**
> El USB y la red comparten bus.
> El límite no es el disco, es la arquitectura.

---

## 5.5 Modo Kiosko: sistemas dedicados

El **modo kiosko** convierte la Pi en un dispositivo de propósito único.

Casos reales:

- paneles informativos
- dashboards industriales
- señalización digital

Características clave:

- arranque automático
- navegador a pantalla completa
- sin acceso del usuario al sistema

> **Buena práctica**
> Un sistema kiosko:
>
> - no expone escritorio
> - no depende de interacción humana
> - se recupera solo tras reinicio

---

## 5.6 Multimedia y emulación: contexto correcto

### Kodi (Centro multimedia)

Uso adecuado:

- HTPC doméstico
- streaming local
- reproducción de medios

Limitaciones:

- codecs
- resolución
- potencia gráfica

### RetroPie

RetroPie **no es educativo a nivel técnico profundo**, pero:

- introduce emulación
- mapeo de hardware
- sistemas especializados

👉 Útil como:

- demostración de versatilidad
- motivación
- proyecto extracurricular

> **Criterio docente**
> No todo lo divertido es técnicamente formativo.
> Saber cuándo usarlo también es ingeniería.

---

## 5.7 Seguridad básica en servicios (mínimo obligatorio)

Cualquier servicio en red introduce riesgo.

Buenas prácticas mínimas:

- No exponer puertos innecesarios
- No usar credenciales por defecto
- Limitar acceso a LAN
- Documentar servicios activos

> **Error crítico**
> Exponer Flask a Internet “para probar”.
> Eso es una mala práctica grave.

---

## Resultado esperado del módulo

Al finalizar este módulo, el estudiante debe ser capaz de:

- Entender el rol de la Raspberry Pi como servidor ligero
- Desplegar servicios web básicos
- Diferenciar prototipo vs servicio real
- Implementar almacenamiento en red con criterio
- Configurar sistemas dedicados (kiosko)
- Evaluar cuándo la Pi **no es la herramienta adecuada**

---

## Relación con el siguiente módulo

Este módulo prepara directamente para:

- redes
- seguridad
- automatización
- proyectos integradores

> Un servicio que funciona pero no sobrevive a un reinicio
> **no es un servicio**.

---

**Recursos Adicionales:**

- [Construir un NAS](../tutorials/How%20to%20build%20a%20Raspberry%20Pi%20NAS%20-%20Raspberry%20Pi.pdf)
- [Modo Kiosko](../tutorials/How%20to%20use%20a%20Raspberry%20Pi%20in%20kiosk%20mode%20-%20Raspberry%20Pi.pdf)
- [Juegos Retro](../tutorials/How%20to%20play%20retro%20games%20on%20your%20Raspberry%20Pi%20with%20RetroPie%20-%20Raspberry%20Pi.pdf)

## Diagramas Conceptuales

### Ciclo Petición Web

```mermaid
sequenceDiagram
    participant Cliente_Web
    participant Flask_Server
    participant Disco_USB
    Cliente_Web->>Flask_Server: GET /fotos
    Flask_Server->>Disco_USB: Leer Archivos
    Disco_USB-->>Flask_Server: Lista de Archivos
    Flask_Server-->>Cliente_Web: HTML Generado
```
