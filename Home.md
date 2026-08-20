# Monitoreo IoT para la Gestión del Agua en Sabana Centro (Challenge #1)

> **Asignatura:** Internet de las Cosas | **Universidad de La Sabana**  
> **Integrantes:** Samuel Borda Munevar, Juan Jose Gomez Saavedra, Gabriel Alejandro Corzo Fernandez  
> **Gestión de Proyecto:** [Enlace a Jira/Trello/Planner]  
> **Video Demostrativo:** [Enlace al Video en MS Teams / Stream]

---

## Resumen Ejecutivo
Este documento describe un prototipo funcional de un sistema IoT de bajo costo diseñado para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento en la región Sabana Centro, Cundinamarca. El sistema busca alertar rápidamente a la comunidad y autoridades locales ante niveles de desabastecimiento o sequía peligrosos provocados por el Fenómeno de El Niño.

---

## 📍 Navegación de la Wiki 📍
- [1. Contextualización y Motivación](#1-contextualización-y-motivación)
- [2. Requisitos y Restricciones de Diseño](#2-requisitos-y-restricciones-de-diseño)
- [3. Arquitectura del Sistema y Diseño Teórico](#3-arquitectura-del-sistema-y-diseño-teórico)
- [4. Simulación y Configuración Experimental (Wokwi)](#4-simulación-y-configuración-experimental-wokwi)
- [5. Resultados, Análisis y Protocolo de Pruebas](#5-resultados-análisis-y-protocolo-de-pruebas)
- [6. Gestión del Proyecto y Roles del Equipo](#6-gestión-del-proyecto-y-roles-del-equipo)
- [7. Uso de Inteligencia Artificial](#7-uso-de-inteligencia-artificial)
- [8. Conclusiones y Trabajo Futuro](#8-conclusiones-y-trabajo-futuro)
- [9. Anexos y Enlaces](#9-anexos-y-enlaces)

---

##  🌎 1. Contextualización y Motivación 🌎
### Contexto Climático 
* La confirmación oficial del inicio anticipado del Fenómeno de El Niño ha extremado drásticamente las vulnerabilidades ambientales, climáticas e hidrológicas en la región de la Sabana de Bogotá y el departamento de Cundinamarca[cite: 1].
### Justificación 
* Existe una falta de herramientas comunitarias locales que crucen variables atmosféricas y niveles hidráulicos de forma simultánea[cite: 1]. Se requiere con urgencia una infraestructura de vigilancia distribuida basada en sistemas de monitoreo IoT como estrategia complementaria a las redes institucionales[cite: 1].
### Pregunta Guía 
* ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ a las autoridades locales de manera efectiva, sin el uso de redes de comunicación convencionales?[cite: 1]

## 🏁 2. Requisitos y Restricciones de Diseño 🏁
* **Restricciones de Hardware:** Emplear un microcontrolador como sistema embebido (e.g., ESP32, Arduino, Intel Galileo)[cite: 1]. NO se permite el uso de Raspberry Pi[cite: 1].
* **Notificación “in situ”:** Debe incluir una alarma física y visualización de variables en tiempo real sin el uso de una red de comunicaciones ni tecnologías físicas de comunicaciones[cite: 1].
* **Matriz de Diseño:** Se deben identificar y documentar restricciones técnicas, económicas, regulatorias, de espacio, escalabilidad y temporales[cite: 1].

## 3. Arquitectura del Sistema y Diseño Teórico
* **Diagrama de Arquitectura:** [Insertar aquí el diagrama de bloques (hardware y software)][cite: 1].
* **Diseño Teórico Modular:** 
  * Criterios de diseño establecidos[cite: 1].
  * Diagramas de UML de la solución y de cada módulo software desarrollado[cite: 1].
  * Esquemáticos de hardware diseñados[cite: 1].
* **Estándares y Viabilidad:** Estándares de diseño de ingeniería aplicados y modelo de negocio propuesto[cite: 1].

## 4. Simulación y Configuración Experimental (Wokwi)
* **Plataforma de Simulación:** Se utiliza la plataforma Wokwi (u otro simulador recomendado) para la fase de diseño y validación del circuito[cite: 1].
* **Configuración:** [Describir aquí cómo se configuraron los sensores de medición de nivel/caudal y variables meteorológicas en el simulador y la integración de la lógica de fusión][cite: 1].

## 5. Resultados, Análisis y Protocolo de Pruebas
* **Resultados y Análisis:** [Documentar el comportamiento de las señales, la integración en tiempo real y la precisión de la detección de eventos críticos][cite: 1].
* **Protocolo de Pruebas:** [Insertar tabla de autoevaluación del protocolo de pruebas, verificando la activación in situ ante diferentes niveles simulados de calor y descenso de agua][cite: 1].

## 6. Gestión del Proyecto y Roles del Equipo
* **Herramienta de Gestión:** [Enlace a tableros de Jira, Trello o Planner utilizados para dejar evidencia del trabajo][cite: 1].
* **Roles y Contribuciones:** Se presenta de forma clara el rol, actividades y contribuciones de cada uno de los miembros del equipo (Samuel Borda Munevar, Juan Jose Gomez Saavedra, Gabriel Alejandro Corzo Fernandez) en la solución alcanzada[cite: 1].

## 7. Uso de Inteligencia Artificial
> *Nota: Esta sección detalla el uso de herramientas de IA (Gemini, ChatGPT, Claude, etc.) para el desarrollo del reto, en cumplimiento con las directrices del proyecto[cite: 1].*

1. **IA Consultada:** [Indicar qué IA se utilizó][cite: 1].
2. **Registro de Prompts:** [Compartir el enlace de conversión con el asistente de IA o transcribir las preguntas o instrucciones exactas enviadas para obtener asistencia técnica/teórica o redactar esta Wiki][cite: 1].
3. **Validación:** [Explicar brevemente cómo el equipo validó la veracidad de la respuesta proporcionada por la IA y cómo se aplicó específicamente a la solución][cite: 1].

## 8. Conclusiones y Trabajo Futuro
* **Conclusiones:** [Redactar las conclusiones principales sobre el desempeño del prototipo in situ][cite: 1].
* **Retos Presentados:** [Describir los desafíos técnicos o lógicos durante el desarrollo del proyecto][cite: 1].
* **Trabajo Futuro:** [Describir las posibles expansiones del proyecto][cite: 1].
* **Referencias:** [Incluir aquí la bibliografía utilizada][cite: 1].

## 9. Anexos y Enlaces
* **Código Fuente:** Carpeta ["CODIGO Y SIMULACIONES"](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/https://github.com/G-Corzo/DetectorNivelAgua/tree/main/CODIGO%20Y%20SIMULACIONES), ver guia de descarga para ejecutar el dispositivo
* **Esquemáticos y Material Extra:** Carpeta ["DOCUMENTACION"](https://github.com/G-Corzo/DetectorNivelAgua/tree/main/DOCUMENTACION), todos los componentes tienen sus esquematicos presentes, y se tiene una guia de asambleaje para el dispositivo
* **Video Demostrativo:** [Enlace al video explicativo (máximo 5 minutos) de la validación del prototipo funcional. Todos los miembros aportaron y aparecen con cámara encendida][cite: 1].
* **Acceso a la Wiki:** Esta Wiki está alojada en GitHub y se encuentra en estado de acceso publico.
