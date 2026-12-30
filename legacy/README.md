# Código original de la memoria

Scripts de MATLAB y notebooks de Google Colab usados en la primera versión de la memoria (2023). Se conservan como referencia, sin cambios en el código. La versión actual se desarrolla en Python, fuera de esta carpeta.

## Estructura

```
matlab/
  GenTrainingData_GlottalSynth.m    genera la base de datos: 400 señales por vocal, clases de f1 y f2, y coeficientes LPC
  GlottalPulse.m                    crea un pulso glotal con una de las 6 formas de Rosenberg (V. Espinoza y A. Morales)
  PulseTrain.m                      crea el tren de pulsos con jitter y shimmer (V. Espinoza)
  SNF_Inv.m                         aplica una resonancia del tracto vocal a la señal; usa vtractz.m
  vtractz.m                         convierte frecuencias y anchos de banda en polos del filtro (H. Cheyne)
  Generator_VoiceSynth.m            sintetiza un ejemplo con una resonancia y grafica su espectro
  GlottalPulseShape_Rosenberg.m     grafica las 6 formas de pulso de Rosenberg y la derivada del pulso D
  PulseTrain_Graphic.m              grafica un tren de pulsos de ejemplo
notebooks/
  Conv1D_ReLU_f1_v1.ipynb           clasifica f1 con la red sin dropout, 200 épocas
  Conv1D_ReLU_f1_v1_500.ipynb       clasifica f1 con la red sin dropout, 500 épocas
  Conv1D_ReLU_f1_v2.ipynb           clasifica f1 con la red con dropout, 200 épocas
  Conv1D_ReLU_f1_v2_500.ipynb       clasifica f1 con la red con dropout, 500 épocas
  Conv1D_ReLU_f2_v1.ipynb           clasifica f2 con la red sin dropout, 200 épocas
  Conv1D_ReLU_f2_v1_500.ipynb       clasifica f2 con la red sin dropout, 500 épocas
  Conv1D_ReLU_f2_v2.ipynb           clasifica f2 con la red con dropout, 200 épocas
  Conv1D_ReLU_f2_v2_500.ipynb       clasifica f2 con la red con dropout, 500 épocas
```