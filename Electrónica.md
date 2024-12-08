# Componentes Electrónicos

En esta sección explicaremos las piezas principales utilizadas en el proyecto, su propósito y el conocimiento necesario para utilizarlas eficazmente. Estas piezas permiten que Eva realice funciones clave, como mover su cabeza, emitir sonidos y mostrar imágenes en un display.

---

## Principales Componentes Electrónicos

### 🦾 Miniservo
- **¿Por qué es necesario?**
  El miniservo controla el movimiento de la cabeza de Eva, permitiéndole girar o inclinarse. Esto añade un aspecto dinámico y realista al prototipo.
- **Conocimiento necesario:**
  - Cómo controlar un servo con PWM (modulación por ancho de pulso).
  - Configuración de los pines del Arduino Nano para enviar señales al servo.

<div align="center">
  <img src="https://github.com/jimenade/Mecatronica-proyectos/blob/main/Media/motor.jpeg" width=200>
</div>

---

### 💡 Módulo OLED 0.91 pulgadas
- **¿Por qué es necesario?**
  Este módulo es el encargado de mostrar un corazón animado, lo que da vida al proyecto y lo hace visualmente atractivo.
- **Conocimiento necesario:**
  - Familiaridad con librerías gráficas como `Adafruit_GFX.h` y `Adafruit_SSD1306.h`.
  - Cómo convertir imágenes a código C++ para mostrarlas en el display.

<div align="center">
  <img src="https://github.com/jimenade/Mecatronica-proyectos/blob/main/Media/oled.jpg" width=200>
</div>

---

### 🎵 Zumbador
- **¿Por qué es necesario?**
  El zumbador permite que Eva reproduzca sonidos o melodías simples. Esto refuerza la interacción auditiva del prototipo.
- **Conocimiento necesario:**
  - Uso de funciones básicas de Arduino como `tone()` para generar diferentes frecuencias.
  - Configuración de pines digitales para salida de sonido.

<div align="center">
  <img src="https://github.com/jimenade/Mecatronica-proyectos/blob/main/Media/zumbador.jpeg" width=200>
</div>

---

## Placas Principales

### ⚡ Arduino Nano
- **¿Por qué es necesario?**
  Es el cerebro principal que gestiona los componentes electrónicos y ejecuta el código necesario para las funciones del prototipo.
- **Conocimiento necesario:**
  - Programación en Arduino IDE.
  - Configuración de pines digitales y analógicos.

<div align="center">
  <img src="https://github.com/jimenade/Mecatronica-proyectos/blob/main/Media/arduino.jpg" width=200>
</div>

---

### 🧠 FPGA Alhambra II
- **¿Por qué es necesario?**
  Complementa el Arduino Nano en tareas que requieren mayor procesamiento o paralelismo, como la gestión de señales complejas.
- **Conocimiento necesario:**
  - Lenguajes de descripción de hardware como VHDL o Verilog.
  - Configuración y programación de bloques lógicos en la FPGA.

<div align="center">
  <img src="https://github.com/jimenade/Mecatronica-proyectos/blob/main/Media/fpga.jpg" width=200>
</div>

---

## Otros Componentes

### 🔗 Cables (M-M, M-H, H-H)
- **¿Por qué son necesarios?*
  Permiten realizar todas las conexiones entre los diferentes componentes electrónicos y las placas.

<div align="center">
  <img src="https://github.com/jimenade/Mecatronica-proyectos/blob/main/Media/cables.jpg" width=200>
</div>

### 🔋 Fuente de alimentación
- **¿Por qué es necesaria?**
  Proporciona energía a todos los componentes. Su elección dependerá del consumo total del prototipo.
- **Conocimiento necesario:**
  - Cómo calcular el consumo total del sistema.
  - Configuración de fuentes de alimentación seguras.

---

## Montaje Electrónico

Usamos la FPGA junto con el Arduino Nano para conectar y controlar todos los componentes mencionados. El montaje se realiza siguiendo un esquema claro que asegura un funcionamiento estable y seguro.

---

Si tienes preguntas sobre la implementación o necesitas más información, no dudes en visitar la [sección de issues](https://github.com/jimenade/Mecatronica-proyectos/issues) para plantearlas. 💡

