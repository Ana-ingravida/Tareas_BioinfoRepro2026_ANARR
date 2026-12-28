# Tarea 4.1

### Unidad 4

#### Bioinformática e investigación reproducible para análisis genómicos

**Fecha: 11 de diciembre de 2026**

**Autora: Ana Ramírez Rivas**

1. *Obtener la matriz completa de datos, disponible en el archivo `Illum_data.txt`. Asegúrese tarmbién usar el archivo de anotaciones `MouseRef-8_annot_full.txt` que contiene todas las 25697 sondas. Ambos archivos están disponibles en la carpeta del tutorial.*
   
   <img width="511" height="202" alt="Extracción de todos los datos" src="https://github.com/user-attachments/assets/225f257f-82e3-4741-a09e-c189306215c3" />
   
   *Figura 1:* Resultado obtenido al crear una matriz completa de los datos con los archivos del tutorial.

2. *Importar la matriz en R, seleccionar aleatoriamente 5000 filas y exportar el subset de datos en un archivo plano separado por tabulaciones.*
   
   El archivo de texto plano puede encontrarse en el repositorio: /Unit 4/Tarea 4.1/Files/Illum_data_5000.txt

3. *Ejecute este tutorial, pero con algunos cambios:*
   
   1. *Usando su matriz de datos en vez de la usada en la demostración.*
   2. *En vez de considerar un transcrito presente si la sonda lo detectó en el 50% de las muestras de cualquier grupo experimental, hágalo cuando se detectó en al menos el 25% de las muestras de **todos** grupos experimentales.*
   3. *En vez de usar 200 permutaciones, use 500.*
   4. *En vez de usar un FDR 0.2, use uno de 0.19.*
   5. *En vez de seleccionar un gen si cualquier sonda asociada al gen está seleccionada, hágalo solo cuando **todas** las sondas lo están.*

4. *Genere un reporte usando Markdown o Rmarkdown si usa Rstudio.*

5. *En este documento se explica cada comando del tutorial pero esto no es necesario en su reporte. Éste, debe estar enfocado al análisis de los datos. Muestre los comandos más importantes y enfóquese en los resultados y en su interpretación correcta.*

### Análisis de expresión diferencial en R

El análisis de expresión génica al usar microarreglos permite identificar genes diferencialmente expresados en respuesta a factores genéticos, ambientales o a la interacción entre ambos. En este trabajo se analizan datos de expresión génica en tejido cardíaco de ratón con el objetivo de evaluar el efecto del genotipo del cromosoma Y, el tratamiento hormonal (castración) y su interacción sobre la expresión génica.

El diseño experimental fue el siguiente. Se ensayaron ocho ratones machos adultos de dos cepas, C57BL/6J y C57BL/6J-chrY <A/J/NaJ> , denominadas B y BY de aquí en adelante. De cada cepa (genotipo), cuatro animales fueron castrados y cuatro fueron intervenidos con el mismo procedimiento quirúrgico, excepto que no se realizó la castración (animales intactos usados como control) . El ARN se hibridizó a BeadChips Illumina MouseRef-8 v2.0 que contienen ocho microarreglos con 25,697 sondas cada uno. Solo se seleccionaron arbitrariamente 5000 sondas para este tutorial.

#### Objetivo

Introducir técnicas del análisis de datos de microarreglos para detectar genes diferencialmente expresados (DE por sus siglas en inglés) producto de factores experimentales o de sus interacciones.

**Preliminares**

<img width="522" height="270" alt="Diseño" src="https://github.com/user-attachments/assets/28133b7d-681c-472d-9f41-174be89b3486" />

*Tabla 1*: Diseño de las hibridaciones.

**Control de calidad**

<img width="975" height="600" alt="boxplot_raw_probe_qc2" src="https://github.com/user-attachments/assets/94b595f6-9d7f-4ed6-8950-187e28fee784" />

*Figura 2:* Boxplot por calidad de sonda. En el gráfico se observan diagramas de caja de datos sin procesar en escala log2 por microarreglo y calidad de sonda (en base a este dato se encuentran coloreadas las cajas). Las distribuciones indican medianas y rangos intercuartílicos comparables entre microarreglos, sin revelar muestras con valores extremos o comportamientos no esperados. Lo anterior podría sugerir una adecuada calidad técnica de los datos y permitir seguir con el análisis sin excluir muestras completas.

<img width="600" height="600" alt="boxplot_raw_treatment" src="https://github.com/user-attachments/assets/9755e6c9-1ad5-46b2-967c-9c4feb61bc76" />

*Figura 3:* Diagramas de caja de datos en bruto por microarreglo. En el gráfico se observan diagramas de cajas que están coloreadas según tratamiento y en escala log2. Los resultados reflejan distribuciones parecidas entre ratones intactos y castrados, esto podría sugerir que no hay sesgos globales de intensidad asociados al tratamiento y que las diferencias que se encuentran posteriormente se deben a cambios específicos en la expresión génica.

<img width="1200" height="1200" alt="Pairs_scatter_log2" src="https://github.com/user-attachments/assets/4214d8b8-297b-4a96-ac24-8e4e6719ed38" />

*Figura 4:* Matriz de gráficos de dispersión de las intensidades crudas en escala log2 para 16 muestras del microarreglo. En la figura se observa una alta correlación entre muestras, esto se ve reflejado en la concentración de puntos a lo largo de la diagonal. Estos hallazgos confirman una buena reproducibilidad técnica y biológica de los datos además de reflejar que no hay muestras atípicas evidentes.

**Filtrado de sondas**

Se ajustó el filtrado de sondas en base a las probabilidades de detección calculadas por BeadStudio. Una sonda se consideró presente cuando fue detectada (p < 0.04) en al menos el 25% de las muestras de todos los grupos experimentales. 

<img width="567" height="127" alt="Filtrado de sondas" src="https://github.com/user-attachments/assets/f0f80fd7-ec7f-4d44-b5c2-56e8c9a4c972" />

*Figura 5:* Código utilizado para ajustar el filtrado de sondas.

**Pruebas de expresión diferencial**

El análisis de expresión diferencial utilizando un modelo lineal ajustado en el que se evaluaron los efectos de genotipo, tratamiento y su interacción. Para la estimación de los valores p se utilizaron 500 permutaciones.

<img width="580" height="141" alt="Permutaciones" src="https://github.com/user-attachments/assets/a8b3e79b-9df2-4c58-85fe-04a0b945e340" />

*Figura 6:* Código utilizado para ajustar el número de permutaciones.

<img width="900" height="900" alt="P-values Hist" src="https://github.com/user-attachments/assets/7bb83926-b70c-4576-ab4d-01a7a45bb25e" />

*Figura 7:* Densidad de la distribución de los valores de *p*. Ptab: tabular, Pvalperm: permutación, F1: prueba de *F* convencional, Fs: prueba de *F* con contracción de la varianza usando información de múltiples sondas (técnica para aumentar el poder de la prueba). En los gráficos se evidencia una desviación de la distribución uniforme esperada bajo la hipótesis nula, especialmente para el efecto de interacción.

**Conteo de genes expresados diferencialmente**

Se aplicó un umbral de FDR = 0.19:

<img width="446" height="185" alt="Conteo con FDR 0 19" src="https://github.com/user-attachments/assets/42fec049-6a96-43eb-a7d2-f0a472434334" />

*Figura 8:* Código utilizado para realizar el conteo de genes expresados diferencialmente según las diferentes condiciones y sus respectivos resultados.

Se identificó:

-895 genes diferencialmente expresados por efecto del genotipo.

-858 genes diferencialmente expresados por efecto del tratamiento

-142 genes con efecto significativo de interacción genotipo vs tratamiento.

**Diagramas de Venn**

<img width="525" height="450" alt="vennDiagram_DiffExprs" src="https://github.com/user-attachments/assets/2b98a02d-08e8-4506-b8b3-a9a6641864c9" />

*Figura 9:* Genes DE por efectos marginales y de interacción. En el gráfico se evidencia un solapamiento parcial entre los conjuntos, se destaca que gran parte de los genes con interacción forman parte de un grupo específico y no simplemente la intersección de efectos marginales.

Se utilizó la librería `limma` para crear diagramas de Venn. Se contaron genes para cada combinación de efectos marginales y de interacción; además, se contaron los genes DE entre niveles de un factor condicional en el otro factor.

<img width="347" height="435" alt="Conteo de genes para 2do diagrama de venn" src="https://github.com/user-attachments/assets/12b2306e-b51a-4b40-9b6f-bf0bd4170874" />

*Figura 10*: Código propuesto y resultados obtenidos al contar los genes diferencialmente expresados.

<img width="975" height="450" alt="vennDiagram_Int" src="https://github.com/user-attachments/assets/adfff198-7dba-41fb-bf8b-8dc0059d19fa" />

*Figura 11*: Genes DE por efectos de interacción, divididos por tratamiento (izquierda) y genotipo (derecha). En ambos casos predomina la respuesta específica de una condición sobre la intersección, mostrando efectos mayoritariamente divergentes.

**Gene Ontology**

Para el análisis funcional se seleccionaron genes solo cuando todas las sondas asociadas al gen fueron significativas. Se utilizó el siguiente código:

```
genes.int <- tapply(probes.int, results$EntrezID, all)
```

<img width="564" height="605" alt="Gene ontology table" src="https://github.com/user-attachments/assets/19c484bf-abd7-435f-a001-1926ea5e659c" />

*Tabla 2:*  Análisis de enriquecimiento funcional de gene ontology en la categoría de Procesos Biológicos  generado con el paquete `topGO` en R.

Se evidencian 20 procesos biológicos, los cuales se encuentran más enriquecidos, estos se agrupan en cuatro ejes funcionales: 

* Transporte de iones y cationes.

* Desarrollo y función del sistema nervioso.

* Metabolismo de isoprenoides / retinoides.

* Localización de proteínas, cilios e inmunidad.

#### Conclusiones

Los datos crudos muestran alta reproducibilidad  entre las 16 muestras, presentando un ruido de baja intensidad, lo que respalda la normalización aplicada. El análisis de interacción genotipo–tratamiento (mostrado en el diagrama de venn) evidencia una respuesta mayoritariamente específica de cada condición sobre los genes compartidos (23 y 29 en las intersecciones).  El enriquecimiento funcional (mostrado en el análisis de gene ontology) señala principalmente a transporte de iones/cationes, desarrollo del sistema nervioso, metabolismo de retinoides/isoprenoides y activación mieloide, aunque con p-valores nominales (p < 0.03) sin ajuste por múltiples pruebas.
