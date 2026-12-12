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
   
   <img width="491" height="76" alt="Evidencia 1, parte 1" src="https://github.com/user-attachments/assets/ea010554-2731-4318-a3f3-d17b20b63d9f" />
   
   Considerando que inicialmente se tenían 813.366, se eliminaron 4.680 variantes por datos perdidos.
3. *¿Cuántos individuos tenían una tasa de datos perdidos mayor a 0.02?*
   
   Para este segundo filtrado se utilizó el siguiente código:
   
   ```
   plink --bfile chilean_all48_hg19_3 --geno 0.02 --make-bed --out chilean_all48_hg19_4
   plink --bfile chilean_all48_hg19_4 --mind 0.02 --make-bed --out chilean_all48_hg19_5
   ```
   
   Resultado de la ejecución:
   
   <img width="550" height="188" alt="Evidencia 2, parte 1" src="https://github.com/user-attachments/assets/a7420fea-a08a-4733-b850-2effc47e1c29" />
   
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
   
   <img width="540" height="160" alt="Evidencia 1, Parte 2" src="https://github.com/user-attachments/assets/161eb3b8-1453-45b3-b505-37a1f02cfc4a" />
   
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
   
   <img width="484" height="144" alt="Evidencia 1, PArte 3" src="https://github.com/user-attachments/assets/06a65e78-1f0f-47ca-b57b-402ad27593b9" />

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
   
   <img width="476" height="115" alt="Evidencia 1, PARte 5" src="https://github.com/user-attachments/assets/eb3eed19-ff89-47a6-a664-bd36778513f0" />
   
   346.968 variantes estaban en LD, por lo tanto, 103.214 SNP's se encuentran en equilibrio de ligamiento.
2. *¿Cuántos SNPs se eliminaron por estar en regiones de inversiones conocidas?*
   
   Del código anterior, la sección con la flag `--range` señala directamente lo siguiente:
   
   <img width="461" height="87" alt="Evidencia 2, PARte 5" src="https://github.com/user-attachments/assets/b90c5816-38e9-4394-b8cb-5263cced79ef" />

   
   Por lo tanto, 7.915 variantes fueron eliminadas de regiones conocidas.
3. *¿Cuántos individuos quedaron luego del filtro de parentesco?*
   
   Inicialmente se aplica un primer filtro (mediante pi_hat >0.2) con el siguiente código:
   
   ```
   plink --bfile chilean_all48_hg19_9 --extract indepSNP.prune.in --genome --min 0.2 --out pihat_min0.2
   ```
   
   Resultado de la ejecución:
   
   <img width="488" height="128" alt="Evidencia 3, PARte 5" src="https://github.com/user-attachments/assets/4bb73364-a767-4111-90a2-c6ffeb08eeaf" />
   
   De lo obtenido anteriormente se analizarán individuos que generan problemas de parentesco para elimiarlos con el código:
   
   ```
   plink -bfile chilean_all48_hg19_9 -remove to_romeve_by_relatedness.txt -make-bed --out chilean_all48_hg19_10
   ```
   
   Se eliminaron 3 individuos: `ARI001`, `ARI021` y `ARI018`.
4. *¿Cuál fue el mayor coeficiente de parentesco efectivamente aceptado?*
   
   Al visualizar el archivo con el código `less pihat_min0.2.genome`, se observa lo siguiente:
   
   <img width="766" height="708" alt="Evidencia 4, PARte 5" src="https://github.com/user-attachments/assets/d32dc0b9-6e4e-4ef9-8f06-73b1a0de25fe" />
   
   Con esta información es posible decir que el mayor coeficiente de parentesco efectivamente aceptado es entre `ARI008` y `ARI0019` (0.2005).

***Parte 3: Análisis de estructura poblacional***

*Paso 3: Graficar resultados de MDS*

1. *En R, genere gráficos similares para las combinaciones Component 2 vs 3 y 3 vs 4. ¿Qué puede concluir de estos gráficos?*
   
   *Component 2 vs 3*
   
   <img width="623" height="620" alt="Componente 2 y 3" src="https://github.com/user-attachments/assets/ec50713c-340b-4a81-8930-3e9d395214ec" />
   
   De esta figura se puede decir que el componente 3 captura de forma específica la variación genética propia de las poblaciones nativas americanas (Mapuche y Aymara), separándolas de las poblaciones de referencia mundiales. A su vez, la distribución en diagonal de AMR refleja un gradiente claro de mezcla genómica entre el componente nativo americano y el componente europeo.
   
   
   
   *Component 3 vs 4*
   
   <img width="648" height="637" alt="Componente 3 y 4" src="https://github.com/user-attachments/assets/2c6f04a1-1209-42ce-be5e-fb77947dfc41" />

De esta figura se puede decir que mientras que el componente 3 sigue distinguiendo con claridad la ancestría nativa americana de las referencias globales, el Componente 4 revela una heterogeneidad o subestructura interna importante dentro del panel de referencia europeo (EUR) que no era tan evidente en las dimensiones anteriores.

*Paso 4: Realizar un análisis de ancestría*

1. *¿Cuántos SNPs quedaron luego del filtro?*
   
   Se aplicó el siguiente código: 
   
   ```
   plink --bfile MDS_merge --extract indepSNP.prune.in --make-bed --out MDS_merge_r2_lt_0.2
   ```
   
   Resultado de la ejecución:
   
   <img width="558" height="60" alt="Evidencia 1, parte 1 paso 4" src="https://github.com/user-attachments/assets/e4f7d598-b1b8-4c9a-8745-871c02acf449" />
   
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
