# Tarea 2.3

### Unidad 2

#### Bioinformática e investigación reproducible para análisis genómicos

**Fecha: 20 de octubre de 2026**

**Autora: Ana Ramírez Rivas**



***Parte 1: Análisis del control de calidad***

*Paso 1: Datos perdidos*

*Responda las siguientes preguntas:*

1. *¿Cómo se llaman los archivos que contienen las tasas de datos perdidos por SNP y por muestra?*
   
   Se llaman `.imiss` (por individuo) o `.lmiss` (por locus/SNP). Como no se le entregó ningún archivo de destino, los archivos que se generan se llamarán `plink.imiss` y `plink.lmiss`.
2. *¿Cuántas variantes se eliminaron por tener una tasa de datos perdidos mayor a 0.2?*
   
   Se utilizó el siguiente código:
   
   ```
   plink --bfile $C/chilean_all48_hg19 --geno 0.2 --make-bed --out chilean_all48_hg19_2
   plink --bfile chilean_all48_hg19_2 --mind 0.2 --make-bed --out chilean_all48_hg19_3
   ```
   
   Resultado de la ejecución:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-20-20-59-47-image.png)
   
   Considerando que inicialmente se tenían 813.366, se eliminaron 4.680 variantes por datos perdidos.
3. *¿Cuántos individuos tenían una tasa de datos perdidos mayor a 0.02?*
   
   Para este segundo filtrado se utilizó el siguiente código:
   
   ```
   plink --bfile chilean_all48_hg19_3 --geno 0.02 --make-bed --out chilean_all48_hg19_4
   plink --bfile chilean_all48_hg19_4 --mind 0.02 --make-bed --out chilean_all48_hg19_5
   ```
   
   Resultado de la ejecución:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-20-21-03-10-image.png)
   
   En base a ello se podría decir que al mantenerse los 48 individuos iniciales, no hubo individuos eliminados por pérdida de datos al aplicar el filtrado.
4. *Basados en los histogramas y en sus cálculos, ¿qué valores umbrales de datos perdidos para muestras y SNPs sugeriría?*
   
   Considerando los resultados anteriormente expuestos, se podría decir que 0,02 es un buen umbral para ser usado, esto debido a que permite eliminar un número importante de variantes con datos perdidos sin llegar a descartar a ningún individuo.

*Paso 2: Revisar discrepancias*

1. *¿Cuántos individuos fueron eliminados por discrepancia de sexo?*
   
   Se utilizó el siguiente código:
   
   ```
   plink --bfile chilean_all48_hg19_5 --remove sex_discrepancy.txt --make-bed --out chilean_all48_hg19_6 
   ```
   
   Resultado de la ejecución:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-20-21-13-56-image.png)
   
   Se eliminaron 3 individuos por discrepancia de sexo.
2. *¿Qué riesgo(s) se corre(n) si no se eliminaran?*
   
   Se contemplan diversos riesgos, entre los que se encuentran:
   * Poca confiabilidad de los datos: El sexo es un dato que no debería contener errores para asegurar un primer filtro de calidad de los datos, las incongruencias podrían sugerir que el dato fue registrado de manera erronea. En caso de no ser eliminados, se puede contaminar la muestra.
   
   * Ruido o falsos resultados en los análisis.
   
   * Problemas en la imputación y análisis por cromosoma.

*Paso 3: Filtrado de SNP's*

1. *¿Cuál es el nombre del primer conjunto de datos que solo contiene SNPs en autosomas?*
   
   En este caso quedan guardados en el archivo `snp_1_22.txt` que contiene unicamente los SNPs autosomales. Posteriormente, son extraídos y quedan guardados en el archivo `chilean_all48_hg19_7.bim`.
2. *¿Cuántos SNPs se encontraban en cromosomas sexuales?*
   
   Se utilizó el siguiente código:
   
   ```
   plink --bfile chilean_all48_hg19_6 --extract snp_1_22.txt --make-bed --out chilean_all48_hg19_7
   ```
   
   Resultado de la ejecución:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-20-21-46-30-image.png)
   
   Considerando que luego del filtrado de variantes en cromosomas sexuales, quedan 557.922 variantes autosomales, el restante,  16.702 SNP's, corresponden a SNP's en cromosomas sexuales
3. *¿Como calcularía el número de cromosomas que porta cada uno de los alelos para cada SNP?*
   
   Se podrían producir frecuencias por SNP, a partir de estas se podrían hacer los conteos de cromosomas.

*Paso 4: Borrar SNPs por filtro de HWE*

1. *¿Cuál es el nombre del archivo con los resultados de la prueba de HWE?*
   
   Corresponde al archivo `plink.hwe`, el cual se genera después de ejecutar el siguiente código:
   
   ```
   plink --bfile chilean_all48_hg19_8 --hardy
   ```
2. *¿Basándose en la distribución de los valores de p, le parece el umbral usado razonable o propondría otro valor?*
   
   En este caso gran parte de los SNP's tienen valores de *p* de 0,0 - 0,8, lo que indica que se distribuyen de forma homogénea, por lo tanto, fuertes desviaciones del equilibrio de Hardy-Weinberg. El umbral utilizado en este caso es adecuado pues permite eliminar solo SNP's con desviaciones extremas.

*Paso 5: Eliminar parentescos desconocidos*

1. *¿Cuántos SNPs en aparente equilibrio de ligamiento se encontraron?*
   
   Se utilizó el siguiente código:
   
   ```
   plink --bfile chilean_all48_hg19_9 --exclude $T/inversion.txt --range --indep-pairwise 50 5 0.2 --out indepSNP
   ```
   
   Resultado de la ejecución:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-20-22-12-27-image.png)
   
   346.968 variantes estaban en LD, por lo tanto, 103.214 SNP's se encuentran en equilibrio de ligamiento.
2. *¿Cuántos SNPs se eliminaron por estar en regiones de inversiones conocidas?*
   
   Del código anterior, la sección con la flag `--range` señala directamente lo siguiente:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-20-22-16-55-image.png)
   
   Por lo tanto, 7.915 variantes fueron eliminadas de regiones conocidas.
3. *¿Cuántos individuos quedaron luego del filtro de parentesco?*
   
   Inicialmente se aplica un primer filtro (mediante pi_hat >0.2) con el siguiente código:
   
   ```
   plink --bfile chilean_all48_hg19_9 --extract indepSNP.prune.in --genome --min 0.2 --out pihat_min0.2
   ```
   
   Resultado de la ejecución:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-20-22-23-37-image.png)
   
   De lo obtenido anteriormente se analizarán individuos que generan problemas de parentesco para elimiarlos con el código:
   
   ```
   plink -bfile chilean_all48_hg19_9 -remove to_romeve_by_relatedness.txt -make-bed --out chilean_all48_hg19_10
   ```
   
   Se eliminaron 3 individuos: `ARI001`, `ARI021` y `ARI018`.
4. *¿Cuál fue el mayor coeficiente de parentesco efectivamente aceptado?*
   
   Al visualizar el archivo con el código `less pihat_min0.2.genome`, se observa lo siguiente:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-20-22-28-47-image.png)
   
   Con esta información es posible decir que el mayor coeficiente de parentesco efectivamente aceptado es entre `ARI008` y `ARI0019` (0.2005).

***Parte 3: Análisis de estructura poblacional***

*Paso 3: Graficar resultados de MDS*

1. *En R, genere gráficos similares para las combinaciones Component 2 vs 3 y 3 vs 4. ¿Qué puede concluir de estos gráficos?*
   
   *Component 2 vs 3*
   
   ![](https://github.com/seJorquera/Tareas_BioinfRepro2025_SJA/raw/main/Unidad2/Tarea2.2/figures/MDS2.png)
   
   De esta figura se puede decir que el componente 3 captura de forma específica la variación genética propia de las poblaciones nativas americanas (Mapuche y Aymara), separándolas de las poblaciones de referencia mundiales. A su vez, la distribución en diagonal de AMR refleja un gradiente claro de mezcla genómica entre el componente nativo americano y el componente europeo.
   
   
   
   *Component 3 vs 4*
   
   ![MDS3.png](https://github.com/seJorquera/Tareas_BioinfRepro2025_SJA/blob/main/Unidad2/Tarea2.2/figures/MDS3.png?raw=true)

De esta figura se puede decir que mientras que el componente 3 sigue distinguiendo con claridad la ancestría nativa americana de las referencias globales, el Componente 4 revela una heterogeneidad o subestructura interna importante dentro del panel de referencia europeo (EUR) que no era tan evidente en las dimensiones anteriores.

*Paso 4: Realizar un análisis de ancestría*

1. *¿Cuántos SNPs quedaron luego del filtro?*
   
   Se aplicó el siguiente código: 
   
   ```
   plink --bfile MDS_merge --extract indepSNP.prune.in --make-bed --out MDS_merge_r2_lt_0.2
   ```
   
   Resultado de la ejecución:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-20-23-04-42-image.png)
   
   Como resultado quedaron 70.534 variantes y 671 personas pasaron el filtro.
2. *ADMIXTURE asume que los individuos no están emparentados. Sin embargo, no realizamos ningún filtro. ¿Por qué?*
   
   Podría explicarse porque ADMIXTURE mantiene el conjunto de datos sin filtrar, pues asume independencia entre los individuos (que no estan emparentados). El algoritmo de máxima verosimilitud es robusto a pequeñas dependencias debidas a parentesco, considerando que siempre los datos estén en bajo LD y no contengan duplicados o gemelos.

*Paso 5: Genere gráficos de sus resultados*

1. *Interprete la figura de ADMIXTURE y compare los resultados distintos K.*
   
   Los gráficos muestran la proporción de ancestría individual para diferentes grupos (AFR, EUR, ASN, AMR, AYM y MAP). Cada barra vertical representa a un individuo y los distintos colores indican los componentes ancestrales inferidos por el modelo.
   - K = 3: Este modelo divide la variación genética global en tres componentes principales (representados con los colores rojo, verde y celeste). Las poblaciones continentales AFR, EUR y ASN muestran una alta homogeneidad en sus bloques respectivos, mientras que los grupos americanos (AMR, AYM, MAP) muestran un perfil admixado compuesto por estos componentes.
   
   - K = 4: En este modelo se incorpora un cuarto componente (representado con color anaranjado) que aparece de forma muy marcada en los grupos americanos de la derecha (AMR, AYM, MAP), lo que permite señalar una señal de ancestría nativa o específica de estas poblaciones que no se distinguía con claridad en el modelo anterior.
   
   - K = 5: En este modelo se adiciona un quinto componente (representado con color morado) que subdivide una sección del grupo asiático (ASN), revelando una subestructura interna o divergencia adicional dentro de dicha región.
   
   - K = 6: En este modelo se añade un sexto componente (representado con color rosado) que fragmenta aún más el bloque del grupo asiático (ASN), y se observa la presencia del componente morado afectando a una porción del grupo africano (AFR), lo cual puede reflejar una mayor resolución de subpoblaciones o quizás un inicio de sobrefragmentación estadística del modelo.
2. Utilice un comando de Unix para extraer los valores de error de cross-validación a partir de los archivos log.
   
   Podría utilizar el comando `grep` en el siguiente código:
   
   `grep -H "CV error" MDS_merge_r2_lt_0.2.K*.log``

### Conclusiones

**Sección control de calidad**

- Filtros de calidad de variantes e individuos:
  
  - El filtrado inicial de datos perdidos (`--geno 0.2`) eliminó 4.680 variantes de un total original de 813.366.
  
  - El filtro posterior más estricto (`--mind 0.02` / `--geno 0.02`) conservó a los 48 individuos originales, lo que hace posible afirmar que un umbral de 0,02 es bastante bueno para filtrar variabilidad de baja calidad sin perder individuos.

- Discrepancia de sexo: Se identificaron y eliminaron 3 individuos por presentar inconsistencias en la asignación de sexo genotípico. Este paso es crítico para evitar contaminación de muestras, falsos positivos y sesgos en el análisis de cromosomas sexuales.

- Definición del set de datos: Se aislaron 557.922 SNPs autosómicos luego de descartar 16.702 SNPs ubicados en cromosomas sexuales.

**Sección de Control de estructura y parentesco**

- Equilibrio de ligamiento (LD) e inversiones:
  
  - Se identificaron 103.214 SNPs en equilibrio de ligamiento y 346.968 en desequilibrio de ligamiento.
  
  - Se descartaron 7.915 variantes localizadas en regiones de inversión cromosómica conocidas.

- Control de relaciones familiares:
  
  - Se identificaron pares de individuos emparentados y se descartaron 3 muestras (`ARI001`, `ARI021` y `ARI018`) por coeficientes de parentesco altos  (> 0.2).
  
  - El coeficiente de parentesco máximo que se aceptó en el conjunto final fue de 0.2005 (entre `ARI008` y `ARI019`).

**Sección de Análisis de estructura poblacional**

En conjunto, ambos gráficos de esta sección muestran que el componente 3 aísla de forma consistente la ancestría nativa americana (separando a los grupos Mapuche y Aymara junto con las muestras admixadas de las referencias globales), mientras que las componentes complementarias revelan dinámicas internas particulares: el componente 2 evidencia una clara clina de mestizaje entre el componente europeo y el nativo, y el componente 4 expone una heterogeneidad o subestructura interna dentro del panel de referencia europeo

**Sección de admixture:**

Al incrementar el parámetro K de 3 a 6, se observa la transición desde una diferenciación continental macroscópica hacia una resolución más fina y compleja, destacando la separación de componentes específicos en los grupos americanos (AMR, AYM, MAP) y la aparición de subdivisiones internas en las poblaciones asiáticas y africanas.
