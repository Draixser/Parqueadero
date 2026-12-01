# Sistema de detección de espacios libres en parqueaderos mediante visión computacional

Proyecto final de Visión Computacional con Deep Learning (Universidad Autónoma de Occidente).

## Descripción

En centros comerciales, universidades, edificios y parqueaderos públicos o privados, los conductores pierden tiempo buscando un espacio disponible, lo que genera congestión y gasto innecesario de combustible.

Este proyecto usa una cámara y un modelo de detección de objetos para identificar automáticamente qué espacios del parqueadero están **ocupados** y cuáles están **libres**, de modo que los conductores y los administradores puedan conocer la disponibilidad en tiempo real.

## Integrantes

- David Roa
- Jimmy Lopez
- Maira Balanta

Profesor: Nicolás Llanos Neuta

## Arquitectura

```
Imagen o video del parqueadero
        |
        v
Preprocesamiento (redimensionado, normalización)
        |
        v
Modelo de detección (Faster R-CNN)
        |
        v
Cajas, clases y puntajes de confianza
        |
        v
Asignación a espacios (libre / ocupado)
        |
        v
Video o imagen anotada + conteo de espacios libres
```

## Estructura del repositorio

| Carpeta o archivo | Contenido |
|---|---|
| `Proyecto_Final_Parqueaderos.ipynb` | Notebook principal: preparación de datos, entrenamiento, evaluación y resultados |
| `dataset/` | Imágenes y anotaciones usadas para entrenar el modelo |
| `modelos/` | Pesos del modelo entrenado (`faster.pth`) |
| `escena/` | Videos de la escena: `video_procesado.mp4`, `video_final.mp4`, `video_movil.mp4` |
| `validacion/` | Material y resultados de validación |
| `.gitattributes` | Configuración de Git LFS para los archivos pesados |

## Requisitos

- Python 3.10 o superior
- PyTorch y torchvision
- OpenCV
- NumPy, Matplotlib
- Jupyter Notebook o Google Colab
- **Git LFS** (necesario para descargar el modelo y los videos)

Instalación de dependencias:

```bash
pip install torch torchvision opencv-python numpy matplotlib jupyter
```

## Cómo clonar el repositorio

Los archivos pesados (`.pth` y `.mp4`) están almacenados con Git LFS. Instala Git LFS antes de clonar:

```bash
git lfs install
git clone https://github.com/Draixser/Parqueadero.git
cd Parqueadero
```

Si ya clonaste sin tener LFS, descarga los archivos reales con:

```bash
git lfs pull
```

## Cómo ejecutar

1. Abre `Proyecto_Final_Parqueaderos.ipynb` en Jupyter o Google Colab.
2. Si usas Colab, sube la carpeta `dataset/` y `modelos/` o monta tu Google Drive.
3. Ejecuta las celdas en orden.
4. Para probar el modelo ya entrenado, carga los pesos desde `modelos/faster.pth` y ejecútalo sobre los videos de `escena/`.

Ejemplo de carga del modelo:

```python
import torch
import torchvision

model = torchvision.models.detection.fasterrcnn_resnet50_fpn(weights=None, num_classes=[NUMERO_DE_CLASES])
model.load_state_dict(torch.load("modelos/faster.pth", map_location="cpu"))
model.eval()
```

## Dataset

- Fuente: [describir de dónde salieron las imágenes]
- Cantidad de imágenes: [número]
- Clases: [por ejemplo: espacio libre, espacio ocupado]
- Formato de anotaciones: [por ejemplo: COCO JSON]
- División: [por ejemplo: entrenamiento / validación / prueba]

## Resultados

| Métrica | Valor |
|---|---|
| mAP@0.5 | [valor] |
| Precisión | [valor] |
| Recall | [valor] |

Los videos con las detecciones se encuentran en la carpeta `escena/`.

## Limitaciones

- [Por ejemplo: sensibilidad a cambios de iluminación]
- [Por ejemplo: oclusiones entre vehículos]
- [Por ejemplo: depende del ángulo de la cámara]

## Trabajo futuro

- Detección en tiempo real sobre transmisión de cámara en vivo.
- Interfaz o aplicación móvil para mostrar los espacios libres a los conductores.
- Ampliar el dataset con más parqueaderos y condiciones de luz.

## Nota sobre Git LFS

El repositorio usa Git LFS para el modelo y los videos. El plan gratuito de GitHub ofrece 1 GB de almacenamiento y 1 GB de ancho de banda LFS al mes, por lo que se recomienda no clonar el repositorio repetidamente.
