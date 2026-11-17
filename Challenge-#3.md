# Monitoreo IoT para Gestion de Agua en la Region Sabana Centro, Embalse de Tomine (Challenge #3)

> **Asignatura:** Internet de las Cosas | **Universidad de La Sabana**  
> **Integrantes:** Samuel Borda Munevar, Juan Jose Gomez Saavedra, Gabriel Alejandro Corzo Fernandez  
> **Video Demostrativo**: [Click Aqui](https://youtu.be/wNxU-WQx11g)

---

## 🌐 1. Resumen Ejecutivo 🌐
Esta ultima entrega se desarrolla con el proposito principal de mejorar el dispositivo mediante fallas encontradas durante las pruebas y evaluacion de este durante el Challenge #2 para su estado de producto final. Principalmente, se busca la implementacion de conexiones con el dispositivo ESP32 hacia la nube, y la implementacion de una red neuronal predictiva para acciones preventivas prematuras, junto al arreglo de fallas identificadas en el Challenge #2.
Los cambios principales identificados de las fallas evaluativas caen dentro de:
* Fallas en el tipo de conexion
* Falta de graficos descriptores de los datos

### Motivacion
Durante la segunda evaluacion del sistema, se identificaron varias areas de desarrollo donde se puede mejorar el resultado para una mejor experiencia de usuario. Junto a esto, se evaluó sobre la necesidad de hacer utilidad de los servicios de nubes disponibles para el dispositivo.
### Justificacion
Para mejorar la seguridad y el acceso disponible a los usuarios de los dispositivos, se hace las mejoras y las correcciones previas.

---

## 🧰 2. Solucion Propuesta 🧰

### Restricciones de Diseño
* **Economicas**: El servicio de nube debe ser de bajo costo o tener servicios para dispositivos pequeños para no incurrir costos altos por servicios no usados a completa capacidad. Junto a eso, cada unidad del dispositivo debe ser economica y con componentes fáciles de obtener.
* **Espaciales**: El lugar de despliegue va a ser el **embalse de Tomine**; la estructura fisica de la unidad debe estar diseñada para sostenerse y seguir funcionamiento durante eventos climaticos en esa ubicacion.
* **Escalables**: La unidad debe ser pequeña, y en simultaneo facil de instalar en la ubicacion de interes, y la nube debe tener la capacidad para mantener el flujo de datos de varias unidades.
* **Tecnicas**: Cada unidad debe tener la capacidad de mantener un servidor embebido y conectarse con otros dispositivos de interes permitidos mediante un servicio de nube, con un Gateway generado por un Raspberry Pi.

### Arquitectura Propuesta
La arquitectura propuesta sigue el mismo diseño fisico del diseño anterior; mismas conexiones de hardware, con conexiones modificadas para conectarse a una red foranea, en vez de crear una red propia.

* [Diagrama Bloques Hardware](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaArquitectura.png)
* [Diagrama Bloques Software](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaSoftware.png)

### Desarrollo Teorico Modular
* **Criterios de Diseño:** Los criterios de diseño se enfocan en 4 aspectos especificos, y son la primera prioridad al hacer una modificacion:
  * **Costos:** El precio unitario de cada dispositivo fabricado debe ser lo mas bajo posible, y su precio de mantenimiento/reemplazo debe concordar con esa dinamica; las areas donde se piensan implementar no pueden soportar el presupuesto de sistemas avanzados y mantenimiento constante que viene con estos, mucho menos para despliegues en varios puntos simultaneos. Esto tambien aplica al proveedor de nube.
  * **Efectividad:** El dispositivvo debe captar toda la informacion relevante con precision y frecuencia suficiente para permitir una respuesta rapida e informada sobre situaciones de sequia o de inundacion, y la vista dentro de la nube debe ser coherente al comunicar esta informacion.
  * **Resistencia en el Tiempo:** El diseño debe resistir los factores ambientales de la ubicacion durante tiempos prolongados, sin monitoreo constante, ni una alimentacion de poder constante, funcionando mediante cargas de bateria pequeñas.
  * **Tamaño:** El dispositivo debe ser lo mas pequeño posible al diseñar, para facilitar la facilidad de construccion, instalacion y transportacion entre ubicaciones de despliegue.

* **Diagramas UML:** Describen tanto el diseño como el funcionamiento de los componentes. Recuerda que el data-sheet de cada componente se encuentra dentro del repositorio, en la carpeta de [DOCUMENTACION](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/DOCUMENTACION), y se debe consultar al hacer alguna modificacion al sistema para verificar su correcta modificacion e implementacion.
  * [Diagrama del diseño general](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaUML.png)
  * [Diagrama del ESP32](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaESP32.png)
  * [Diagrama del HC-SR04](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaHC-SR04.png)
  * [Diagrama del DHT22](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaDHT22.png)
  * [Diagrama del BMP280](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaBMP280.png)

---

## ⚙️ 3. Configuracion Experimental ⚙️
Esta seccion consiste de la configuracion y desarrollo de pruebas del dispositivo, junto a sus resultados esperados y desempeño

### Calibracion de Sensores
Para cada sensor, se ideo una calibracion de este, de manera que no se tiene que recurrir a equipos de calibracion costosos para calibrar el sistema:
* **Distancia - HC-SR04**: Se bloquea fisicamente el lector en su punto mas cercano con una superficie plana, y se enciende el sistema; los datos reportados deben ser 0 o extremadamente cerca a cero (tolerancia establecida de 1e-6).
* **Temperatura/Humedad - DHT22**: Se inicializa el sistema dentro de una habitacion termicamente controlada y conocidamente seca, o previamente afectada por un deshumificador, y se reportan los datos; los datos reportados por el sensor deben ser los mismos reportados por la habitacion, con humedad cerca de 0% (tolerancia de .5°C y .05% HR).
* **Presion - BMP280**: Al iniciar, se debe reportar la presion atmosferica habitual de la zona (750 a 755 hPa), con una tolerancia de 5 hpa.
* **Rad. Solar - GL55**: El LDR se debe bloquear con una superficie plana, y al encenderse, debe leer su voltaje minimo, ya que deberia estar reportando su resistencia maxima.

### Emulacion de Condiciones Reales
Para emular las condiciones del sitio de operacion, se simula las condiciones de alerta del sitio mediante:
* **Distancia**: Se aleja la superficie de medicion del lector, simulando la disminucion del nivel del agua dentro del sistema.
* **Temperatura/Humedad**: Se aumenta la temperatura/sequedad del aire de medicion mediante una herramienta como un secador de pelo.
* **Rad. Solar**: Se inicializa el sistema con el LDR en completa oscuridad; lentamente, se va descubriendo el LDR para simular el ciclo solar.

### Umbrales de Alerta y Notificaciones
Para los umbrales de alerta, se dividieron en 3 estados generalizados; actualmente no utilizan datos historicos, solo datos presentes dentro de la lectura actual:
* **Normal**: Nivel del agua mayor a 55% del rango establecido (RE), junto a riesgo de evaporacion menor a 55%.
  * En este estado, solo esta activo el LED verde, el buzzer esta apagado y no se envian notificaciones a los usuarios conectados.
* **Alerta**: Nivel del agua entre 55% y 30% del RE, o riesgo de evaporacion entre 55% y 70%.
  * En este estado, se activan el LED amarillo, con un buzzer intermitente, con notificaciones correspondientes a los usuarios conectados al servidor.
* **Critico**: Nivel del agua menor del 30% del RE, o riesgo de evaporacion mayor a 70%.
  * En este estado, se activan el LED rojo, y el buzzer se vuelve continuo. con notificaciones correspondientes a los usuarios conectados al servidor.

### Pruebas de Robustez
Dentro del desarrollo de nuestro dispositivo, hay una situacion de consideracion a la cual se le genera una prueba de robustez:
* **Desconexion y Reconexion**: Cualquier dispositivo desconectado debe tener la capacidad de volver a conectarse dentro de un marco de 20 segundos, incluso si esta al borde del rango operacional del Gateway.

### Repetibilidad y Desempeño
El sistema debe tener la capacidad de repetir el proceso de recopilacion y reporte de datos de mediciones durante un periodo minimo de 8 horas; el dispositivo debe sostener este funcionamiento a su capacidad completa durante su uso mediante una bateria 3V de 5000mAh, y sobreviviendo el tiempo indicado.

---

## 📜 4. Conclusiones 📜
El desarrollo del proyecto aborda varias mejoras tanto de plantacion del objetivo como de funcionamiento para el entorno de despliegue, haciendo el dispositivo mucho mas adaptado para su ambiente, y mucho mas capaz del desarrollo de la tarea propuesta, todo sin aumentar significativamente el costo de creacion y despliegue por unidad.

### Retos Presentados
* **Impresion de PCB y Cascaron 3D**: Aunque el desarrollo de la carcasa y el PCB fueron exitosos, se presentaron complicaciones, debido a que la impresora genero daños a la carcasa, forzando una reimpresión de este.
* **Desarrollo de Red Neuronal**: Por falta de cercanía y disponibilidad de tiempo del equipo (viviendo en Bogotá y Madrid respectivamente), no se pudieron obtener una gran cantidad de datos de entrenamiento para la red neuronal, haciendo que sus predicciones sean volátiles. Por ende, se implementa una conexión con un agente de IA de tipo LLM para el procesamiento de datos.

---

## 🤖 5. Usos de Inteligencia Artificial 🤖

* Se consulto Gemini Pro 3.1
* Lo que se pregunto: "Mediante los data-sheets adjuntos, mas el diagrama del circuito adjunto, desarrolla diagramas de formato UML sobre el funcionamiento del sistema y cada uno de los componentes. Desarrolla los diagramas en codigo de Mermaid para pegar dentro de LucidChart.", junto a los anexos de los datasheets presentes en la carpeta [DOCUMENTACION](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/DOCUMENTACION).
* Se verifico mediante el software del programa ya hecho, junto a revisiones manuales de los data-sheets de cada uno de los componentes.
* **Porcentaje de la Wiki desarrollada**: ~2%

---

## 📜 6. Anexos y Enlaces 📜
* **Código Fuente:** Carpeta ["CODIGO Y SIMULACIONES"](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/https://github.com/G-Corzo/DetectorNivelAgua/tree/main/CODIGO%20Y%20SIMULACIONES), ver guia de descarga para ejecutar el dispositivo
* **Esquemáticos y Material Extra:** Carpeta ["DOCUMENTACION"](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/DOCUMENTACION), todos los componentes tienen sus esquematicos presentes, y se tiene una guia de asambleaje para el dispositivo
* **Video Demostrativo:** [Video demostrativo del sistema en funcionamiento](https://youtu.be/wNxU-WQx11g)
* **Acceso a la Wiki:** Esta Wiki está alojada en GitHub y se encuentra en estado de acceso para solo las personas permitidas.