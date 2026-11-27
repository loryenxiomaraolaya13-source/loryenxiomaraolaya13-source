# 🏗️ Sistema Inteligente de Inventario de Oficina Técnica mediante YOLO11 e IA Generativa

Prototipo funcional desarrollado para el curso **Herramientas de Desarrollo Profesional Civil** (Universidad Tecnológica del Perú - UTP), que integra Visión Computacional e Inteligencia Artificial Generativa para automatizar el control de activos y útiles de trabajo en oficinas técnicas de Ingeniería Civil.

---

## 📋 Problemática Abordada
En las oficinas técnicas de proyectos de construcción, el control de equipamiento básico de gabinete y campo (laptops, calculadoras científicas, cuadernos de apuntes y lapiceros) suele realizarse de forma manual. Esto ocasiona demoras en el inicio de jornadas, extravíos no trazables y salidas de supervisión con kits de trabajo incompletos. El sistema automatiza la detección visual en tiempo real y genera alertas e informes ejecutivos para apoyar la toma de decisiones del ingeniero residente o jefe de oficina técnica.

## 🎯 Objetivo del Proyecto
Desarrollar una solución inteligente capaz de detectar y contabilizar en tiempo real cuatro elementos esenciales del puesto de oficina técnica mediante **YOLO11**, evaluar la disponibilidad del kit mediante reglas de negocio en **Python** e interpretar los resultados con **Google Gemini** para emitir alertas y recomendaciones técnicas.

## 👥 Integrantes del Equipo
* **Lachira Zapata, Cristofer** – Construcción de dataset propio, etiquetado en Roboflow y entrenamiento del modelo YOLO11.
* **Olaya Risco, Loryen Xiomara** – Implementación de detección en tiempo real (DroidCam + OpenCV), integración con Google Gemini y redacción del informe técnico.
* **Sánchez Estrada, Grecia** – Diseño de interfaz web (`index.html`), validación experimental y análisis de falsos positivos/negativos.
* **Zapata Quezada, Jefferson Stiwar** – Gestión del repositorio GitHub, documentación técnica (`README.md`) y validación de reglas de inventario.

## 🛠️ Tecnologías Utilizadas
* **Lenguaje y Entorno:** Python 3.10+, Visual Studio Code, Google Colab
* **Visión Computacional:** YOLO11 (`ultralytics`), OpenCV
* **Gestión de Dataset:** Roboflow (260 imágenes propias anotadas en 4 clases)
* **Captura de Video:** DroidCam (transmisión en tiempo real)
* **IA Generativa:** Google Gemini (generación de reportes, alertas y recomendaciones)
* **Frontend y Control de Versiones:** HTML5 / CSS3 (`index.html`), GitHub y GitHub Pages

## 🏷️ Clases Detectadas
| ID | Clase | Función en Oficina Técnica |
| :---: | :--- | :--- |
| `0` | `cuaderno` | Bitácora de campo, apuntes técnicos y registro de metrados. |
| `1` | `lapicero` | Anotaciones manuales, firma de protocolos y revisión de planos. |
| `2` | `calculadora_cientifica` | Verificaciones rápidas de cálculo en gabinete y supervisión. |
| `3` | `laptop` | Estación portátil para planos CAD, metrados y gestión documental. |

## 📊 Resultados Principales
* **Dataset:** 260 imágenes propias capturadas bajo distintas condiciones de iluminación, ángulos y fondos.
* **Métricas de Validación:** `[Completar: ej. mAP@50: 93.2% | Precisión: 91.4% | Recall: 88.7%]`
* **Interpretación Automatizada:** Identificación inmediata de kits completos o faltantes con emisión de recomendaciones operativas vía Gemini.

## 📸 Capturas del Sistema
> *Nota: Subir las imágenes a una carpeta `assets/` o `evidencias/` dentro del repositorio y verificar los nombres de archivo.*

* **Entrenamiento y Matriz de Confusión:** `![Matriz de Confusión](evidencias/confusion_matrix.png)`
* **Detección en Tiempo Real (DroidCam):** `![Detección en Tiempo Real](evidencias/deteccion_tiempo_real.png)`
* **Reporte Generado por Gemini:** `![Reporte IA](evidencias/reporte_gemini.png)`
