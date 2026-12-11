---
base_model: LiquidAI/LFM2.5-VL-450M
library_name: peft
datasets:
- philschmid/amazon-product-descriptions-vlm
language:
- en
pipeline_tag: image-text-to-text
license: other
license_name: lfm1.0
license_link: https://huggingface.co/LiquidAI/LFM2.5-VL-450M/blob/fc6221ca597f3315e4f82fc2df606783267b34ba/LICENSE
tags:
- lora
- qlora
- product-description
- vision-language
---

# lfm25-vl-descripciones-tienda

Adaptador QLoRA para generar descripciones comerciales
a partir de fotografias, nombres y categorias de productos.

Proyecto academico del Master AI Engineer de thePower.

Autor del fine-tuning: javiz12188.

## Modelo base y datos

- Modelo original: LiquidAI/LFM2.5-VL-450M, desarrollado por Liquid AI.
- Revision del modelo: fc6221ca597f3315e4f82fc2df606783267b34ba
- Dataset: philschmid/amazon-product-descriptions-vlm
- Revision del dataset: f08a021c69c51d6894cfe39206448e7785d6156b
- Idioma: ingles.
- Entrenamiento: 400 ejemplos.
- Validacion: 50 ejemplos.
- Prueba final: 5 ejemplos independientes.
- Indices de prueba: [5, 36, 38, 100, 200].
- Semilla: 0.

Los cinco productos de prueba fueron reservados antes
del entrenamiento. Se comprobaron los solapamientos
por indice, nombre normalizado y huella exacta de imagen.

No se comprobaron duplicados visuales aproximados.

## Configuracion del entrenamiento

- Modelo multimodal de aproximadamente 450M parametros.
- Cuantizacion NF4 de cuatro bits.
- Doble cuantizacion.
- Precision de calculo FP16.
- LoRA rank: 16.
- LoRA alpha: 32.
- LoRA dropout: 0.05.
- Epocas: 1.
- Learning rate: 0.0002.
- Batch efectivo: 4.
- Adaptadores exclusivamente en el modelo de lenguaje.
- Modelo base congelado durante el entrenamiento.
- Google Colab con GPU NVIDIA Tesla T4.

## Resultados experimentales

| Metrica | Resultado |
|---|---:|
| Parametros entrenables | 5.996.544 |
| Porcentaje entrenable | 1,3187 % |
| Pasos de entrenamiento | 100 |
| Duracion del entrenamiento | 141,23 segundos |
| Training loss | 1,6272 |
| Validation loss final | 1,5264 |
| Pico de memoria GPU asignada durante entrenamiento | 1435,50 MiB |
| Tamano del adaptador | 22.90 MiB |

## Comparacion antes y despues

Evaluacion sobre los mismos cinco productos,
con iguales instrucciones y parametros de generacion.

| Metrica | Antes | Despues |
|---|---:|---:|
| Media de palabras | 145,2 | 37,2 |
| Error medio de longitud | 111,2 | 10,4 |
| Productos con CTA detectada | 0/5 | 4/5 |
| Media de tokens generados | 186,2 | 54,4 |
| Latencia media observada (s) | 21,6643 | 3,3041 |
| Respuestas que alcanzan el limite de tokens | 2/5 | 0/5 |

La longitud media de las referencias es de 34 palabras.

La longitud media generada se redujo un 74,38 %.
Los cinco productos mejoraron su proximidad a la
longitud de referencia.

La reduccion observada de latencia no constituye
un benchmark independiente de velocidad, ya que
influyen la longitud generada y el calentamiento
del modelo.

## Evaluacion cualitativa

Evaluacion manual asistida por IA, con cuatro
criterios puntuados entre 0 y 2 por producto.

| Criterio | Antes | Despues | Maximo |
|---|---:|---:|---:|
| Fidelidad visual | 7 | 9 | 10 |
| Identificacion del producto | 7 | 8 | 10 |
| Estilo comercial | 4 | 9 | 10 |
| Ausencia de invenciones | 2 | 4 | 10 |
| Total | 20 | 30 | 40 |

La puntuacion aumento del 50 % al 75 % del maximo,
equivalente a una mejora relativa del 50 %.

Cuatro productos mejoraron y uno mantuvo su puntuacion.

Persisten errores factuales, afirmaciones no verificadas
y problemas de adecuacion al contexto del producto.

La evaluacion es subjetiva, asistida por IA y no
constituye una validacion por expertos independientes.

## Recuperacion de la ejecucion

Tras una desconexion del entorno de Google Colab,
se recuperaron el adaptador y las evidencias
persistidas en Google Drive.

Se reprodujeron las cinco descripciones posteriores
al entrenamiento con cinco coincidencias textuales
exactas de cinco.

No fue necesario repetir el entrenamiento.

## Uso del adaptador

1. Cargar el modelo base en cuatro bits NF4,
   con doble cuantizacion y calculo FP16.
2. Utilizar la revision exacta del modelo base indicada.
3. Cargar el adaptador mediante PeftModel.from_pretrained
   desde javiz12188/lfm25-vl-descripciones-tienda.
4. Cargar el procesador mediante
   AutoProcessor.from_pretrained desde el mismo repositorio.
5. Utilizar el modelo en modo evaluacion.

Parametros de generacion utilizados:

- max_new_tokens: 200
- do_sample: False
- repetition_penalty: 1.05

El repositorio contiene el adaptador LoRA y el
procesador, no los pesos completos del modelo base.

## Limitaciones

- Evaluacion final limitada a cinco productos.
- Una sola epoca de entrenamiento.
- No garantiza exactitud factual ni fidelidad visual.
- Puede inventar caracteristicas de los productos.
- Puede reproducir sesgos y patrones del dataset.
- Requiere revision humana de las descripciones.
- La entrada incluye imagen, nombre y categoria.
- No se ha evaluado su rendimiento en produccion.
- Los resultados no permiten garantizar generalizacion.
- No se han verificado atributos como seguridad,
  durabilidad o edad recomendada.

## Licencias, atribucion y modificaciones

Proyecto academico y no comercial.

### Modelo base

Modelo original desarrollado por Liquid AI:

https://huggingface.co/LiquidAI/LFM2.5-VL-450M

Este adaptador constituye una modificacion mediante
fine-tuning QLoRA del modelo original.

Se incluye el archivo LICENSE original correspondiente
a LFM Open License v1.0.

Licencia original:

https://huggingface.co/LiquidAI/LFM2.5-VL-450M/blob/fc6221ca597f3315e4f82fc2df606783267b34ba/LICENSE

### Dataset

Dataset publicado por philschmid:

https://huggingface.co/datasets/philschmid/amazon-product-descriptions-vlm

Licencia declarada: CC BY-NC 4.0.

https://creativecommons.org/licenses/by-nc/4.0/

Se utilizaron ejemplos seleccionados del dataset
para entrenamiento, validacion y evaluacion.

No se redistribuyen las fotografias originales
en este repositorio.

La licencia declarada del dataset no garantiza
la disponibilidad de todos los derechos sobre
materiales de terceros.

No se concede una autorizacion comercial adicional
sobre materiales o modelos de terceros.

## Verificacion independiente

Recarga independiente del adaptador completada.

- Revision verificada: bd50b7e4b22c1ce5e31daa9ffe1fb2b16a9a53e5.
- Productos verificados: 5.
- Coincidencias textuales exactas: 5 de 5.
- Integridad SHA256 del adaptador: verificada.
- SHA256: 74a88a5039b054764b4338535c10e8ce870b648de8602fd279f7d1a15609e7f7.
- Modelo base cuantizado en cuatro bits.
- Sin necesidad de repetir el entrenamiento.

