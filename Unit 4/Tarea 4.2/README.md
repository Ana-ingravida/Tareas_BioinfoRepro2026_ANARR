# Tarea 4.2

### Unidad 4

#### Bioinformática e investigación reproducible para análisis genómicos

**Fecha: 23 de diciembre de 2026**

**Autora: Ana Ramírez Rivas**

- *Realice un particionamiento jerárquico de sus muestras con la medida de distancia euclidiana.*
- *Realice un particionamiento jerárquico de sus sondas usando el complemento de la correlación de Pearson como la medida de distancia.*
- *Asegúrese de realizar los procesamientos de datos necesarios para que la distribución y escala de los datos sean apropiadas para la metodología de clústeres utilizada en cada caso.*
- *Genere gráficos de suma de cuadrados para sondas y para muestras.*
- *Basándose en los gráficos de sumas de cuadrados, elija el k más apropiado en su criterio para sondas y para muestras.*
- *Agregue rectángulos a los particionamientos jerárquicos (nota: en su informe puede mostrar solo el árbol final, con los rectángulos).*
- *Guarde su trabajo como un informe en formato pdf.*

### Análisis clustering

#### Datos

Para este tutorial se utilizará la matriz datos normalizados `normdata.txt`que fue generada en el tutorial Análisis de expresión diferencial en R.

A continuación se muestran los pasos previos a la obtención del archivo con datos normalizados `normdata.txt`:

```
outdir     <- "output"

if(!file.exists(outdir)) {
  dir.create(outdir, mode = "0755", recursive=T)
 }

Data.Raw  <- read.delim("Illum_data_5000.txt")
signal    <- grep("AVG_Signal", colnames(Data.Raw)) # vector de columnas con datos 
detection <- grep("Detection.Pval", colnames(Data.Raw))

annot     <- read.delim("MouseRef-8_annot.txt")
probe_qc  <- ifelse(annot$ProbeQuality %in% c("Bad", "No match"), "Bad probes",
  "Good probes")

design    <- read.csv("YChrom_design.csv")
print(design)

Data.Raw <- Data.Raw[probe_qc %in% "Good probes",]
annot    <- annot[probe_qc %in% "Good probes",]

rawdata           <- as.matrix(Data.Raw[,signal])
rownames(rawdata) <- Data.Raw$PROBE_ID
colnames(rawdata) <- design$Sample_Name

library(preprocessCore)
normdata           <- normalize.quantiles(rawdata) 
colnames(normdata) <- colnames(rawdata)
rownames(normdata) <- rownames(rawdata)

probe_present      <- Data.Raw[,detection] < 0.04
detected_per_group <- t(apply(probe_present, 1, tapply, design$Group, sum))

present  <- apply(detected_per_group >= 2, 1, any)
normdata <- normdata[present,]
annot    <- annot[present, ]

write.table(normdata, file.path(outdir, "normdata.txt"), sep="\t", row.names=T)
```

#### Selección de genes diferencialmente expresados

1.- Importar matriz normdata:

```
mydata <- read.delim(file.path(outdir, "normdata.txt"), as.is = TRUE)
```

2.- Cambiar los nombres de las columnas para que sea más fácil identificar el grupo experimental en los siguientes gráficos:

```
design <- read.csv("YChrom_design.csv")
colnames(mydata) <- design$Group
```

3.- Preparar los datos:

```
mydata <- na.omit(mydata) # eliminación filas con faltantes
mydata <- scale(mydata) # estandarizar variables
```

4.- Leer resultados DE:

```
res <- read.csv("DE_results.csv", check.names = FALSE)
```

5.- Filtrar sondas DE por Geno/Trt/Int (FDR <= 0.19):

```
fdr_th <- 0.19
keep <- (res FDR.Geno  <= fdr_th) | (res FDR.Trt <= fdr_th) | (res FDR.Int <= fdr_th)

probes_keep <- res$ProbeID[keep]
```

6.- Establecer subset a solo DE:

```
myDE <- mydata[rownames(mydata) %in% probes_keep, , drop = FALSE]
```

7.- Realizar comprobaciones:

```
cat("Sondas (normdata):", nrow(mydata), "\n")
cat("Muestras (normdata):", ncol(mydata), "\n")
cat("Sondas DE:", nrow(myDE), "\n")
cat("Muestras (DE):", ncol(myDE), "\n")
table(colnames(myDE))
```

<img width="546" height="227" alt="Evidencia 1" src="https://github.com/user-attachments/assets/9b33013e-299d-4ad5-8f6b-c7bb91373eaf" />

*Figura 1*: Resultado al aplicar el código propuesto. El análisis se inicia con **2214 sondas** tras normalización y filtros de detección. Quedan **111 sondas DE** (filtradas por genotipo / tratamiento / interacción)

Se mantienen **16 muestras**.

#### Clustering de muestras

Para este paso se utilizó el método del codo basado en la suma de cuadrados intra-cluster (WSS).

1.- Preprocesamiento para muestras: Estandarizar por sonda (cada gen aporta igual):

```
myDE_scaled <- t(scale(t(myDE)))
```

2.- Matriz: filas = muestras:

```
samples_mat <- t(myDE_scaled)
```

3.- WSS:

```
wss_samples <- numeric(10)
wss_samples[1] <- (nrow(samples_mat) - 1) * sum(apply(samples_mat, 2, var))

for (k in 2:15) {
 wss_samples[k] <- sum(kmeans(samples_mat, centers = k, nstart = 25)$withinss)
}
```

4.- Gráfico:

```
 png(file.path(outdir, "SSQ_by_K_using_kmeans2.png"), width = 800, height = 600, res = 120)
   plot(1:15, wss_samples, type="b", xlab="Number of Clusters",
     ylab="Within groups sum of squares")
 dev.off()


```

<img width="800" height="600" alt="SSQ_by_K_using_kmeans2" src="https://github.com/user-attachments/assets/4584e7b5-e1ae-4aac-ab37-2952e1421f99" />

*Figura 2*: Gráfico de codo o  de suma de cuadrados intra-clúster. En este gráfico la bajada es gradual y continua (sin un quiebre muy marcado), esto podría indicar que el criterio del codo por sí solo es ambiguo.

Se elige como k el 6.

#### Clustering jerárquico de MUESTRAS K=6

```
fit <- kmeans(samples_mat, 6)
class (fit)
# append cluster assignment
mydata_2 <- t(samples_mat)
mydata_2 <- data.frame(samples_mat, fit$cluster)
head(mydata_2)
```

<img width="531" height="707" alt="Evidencia 2" src="https://github.com/user-attachments/assets/f39ffd39-98bc-4fca-8a0c-2f7b4f99d0d1" />

<img width="532" height="709" alt="Evidencia 2 1" src="https://github.com/user-attachments/assets/0acc56b9-136b-4dbf-8be1-93b4c8a2d83c" />

<img width="532" height="706" alt="Evidencia 2 2" src="https://github.com/user-attachments/assets/3e85cd87-91cc-4467-82b8-11f76f03bfa1" />

<img width="534" height="171" alt="Evidencia 2 3" src="https://github.com/user-attachments/assets/d6af0b53-5a01-4a34-ac2e-f1739d85e767" />

*Figura 3:* Copia de mydata, llamada mydata2, que agrega una columna final con el número de clúster asignado a cada fila por el modelo k-means.

#### Calcule los promedios de expresión por cluster

```
aggregate(mydata_2,by=list(fit$cluster),FUN=mean)
```

<img width="562" height="712" alt="Evidencia 3" src="https://github.com/user-attachments/assets/de529f66-a1f1-438e-9f85-437beb584a2b" />

<img width="562" height="708" alt="Evidencia 3 1" src="https://github.com/user-attachments/assets/49134d00-28e6-4bc5-bbad-0a53af28d40a" />

<img width="565" height="462" alt="Evidencia 3 2" src="https://github.com/user-attachments/assets/531dc259-73ec-485d-80c1-46ef0e75cf2b" />

*Figura 4:* Se calcula el promedio de cada columna numérica de `mydata_2` agrupando las filas según los clústeres de k-means.

#### Clustering de sondas

1.- Kmeans:

```
library(cluster)

set.seed(123)
fit <- kmeans(samples_mat, centers = 6, nstart = 25)
```

2.- PCA con prcomp:

```
pca <- prcomp(samples_mat, center = TRUE, scale. = FALSE)
pc2 <- pca$x[, 1:2] # 16 x 2
```

3.- Gráfico:

```
png(file.path(outdir,"Clusplot_muestra_k6_2.png"), width = 600, height = 500)
clusplot(pc2, fit$cluster, color = TRUE, shade = TRUE,
          labels = 2, lines = 0,
          main = "CLUSPLOT (muestras escaladas) - kmeans k=6")
dev.off() > dev.off()
```

<img width="600" height="500" alt="Clusplot_muestra_k6_2" src="https://github.com/user-attachments/assets/68b4a02b-9c11-4a8c-8969-268faa91ec27" />

*Figura 5:* En el gráfico se observan las muestras escaladas proyectadas en dos componentes que explican el 100 % de la variabilidad, agrupadas en k=6 clústeres de k-means. 

Se observa una separación entre grupos, muestras -DIL a la derecha, CDR027-DIL/CDR028-DIL abajo y CDR022 aislada arriba a la izquierda; sin embargo, CDR026-DIL queda visualmente muy cerca/solapada con otro grupo y hay etiquetas superpuestas, esto podría sugerir una posible sobresegmentación, es decir, k=6 es un valor alto para pocas muestras.

#### Clustering jerárquico de sondas

1.- kmeans por SONDA:

```
set.seed(123)
> fit_genes <- kmeans(mydata_2, centers = 6, nstart = 25)
```

2.- Reducir a 2 componentes para clusplot:

```
pca_g <- prcomp(mydata_2, center = TRUE, scale. = FALSE)
> pc2_g <- pca_g$x[, 1:2]
```

3.- Gráfico:

```
png(file.path(outdir, "Clusplot_sondas_k6.png"), width = 900, height = 700)
 clusplot(
   pc2_g,
   fit_genes$cluster,
   color = TRUE,
   shade = TRUE,
   labels = 0,
   lines = 0,
   main = "CLUSPLOT (sondas) - kmeans k=6")
dev.off()


```

<img width="900" height="700" alt="Clusplot_sondas_k6" src="https://github.com/user-attachments/assets/902c7db3-4aca-420b-8355-5704ed4b1dd8" />

*Figura 6:* En el gráfico se observan las sondas en dos componentes principales que explican el 100 % de la variabilidad, agrupadas en k=6 clústeres de k-means, separados y sin solapamiento.
Se distinguen 6 grupos de pequeño tamaño, destacando un punto aislado en la parte superior que forma un clúster individual y otros grupos muy compactos. Esta configuración podría sugerir que el número de clústeres (k=6) podría ser muy alto para la cantidad de puntos graficados, o bien que las sondas tienen perfiles de expresión muy divergentes entre sí. 

#### Clúster jerárquico

Hay una amplia gama de enfoques de agrupamiento jerárquico. He tenido buena suerte con el método de Ward que se describe a continuación.

**Distancia euclidiana**

**Datos:** estandarizados por sonda.  

**Método de enlace:** Ward.D2.

1.- Distancia euclidiana entre muestras:

```
d_samples <- dist(samples_mat, method = "euclidean")
```

2.- Clustering jerárquico:

```
hc_samples <- hclust(d_samples, method = "ward.D2")
```

3.- Dendrograma final con rectángulos (k = 6):

```
plot(hc_samples,
      main = "Clustering jerárquico de muestras\n(Euclidiana + Ward.D2)",
      xlab = "",
      sub = "",
      hang = -1,
      cex = 0.9)
 rect.hclust(hc_samples, k = 6, border = "red")
```

4.- Distancia euclidiana entre muestras:

```
d <- dist(t(samples_mat), method = "euclidean") # distance matrix
fit <- hclust(d, method="ward.D")

 png(file.path(outdir, "hclust_samples.png"), width=600, heigh=500)
   plot(fit, hang = -1, cex = 0.8) # display dendogram
dev.off()
```

<img width="600" height="500" alt="hclust_samples" src="https://github.com/user-attachments/assets/40d3df1c-4abc-40c4-a2ac-779516fadfcc" />

*Figura 7:* Este gráfico corresponde a un dendrograma de agrupamiento jerárquico, el cual agrupa sondas según la similitud de sus perfiles de expresión.
A una altura cercana a 25–30 se distinguen 3 grandes clústeres principales separados, el salto más alto se observa cerca de 40, lo que divide el conjunto en 2 grandes ramas.
Dentro de cada rama principal existen subgrupos más compactos a alturas menores (< 15), el eje X corresponde a las sondas individuales del microarray ordenadas según su similitud por el algoritmo de agrupamiento jerárquico.

groups <- cutree(fit, k=6) # cut tree into 6 clusters
groups

<img width="550" height="541" alt="Evidencia 4" src="https://github.com/user-attachments/assets/81f00990-87ed-47bd-9100-6875f404e91b" />

*Figura 8:* Resultado gráfico al aplicar el código propuesto. Cada etiqueta "ILMN_" es una sonda del microarray y el número que aparece debajo (1 a 6) es el clúster al que fue asignada al cortar el dendrograma en k = 6 grupos.   

### Conclusiones

El filtrado DE (FDR ≤ 0.19) reduce de 2214 a 111 sondas en 16 muestras, y el criterio del codo (WSS) es ambiguo, no obstante se decidió usar k=6.

En base a los resultados expuestos, se sugiere que ese valor de k es muy alto para los datos que se trabajan.
Los clusplots muestran separación parcial en muestras (posible sobresegmentación) y grupos pequeños/aislados en sondas, aunque el agrupamiento jerárquico se ejecutó con distancia euclidiana en ambos ejes y no con correlación de Pearson en sondas.
Una posible medida para mejorar los resultados obtenidos podría ser proponer un k menor con métricas complementarias y recalcular el dendrograma de sondas con la distancia solicitada. 
