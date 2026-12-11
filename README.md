# ThePower - Vision QLoRA

## S13 - Fine-Tuning multimodal con LoRA y QLoRA

Proyecto del Máster AI Engineer de thePower.

**Estado: entrenamiento, evaluación y publicación del adaptador completados.**

## 1. Objetivo

Especializar un modelo pequeño de visión y lenguaje para generar
descripciones comerciales de productos de una tienda online
a partir de fotografías, nombres y categorías.

El proyecto aplica QLoRA para reducir los recursos necesarios
para el entrenamiento, utilizando una GPU de Google Colab gratuito.

## 2. Entregables

- [Notebook ejecutado](notebooks/javiz12188_QLoRA_FineTuning.ipynb).
- [Comparación antes y después](evidencias/s13/comparacion.csv).
- [Métricas de entrenamiento](evidencias/s13/metricas_entrenamiento.json).
- [Métricas comparativas](evidencias/s13/metricas_comparacion.json).
- [Evaluación cualitativa](evidencias/s13/evaluacion_cualitativa.json).
- [Model Card](evidencias/s13/model_card.md).
- [Adaptador publicado en Hugging Face](https://huggingface.co/javiz12188/lfm25-vl-descripciones-tienda).
- [Dependencias del experimento](requirements-colab.txt).

El notebook público conserva las 39 celdas, las 18 celdas de
código ejecutadas, las métricas, las descripciones y las gráficas.

Por precaución respecto a los derechos de redistribución, se han
retirado las fotografías originales incrustadas en las salidas.
La versión académica íntegra se conserva por separado.

## 3. Tecnologías

| Componente | Tecnología |
|---|---|
| Entorno | Google Colab gratuito |
| GPU | NVIDIA Tesla T4 |
| Modelo base | LiquidAI/LFM2.5-VL-450M |
| Dataset | philschmid/amazon-product-descriptions-vlm |
| Framework | PyTorch |
| Entrenamiento | Transformers, TRL y Accelerate |
| Adaptadores | PEFT / LoRA |
| Cuantización | BitsAndBytes, NF4 de 4 bits |
| Precisión de cálculo | FP16 |
| Publicación | Hugging Face Hub |

## 4. Metodología experimental

1. Validación del entorno GPU y las dependencias.
2. Reserva de cinco fotografías de prueba antes del entrenamiento.
3. Generación de descripciones con el modelo base.
4. Preparación de los conjuntos de entrenamiento y validación.
5. Cuantización del modelo base a 4 bits.
6. Entrenamiento de los adaptadores mediante QLoRA.
7. Evaluación de las mismas cinco fotografías.
8. Comparación cuantitativa y cualitativa.
9. Publicación y verificación del adaptador en Hugging Face.

### Distribución del dataset

| Conjunto | Productos |
|---|---:|
| Entrenamiento | 400 |
| Validación | 50 |
| Prueba reservada | 5 |
| No utilizados | 890 |
| Total | 1345 |

Índices reservados para prueba: 5, 36, 38, 100 y 200.

Se verificó la ausencia de solapamientos por índice, nombre
normalizado y hash exacto de imagen entre los conjuntos utilizados.
No se realizó una detección exhaustiva de duplicados aproximados.

### Configuración QLoRA

| Parámetro | Valor |
|---|---:|
| Bits de cuantización | 4 |
| Tipo de cuantización | NF4 |
| Doble cuantización | Sí |
| Rango LoRA | 16 |
| Alpha LoRA | 32 |
| Dropout LoRA | 0.05 |
| Learning rate | 0.0002 |
| Batch size | 1 |
| Gradient accumulation | 4 |
| Épocas | 1 |
| Pasos de optimización | 100 |
| Parámetros entrenables | 5 996 544 |
| Parámetros totales | 454 715 392 |
| Porcentaje entrenable | 1.3187 % |

El modelo base permanece congelado. Los adaptadores se aplican
a módulos del componente de lenguaje.

## 5. Resultados del entrenamiento

| Métrica | Resultado |
|---|---:|
| Duración | 141.23 segundos |
| Duración en minutos | 2.35 |
| Train loss global | 1.6272 |
| Validation loss final | 1.5264 |
| Accuracy de tokens en validación | 65.08 % |
| Pico de VRAM asignada | 1435.50 MiB |
| Pico de VRAM reservada | 1538.00 MiB |
| Tamaño de los pesos del adaptador | 22.90 MiB |

![Curva de entrenamiento](evidencias/s13/curva_loss.png)

La pérdida de validación disminuyó durante el entrenamiento.
No se observaron señales claras de sobreajuste en la única
época realizada, aunque esto no demuestra generalización.

La accuracy de tokens no equivale a una medida de fidelidad
visual ni de calidad comercial de las descripciones.

## 6. Comparación antes y después

| Métrica | Modelo base | Modelo ajustado |
|---|---:|---:|
| Palabras medias | 145.2 | 37.2 |
| Error medio de longitud | 111.2 | 10.4 |
| Tokens generados medios | 186.2 | 54.4 |
| Latencia media observada (s) | 21.6643 | 3.3041 |
| Productos con CTA | 0/5 | 4/5 |
| Productos con titular aproximado | 0/5 | 1/5 |
| Productos que alcanzan el límite de tokens | 2/5 | 0/5 |

La longitud media de las descripciones de referencia es de
34 palabras.

El ajuste consigue:

- Reducción del 74.38 % en la longitud media generada.
- Reducción del 90.65 % en el error medio de longitud.
- Reducción del 70.78 % en los tokens generados.
- Descripciones más próximas a la longitud de referencia en 5/5 casos.

La latencia observada disminuye aproximadamente un 84.75 %.
Este resultado está condicionado por la menor longitud de salida
y el posible calentamiento del entorno; no constituye un benchmark
controlado de velocidad de inferencia.

![Comparación de longitud](evidencias/s13/comparacion_longitud.png)

## 7. Evaluación cualitativa

Evaluación manual asistida por IA, con cuatro criterios
puntuados de 0 a 2 por producto.

| Criterio | Antes | Después |
|---|---:|---:|
| Fidelidad visual | 7/10 | 9/10 |
| Identificación del producto | 7/10 | 8/10 |
| Estilo comercial | 4/10 | 9/10 |
| Ausencia de invenciones | 2/10 | 4/10 |
| Total | 20/40 | 30/40 |

| Producto | Antes | Después |
|---|---:|---:|
| Taburete cilíndrico azul | 6/8 | 7/8 |
| Jabber Ball Cat Junior | 5/8 | 7/8 |
| Cometa Prism Neutrino | 3/8 | 7/8 |
| Hot Wheels Twin Mill | 2/8 | 5/8 |
| Adorno de tarta Mr & Mrs | 4/8 | 4/8 |

Resultados:

- Mejora relativa de la puntuación: 50 %.
- Puntuación normalizada: del 50 % al 75 %.
- Productos mejorados: 4/5.
- Productos sin cambios: 1/5.
- Productos empeorados: 0/5.

Persisten errores semánticos y afirmaciones no verificadas.
Por ejemplo, referencias incorrectas a bricolaje, edades
recomendadas, características de uso y celebraciones de cumpleaños.

La evaluación es subjetiva, asistida por IA y limitada a cinco
productos. No constituye una evaluación humana independiente
ni permite extrapolar los resultados a todo el catálogo.

## 8. Publicación en Hugging Face

Adaptador público:

https://huggingface.co/javiz12188/lfm25-vl-descripciones-tienda

Se publican los pesos del adaptador, su configuración, el
procesador, el tokenizador, la Model Card y la licencia original.

No se publican los pesos completos del modelo base, los
checkpoints de entrenamiento ni las fotografías del dataset.

| Verificación | Resultado |
|---|---|
| Repositorio público | Correcto |
| Descarga anónima | Correcta |
| Integridad SHA256 del adaptador | Correcta |
| Recarga cuantizada | Correcta |
| Coincidencias exactas de inferencia | 5/5 |
| Model Card publicada | Sí |
| Licencia original publicada | Sí |

Revisión final publicada:

    f62b8ff5db5577f7ef1f46b2098c7cacdcb2cfc0

Revisión utilizada para verificar la inferencia:

    bd50b7e4b22c1ce5e31daa9ffe1fb2b16a9a53e5

SHA256 de los pesos del adaptador:

    74a88a5039b054764b4338535c10e8ce870b648de8602fd279f7d1a15609e7f7

Evidencias:

- [Publicación](evidencias/s13/publicacion_hub.json).
- [Recarga desde Hugging Face](evidencias/s13/recarga_hub.json).
- [Verificación final](evidencias/s13/verificacion_hub.json).

## 9. Recuperación y reproducibilidad

Identificador de ejecución:

    20261211-114312

Revisión del modelo base:

    fc6221ca597f3315e4f82fc2df606783267b34ba

Revisión del dataset:

    f08a021c69c51d6894cfe39206448e7785d6156b

Durante el experimento se produjo un reinicio del entorno de Colab.
Los resultados y el adaptador se recuperaron desde Google Drive.

Se reinstalaron las versiones utilizadas y se recargó el adaptador
sin repetir el entrenamiento. Las cinco descripciones generadas
coincidieron exactamente con las obtenidas antes del reinicio.

Posteriormente se verificó también la recarga desde Hugging Face,
obteniendo nuevamente cinco coincidencias exactas.

[Verificación de recuperación](evidencias/s13/verificacion_recuperacion.json).

No se ha realizado una segunda ejecución completa del entrenamiento
desde cero. La reproducibilidad comprobada corresponde a la
recuperación del adaptador y a la inferencia sobre los cinco ejemplos.

## 10. Instrucciones de ejecución

1. Abrir el notebook en Google Colab.
2. Seleccionar un entorno de ejecución con GPU.
3. Configurar HF_TOKEN mediante los secretos de Colab.
4. Utilizar las versiones de dependencias registradas.
5. Ejecutar las etapas de preparación, entrenamiento y evaluación.
6. Utilizar un nuevo repositorio de Hugging Face para repetir
   las etapas de publicación.

El notebook conserva las salidas históricas de la ejecución real.
La celda original de instalación utilizó dependencias sin fijar.
Para futuras ejecuciones se recomienda sustituir esa instalación
por las versiones recogidas en requirements-colab.txt.

Las etapas históricas de publicación privada y verificación no
deben ejecutarse directamente contra el repositorio ya publicado.

## 11. Estructura del repositorio

    .
    |-- README.md
    |-- requirements-colab.txt
    |-- .gitignore
    |-- notebooks/
    |   `-- javiz12188_QLoRA_FineTuning.ipynb
    `-- evidencias/
        `-- s13/
            |-- baseline.json
            |-- comparacion.csv
            |-- comparacion.json
            |-- comparacion_longitud.png
            |-- configuracion.json
            |-- curva_loss.png
            |-- dataset_split.json
            |-- evaluacion_cualitativa.json
            |-- fine_tuned.json
            |-- historial_entrenamiento.csv
            |-- historial_entrenamiento.json
            |-- lora.json
            |-- metricas_comparacion.json
            |-- metricas_entrenamiento.json
            |-- modelo_base.json
            |-- model_card.md
            |-- publicacion_hub.json
            |-- recarga_hub.json
            |-- verificacion_hub.json
            |-- verificacion_recuperacion.json
            `-- licencias/
                `-- LICENSE

## 12. Licencias y referencias

Proyecto académico y no comercial.

- [Modelo base LiquidAI/LFM2.5-VL-450M](https://huggingface.co/LiquidAI/LFM2.5-VL-450M).
- [Dataset original](https://huggingface.co/datasets/philschmid/amazon-product-descriptions-vlm).
- Modelo base: LFM Open License v1.0.
- Dataset: CC BY-NC 4.0.
- [Copia de la licencia original del modelo](evidencias/s13/licencias/LICENSE).

El adaptador constituye una modificación del modelo mediante
fine-tuning QLoRA. Se mantienen las atribuciones correspondientes.

No se garantiza la disponibilidad de derechos independientes sobre
las fotografías originales de los productos.

Referencias docentes:

- Presentación S13 sobre LoRA y fine-tuning.
- Notebook S13_QLoRA.ipynb del profesor.

Los materiales docentes originales se conservan localmente
y no se redistribuyen en este repositorio.

## 13. Conclusiones

QLoRA ha permitido especializar un modelo multimodal de menos
de mil millones de parámetros utilizando una GPU gratuita.

El ajuste mejora la concisión, el estilo comercial y la
identificación de varios productos, con un adaptador de
aproximadamente 23 MiB.

Los resultados muestran una mejora experimental sobre la muestra
reservada, pero todavía existen errores semánticos y afirmaciones
no verificadas que requieren revisión humana.

El proyecto demuestra la viabilidad técnica del enfoque,
sin acreditar que el modelo esté preparado para producción
ni para un uso comercial.
