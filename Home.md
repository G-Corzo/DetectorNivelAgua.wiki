# Monitoreo IoT para la Gestión del Agua en Sabana Centro (Challenge #1)

> **Asignatura:** Internet de las Cosas | **Universidad de La Sabana**  
> **Integrantes:** Samuel Borda Munevar, Juan Jose Gomez Saavedra, Gabriel Alejandro Corzo Fernandez  
> **Gestión de Proyecto:** [Enlace a Jira/Trello/Planner]  
> **Video Demostrativo:** [Enlace al Video en MS Teams / Stream]

---

## Resumen Ejecutivo
Este documento describe un prototipo funcional de un sistema IoT de bajo costo diseñado para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento en la región Sabana Centro, Cundinamarca. El sistema busca alertar rápidamente a la comunidad y autoridades locales ante niveles de desabastecimiento o sequía peligrosos provocados por el Fenómeno de El Niño.

---

##  🌎 1. Contextualización y Motivación 🌎
### Contexto Climático 
* La confirmación oficial del inicio anticipado del Fenómeno de El Niño ha extremado drásticamente las vulnerabilidades ambientales y climaticas de todas las regiones del mundo, generando varias sequias y desbordamiendo de cuerpos de agua por nuevos rangos extremos de rocio; aunque Colombia aun no ha declarado oficialmente de estar debajo de los efectos de El Niño, el concenso general de la poblacion es que se encuentra en efecto, incluso si es un efecto leve.
### Justificación 
* Existe una falta de herramientas comunicantes de informacion tanto de un cuerpo de agua como el entorno alrededor de este; no solo esto, pero existe una necesidad de un despliegue rapido, sencillo y economico para las comunidades involucradas, que funcione en varios entornos no estables / caoticos o que no se pueden evaluar en un tiempo razonable.
### Pregunta Guía 
* ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel del agua, la evaporación potencial y variables meteorológicas locales en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas In-Site a las autoridades locales de manera efectiva, sin el uso de redes de comunicación convencionales?

---

## 🏁 2. Requisitos y Restricciones de Diseño 🏁
### Restricciones de Hardware
* La unica restriccion presente para el proyecto es la utilizacion de un microcontrolador embebido en el dispositivo final desarrollado, inmediatamente descartando el uso de un Raspberry Pi, debido a su precio por unidad individual.
### Notificación In-Site
* Debe incluir una alarma física configurada para notificar sobre metricas fuera de sus valores de rango normales / esperados. La comunicacion de esta puede ser por cualquier medio (visual, auditiva, etc), pero no puede utilizar redes de comunicaciones externas a las conexiones de sensores y accionadores presentes en el dispositivo, es decir, nada digital.
### Matriz de Diseño
* Las restricciones por las cuales se genera la matriz de diseño del proyecto dependen de:
* *Tecnicas*: El codigo final del dispositivo debe ser facil de desplegar, ligero para correr eficientemente en el dispositivo elegido, y facil de modificar para establecer nuevos niveles de alerta o nueva informacion a ser comunicada.
* *Economicas*: Se debe tener los costos de desarrollo y despliegue como la segunda prioridad debajo de funcionalidad, ya que el dispositivo debe funcionar en partes remotas y en pueblos con presupuestos pequeños, junto a considerar el tamaño del equipo de desarrollo. Junto a esto, se debe tener en cuenta para la escalabidad de el sistema, como tener varios puntos de despliegue en el mismo cuerpo de agua, o monitoreos de multiples cuerpos simultaneos.

---

## 🏗️ 3. Arquitectura del Sistema y Diseño Teórico 🏗️
### Diagrama de Arquitectura
[Imagen de Diagrama de Arquitectura](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaArquitectura.png)
### Diseño Teórico Modular 
**Criterios de Diseño:**
* ***Funcional***: El modelo debe cumplir con todos los requerimientos de funcionalidad propuestos, no se debe omitir ninguna parte para el beneficio de todos los involucrados.
* **Compacto**: El modelo debe ser compacto para obtener los mejores beneficios de utilizar un microcontrolador embedido.
* **Economico**: El modelo debe ser facil de financiar y producir en masa, tanto para el beneficio del equipo de desarrollo como para el beneficio de las entidades buscando implementar el modelo a su funcionamiento diario.
* Los diagramas de la solucion propuesta se encuentran en la carpeta de "DOCUMENTACION", accesible por [este hipervinculo](https://github.com/G-Corzo/DetectorNivelAgua/blob/main/DOCUMENTACION/DiagramaUML.png)
### Estándares y Viabilidad
* No se aplicaron ningun estandard normalmente implementado para estos proyectos (IEEE), debido a la naturaleza del problema resuelto y el equipo de trabajo; el problema es altamente variable, y el equipo esta desarrollando el proyecto con tiempo y recursos altamente limitados, limitando los estandares a seguir
* La viabilidad del diseño propuesto es alta, su fabicracion compone de componentes baratos y faciles de conectar, no sacrifica funcionalidad y es extremadamente compacto.

---

##  ⚙️ 4. Simulación y Configuración Experimental (Wokwi) ⚙️
### Plataforma de Simulación
* Se utilizo la plataforma Wokwi para la fase de simulaciones y validacion del funcionamiento teorico del circuito, otorgando una plataforma de seguridad para empezar con el desarrollo fisico del dispositivo. Las simulaciones, junto al codigo del proyecto, queda en la carpeta de "[CODIGO Y SIMULACIONES](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/CODIGO%20Y%20SIMULACIONES)"
### Configuración
* Se configuro mediante el codigo dentro del ESP32, donde automaticamente hace toda la traduccion de voltajes, procesamiento de datos obtenidos, y activaciones de actuadores externos, en nuestro caso, alarmas fisicas. Los valores de activacion del dispositivo actualmente son placeholders, y modificables solo por codigo.

---

## 📋 5. Resultados, Análisis y Protocolo de Pruebas 📋
### Resultados y Análisis
* **Integracion**: La integracion de los componentes del dispositivo resultaron faciles, con la mayoria de los componentes requiriendo modificacion / configuracion minima, y funcionando correctamente durante la primera prueba. El unico problema presentado fue la falla de la pantalla LCD integrada, requeriendo la integracion de un LCD externo para mostrar la informacion relevante.
* **Precision**: Todos los componentes presentaron precision en la toma y envio de datos; tanto la precision de las metricas medidas, como el tiempo de respuesta y variabilidad.
* **Comportamiento**: El sistema se comporta igual a como fue diseñado, sin ninguna irregularidad de comportamiento detectada durante las pruebas.
### Protocolo de Pruebas
* [Insertar tabla de autoevaluación del protocolo de pruebas, verificando la activación in situ ante diferentes niveles simulados de calor y descenso de agua][cite: 1].

---

## 👤 6. Gestión del Proyecto y Roles del Equipo 👤
### Herramienta de Gestión
* [Enlace a tableros de Jira, Trello o Planner utilizados para dejar evidencia del trabajo][cite: 1].
### Roles y Contribuciones
Se presenta de forma clara el rol, actividades y contribuciones de cada uno de los miembros del equipo (Samuel Borda Munevar, Juan Jose Gomez Saavedra, Gabriel Alejandro Corzo Fernandez) en la solución alcanzada[cite: 1].

---

## 🤖 7. Uso de Inteligencia Artificial 🤖
> *Nota: Esta sección detalla el uso de herramientas de IA (Gemini, ChatGPT, Claude, etc.) para el desarrollo del reto, en cumplimiento con las directrices del proyecto[cite: 1].*

1. **IA Consultada:** [Indicar qué IA se utilizó][cite: 1].
2. **Registro de Prompts:** [Compartir el enlace de conversión con el asistente de IA o transcribir las preguntas o instrucciones exactas enviadas para obtener asistencia técnica/teórica o redactar esta Wiki][cite: 1].
3. **Validación:** [Explicar brevemente cómo el equipo validó la veracidad de la respuesta proporcionada por la IA y cómo se aplicó específicamente a la solución][cite: 1].

---

## 🔜 8. Conclusiones y Trabajo Futuro 🔜
### Conclusiones
* [Redactar las conclusiones principales sobre el desempeño del prototipo in situ][cite: 1].
### Retos Presentados
* [Describir los desafíos técnicos o lógicos durante el desarrollo del proyecto][cite: 1].
### Trabajo Futuro
* [Describir las posibles expansiones del proyecto][cite: 1].
### Referencias
* [Incluir aquí la bibliografía utilizada][cite: 1].

---

## 📜 9. Anexos y Enlaces 📜
* **Código Fuente:** Carpeta ["CODIGO Y SIMULACIONES"](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/https://github.com/G-Corzo/DetectorNivelAgua/tree/main/CODIGO%20Y%20SIMULACIONES), ver guia de descarga para ejecutar el dispositivo
* **Esquemáticos y Material Extra:** Carpeta ["DOCUMENTACION"](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/DOCUMENTACION), todos los componentes tienen sus esquematicos presentes, y se tiene una guia de asambleaje para el dispositivo
* **Video Demostrativo:** [Enlace al video explicativo (máximo 5 minutos) de la validación del prototipo funcional. Todos los miembros aportaron y aparecen con cámara encendida][cite: 1].
* **Acceso a la Wiki:** Esta Wiki está alojada en GitHub y se encuentra en estado de acceso publico.
