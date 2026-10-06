# Monitoreo IoT para Gestion de Agua en la Region Sabana Centro, Embalse de Tomine (Challenge #2)

> **Asignatura:** Internet de las Cosas | **Universidad de La Sabana**  
> **Integrantes:** Samuel Borda Munevar, Juan Jose Gomez Saavedra, Gabriel Alejandro Corzo Fernandez  
> **Video Demostrativo:** WIP

---

## Resumen Ejecutivo
Esta nueva entrega se desarrolla con el proposito principal de mejorar el dispositivo mediante fallas encontradas durante las pruebas y evaluacion de este durante el Challenge #1. Junto a esto, se busca la implementacion de conexiones con el dispositivo ESP32 con un servidor embebido, incluyendo su seguridad de acceso, reporte de datos historicos relevantes, despliegue inicial, desarrollo de pruebas categoricamente relevantes, y aseguracion fisica.
Los cambios principales identificados de las fallas evaluativas caen dentro de:
* Fallas al adaptarse al ambiente local
* Componentes e metricas mal configurados
* Componentes faltantes para calculos adicionales

---

## 🌎 1. Motivacion y Justificacion 🌎

### Motivacion
Durante la evaluacion inicial del sistema, se identificaron varias areas de desarrollo donde se puede mejorar el resultado para un mejor desempeño del sistema y dispositivo relacionado, evitando menos falsos positivos o falsos negativos. Junto a esto, se identifico una necesidad de enfocar los desarrollos en el area especifica de desarrollo, donde previamente solo se desarrollo con funcionalidad sin tener presente las caracteristicas del sitio a instalar las unidades.

### Justificacion
Debido a los problemas identificados durante la evaluacion del Challenge #1, junto a la falta de conexion del dispositivo, solo reportando los datos detectados in-site, se determino que el dispositivo **no puede funcionar sin las correcciones y mejoras propuestas**, a menos de asegurar un mal funcionamiento del sistema, haciendo el objetivo del proyecto nulo.

---

## 🧰 2. Solucion Propuesta 🧰

### Restricciones de Diseño
* **Economicas**: El precio por unidad operativa es la prioridad principal para ser una opcion viable para la region de foco; no debe sacrificar funcionalidad basica, pero puede admitir un margen de precision menor.
* **Espaciales**: El lugar de despliegue va a ser el **embalse de Tomine**; la estructura fisica de la unidad debe estar diseñada para sostenerse y seguir funcionamiento durante eventos climaticos en esa ubicacion.
* **Escalables**: La unidad debe ser pequeña, y en simultaneo facil de instalar en la ubicacion de interes.
* **Tecnicas**: Cada unidad debe tener la capacidad de mantener un servidor embebido y conectarse con otros dispositivos de interes permitidos; debe hacer esto mientras se mantiene funcionamiento mediante una bateria.

### Arquitectura Propuesta
La arquitectura propuesta sigue la misma dinamica general del diseño anterior; mismas conexiones de hardware, con unas adicionales debido a componentes nuevos. Junto a eso, se diseño la estructura del software de manera que tenga funcionalidad completa pero sin uso excesivo energetico por parte del ESP32.

* [Diagrama Bloques Hardware](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaArquitectura.png)
* Diagrama Bloques Software

### Desarrollo Teorico Modular
* **Criterios de Diseño:** Los criterios de diseño se enfocan en 4 aspectos especificos, y son la primera prioridad al hacer una modificacion:
  * **Costos:** El precio unitario de cada dispositivo fabricado debe ser lo mas bajo posible, y su precio de mantenimiento/reemplazo debe concordar con esa dinamica; las areas donde se piensan implementar no pueden soportar el presupuesto de sistemas avanzados y mantenimiento constante que viene con estos, mucho menos para despliegues en varios puntos simultaneos.
  * **Efectividad:** El dispositivvo debe captar toda la informacion relevante con precision y frecuencia suficiente para permitir una respuesta rapida e informada sobre situaciones de sequia o de inundacion.
  * **Resistencia en el Tiempo:** El diseño debe resistir los factores ambientales de la ubicacion durante tiempos prolongados, sin monitoreo constante, ni una alimentacion de poder constante, funcionando mediante cargas de bateria pequeñas
  * **Tamaño:** El dispositivo debe ser lo mas pequeño posible al diseñar, para facilitar la facilidad de construccion, instalacion y transportacion entre ubicaciones de despliegue.

* **Diagramas UML:** Describen tanto el diseño como el funcionamiento de los componentes. Recuerda que el data-sheet de cada componente se encuentra dentro del repositorio, en la carpeta de [DOCUMENTACION](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/DOCUMENTACION), y se debe consultar al hacer alguna modificacion al sistema para verificar su correcta modificacion e implementacion.
  * [Diagrama del diseño general](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaUML.png)
  * [Diagrama del ESP32](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaESP32.png)
  * [Diagrama del HC-SR04](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaHC-SR04.png)
  * [Diagrama del DHT22](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaDHT22.png)
  * [Diagrama del BMP280](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaBMP280.png)