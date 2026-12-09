# ROBOT-SEMBRADOR-AUTOMATICO
# 🌱 ROBOT SEMBRADOR AUTOMÁTICO

**Prototipo de robot sembrador autónomo basado en ESP32 que aplica los Métodos Numéricos a un problema real de automatización agrícola.**

---

## 📋 Datos del proyecto

| | |
|---|---|
| **Asignatura** | Métodos Numéricos |
| **Grupo** | G1 |
| **Integrantes** | 1. Ayala Carrión, Fernando Edwin (25190045)<br>2. Bullon Leon, Jonathan (26190310)<br>3. Chuquillanqui Espinoza, Diego Manuel (25190220) |
| **Escuela Profesional** | Ingeniería Eléctrica |
| **Institución** | Universidad Nacional Mayor de San Marcos |
| **Línea de aplicación** | Automatización Agrícola, Sensórica y Computación Científica |
| **Fecha y lugar** | Lima, Perú – Noviembre de 2026 |

---

## 🎯 ¿De qué trata el proyecto?

El **Robot Sembrador Automático** es un vehículo de cuatro ruedas capaz de desplazarse por un terreno, **medir la humedad del suelo, regar si hace falta, perforar y depositar una semilla** en cada punto, de forma ordenada y sin intervención humana constante.

Su objetivo principal es llevar los conceptos del curso de **Métodos Numéricos** a una aplicación física y tangible: demostrar cómo el cálculo matemático permite **controlar con exactitud un mecanismo real**.

## 💡 ¿Cómo nace la idea?

La idea surge al observar dos realidades:

- **En el campo:** sembrar a mano es un trabajo repetitivo, agotador y poco uniforme en la distancia y la profundidad de cada semilla.
- **En el aula:** en las clases de ingeniería solemos ver ecuaciones y algoritmos en papel sin notar su impacto directo en el mundo físico.

Decidimos unir ambos mundos creando una máquina accesible que resuelve un problema práctico, usando las herramientas matemáticas del curso como el **"cerebro"** que da precisión a sus movimientos.

## 🔧 Desarrollo del prototipo

Usamos componentes electrónicos y mecánicos accesibles. El controlador principal es una placa **ESP32**, que coordina en secuencia las siguientes tareas:

| Tarea | Cómo se realiza |
|---|---|
| 🚗 **Avance** | Cuatro ruedas todo terreno con motorreductores DC |
| 💧 **Medición y riego** | Sensor de humedad del suelo y mini bomba de agua sumergible |
| 🔩 **Perforación** | Taladro con broca y elevador vertical de tornillo sin fin (husillo) |
| 🌰 **Siembra** | Caída controlada de la semilla desde una tolva accionada por un servomotor |
| 📟 **Información** | Pantalla LCD 16×2 que muestra la etapa del proceso en todo momento |

**Otros componentes:** 2 módulos puente H L298N, convertidor reductor de voltaje (Buck), 3 baterías de litio, pulsador de inicio e interruptor general.

## 🔁 Secuencia de funcionamiento

1. Se presiona el **pulsador** y el robot avanza.
2. Se detiene y **mide la humedad** del suelo.
3. Si es insuficiente, **riega**, espera y vuelve a medir.
4. **Baja el taladro**, perfora y sube.
5. La tolva **suelta una semilla** y se cierra.
6. El robot **avanza** al siguiente punto y repite el ciclo hasta completar el número de semillas.

## 📐 ¿Dónde están los Métodos Numéricos?

Armar el robot fue solo la primera parte; el verdadero reto fue lograr que trabajara con **exactitud**. Como los motores no siempre responden de forma ideal ante el peso o las irregularidades del suelo, realizamos pruebas experimentales **midiendo tiempos, distancias y profundidades**. Con esos datos aplicamos técnicas del curso para obtener las ecuaciones que nos permitieron calibrar el código:

| Tema del curso | Aplicación en el robot |
|---|---|
| **Errores y propagación** | Resolución del ADC y error en distancia, profundidad y posición final |
| **Interpolación** | Calibración del sensor de humedad (lectura → % de humedad) |
| **Ajuste de curvas (mínimos cuadrados)** | Ecuación de calibración y relación tiempo–distancia |
| **Sistemas lineales (Gauss)** | Resolución de las ecuaciones normales del ajuste |
| **Raíces de ecuaciones** | Valor de lectura que corresponde al umbral de siembra |
| **Integración numérica** | Distancia recorrida y volumen de agua del riego |
| **Derivación numérica** | Velocidad a partir de la posición |
| **Ecuaciones diferenciales** | Arranque del motor y respuesta de la humedad al riego |

Gracias a ello, el robot **avanza la distancia exacta y perfora a la profundidad adecuada** antes de soltar cada semilla.

## 📁 Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `INFORME FINAL.pdf` | Informe final del proyecto (curso de Métodos Numéricos) |
| `INFORME MEDIO.pdf` | Informe de avance |
| `PRESENTACION ROBOT SEMBRADOR` | Presentación del proyecto |
| `CODIGO ESP32` | Código del firmware para el ESP32 |

---

<p align="center"><i>Universidad Nacional Mayor de San Marcos · Facultad de Ingeniería Electrónica y Eléctrica · Lima, Perú</i></p>
