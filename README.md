# Predicción de Calidad de Vinos con k-Nearest Neighbors (k-NN)

---

## Introducción
Este proyecto utiliza un **modelo de clasificación k-Nearest Neighbors (k-NN)** para estimar la **calidad de un vino** a partir de sus características químicas.  
El modelo se entrena con variables seleccionadas del dataset *Wine Quality*: **Alcohol, Sulfatos y Ácido Cítrico**.  
El objetivo es predecir la calidad del vino ingresando manualmente valores de estas características y analizar cómo influyen en la estimación de calidad.

---

## Justificación de la elección de variables
- **Alcohol:** Es un factor clave en la percepción de calidad; vinos con mayor contenido de alcohol suelen recibir mejores calificaciones.  
- **Sulfatos:** Contribuyen a la estabilidad y sabor del vino; niveles equilibrados mejoran la calidad percibida.  
- **Ácido Cítrico:** Aporta frescura y balance; ayuda a diferenciar vinos de calidad media y alta.  

Estas variables permiten construir un modelo sencillo e interpretable, capaz de clasificar vinos de manera efectiva según sus propiedades químicas principales.

---

## Casos de prueba

### 1️⃣ Vino Malo
- **Alcohol:** 3 %  
- **Sulfatos:** 0.20  
- **Ácido Cítrico:** 0.40  
- **Calidad estimada:** 3  

> Valores bajos de alcohol y sulfatos resultan en una clasificación baja, indicando que el vino es percibido como de menor calidad.

<img width="371" height="65" alt="image" src="https://github.com/user-attachments/assets/f51ac9da-7e44-41f5-ae45-e318c20b182e" />

---

### 2️⃣ Vino Moderado
- **Alcohol:** 8 %  
- **Sulfatos:** 0.50  
- **Ácido Cítrico:** 0.30  
- **Calidad estimada:** 5  

> Un aumento moderado en alcohol y sulfatos mejora la calidad estimada, mostrando que estos factores influyen positivamente.

<img width="347" height="61" alt="image" src="https://github.com/user-attachments/assets/6ce6ecc6-49de-43f5-b232-4db610a7e656" />

---

### 3️⃣ Vino Bueno
- **Alcohol:** 10 %  
- **Sulfatos:** 0.50  
- **Ácido Cítrico:** 0.20  
- **Calidad estimada:** 6  

> Con alcohol más alto y niveles equilibrados de sulfatos y ácido cítrico, el vino recibe una clasificación favorable.

<img width="341" height="57" alt="image" src="https://github.com/user-attachments/assets/4425c6db-09c6-4658-8c30-0451dd9bbb7e" />

---

### 4️⃣ Vino Excelente
- **Alcohol:** 13 %  
- **Sulfatos:** 0.60  
- **Ácido Cítrico:** 0.40  
- **Calidad estimada:** 7  

> Valores altos de alcohol y sulfatos, junto con ácido cítrico equilibrado, llevan a la estimación más alta de calidad, indicando un vino de alta categoría.

<img width="351" height="61" alt="image" src="https://github.com/user-attachments/assets/7a2d422a-f7e5-41a9-a4b6-558866fafb7c" />

---

## Conclusión
El modelo k-NN evidencia que **el alcohol y los sulfatos son los factores más determinantes** para la calidad del vino, mientras que el ácido cítrico aporta un ajuste fino a la clasificación.  

- Vinos con alcohol y sulfatos bajos se clasifican como malos.  
- Valores moderados generan vinos de calidad media.  
- Vinos con alcohol y sulfatos altos, junto con ácido cítrico equilibrado, reciben las mejores calificaciones.  
- Este enfoque permite predecir rápidamente la calidad de un vino a partir de sus propiedades químicas principales, facilitando análisis preliminares o comparaciones entre distintas muestras.

---
