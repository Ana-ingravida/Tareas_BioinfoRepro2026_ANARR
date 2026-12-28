# Tarea 4.3

### Unidad 4

#### Bioinformática e investigación reproducible para análisis genómicos

**Fecha: 25 de diciembre de 2026**

**Autora: Ana Ramírez Rivas**

*Realizar desde el punto 8 en adelante. Entregar un informe en Rmarkdown con la siguiente estructura:*

- *Introducción*
- *Métodos (incluir códigos). Describir también los métodos y resultados de los puntos anteriores al 8, a pesar de que usted no los haya ejecutado.*
- *Resultados y discusión (incluir de forma automática las figuras de los códigos en R usando Rmarkdown)*
- *Conclusiones*
- *Exporte a Markdown, versión GitHub, para incluir en su repositorio de GitHub.*
- *Incluya el archivo Rmarkdown en la misma carpeta del Markdown con su informe.*

**El archivo en versión Rmarkdown se encuentra disponible en el repositorio de GitHub**

## Introducción

Para realizar el presente tutorial se emplearon los datos correspondientes a cuatro librerías de lecturas pertenecientes a la arqueobacteria *Sulfolobus acidocaldarius*. A dicho organismo, se le incorporó una mutación knockdown en el gen *Lrs14-like*, conocido por su rol en la formación de biopelículas, con la finalidad de estudiar los genes preponderantes en este fenotipo ya sea dependientes o independientes del gen previamente mutado. Parte de la metodología del estudio contempla cultivar a la arqueobacteria en un medio Plantónico y, por otro lado, en un medio de Biopelícula, tanto su versión Wildtype como en su versión mutada. A continuación se exponen los grupos experimentales definidos:

- Organismo Wildtype en medio plantónico, el cual se denominará “WildType_P”.

- Wildtype cultivado en biopelícula, denominado “Wildtype_B”.

- Organismo mutado en medio plantónico, se denominará Mutant_P.

- Organismo mutado y cultivado en biopelícula, denominado Mutant_B.

## Metodología

### Datos

Los datos procesados, que ya contemplan el control de calidad, filtrado, alineamiento y conteo, se encontran disponibles en la carpeta del servidor RNA_seq. Con el fin de acceder a los datos y archivos de referencia se establecieron las rutas a través las siguientes variables de entorno:

```
RAW=/home/bioinfo1/Tutorial_RNAseq/common/raw_data/
ANN=/home/bioinfo1/Tutorial_RNAseq/common/annot/
REF=/home/bioinfo1/Tutorial_RNAseq/common/ref_genome/Crear tres nuevas variables, las cuales contendrán la ubicación de las tres carpetas contenidas en ‘common’.
```

### Carpetas

Los resultados fueron organizados en carpetas de acuerdo a como fueron obtenidos en en las distintas etapas del análisis, a continuación se detallan las rutas:

```
QC=../qc
FIL=../filtered
ALN=../alignment
CNT=../count
```

### Control de calidad

Se utilizó para el control de calidad de las lecturas el programa IlluQC_PRLL.pl, perteneciente al paquete NGSQC Toolkit, el cual genera reportes detallados sobre la calidad de las secuencias, incluyendo métricas como la distribución de puntajes PHRED, contenido GC y longitud de las lecturas. Se generaron 5 carpetas, una exclusiva para el control de calidad (QC) y las demás para cada librería analizada, que estarán contenidas en la carpeta QC (QC/wild_planctonic, QC/wild_biofilm, QC/mut_planctonic, QC/mut_biofilm). 

### Filtrado

En base a los resultados del control de calidad, las lecturas fueron filtradas para eliminar aquellas con baja calidad. Para esto, se consideró un mínimo de 80% del largo de lectura con una PHRED quality superior a 20. Se generaron 5 carpetas, una exclusiva para el filtrado (FIL) y las demás para cada librería analizada, que estarán contenidas en la carpeta FIL (FIL/wild_planctonic, FIL/wild_biofilm, FIL/mut_planctonic, FIL/mut_biofilm).
Para ell filtrado se utilizó IlluQC, aplicando los parámetros definidos.

### Alineamiento

Las lecturas filtradas fueron alineadas contra el genoma de referencia de Sulfolobus acidocaldarius utilizando el algoritmo BWA-MEM. Se creó una nueva carpeta para resultados (ALN).

### Estimar abundancia

La cuantificación de la expresión génica se realizó utilizando HTSeq-count (versión 0.6.1), el cual permite contar el número de lecturas alineadas a cada gen anotado en el genoma de referencia. Se creó una nueva carpeta para resultados (CNT).

## Expresión diferencial

Esta prueba se ejecutó utilizando el paquete edgeR, se realizan dos comparaciones principales: diferencias en cuanto al medio de cultivo y diferencias en cuanto al genotipo. Una vez realizado el filtrado inicial, se mantienen aquellos genes con niveles de expresión significativa, además se excluyen aquellas lecturas no alineadas o ambiguas. Se obtienen pseudoconteos y se transforman a una escala logarítmica. Estos valores corresponden a los conteos normalizados (considerando el tamaño de cada librería) y calculados al aplicar `exactTest`.

**1.- Pasos preliminares**

Se define el directorio con los archivos de entrada y aquellos donde se almacenarán los resultados. Se utiliza el siguiente código:

```
input_dir  <- file.path("..","count")
output_pseudo <- file.path("..","diff_expr", "pseudocounts") 
output_histogram <- file.path("..","diff_expr", "histograms") 
output_pvalue_fdr <- file.path("..","diff_expr", "pvalue_fdr") 
output_table <- file.path("..","diff_expr", "tables")
```

Cargar librería `edgeR`:

`library(edgeR)`

**2.- Cargar y procesar archivos de entrada**

Leer archivos de entrada y asignarles nombres a sus columnas. Se utiliza el siguiente código:

```
library(edgeR)

wild_p <- read.delim(file=file.path(input_dir, "MW001_P.count"), sep="\t", header = F, check=F); colnames(wild_p) <- c("Gen_ID", "Count")
wild_b <- read.delim(file=file.path(input_dir, "MW001_B3.count"), sep="\t", header = F, check=F); colnames(wild_b) <- c("Gen_ID", "Count")
mut_p <- read.delim(file=file.path(input_dir, "0446_P.count"), sep="\t", header = F, check=F); colnames(mut_p) <- c("Gen_ID", "Count")
mut_b <- read.delim(file=file.path(input_dir, "0446_B3.count"), sep="\t", header = F, check=F); colnames(mut_b) <- c("Gen_ID", "Count")
```

Juntar los cuatro set de datos. Se utiliza el siguiente código:

```
rawcounts <- data.frame(wild_p$Gen_ID, WildType_P = wild_p$Count, WildType_B = wild_b$Count, Mutant_P = mut_p$Count, Mutant_B = mut_b$Count, row.names = 1)
```

Calcular RPKM:

```
rpkm <- cpm(rawcounts)
```

Remover filas que no serán utilizadas y aquellos genes con un valor de RPKM menor a 1, en tres de las cuatro librerías. Se utiliza el siguiente código:

```
to_remove <- rownames(rawcounts) %in% c("__no_feature","__ambiguous","__too_low_aQual","__not_aligned","__alignment_not_unique")
keep <- rowSums(rpkm > 1) >= 3 & !to_remove
rawcounts <- rawcounts[keep,]
```

**3.- Expresión Diferencial para Medios de Cultivo**

<img width="367" height="596" alt="Tabla 1" src="https://github.com/user-attachments/assets/a22c9d16-79f3-4324-9ca9-b3900bbe9ada" />

*Tabla 1:* Comparación entre condiciones planctónicas y de biopelícula.

Al comparar ambas condiciones de medio de cultivo, se identificó un conjunto de genes diferencialmente expresados, aquellos con FDR menor a 0,1. Entre estos genes, destacan aquellos con valores elevados de cambio de expresión (logFC > 2) y valores de FDR muy bajos, esto podría sugerir una fuerte asociación entre el estado de crecimiento en biopelícula y la regulación transcripcional.

**4.- Expresión Diferencial para Genotipos**

<img width="366" height="617" alt="Tabla 2" src="https://github.com/user-attachments/assets/80b941ef-78e9-4c49-9493-735645cee2ab" />

*Tabla 2:* Comparación entre genotipos (mutante/wild type).

Luego de remover los genes diferencialmente expresados por el medio de cultivo, se evaluó el efecto del genotipo. En esta comparación, se identificó un número considerablemente menor de genes con expresión diferencial significativa. Los resultados podrían sugerir que el efecto del *knockdown* del gen **Lrs14-like** sobre el transcriptoma global es más sutil en comparación con el impacto del medio de cultivo.

**5.- Pseudoconteos para cada gen**

<img width="566" height="270" alt="Pseudoconteos de genes" src="https://github.com/user-attachments/assets/f8b4b238-bf42-4415-acae-42190a1e6faf" />

*Figura 1*: Observar aquellos genes que estan sobre y sub-expresados según las condiciones del medio de cultivo

En el gráfico de dispersión de niveles de expresión de genes se define el *eje X* para cultivo plantonico y el *eje Y* para biofilm. En el gráfico de la izquierda se observa la especie Wild type y en el de la derecha la especie mutante. Se utiliza el color rojo para destacar aquellos genes con expresión diferencial significativa; en relación a ello, se observa que para ambos grupos (Wild type y mutante) existe una distribución similar de genes de expresión diferencial, por lo cual es posible que el cambio en la expresión pudiera estar directamente relacionado con el medio de cultivo independientemente a las características del organismo.

**6.- Expresión diferencial asociada al genotipo**

<img width="569" height="261" alt="Expresión diferencial asociada al genotipo" src="https://github.com/user-attachments/assets/eb77024f-cea7-473c-960f-1ab8c9f1cfe0" />

*Figura 2*: Observar que genes estan sobre y sub-expresados según los genotipos.

En el gráfico de dispersión de niveles de expresión de genes se define el *eje X* para la especie Wild type y el *eje Y* para la especie mutante. En el gráfico de la izquierda se observa el medio de cultivo Planctonic y en el de la derecha el medio de cultivo Biofilm. Se utiliza el color rojo para destacar aquellos genes con expresión diferencial significativa; en relación a ello, se observa que un solo gen presenta expresión diferencial, el cual esta sobre-expresado en la especie mutante en ambos medios de cultivo (biofilm y plantónico), por lo cual el genotipo (WT o mutante) no tiene un efecto determinante en el perfil de expresión diferencial; en contraste, con estos resultados se respalda que es el medio de cultivo el que es determinante para el fenotipo.

**7.- Histograma de Valores P**

<img width="566" height="278" alt="Histograma" src="https://github.com/user-attachments/assets/b071f67e-aef8-4994-8296-993f4e4634bb" />

*Figura 3*: Observar la distribución de significancia de genes que estan expresados de manera diferencial.

En el gráfico tipo histograma, se observa la frecuencia de genes según expresión diferencial en relación al medio de cultivo (a este nivel gran parte de los genes se encuentran diferencialmente expresados, con un valor de p < 0.1) y al genotipo ( a este nivel la expresión diferencial es uniforme para los genes en estudio). Con esta comparación se refuerza que el medio de cultivo es el que tiene mayor peso en relación al perfil de expresión de la bacteria, en contraste con el genotipo.

**8.- Valores P vs FDR**

<img width="567" height="265" alt="Distribución" src="https://github.com/user-attachments/assets/7afc53be-01b3-44fa-9be7-ba90a3d91783" />


*Figura 4*: Observar la distribución de significancia de genes que estan expresados de manera diferencial cuando se ha realizado una corrección por pruebas múltiples.

Aún con la corrección, los resultados apuntan a lo identificado en el gráfico anterior: el medio de cultivo es el que tiene mayor peso en relación al perfil de expresión de la bacteria, en contraste con el genotipo.

## Discusión

En base a los resultados obtenidos se podría decir que:

- En relación al medio de cultivo: Constituye el factor más influyente en la modulación de la expresión génica en la arqueobacteria en estudio. La formación de biofilm podría ser un factor determinante, pues le entrega a la bacteria mayor capacidad de supervivencia por la cooperación adaptativa de la colonia ante las condiciones ambientales (en este caso, de cultivo).

- En relación al genotipo: Este tiene un poder limitado en contraste con el medio de cultivo, ya que aunque si hay genes expresados de manera diferencial, este cambio es uniforme en todos ellos, no destaca el nivel de expresión de un gen sobre otro (de los sobre-expresados), por lo cual la mutación afectaría un subgrupo de genes o debería estar asociada a otros factores para poder ejercer un efecto más influyente en la expresión génica. Además, el poder estadístico, para detectar pequeñas diferencias asociadas al genotipo, podría estar limitado por la ausencia de réplicas biológicas. 

- Los ensayos de RNA-seq son útiles para la  identificación de patrones globales de regulación génica.

Sería interesante incluir estudios para realizar análisis funcionales con el fin de conocer más sobre la función de los genes identificados.

## Conclusión

El análisis de expresión diferencial por medio de RNAseq hizo posible determinar cambios en los niveles de expresión asociados tanto al medio de cultivo como al genotipo en *Sulfolobus acidocaldarius*. En los resultados se observa que el crecimiento según en el medio de cultivo induce cambios significativos en la expresión de los genes (el crecimiento en biopelícula induce cambios significativos y robustos en la expresión génica), en contraste al genotipo del organismo, con lo cual el la expresión génica se observa más sutil (el efecto del knockdown del gen Lrs14-like es más limitado y específico).

Al complementar este tipo de ensayos éplicas biológicas y análisis funcionales, podría ser posible comprender de mejor manera en los mecanismos moleculares subyacentes y validar el rol de los genes identificados.
