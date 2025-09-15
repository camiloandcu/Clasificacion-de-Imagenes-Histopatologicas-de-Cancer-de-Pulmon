# Clasificación de Imágenes Histopatológicas de Cáncer de Pulmón

## Descripción del Problema

El cáncer de pulmón continúa siendo **una de las principales causas de mortalidad a nivel mundial** y su diagnóstico histopatológico constituye un paso fundamental para la correcta clasificación del tipo y grado del tumor.

El objetivo de este trabajo es diseñar un pipeline para clasificar imágenes histopatológicas teñidas con H&E en siete categorías:  

- Tejido normal (`nor`)  
- Adenocarcinoma bien diferenciado (`aca_bd`)  
- Adenocarcinoma moderadamente diferenciado (`aca_md`)  
- Adenocarcinoma pobremente diferenciado (`aca_pd`)  
- Carcinoma de células escamosas bien diferenciado (`scc_bd`)  
- Carcinoma de células escamosas moderadamente diferenciado (`scc_md`)  
- Carcinoma de células escamosas pobremente diferenciado (`scc_pd`)  

El conjunto de datos disponible incluye **691 imágenes** con resolución original de 1200×1600 píxeles, correspondientes a 45 pacientes, pero **carece de información explícita de identificación de paciente**.

---

## Revisión Literaria

Para la elaboración del modelo se revisó el artículo **“A review: The detection of cancer cells in histopathology based on machine vision” (https://doi.org/10.1016/j.compbiomed.2022.105636, 2022, Wenbin He et al.)**, que ofrece un panorama actualizado sobre técnicas de preprocesamiento y arquitecturas aplicadas a imágenes histológicas.

El texto destaca la relevancia de distintas técnicas, de las cuales se adoptaron las siguientes en el presente trabajo:

- **Normalización de color:** estrategia clave para reducir la variabilidad de tinciones y mejorar la consistencia en los modelos de aprendizaje automático. 

- **Arquitecturas CNN:** ampliamente empleadas para tareas de clasificación histológica, con adaptaciones según el tamaño del dataset y el nivel de variabilidad en las imágenes.

---

## Decisiones de Diseño

1. **Preprocesamiento:**  
   -  Se aplicó la técnica **Macenko** (implementada con `torchstain`) para reducir la variabilidad de tinciones y homogenizar la apariencia de los tejidos antes del entrenamiento.   
   - Entre los métodos revisados (Reinhard, Macenko, Vahadane/SPCN), se seleccionó Macenko como opción principal por su amplia adopción en la literatura y su capacidad de estandarizar la apariencia del tejido antes del entrenamiento.  

2. **Particionado de datos**  
   - Ya que no hay forma de identificar los pacientes, se utilizó un **split estratificado**: 20% para prueba y, dentro del 80% restante, un 12.5% para validación (aunque lo optimo sería usar un split a nivel de paciente).
   - El balance por clase se mantiene en cada división.

3. **Modelo**  
   - Se adoptó **ResNet18 preentrenado en ImageNet** y se reemplazó la capa final para ajustarla a las siete clases.  
   - La elección busca un equilibrio entre capacidad de representación y eficiencia computacional.

4. **Augmentations y preprocesamiento**  
   - Entrenamiento: recortes aleatorios, flips horizontales, rotaciones pequeñas y ColorJitter.  
   - Validación y prueba: resize + center crop.  
   - Normalización con medias y desviaciones estándar de ImageNet.  

5. **Balance de clases**  
   - Se realizó un análisis de distribución que confirmó **desbalance entre categorías**.  
   - Por ello, se utilizó **entropía cruzada con pesos de clase**, calculados según la frecuencia relativa de cada categoría en el entrenamiento.

6. **Optimización y entrenamiento**  
   - Optimizador: **AdamW** con weight decay.  
   - Scheduler: **ReduceLROnPlateau** con factor 0.5.  
   - **Early stopping** con paciencia de 5 épocas.  
   - Entrenamiento por un máximo de 10 épocas, calibrado para completarse en un tiempo razonable en la CPU.   

---

## Requisitos y Ejecución

El entorno está definido en el notebook y se instala automáticamente con la celda:

```bash
pip install torch torchvision torchaudio
pip install scikit-learn seaborn matplotlib tqdm
pip install torchstain scikit-image
```
### Uso

Extraer el dataset en ./data/.

Ejecutar el jupyter notebook model.ipynb paso a paso.
