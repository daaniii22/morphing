# Morphing facial con modelos generativos

Proyecto de estudio y comparación de distintos modelos generativos para hacer **morphing facial** (transiciones progresivas entre dos rostros) sobre el dataset **CelebA** en resolución `64×64`.

En lugar de probar un único modelo, el proyecto recorre de forma incremental cómo afectan las decisiones de arquitectura y función de pérdida a la calidad de las transiciones: desde autoencoders convolucionales básicos hasta VAEs, mecanismos de atención, VAE-GAN y difusión, comparándolos al final frente a métodos clásicos sin entrenamiento.

---

## Cómo se ha trabajado

### 1. Datos y preprocesamiento (`preprocessing.ipynb`)
- Se parte de **CelebA alineada** (`img_align_celeba`, 178×218 px) junto con sus CSV oficiales de particiones y atributos.
- Se aplica un recorte cuadrado fijo y se redimensiona a **`64×64` RGB**.
- Para que todos los modelos se entrenen y comparen exactamente sobre las mismas imágenes en tiempos razonables, se toma una submuestra reproducible.
- Cada modelo normaliza al cargar según su arquitectura (`[0, 1]` en autoencoders/VAE/VAE-GAN y `[-1, 1]` en difusión).

### 2. Autoencoders y VAEs (`autoencoders/`)
Evolución controlada paso a paso para aislar qué aporta cada cambio:
- **`AE_complex1.ipynb`**: baseline convolucional con espacio latente de 128 dimensiones.
- **`AE_complex1_latent.ipynb`**: ampliación del cuello de botella a 256 dimensiones.
- **`AE_complex2.ipynb`**: incorporación de bloques residuales sobre el latente de 256.
- **`AE_complex2_VGG.ipynb`**: mejora de la pérdida combinando `L1 + (1 - SSIM)` con **pérdida perceptual VGG** para ganar definición en rasgos faciales.
- **`AE_complex3.ipynb`**: experimento de mayor capacidad en escala de grises (latente de 512) para comprobar si el problema de borrosidad se resolvía escalando el modelo.
- **`VAE_complex1.ipynb`**: paso a **Autoencoder Variacional (VAE)** a partir de `AE_complex2_VGG` (latente 256), comparando interpolación lineal y esférica (SLERP).
- **`VAE_complex2.ipynb`**: barrido de $\beta$ y de la dimensión latente (`z = 16, 32, 64`), además de la selección del conjunto fijo de **24 pares de evaluación** (12 fáciles y 12 difíciles).

### 3. Mejoras arquitectónicas y otros enfoques (`mejoras_autoencoders/`)
A partir de las conclusiones de la serie anterior (resumidas en `explicacion_mejoras.ipynb`), se prueban mejoras enfocadas en estructura espacial y nitidez:
- **`mejora1.ipynb` (*Spatial Bottleneck*)**: sustituye el vector latente plano por un mapa espacial `4×4×16` mediante convolución `1×1`.
- **`mejora2.ipynb` (CBAM)**: añade atención espacial y de canales (CBAM) sobre el *Spatial Bottleneck*.
- **`mejora3.ipynb` (*Self-Attention*)**: añade atención global para capturar dependencias entre zonas alejadas del rostro.
- **`mejora4.ipynb` (VAE-GAN)**: incorpora un discriminador adversarial al VAE para atacar directamente la borrosidad típica de la reconstrucción.
- **`diffusion_generator.ipynb` (Difusión)**: entrena un modelo de difusión **DDPM / DDIM** sobre las mismas imágenes `64×64` adaptado al morphing entre dos caras reales.

### 4. Evaluación y resultados (`evaluacion/` y `gif/`)
- **`evaluacion/comparativa_morphing.ipynb`**: evalúa los modelos entrenados frente a dos referencias sin entrenamiento —**mezcla directa (*cross-dissolve*)** y **transporte óptimo (Sinkhorn OT)**— sobre los 24 pares fijos de `test` (41 pasos por transición). Se comparan métricas cuantitativas (FID de fotogramas, nitidez, preservación de identidad y monotonía) junto a secuencias visuales. El modelo de difusión **no** está incluido: no evalúa los 24 pares fijos ni guarda sus fotogramas.
- **`evaluacion/direcciones_semanticas.ipynb`** (extensión **opcional**, fuera de la comparativa): explora la interpretabilidad del espacio latente del VAE buscando direcciones asociadas a los atributos de CelebA (sonrisa, gafas, etc.). Es supervisado (usa las etiquetas de CelebA) y mide la capacidad de edición, no la calidad del morphing.
- **`gif/`**: recopila animaciones de ejemplo generadas con los distintos modelos.

En conjunto, los modelos generativos evitan la doble exposición (*ghosting*) de la mezcla directa y producen caras intermedias coherentes, a cambio de algo más de suavizado en los detalles finos respecto a las imágenes originales.

---

## Estructura del repositorio

```text
morphing/
├── preprocessing.ipynb          # Generación de train/val/test en data/processed/
├── autoencoders/                # Serie principal de AEs y VAEs (+ checkpoints/)
├── mejoras_autoencoders/        # Hoja de ruta, mejoras 1–4 y difusión (+ checkpoints/)
├── evaluacion/                  # Comparativa cuantitativa/visual y direcciones semánticas
├── gif/                         # Ejemplos animados de morphing
├── paper/                       # Paper (PDF y fuente LaTeX)
├── presentacion/                # Presentación (PPTX y PDF)
├── data/                        # Dataset CelebA y procesados (no versionado)
├── outputs/                     # Salidas auxiliares
├── requirements.txt             # Dependencias de Python
└── LICENSE                      # Licencia MIT
```

**Checkpoints:** los pesos entrenados (`checkpoints*/`) no están en el repositorio. Se pueden descargar desde [esta carpeta de Drive](https://drive.google.com/drive/folders/1l_jaumVsY4rj_hjNR33sN8rfZQ57O7JH?usp=sharing).

---

## Instalación y uso

1. **Clonar el repositorio e instalar dependencias** (recomendado en un entorno virtual):
   ```bash
   pip install -r requirements.txt
   ```
   > Los modelos de `autoencoders/`, `mejoras_autoencoders/` y `evaluacion/` están escritos con **Keras sobre TensorFlow** (con GPU NVIDIA o Colab); `torch` se usa para el FID (`torchmetrics`) y para FaceNet (`facenet-pytorch`), y `preprocessing.ipynb` fija el backend de Keras a PyTorch solo para el preprocesado. Además de `requirements.txt`, hacen falta `tensorflow`, `torchmetrics`, `torch-fidelity`, `scikit-learn` y `facenet-pytorch` (instálalos en local con `pip`; en Colab, algunos notebooks los instalan por su cuenta).

2. **Descargar CelebA:**
   Descarga el dataset desde [Kaggle (CelebA)](https://www.kaggle.com/datasets/jessicali9530/celeba-dataset) y colócalo en `data/` con esta estructura:
   ```text
   data/
   ├── img_align_celeba/img_align_celeba/*.jpg
   ├── list_attr_celeba.csv
   ├── list_eval_partition.csv
   └── list_landmarks_align_celeba.csv
   ```

3. **Ejecutar el preprocesamiento:**
   Abre y ejecuta `preprocessing.ipynb`. Esto generará `data/processed/{train,val,test}/`.

4. **Entrenar o evaluar:**
   - Los notebooks de `autoencoders/` y `mejoras_autoencoders/` se pueden ejecutar de forma independiente una vez generado `data/processed/`.
   - Para ver la comparativa completa y el análisis de atributos, abre los notebooks en `evaluacion/`.

---

## Licencia

Distribuido bajo licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
