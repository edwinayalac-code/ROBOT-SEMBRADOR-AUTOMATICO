# ROBOT-SEMBRADOR-AUTOMATICO
Prototipo de robot sembrador autónomo basado en ESP32. Proyecto práctico que aplica lo aprendido en Métodos Numéricos
El presente proyecto consiste en el diseño y construcción de un Carro Sembrador Automático, un prototipo robótico capaz de desplazarse por un terreno, perforar el suelo y depositar semillas de manera ordenada y sin intervención humana constante. El objetivo principal de esta iniciativa es llevar los conceptos teóricos del curso de Métodos Numéricos hacia una aplicación física y tangible, demostrando cómo el cálculo matemático permite controlar con exactitud un mecanismo real.

¿Cómo nace el proyecto?

La idea surge al observar dos realidades muy claras: por un lado, el trabajo manual de sembrar en la agricultura suele ser repetitivo, agotador y poco uniforme en cuanto a la distancia y profundidad de cada semilla; por otro, en las clases de ingeniería muchas veces vemos ecuaciones y algoritmos en papel sin llegar a notar su impacto directo en el mundo físico. Por ello, decidimos unir ambos mundos creando una máquina accesible que resolviera un problema práctico de automatización, utilizando las herramientas matemáticas del curso como el "cerebro" que le da precisión a sus movimientos.

Desarrollo del prototipo

Para la construcción del robot utilizamos componentes electrónicos y mecánicos accesibles, teniendo como controlador principal una placa ESP32. Esta se encarga de coordinar tres tareas fundamentales en secuencia: el avance mediante cuatro ruedas con motorreductores, la perforación vertical a través de un sistema de tornillo sin fin con una broca, y la caída controlada de las semillas desde una tolva accionada por un servomotor. Además, incorporamos una pantalla LCD para visualizar en todo momento en qué etapa del proceso se encuentra el equipo.

Sin embargo, armar el robot fue solo la primera parte; el verdadero reto fue lograr que trabajara con exactitud. Como los motores no siempre responden de forma ideal ante el peso o las irregularidades del suelo, realizamos varias pruebas experimentales midiendo tiempos, distancias y profundidades. Con esos datos aplicamos técnicas de Métodos Numéricos —como interpolación y ajuste de curvas— para obtener las ecuaciones que nos permitieron calibrar el código, logrando que el robot avance la distancia exacta y perfore a la profundidad adecuada antes de soltar cada semilla.
