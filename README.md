# Guía de Práctica – Módulo 2: Redes Neuronales Convolucionales (CNN)
**Curso:** Aprendizaje Profundo  
**Programa:** Ingeniería en Inteligencia Artificial y Ciencia de Datos  
**Lenguaje:** Python (TensorFlow / Keras)

Este repositorio acompaña la **Guía de Práctica del Módulo 2 – CNN** y explica los conceptos fundamentales de las **Redes Neuronales Convolucionales**, su implementación en Python y su aplicación a problemas reales de clasificación de imágenes.

---

## 1. Objetivo de la guía

El objetivo de esta guía es que el estudiante:
- Comprenda el funcionamiento interno de una CNN.
- Implemente una red convolucional desde cero.
- Aplique **Transfer Learning** y **Fine-Tuning** con modelos preentrenados.
- Analice resultados y reflexione sobre implicaciones técnicas y éticas.

---

## 2. Requisitos del sistema

- Python 3.9 o superior
- Sistema operativo Windows, Linux o macOS

### Instalación de dependencias

```bash
pip install tensorflow matplotlib numpy
```

> Se recomienda el uso de un entorno virtual para evitar conflictos de dependencias.

---

## 3. Estructura conceptual del código

El código de la guía está organizado de forma secuencial para ilustrar claramente cada concepto del módulo:

1. **Carga y preprocesamiento de imágenes**
2. **Definición de la arquitectura CNN**
3. **Entrenamiento y evaluación del modelo**
4. **Visualización del desempeño**
5. **Transfer Learning**
6. **Fine-Tuning**
7. **Análisis crítico y reflexión ética**

---

## 4. Redes Neuronales Convolucionales (CNN)

Las CNN están diseñadas para procesar datos con estructura espacial, como imágenes. El modelo aprende automáticamente características jerárquicas:

- Capas iniciales: bordes y contornos
- Capas intermedias: texturas y patrones
- Capas profundas: objetos o regiones completas

En Python, esto se implementa con capas como:

- `Conv2D`
- `MaxPooling2D`
- `Flatten`
- `Dense`
- `Dropout`

---

## 5. Flujo de datos

El flujo típico del modelo es:

1. Imagen de entrada (RGB)
2. Capas convolucionales + activación ReLU
3. Capas de pooling
4. Aplanamiento (`Flatten`)
5. Capas densas para clasificación
6. Función Softmax para probabilidades por clase

---

## 6. Transfer Learning

El Transfer Learning permite reutilizar modelos entrenados con grandes volúmenes de datos (por ejemplo, ImageNet). En esta guía se emplean modelos como:

- MobileNetV2
- VGG16
- ResNet50 (opcional)

Durante esta fase:
- Se congela la red base.
- Se entrena solo la capa clasificadora final.

Ventajas:
- Menor tiempo de entrenamiento.
- Mejor generalización con pocos datos.

---

## 7. Fine-Tuning

El Fine-Tuning consiste en:
- Descongelar algunas capas profundas del modelo preentrenado.
- Entrenar con una tasa de aprendizaje baja.

Esto permite ajustar el modelo a un dominio específico, manteniendo el conocimiento previo.

---

## 8. Entrenamiento y evaluación

El modelo se entrena mediante backpropagation usando optimizadores como `Adam`.

Durante el entrenamiento se analizan:
- Precisión en entrenamiento y validación.
- Curvas de aprendizaje.
- Posible sobreajuste.

Las métricas se visualizan mediante gráficos.

---

## 9. Resultados esperados

Al finalizar la guía, el estudiante podrá:
- Implementar CNN funcionales.
- Comparar modelos desde cero vs. preentrenados.
- Justificar decisiones arquitectónicas.
- Interpretar resultados de clasificación.
- Reconocer limitaciones técnicas y éticas.

---

## 10. Consideraciones éticas

El uso de CNN en aplicaciones reales implica reflexionar sobre:
- Sesgos en los datos de imágenes.
- Interpretabilidad de modelos.
- Impacto de decisiones automatizadas.
- Uso responsable de datos visuales.

---

## 11. Extensiones sugeridas

- Incorporar aumento de datos (Data Augmentation).
- Aplicar Grad-CAM para interpretabilidad.
- Usar datasets reales del dominio local.
- Comparar distintas arquitecturas CNN.

---

**Autor:** Joaquín F. Sánchez  
**Curso:** Aprendizaje Profundo – Módulo 2  
**Institución:** Fundación Universitaria San Mateo  
