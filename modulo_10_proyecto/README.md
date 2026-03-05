![Header Módulo](header.svg)

# Módulo 10: Proyecto Integrador Final y Buenas Prácticas Profesionales

> **Fuentes transmutadas y ampliadas:** > `tutorials/Build your own Raspberry Pi flight tracker` > `tutorials/How to build a super-slim smart mirror` > `tutorials/How to build a Raspberry Pi cluster`

---

## 10.1 Objetivo del Proyecto Integrador

El proyecto final **no es un experimento**, es una **demostración técnica integral**.

Debe evidenciar dominio de:

- sistema operativo Linux
- redes y servicios
- hardware y periféricos
- automatización / IoT
- seguridad básica
- documentación técnica

> **Criterio de evaluación central**
> No se evalúa “qué tan bonito es”.
> Se evalúa **qué tan bien está diseñado, documentado y justificado**.

---

## 10.2 Selección del proyecto (elige con criterio)

El estudiante debe elegir **una** de las siguientes opciones.
Todas son válidas, pero **no todas son igual de simples**.

---

### Opción A: Espejo Inteligente (Smart Mirror)

📌 **Perfil del proyecto:**
Sistemas dedicados, servicios web, UX técnica.

**Concepto:**
Un espejo de dos vías con un monitor que muestra información contextual.

**Componentes clave:**

- Raspberry Pi
- Monitor
- Modo kiosko (Módulo 5)
- Servicios web/APIs externas

**Aspectos técnicos evaluables:**

- Arranque automático confiable
- Modo kiosko sin acceso al sistema
- Manejo de red y fallos de conexión
- Separación frontend / backend

> **Error común**
> Hacer un “navegador en pantalla completa” sin control de fallos.
> Eso no es un sistema dedicado.

---

### Opción B: Rastreador de Vuelos (Flight Tracker)

📌 **Perfil del proyecto:**
IoT científico, procesamiento de datos, sistemas autónomos.

**Concepto:**
Recepción y visualización de señales ADS-B (1090 MHz) emitidas por aviones.

**Componentes clave:**

- Raspberry Pi
- Receptor SDR
- Antena adecuada
- Servicios de decodificación

**Aspectos técnicos evaluables:**

- Automatización de captura
- Procesamiento continuo de datos
- Gestión de almacenamiento
- Exposición de datos por red

> **Lección clave**
> El sistema debe funcionar **sin intervención humana**.
> Si depende de “ejecutar un comando”, está incompleto.

---

### Opción C: Cluster de Raspberry Pi

📌 **Perfil del proyecto:**
Arquitectura distribuida, redes, orquestación.

**Concepto:**
Varias Raspberry Pi trabajando como un solo sistema.

**Componentes clave:**

- ≥2 Raspberry Pi
- Red local estable
- SSH, servicios distribuidos

**Casos de uso:**

- Docker / Docker Swarm
- Kubernetes (nivel introductorio)
- Compilación distribuida
- Cómputo paralelo educativo

**Aspectos técnicos evaluables:**

- Configuración de red entre nodos
- Automatización de despliegue
- Manejo de fallos de un nodo
- Documentación de arquitectura

> **Advertencia honesta**
> Un cluster de Pi **no es potente**,
> pero es **excelente para aprender arquitectura distribuida**.

---

## 10.3 Requisitos técnicos mínimos (obligatorios)

Independiente del proyecto elegido, **todos deben cumplir**:

### Sistema

- Arranque automático funcional
- Servicios persistentes (`systemd`)
- Uso responsable de recursos

### Red

- Acceso remoto documentado
- IP estable o método de descubrimiento
- Puertos justificados

### Seguridad

- Usuarios no genéricos
- Firewall básico activo
- Servicios mínimos expuestos

### Código

- Código legible y comentado
- Separación de responsabilidades
- Manejo básico de errores

---

## 10.4 Documentación técnica (no negociable)

Cada proyecto debe incluir un `README.md` con:

1. **Descripción del proyecto**
2. **Arquitectura general** (diagrama simple)
3. **Hardware utilizado**
4. **Servicios y puertos**
5. **Instrucciones de despliegue**
6. **Riesgos conocidos**
7. **Mejoras futuras**

> **Regla profesional**
> Un proyecto sin documentación
> **no existe técnicamente**.

---

## 10.5 Backups y recuperación

Antes de entregar:

- Imagen completa del sistema (SD o SSD)
- Backup de configuraciones clave
- Evidencia de que el sistema se puede restaurar

Herramientas:

- `dd`
- Win32DiskImager
- Raspberry Pi Imager (backup)

> **Error típico**
> “Funcionaba antes del reinicio”.
> Eso es evidencia de falta de control.

---

## 10.6 Criterios de evaluación sugeridos (rúbrica)

| Criterio               | Peso |
| ---------------------- | ---- |
| Arquitectura y diseño  | 30%  |
| Funcionamiento estable | 25%  |
| Seguridad básica       | 15%  |
| Documentación          | 20%  |
| Justificación técnica  | 10%  |

---

## Resultado esperado del curso

Al finalizar este módulo, el estudiante debe ser capaz de:

- Diseñar y desplegar un sistema completo con Raspberry Pi
- Justificar decisiones técnicas
- Identificar limitaciones reales del hardware
- Documentar correctamente un proyecto técnico
- Diferenciar un prototipo de un sistema funcional
- Defender su proyecto frente a revisión técnica

---

## Cierre del curso

> Raspberry Pi no te enseña a “jugar con hardware”.
> Te enseña a **pensar sistemas** con restricciones reales.

Si este proyecto:

- sobrevive a reinicios,
- se puede explicar,
- se puede reproducir,
- y se puede defender técnicamente,

entonces **el objetivo del curso se cumplió**.

---

**Recursos Adicionales:**

- [Smart Mirror](../tutorials/How%20to%20build%20a%20super-slim%20smart%20mirror%20-%20Raspberry%20Pi.pdf)
- [Flight Tracker](../tutorials/Build%20your%20own%20Raspberry%20Pi%20flight%20tracker%20-%20Raspberry%20Pi.pdf)
- [Cluster Pi](../tutorials/How%20to%20build%20a%20Raspberry%20Pi%20cluster%20-%20Raspberry%20Pi.pdf)

## Diagramas Conceptuales

### Arquitectura Integrada

```mermaid
graph TD
    subgraph Proyecto_Integrado
        Hardware[Sensores/Hardware] -->|Datos| Python[Servicio Python]
        Python -->|Persistencia| DB[Base de Datos/Log]
        Python -->|API| Web[Interfaz Web/Dashboard]
    end
    User -->|Navegador| Web
    Cron[Systemd/AutoStart] --> Python
```
