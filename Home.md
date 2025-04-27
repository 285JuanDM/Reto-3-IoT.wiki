# 📡 Sistema de Monitoreo de Crecidas de Ríos con Arduino

## 👨‍💻 Autores  

|       Nombre          |                    Contacto              |
|-----------------------|------------------------------------------|
| Camilo Arciniegas     | [GitHub](https://github.com/CamiloArci)  |
| Santiago Andrés Araque| [GitHub](https://github.com/SantiagoAral)|
| Juan David Moreno     | [GitHub](https://github.com/285JuanDM)   |

## 📑 Índice

1. [Introducción](./1.-Introducción)
2. [Solución Propuesta](./2.-Solución-propuesta)
3. [Desarrollo e Implementación](./3.-Desarrollo-e-Implementación)  
4. [Pruebas](./4.-Pruebas)
5. [Conclusiones, retos y trabajo futuro](./5.-Conclusiones,-retos-y-trabajo-futuro)
6. [Referencias](./6.-Referencias)
7. [Anexos](./7.-Anexos)
8. [Demostración en video](./8.-Demostración-en-video)

# 📋 Acta de Responsabilidad

## Proyecto
- **Nombre:** Challenge 3 – Sistema de monitoreo de crecidas
- **Fecha de inicio:** 9 de abril de 2025
- **Fecha de finalización:** 27 de abril de 2025

## 👥 Participantes
| Nombre               |
|-----------------------|
| Juan David Moreno     |
| Camilo Arciniegas     |
| Santiago Araque       |

## 📝 Contexto del Proyecto
Con base en el reto planteado en los Challenge #1 y #2, se desarrolla un **sistema IoT** para la **detección temprana de crecidas de ríos y precipitaciones** en Colombia.

El sistema recogerá, analizará y controlará en tiempo real las condiciones de nivel de agua y precipitación, notificando tanto **in situ** como a través de un **tablero de control local y global**.

### Tecnologías y Componentes:
- **ESP32**: Microcontrolador principal para medición, control de alarmas y servidor web embebido.
- **Raspberry Pi**: Funciona como **Gateway IoT**, recibiendo datos vía **MQTT** y enviándolos a **Ubidots**.
- **Sensores**: Sensor ultrasónico (nivel de agua) y sensor detector de lluvia.
- **Sistema de alertas**: Visuales y sonoras en caso de crecidas.
- **Bases de datos**: Almacenamiento de datos en **SQLite**.

## 🔎 Fases del Proyecto y Responsabilidades

### 1. Planeación
- **Juan David Moreno**  
  Diseño de la arquitectura general del sistema y flujo de datos.

- **Santiago Araque**  
  Definición de la estructura del tablero de control.

### 2. Implementación
- **Juan David Moreno y Camilo Arciniegas**  
  - Programación del ESP32, transmisión de datos por MQTT al broker MQTT, hilos para medición de sensores y transmisión de datos al IoT Gateway y 
  - Programación de la Raspberry Pi: recepción de MQTT, almacenamiento en SQLite y conexión a Ubidots.

- **Santiago Araque**  
   - Configuración de Ubidots y como se comunica con el IoT Gateway.

### 3. Pruebas y Corrección de Errores
- **Todos los integrantes**  
  - Pruebas de sensores y funcionamiento de alarmas físicas.
  - Validación de almacenamiento en SQLite y recepción de datos en la Raspberry Pi.
  - Pruebas de transmisión a Ubidots y verificación del dashboard global.

## 📜 Compromisos
- Cumplir con los plazos de entrega establecidos.
- Trabajar bajo los principios de colaboración, responsabilidad y respeto mutuo.
- Asegurar el correcto funcionamiento del prototipo.
- Documentar adecuadamente el desarrollo del proyecto.
- Brindar apoyo en caso de obstáculos técnicos o de tiempo.

## ✍️ Firmas

| Participante           | Firma                     |
|-------------------------|----------------------------|
| Juan David Moreno       | __________________________ |
| Camilo Arciniegas       | __________________________ |
| Santiago Araque         | __________________________ |
