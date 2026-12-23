# Tarea 2.2

### Unidad 2

#### Bioinformática e investigación reproducible para análisis genómicos

**Fecha: 07 de octubre de 2026**

**Autora: Ana Ramírez Rivas**

*Consulta el [manual de VCFtools](https://vcftools.github.io/man_latest.html) y escribe un script que responda lo siguiente para el archivo `GATK_ChGdb_recalibrated.autosomes.12262013.snps.known.vcf` **sin copiarlo a su directorio**:*

1. *¿Cuántos individuos y variantes (SNPs) tiene el archivo?*
   
   Para calcular el número de individuos se utiliza el siguiente código:
   
   ```
   grep "^#CHROM" /datos/compartido/ChileGenomico/GATK_ChGdb_recalibrated.autosomes.12262013.snps.known.vcf | awk '{print NF-9}'
   ```
   
   N° de individuos= 18.
   
   Para calcular el número de variantes (SNP's) se utiliza el siguiente código:
   
   ```
   zcat /datos/compartido/ChileGenomico/GATK_ChGdb_recalibrated.autosomes.12262013.snps.known.vcf.gz | grep -v -c "^#"
   ```
   
   N° de variantes= 4450360.
   
   <img width="644" height="146" alt="Evidencia 1 tarea 2 2" src="https://github.com/user-attachments/assets/b4eb441b-41ba-4846-8cdd-1b9e49b4ab13" />
   
   *Figura 1:* Resultado obtenido al aplicar los códigos propuestos para calcular el n° de individuos y variantes en el archivo.

2. *¿Cuántos sitios del archivo no tienen datos perdidos?*
   
   Para esto se utiliza el comando `vcftools --vcf` el cual se incluye en el código:
   
   ```
   vcftools --gzvcf /datos/compartido/ChileGenomico/GATK_ChGdb_recalibrated.autosomes.12262013.snps.known.vcf.gz --max-missing 1.0 --out results/missing_site
   ```
   
   N° de sitios que no tienen datos perdidos: 382.626.
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-21-27-28-image.png)
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-21-26-29-image.png)
   
   *Figura 2:* Resultado obtenido al aplicar el comando `vcftools --vcf` para calcular el n° de sitios que no tienen datos perdidos en el archivo.

3. *Genera un archivo en tu carpeta de trabajo `Prac_Uni5/data` que contenga solo SNPs en una ventana de 2Mb en cualquier cromosoma. Nombra el archivo`CLG_Chr<X>_<Start>-<End>Mb.vcf` donde es número del cromosoma, es el inicio de la ventana genómica y es el final en megabases.*
   
   Se elige el cromosoma 1, el inicio será 20 y el final será 22 Mb.
   
   Se utiliza el siguiente código:
   
   ```
   vcftools --gzvcf /datos/compartido/ChileGenomico/GATK_ChGdb_recalibrated.autosomes.12262013.snps.known.vcf --chr 1 --from-bp 20000000 --to-bp 22000000 --recode -c  > ./data/CLG_Chr1_20-24Mb.vcf
   ```
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-21-44-13-image.png)
   
   *Figura 3:* Se muestra el archivo creado dentro de la carpeta `data` en el directorio personal.

4. *Reporta cuántas variantes tienen el archivo generado.*
   
   Se utiliza el siguiente código:
   
   ```
   vcftools --gzvcf CLG_Chr1_20-22Mb.vcf
   ```
   
   N° de variantes en el archivo generado: 2.933.
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-22-01-00-image.png)
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-22-03-16-image.png)
   
   *Figura 4:* Se muestra el resultado al aplicar el código propuesto para calcular el n° de variantes en el archivo creado previamente.

5. *Reporta la cobertura promedio para todos los individuos del set de datos*.
   
   Para esto se utiliza el comando `vcftools --depth` el cual se incluye en el código:
   
   ```
   vcftools --gzvcf CLG_Chr1_20-22Mb.vcf --depth
   ```
   
   Al aplicar el comando `vcftools --depth` se genera el siguiente output:
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-22-20-35-image.png)
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-22-21-54-Evidencia%205.2%20tarea%202.2.png)
   
   *Figura 5:* Se muestra el output generado, para reportar la cobertura promedio para todos los individuos del set de datos, al aplicar el código propuesto.

6. *Calcula la frecuencia de cada alelo para todos los individuos dentro del archivo y guarda el resultado en un archivo*
   
   Para esto se utiliza el comando `vcftools --freq` el cual se incluye en el código:
   
   ```
   vcftools --vcf ./data/CLG_Chr1_20-22Mb.vcf --freq --out ./data/CLG_Chr1_20-22Mb_frec.frq
   ```
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-22-31-51-image.png)
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-22-28-36-image.png)
   
   *Figura 6:* Se muestra el output generado, para reportar la frecuencia de cada alelo para todos los individuos dentro del archivo, al aplicar el código propuesto.

7. *Filtra el archivo de frecuencias para solo incluir variantes bialélicas (tip: awk puede ser útil para realizar esta tarea, tip2: puedes usar bcftools para filtrar variantes con más de dos alelos antes de calcular las frecuencias)*
   
   Se utilizó el siguiente código:
   
   ```
   awk '$3 == 2' ./data/CLG_Chr1_20-22Mb_frec.frq.frq > ./data/CLG_Chr1_20-22Mb_frec_bialelicas.frq
   ```
   
   Al utilizar el comando `wc -l` con el archivo generado `CLG_Chr1_20-22Mb_frec_bialelicas.frq`, se puede saber el n° de variantes bialélicas resultantes: 2933
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-22-42-53-image.png)
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-22-47-55-image.png)
   
   *Figura 7:* Se muestra el output generado, al filtrar para obtener variantes bialélicas en el archivo de frecuencia, al aplicar el código propuesto.

8. *Llama a un script escrito en lenguaje R que lee el archivo de frecuencias de variantes bialélicas y guarda un histograma con el espectro de MAF para las variantes bialélicas*

9. *¿Cuántos sitios tienen una frecuencia del alelo menor <0.05?*
   
   Se utilizó el siguiente código:
   
   ```
   vcftools --gzvcf CLG_Chr1_20-22Mb.vcf --maf 0.05 --out maf_filter
   ```
   
   Inicialmente, se tenían 2.933 variantes reportadas, luego de aplicar el filtro se reportan 2.441, por lo cual el n° de sitios que tienen una frecuencia del alelo menor <0.05 es **492**.
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-23-01-04-image.png)
   
   ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-22-58-17-image.png)
   
   *Figura 9:* Resultado al aplicar el filtro `--maf 0.05` en el archivo creado.

10. *Calcula la heterocigosidad de cada individuo.*
    
    Se utilizó el siguiente código:
    
    ```
    vcftools --gzvcf CLG_Chr1_20-22Mb.vcf --het --out CLG_Chr1_20-22Mb_het
    ```
    
    ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-23-09-09-image.png)
    
    ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-23-08-28-image.png)
    
    *Figura 10:* Se muestra el output generado al utilizar el comando `--het` en el archivo, al aplicar el código propuesto.

11. *Calcula la diversidad nucleotídica por sitio.*
    
    Se utilizó el siguiente código:
    
    ```
    vcftools --vcf CLG_Chr1_20-22Mb.vcf --site-pi --out nucleotide_diversity
    ```
    
    ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-23-18-57-image.png)
    
    ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-23-14-41-image.png)
    
    *Figura 11:* Se muestra el output generado al aplicar el código propuesto, para calcular la diversidad nucleotídica por sitio.

12. *Filtra los sitios que tengan una frecuencia del alelo menor <0.05*
    
    Se utiliza el siguiente código:
    
    ```
    vcftools --vcf CLG_Chr1_20-22Mb.vcf --maf 0.05 --recode --out CLG_Chr1_20-22Mb_maf
    ```
    
    Con este código se generaron 2 archivos: 1) Nuevo archivo filtrado: `CLG_Chr1_20-22Mb.recode.vcf` 2) Archivo log con información del proceso: `CLG_Chr1_20-22Mb_maf.log`
    
    ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-23-39-03-image.png)
    
    ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-23-39-51-image.png)
    
    *Figura 12:* Creación de archivos al aplicar el código propuesto para filtrar los sitios que tengan una frecuencia del alelo menor <0.05.

13. Convierte el archivo `wolves_maf05.vcf` a formato plink.
    
    Se utilizó el siguiente código:
    
    ```
    plink --vcf CLG_Chr1_20-22Mb_maf.recode.vcf --make-bed --double-id --out maf_menor_005
    ```
    
    ![](C:\Users\cosit\AppData\Roaming\marktext\images\2026-10-09-23-45-49-image.png)
    
    *Figura 13:* Se muestran los archivos .bed, .bim y .fam creados luego de aplicar el código propuesto.

#### Conclusiones:

* En relación al archivo `GATK_ChGdb_recalibrated.autosomes.12262013.snps.known.vcf` , solo 382,626 no tienen datos perdidos, lo que podría indicar que la gran mayoría de las variantes en el conjunto genómico original presentan datos faltantes en al menos un individuo.

* Al trabajar la región genómica elegida Cromosoma 1: 20–22 Mb, se podría decir que:
  
  * Se obtuvieron 2,933 SNPs.
  
  * Las 2,933 variantes presentes en esta ventana corresponden a variantes bialélicas.
  
  * Un total de 492 sitios (aproximadamente el 16.8%) presentan una frecuencia del alelo menor inferior a 0.05, quedando **2,441 variantes** tras filtrar las variantes de baja frecuencia.
  
  Además, al utilizar diversos comandos explicados en el manual de VCFtools fue posible realizar la tarea.
  
  - Evaluar la profundidad de cobertura promedio por individuo (`--depth`), la heterocigosidad (`--het`) y la diversidad nucleotídica por sitio (`--site-pi`)
