# Morphing facial con modelos generativos

Proyecto de la asignatura de Visión por Computador (CDIA, ETSISI-UPM). Transforma progresivamente un rostro en otro (facial morphing) y compara tres enfoques bajo las mismas condiciones: deformación geométrica clásica, un VAE propio y una DCGAN propia.

> Estado: **desarrollo y experimentos completados**; falta la memoria final. Todo el trabajo está en cuadernos de Jupyter (ver «Estructura del repositorio»). Los resultados clave están en la sección «Resultados principales».

## Objetivo

Comparar de forma rigurosa y reproducible qué aporta cada enfoque al problema del morphing facial: calidad visual, conservación de la identidad, continuidad de la transición y coste computacional.

| Enfoque | Descripción |
| --- | --- |
| Morphing clásico | Baseline con landmarks, triangulación de Delaunay y transformaciones afines locales |
| VAE convolucional | Modelo propio entrenado desde cero; interpolación en el espacio latente |
| DCGAN | Modelo propio con los mismos datos y resolución que el VAE; inversión de fotos reales por optimización |
| StyleGAN preentrenada | Extra opcional, tratado aparte (no comparable de forma justa a 64 × 64) |

## Dataset

**CelebA**, con anotaciones de atributos.

- Resolución de trabajo: 64 × 64 RGB para VAE y DCGAN. Las imágenes originales se conservan en alta resolución para el baseline clásico.
- Preprocesamiento común: selección de imágenes válidas, recorte y alineación facial, redimensionado y normalización.
- Particiones de entrenamiento, validación y prueba.
- **Conjunto de evaluación:** 20-30 pares de rostros, iguales para todos los métodos, repartidos entre fáciles (pose y expresión similares) y difíciles (poses muy distintas). Se reporta media y desviación típica.

## Estructura del repositorio

El trabajo está organizado en cuadernos, no en módulos de `src/`:

```
.
├── data/                       # CelebA, particiones en data/processed y los 24 pares de evaluación (eval_pairs.json); no se versiona
├── classic_morphing.ipynb      # morphing clásico (landmarks, Delaunay, transporte óptimo)
├── autoencoders/               # serie de modelos, en orden
│   ├── AE_complex1 / AE_complex1_latent / AE_complex2 / AE_complex2_VGG / AE_complex3
│   ├── VAE_complex1 / VAE_complex2          # VAE; experimentos A, B y C
│   ├── VAE_perceptual_F                     # experimento F (pérdida VGG)
│   └── checkpoints/
├── mejoras_autoencoders/       # mejoras estructurales y generativas
│   ├── mejora1-3               # cuello de botella espacial, CBAM, self-attention
│   ├── mejora4                 # VAE-GAN
│   ├── mejora5                 # DCGAN con inversión
│   └── explicacion_mejoras     # hoja de ruta y resumen de todas las mejoras
├── evaluacion/
│   ├── comparativa_morphing    # experimento D: todos los métodos sobre los mismos pares, con identidad
│   └── direcciones_semanticas  # experimento E
├── outputs/frames/             # fotogramas guardados de los modelos externos para la comparativa
└── gif/                        # secuencias exportadas
```

La memoria final (`report/`) está pendiente.

## Métodos

### 1. Morphing clásico (baseline)

1. Detección de landmarks y correspondencia entre ambos rostros.
2. Triangulación de Delaunay y deformación con transformaciones afines locales.
3. Mezcla de las imágenes deformadas para generar los fotogramas intermedios.
4. Exportación como GIF o vídeo.

Los landmarks se detectan sobre la imagen original, el morphing se hace a mayor resolución y el resultado se reduce a 64 × 64 para compararlo con el resto de métodos.

### 2. VAE convolucional (núcleo del proyecto)

El encoder representa cada imagen como una distribución latente (media y varianza), el decoder la reconstruye y el entrenamiento combina reconstrucción y divergencia KL:

```
L = L_recon + β · D_KL( q_φ(z|x) ‖ p(z) )
```

Para generar el morphing se codifican dos rostros, se interpola entre sus latentes y se decodifican los puntos intermedios.

Configuración base: dimensión latente 32 y β = 1. En cada experimento se varía un solo factor.

### 3. DCGAN

Entrenada desde cero con CelebA a 64 × 64, vigilando la estabilidad (curvas de pérdida, muestras periódicas, mode collapse). Para usar fotos reales se invierte la imagen por optimización: se ajusta z para minimizar la distancia entre G(z) y la foto. Después se interpola entre los latentes (lineal y SLERP).

Si la inversión no reconstruye bien, se interpola entre dos rostros generados por la propia GAN, separando esos resultados de los de fotos reales.

## Experimentos

| ID | Experimento | Prioridad | Estado | Dónde |
| --- | --- | --- | --- | --- |
| A | Interpolación latente: lineal frente a SLERP | Imprescindible | Hecho | `VAE_complex2` y `comparativa_morphing` |
| B | Dimensión latente: 16, 32 y 64 | Si hay tiempo | Hecho | `VAE_complex2` |
| C | Regularización: β = 0,5, 1 y 2 | Imprescindible | Hecho | `VAE_complex2` |
| D | Comparación con el morphing clásico (mismos pares) | Imprescindible | Hecho | `evaluacion/comparativa_morphing` |
| E | Direcciones semánticas con atributos de CelebA (sonrisa, gafas...) | Muy recomendable | Hecho | `evaluacion/direcciones_semanticas` |
| F | Pérdida perceptual (LPIPS o VGG) frente al VAE base | Muy recomendable | Hecho (con VGG, no LPIPS) | `autoencoders/VAE_perceptual_F` |

Experimento E: la dirección latente de un atributo se calcula como la diferencia entre la media de los latentes con y sin ese atributo; se comprueba si moverse en esa dirección cambia solo ese rasgo. Se mide con un evaluador de atributos entrenado en fotos reales (eficacia, fuga a otros atributos e identidad con FaceNet) y se compara con una dirección por regresión logística.

## Resultados principales

Evaluados sobre los 24 pares comunes (12 fáciles y 12 difíciles) y con una sola semilla de entrenamiento por modelo.

- **El morphing clásico es mejor que todos los modelos** en FID de los fotogramas (≈ 71-78 frente a ≈ 99-135) y en identidad (1,00 en los extremos frente a ≈ 0,6 de los modelos; 0,48 en el punto medio frente a ≈ 0,3). Pero solo mezcla las dos fotos: no genera, no muestrea ni permite editar atributos.
- **VAE:** el VAE propio (`VAE_complex1`, z = 256) alcanza FID de reconstrucción 61,57, de generación 87,43 y de fotogramas 99,18. SLERP da puntos medios más nítidos que la interpolación lineal, pero pasos menos regulares y sin mejora del FID de los fotogramas.
- **VAE-GAN (`mejora4`):** el discriminador solo mejora la generación desde el prior (87,43 → 82,02). Empeora la reconstrucción y el morphing, y no mejora la identidad frente al control.
- **DCGAN con inversión (`mejora5`):** peor que los VAE en generación (FID 97,44), en reconstrucción de fotos (MSE 2,6 veces mayor) y en morphing (FID de fotogramas ≈ 133-135); la identidad en los extremos es 0,22.
- **Mejoras de arquitectura (`mejora1` y `mejora3`):** no mejoran el morphing frente al autoencoder base. `mejora2` no es fiable: sus ficheros guardados reconstruyen mucho peor y está pendiente de confirmar.
- **Pérdida VGG en un VAE (F):** con λ = 10⁻⁴ no hay diferencia medible en reconstrucción, generación, morphing ni identidad, y cuesta un 60 % más de entrenamiento.
- **Direcciones semánticas (E):** funcionan bien con la sonrisa, a medias con género y maquillaje (atributos correlacionados) y no funcionan con gafas ni pelo rubio.

El detalle de cada modelo, con sus tablas y limitaciones, está en su cuaderno y en `mejoras_autoencoders/explicacion_mejoras.ipynb`.

## Evaluación

Se evalúan por separado la calidad de los fotogramas, la continuidad de la transición y la conservación de la identidad.

| Métrica | Qué mide | Limitación |
| --- | --- | --- |
| MSE y SSIM | Calidad de reconstrucción | Penalizan reconstrucciones plausibles pero distintas del original |
| FID o KID (una de las dos) | Calidad global de las imágenes generadas | No mide la calidad del morphing |
| Curva de identidad | Similitud de cada fotograma con el rostro de origen y con el de destino (embeddings de un modelo de reconocimiento facial) | Esos modelos usan mayor resolución: se reescala y se declara |
| Suavidad temporal | Cambio entre fotogramas consecutivos y artefactos visuales | La continuidad no garantiza realismo |
| Coste computacional | Tiempos de entrenamiento y generación, hardware | Depende del equipo |

Se mantienen constantes los pares, el número de fotogramas y las condiciones de evaluación. Si no es posible una comparación equivalente, se documenta la limitación.

## Roadmap

- [x] **1. Preparación y baseline:** preprocesar CelebA, fijar los pares de evaluación, implementar el morphing clásico.
- [x] **2. VAE:** implementar el modelo base, entrenarlo, validar reconstrucciones y generación.
- [x] **3. Experimentos con el VAE:** A, B, C, D, E y F, con métricas y casos de fallo.
- [x] **4. DCGAN:** entrenarla, invertir fotos reales, interpolar y comparar con los otros métodos (`mejora5`).
- [ ] **5. Evaluación final y memoria:** la evaluación común está hecha (`comparativa_morphing`); **falta redactar la memoria**. Pendientes menores: confirmar `mejora2`, repetir con otras semillas para conocer la variabilidad entre entrenamientos y medir el *ghosting* de forma explícita.
- [ ] **Extra opcional:** StyleGAN preentrenada (no realizado).

## Prioridades

- **Imprescindible:** morphing clásico, VAE propio, experimentos A, C y D, curva de identidad.
- **Muy recomendable:** direcciones semánticas (E) y pérdida perceptual (F).
- **Si hay tiempo:** DCGAN con inversión por optimización y experimento B.
- **Extra opcional:** StyleGAN preentrenada.

Fuera de alcance: entrenar una GAN de gran escala o un modelo de difusión desde cero.

## Resultado esperado

1. Un sistema de morphing facial clásico.
2. Un VAE convolucional propio con estudio de interpolación latente, hiperparámetros, direcciones semánticas y pérdida perceptual.
3. Una DCGAN propia con morphing por inversión de imágenes reales, si resulta viable.
4. Una evaluación comparativa con métricas y análisis visual.
5. Una memoria con fundamentos matemáticos, arquitectura, entrenamiento, experimentos, resultados y limitaciones.

El criterio de éxito no es la animación más atractiva, sino una comparación rigurosa y reproducible que explique qué aporta cada enfoque y por qué funciona o falla.