# 🔗 Integración con Métodos Numéricos Aplicados en Software

Este documento describe cómo integrar el conocimiento del curso **Métodos Numéricos Aplicados en Software** en los proyectos prácticos de **Raspberry Pi Básico**.

## Relación entre Cursos

El curso de Métodos Numéricos proporciona los **fundamentos matemáticos y algorítmicos** necesarios para implementar sistemas inteligentes en Raspberry Pi.

```
Métodos Numéricos (Teoría)
           ↓
    Algoritmos Precisos
           ↓
  Implementación en Python
           ↓
   Aplicación en Raspberry Pi
           ↓
  Sistema Embebido Inteligente
```

---

## Módulos de Métodos Numéricos Aplicables

### 📍 Módulo 0: Aritmética Computacional y Errores
**Aplicación en Raspberry Pi**:
- Entender las limitaciones de precisión de números flotantes en ARM
- Evaluar la acumulación de errores en cálculos iterativos
- Diseñar sistemas tolerantes a errores

**Casos de Uso Raspberry Pi**:
- Validar precisión de sensores analógicos (ADC de 12-16 bits)
- Evaluar estabilidad numérica de controladores

---

### 📍 Módulo 1: Búsqueda de Raíces
**Aplicación en Raspberry Pi**:
- Encontrar puntos de operación en sensores no lineales
- Calibración automática de sensores

**Casos de Uso Raspberry Pi**:
- **Termistor NTC**: Usar bisección para convertir resistencia a temperatura
- **Fotoresistor LDR**: Encontrar punto de inflexión lumínico
- **Micrófono MEMS**: Detectar umbrales de sonido

**Ejemplo Práctico**:
```python
# Conversión de resistencia a temperatura en termistor
import numpy as np

def f(T, R_measured):
    """Ecuación de Steinhart-Hart invertida"""
    A = 1.009e-3
    B = 2.378e-4
    C = 9.701e-8
    R_ref = 10000  # 10k a 25°C
    
    ln_R = np.log(R_measured / R_ref)
    return (1/T - A - B*ln_R - C*(ln_R**3))**2

# Usar bisección para encontrar T
from scipy.optimize import brentq
T_celsius = brentq(lambda T: f(T+273.15, R_medida), -50, 100)
```

---

### 📍 Módulo 2: Álgebra Lineal Numérica
**Aplicación en Raspberry Pi**:
- Procesamiento multi-sensor (sensor fusion)
- Calibración de sistemas complejos
- Filtros de Kalman para fusión de datos

**Casos de Uso Raspberry Pi**:
- **Fusión IMU**: Combinar acelerómetro + giroscopio + magnetómetro
- **Múltiples sensores de temperatura**: Promediar y ponderar
- **Matriz de sensores**: Procesar arrays de datos

**Ejemplo Práctico**:
```python
# Sensor fusion: acelerómetro + giroscopio
import numpy as np

# Matriz de transición (complementary filter)
A = np.array([
    [1, 0, 0, dt, 0, 0],    # posición = posición anterior + dt*velocidad
    [0, 1, 0, 0, dt, 0],
    [0, 0, 1, 0, 0, dt],
    [0, 0, 0, 1, 0, 0],
    [0, 0, 0, 0, 1, 0],
    [0, 0, 0, 0, 0, 1]
])

# Matriz de medición
H = np.eye(6)

# Actualizar estado del sistema
state = A @ state_previous + K @ (measurement - H @ state_previous)
```

---

### 📍 Módulo 3: Interpolación y Ajuste de Curvas
**Aplicación en Raspberry Pi**:
- Suavizado de datos ruidosos
- Mapeo de valores no lineales
- Compresión de datos de sensores

**Casos de Uso Raspberry Pi**:
- **Suavizado de sensores analógicos**: Filtro de interpolación para reducir ruido
- **Mapeo ADC**: Convertir valores digitales a magnitudes físicas
- **Predicción de lecturas**: Interpolar entre muestreos

**Ejemplo Práctico**:
```python
# Suavizado de datos con interpolación cúbica
from scipy.interpolate import CubicSpline
import numpy as np

# Datos ruidosos del sensor
tiempo = np.array([0, 1, 2, 3, 4])
temperatura = np.array([20.1, 20.4, 20.2, 20.5, 20.3])  # Ruido ~0.3°C

# Crear interpolador
cs = CubicSpline(tiempo, temperatura)

# Obtener valores suavizados
tiempo_fine = np.linspace(0, 4, 100)
temp_suavizada = cs(tiempo_fine)
```

---

### 📍 Módulo 4: Cálculo Diferencial e Integral
**Aplicación en Raspberry Pi**:
- Análisis de velocidad y aceleración
- Cálculo de energía consumida
- Detección de cambios rápidos

**Casos de Uso Raspberry Pi**:
- **Motor DC**: Medir velocidad angular (derivada de posición)
- **Sensor de consumo**: Integrar potencia para obtener energía
- **Acelerómetro**: Detectar impactos (derivada de aceleración)

**Ejemplo Práctico**:
```python
# Calcular velocidad angular de motor
import numpy as np

# Posición angular medida
theta = np.array([0, 10, 25, 45, 70])  # grados
tiempo = np.array([0, 0.1, 0.2, 0.3, 0.4])  # segundos

# Velocidad = dθ/dt (diferencia finita)
velocidad = np.gradient(theta, tiempo)  # [100, 150, 200, 250] grados/s

# Aceleración angular
aceleracion = np.gradient(velocidad, tiempo)
```

---

### 📍 Módulo 5: Ecuaciones Diferenciales Ordinarias
**Aplicación en Raspberry Pi**:
- **Controladores PID** (los más importantes para sistemas embebidos)
- Modelado de sistemas dinámicos
- Simulación en tiempo real

**Casos de Uso Raspberry Pi**:
- **Control de temperatura**: Mantener setpoint constante
- **Control de velocidad**: Regular RPM de motor
- **Estabilización**: Drones, robots equilibristas
- **Predicción de estados**: Simular comportamiento futuro

**Ejemplo Práctico - Controlador PID**:
```python
# Controlador PID para temperatura
class ControladorPID:
    def __init__(self, Kp=1.0, Ki=0.1, Kd=0.05):
        self.Kp = Kp
        self.Ki = Ki
        self.Kd = Kd
        self.error_integral = 0
        self.error_anterior = 0
    
    def calcular(self, setpoint, temperatura_actual, dt):
        # Error actual
        error = setpoint - temperatura_actual
        
        # Términos PID
        P = self.Kp * error
        self.error_integral += error * dt
        I = self.Ki * self.error_integral
        D = self.Kd * (error - self.error_anterior) / dt
        
        # Salida de control (0-100% de potencia)
        salida = max(0, min(100, P + I + D))
        
        self.error_anterior = error
        return salida

# Uso
pid = ControladorPID(Kp=10, Ki=0.5, Kd=1.0)
potencia = pid.calcular(setpoint=25, temperatura_actual=23, dt=0.1)
```

**Simulación del Sistema Dinámico (Runge-Kutta)**:
```python
# Modelo térmico: dT/dt = -k(T - T_ambiente) + P*potencia
def sistema_termico(T, potencia, T_ambiente=20, k=0.01):
    dT_dt = -k * (T - T_ambiente) + potencia * 0.05
    return dT_dt

# Integración temporal (método de Euler simple)
T = 20  # Temperatura inicial
potencia = 80  # % potencia calefactor
dt = 1  # Paso temporal en segundos

for t in range(100):
    dT = sistema_termico(T, potencia)
    T += dT * dt
    
    # Ajustar potencia con PID
    potencia = pid.calcular(setpoint=25, temperatura_actual=T, dt=dt)
    
    print(f"T={T:.1f}°C, P={potencia:.0f}%")
```

---

### 📍 Módulo 6: Proyecto Integrador
**Aplicación en Raspberry Pi**:
Crear un sistema completo que combine:
1. Adquisición de datos (sensores)
2. Procesamiento matemático (métodos numéricos)
3. Control (PID con ODEs)
4. Salida (actuadores)

**Proyecto Sugerido**: Sistema de Invernadero Inteligente
```
Sensores → Adquisición → Métodos Numéricos → Control → Actuadores
 (DHT,     (ADC,        (Interpolación,    (PID)     (Ventilador,
  Suelo)    I2C)         Filtering)                    Riego)
```

---

## Mapa de Integración Práctica

```
MÉTODOS NUMÉRICOS          RASPBERRY PI
═════════════════          ════════════

Módulo 0: Errores    →    Validación de sensores
Módulo 1: Raíces     →    Calibración automática
Módulo 2: Álgebra    →    Fusión de sensores
Módulo 3: Interp.    →    Suavizado de datos
Módulo 4: Cálculo    →    Análisis de velocidad
Módulo 5: ODEs       →    Controladores (PID)
Módulo 6: Integrador →    Sistema completo
```

---

## Proyectos de Aplicación

### 1️⃣ Termómetro Inteligente Autoajustable
**Módulos Requeridos**: MN 3, 4
- Leer termistor (no lineal)
- Aplicar interpolación para convertir resistencia → temperatura
- Mostrar valor suavizado

**Dificultad**: ⭐ Fácil

---

### 2️⃣ Control de Temperatura (Incubadora)
**Módulos Requeridos**: MN 5 (PID)
- Modelar dinámica térmica del sistema
- Implementar controlador PID
- Ajustar automáticamente potencia de calefactor

**Dificultad**: ⭐⭐ Intermedia

---

### 3️⃣ Sistema de Fusión Sensorial (IMU)
**Módulos Requeridos**: MN 2, 5
- Combinar acelerómetro + giroscopio + magnetómetro
- Implementar filtro complementario o Kalman
- Obtener orientación 3D estable

**Dificultad**: ⭐⭐⭐ Avanzada

---

### 4️⃣ Robot Equilibrista (Segway)
**Módulos Requeridos**: MN 5, 6
- Modelar física del sistema (péndulo invertido)
- Implementar controlador de equilibrio
- Usar servomotores para estabilizar

**Dificultad**: ⭐⭐⭐⭐ Muy Avanzada

---

## Recursos Python Recomendados

| Función | Librería | Módulo MN |
|---------|----------|-----------|
| Solución de raíces | `scipy.optimize` | 1 |
| Álgebra lineal | `numpy.linalg` | 2 |
| Interpolación | `scipy.interpolate` | 3 |
| Derivadas/Integrales | `scipy.integrate` | 4, 5 |
| ODEs | `scipy.integrate.odeint` | 5 |

---

## Checklist de Integración

- [ ] Completó Módulos 0-3 de Métodos Numéricos
- [ ] Entiende conversión de datos en Raspberry Pi
- [ ] Tiene Python 3.x instalado en RPi
- [ ] Instaló NumPy y SciPy (`pip install numpy scipy`)
- [ ] Realizó al menos un proyecto básico de MN en Software
- [ ] Está listo para implementar en hardware

---

## Próximos Pasos

1. **Revisar** el curso de Métodos Numéricos en paralelo
2. **Implementar** al menos uno de los 4 proyectos sugeridos
3. **Compartir** resultados con la comunidad Teach-Laoz
4. **Combinar** técnicas de ambos cursos en un proyecto final

---

## Contacto y Soporte

- **Curso Métodos Numéricos**: [../teach-laoz-curso-metodos-numericos-software](../teach-laoz-curso-metodos-numericos-software)
- **Autor**: Andrés Olarte
- **Email**: andres.olarte396@gmail.com
- **GitHub**: https://github.com/andres-olarte396

---

**Última actualización**: 2026-01-26
