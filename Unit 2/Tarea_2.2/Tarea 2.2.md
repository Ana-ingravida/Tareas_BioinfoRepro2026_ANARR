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
   
   <img width="649" height="226" alt="Evidencia 2 1tarea 2 2" src="https://github.com/user-attachments/assets/c46cbc1b-5629-40b6-9654-9ae1e5b0bdf7" />
   
   <img width="649" height="163" alt="Evidencia 2 2 tarea 2 2" src="https://github.com/user-attachments/assets/5c428ed0-f58a-4c80-a274-be135c873571" />
   
   *Figura 2:* Resultado obtenido al aplicar el comando `vcftools --vcf` para calcular el n° de sitios que no tienen datos perdidos en el archivo.

3. *Genera un archivo en tu carpeta de trabajo `Prac_Uni5/data` que contenga solo SNPs en una ventana de 2Mb en cualquier cromosoma. Nombra el archivo`CLG_Chr<X>_<Start>-<End>Mb.vcf` donde es número del cromosoma, es el inicio de la ventana genómica y es el final en megabases.*
   
   Se elige el cromosoma 1, el inicio será 20 y el final será 22 Mb.
   
   Se utiliza el siguiente código:
   
   ```
   vcftools --gzvcf /datos/compartido/ChileGenomico/GATK_ChGdb_recalibrated.autosomes.12262013.snps.known.vcf --chr 1 --from-bp 20000000 --to-bp 22000000 --recode -c  > ./data/CLG_Chr1_20-24Mb.vcf
   ```
   
   <img width="649" height="99" alt="Evidencia 3 tarea 2 2" src="https://github.com/user-attachments/assets/b6f0f27a-38b4-41b6-81ad-4f34622a87f1" />
   
   *Figura 3:* Se muestra el archivo creado dentro de la carpeta `data` en el directorio personal.

4. *Reporta cuántas variantes tienen el archivo generado.*
   
   Se utiliza el siguiente código:
   
   ```
   vcftools --gzvcf CLG_Chr1_20-22Mb.vcf
   ```
   
   N° de variantes en el archivo generado: 2.933.
   
   <img width="652" height="160" alt="Evidencia 4 1 tarea 2 2" src="https://github.com/user-attachments/assets/4d6f3fb2-7de7-4f68-ac3d-c65ecb6dd18b" />
   
   <img width="651" height="98" alt="Evidencia 4 2 tarea 2 2" src="https://github.com/user-attachments/assets/7a71ac7a-8d82-411c-aa16-fd7bbb06d7be" />
   
   *Figura 4:* Se muestra el resultado al aplicar el código propuesto para calcular el n° de variantes en el archivo creado previamente.

5. *Reporta la cobertura promedio para todos los individuos del set de datos*.
   
   Para esto se utiliza el comando `vcftools --depth` el cual se incluye en el código:
   
   ```
   vcftools --gzvcf CLG_Chr1_20-22Mb.vcf --depth
   ```
   
   Al aplicar el comando `vcftools --depth` se genera el siguiente output:
   
   <img width="652" height="178" alt="Evidencia 5 1 tarea 2 2" src="https://github.com/user-attachments/assets/4f0fee62-2dab-480f-bc40-8a766ae27ca6" />
   
   <img width="279" height="322" alt="Evidencia 5 2 tarea 2 2" src="https://github.com/user-attachments/assets/71b9c05c-7908-4e4a-8dd6-10f9c3f65011" />
   
   *Figura 5:* Se muestra el output generado, para reportar la cobertura promedio para todos los individuos del set de datos, al aplicar el código propuesto.

6. *Calcula la frecuencia de cada alelo para todos los individuos dentro del archivo y guarda el resultado en un archivo*
   
   Para esto se utiliza el comando `vcftools --freq` el cual se incluye en el código:
   
   ```
   vcftools --vcf ./data/CLG_Chr1_20-22Mb.vcf --freq --out ./data/CLG_Chr1_20-22Mb_frec.frq
   ```
   
   <img width="653" height="174" alt="Evidencia 6 1 tarea 2 2" src="https://github.com/user-attachments/assets/e7ad651f-a233-4b03-9754-a7d200732ea8" />
   
   <img width="667" height="355" alt="Evidencia 6 2 tarea 2 2" src="https://github.com/user-attachments/assets/2b620c53-4c7e-4554-bbf2-57dc3562fd37" />
   
   *Figura 6:* Se muestra el output generado, para reportar la frecuencia de cada alelo para todos los individuos dentro del archivo, al aplicar el código propuesto.

7. *Filtra el archivo de frecuencias para solo incluir variantes bialélicas (tip: awk puede ser útil para realizar esta tarea, tip2: puedes usar bcftools para filtrar variantes con más de dos alelos antes de calcular las frecuencias)*
   
   Se utilizó el siguiente código:
   
   ```
   awk '$3 == 2' ./data/CLG_Chr1_20-22Mb_frec.frq.frq > ./data/CLG_Chr1_20-22Mb_frec_bialelicas.frq
   ```
   
   Al utilizar el comando `wc -l` con el archivo generado `CLG_Chr1_20-22Mb_frec_bialelicas.frq`, se puede saber el n° de variantes bialélicas resultantes: 2933
   
   <img width="650" height="405" alt="Evidencia 7 1 tarea 2 2" src="https://github.com/user-attachments/assets/b67eeca0-a7f5-44d3-8557-e97b92344b11" />
   
   <img width="650" height="49" alt="Evidencia 7 2 tarea 2 2" src="https://github.com/user-attachments/assets/28022d62-151d-47ff-ab28-0d0847df2e0d" />
   
   *Figura 7:* Se muestra el output generado, al filtrar para obtener variantes bialélicas en el archivo de frecuencia, al aplicar el código propuesto.

8. *Llama a un script escrito en lenguaje R que lee el archivo de frecuencias de variantes bialélicas y guarda un histograma con el espectro de MAF para las variantes bialélicas*

9. *¿Cuántos sitios tienen una frecuencia del alelo menor <0.05?*
   
   Se utilizó el siguiente código:
   
   ```
   vcftools --gzvcf CLG_Chr1_20-22Mb.vcf --maf 0.05 --out maf_filter
   ```
   
   Inicialmente, se tenían 2.933 variantes reportadas, luego de aplicar el filtro se reportan 2.441, por lo cual el n° de sitios que tienen una frecuencia del alelo menor <0.05 es **492**.
   
   <img width="650" height="191" alt="Evidencia 9 1 tarea 2 2" src="https://github.com/user-attachments/assets/16b980f1-3883-4447-b8ff-e7fba3694dc6" />
   
   <img width="461" height="50" alt="Evidencia 9 2 tarea 2 2" src="https://github.com/user-attachments/assets/64241341-99c4-4e0f-9a5d-57048530ad80" />
   
   *Figura 9:* Resultado al aplicar el filtro `--maf 0.05` en el archivo creado.

10. *Calcula la heterocigosidad de cada individuo.*
    
    Se utilizó el siguiente código:
    
    ```
    vcftools --gzvcf CLG_Chr1_20-22Mb.vcf --het --out CLG_Chr1_20-22Mb_het
    ```
    
    <img width="661" height="165" alt="Evidencia 10 1 tarea 2 2" src="https://github.com/user-attachments/assets/7dda9c79-b1ab-4940-8c8b-9c59964dd4a4" />
    
    <img width="412" height="324" alt="Evidencia 10 2 tarea 2 2" src="https://github.com/user-attachments/assets/e5b584c6-1854-48c9-942e-7401d9002902" />
    
    *Figura 10:* Se muestra el output generado al utilizar el comando `--het` en el archivo, al aplicar el código propuesto.

11. *Calcula la diversidad nucleotídica por sitio.*
    
    Se utilizó el siguiente código:
    
    ```
    vcftools --vcf CLG_Chr1_20-22Mb.vcf --site-pi --out nucleotide_diversity
    ```
    
    <img width="653" height="165" alt="Evidencia 11 1 tarea 2 2" src="https://github.com/user-attachments/assets/170fb323-de37-4dc5-afbf-d0a71e830cec" />
    
    <img width="325" height="373" alt="Evidencia 11 2 tarea 2 2" src="https://github.com/user-attachments/assets/116f5fea-877d-4924-a9b3-c083f8225e41" />
    
    *Figura 11:* Se muestra el output generado al aplicar el código propuesto, para calcular la diversidad nucleotídica por sitio.

12. *Filtra los sitios que tengan una frecuencia del alelo menor <0.05*
    
    Se utiliza el siguiente código:
    
    ```
    vcftools --vcf CLG_Chr1_20-22Mb.vcf --maf 0.05 --recode --out CLG_Chr1_20-22Mb_maf
    ```
    
    Con este código se generaron 2 archivos: 1) Nuevo archivo filtrado: `CLG_Chr1_20-22Mb.recode.vcf` 2) Archivo log con información del proceso: `CLG_Chr1_20-22Mb_maf.log`
    
    <img width="654" height="187" alt="Evidencia 12 1 tarea 2 2" src="https://github.com/user-attachments/assets/b5bb0d13-be02-489f-8daa-0cf8ec7b3e27" />
    
    <img width="573" height="178" alt="Evidencia 12 2 tarea 2 2" src="https://github.com/user-attachments/assets/97002f6e-6fc6-4526-a8a0-9e2df2e37770" />
    
    *Figura 12:* Creación de archivos al aplicar el código propuesto para filtrar los sitios que tengan una frecuencia del alelo menor <0.05.

13. Convierte el archivo `wolves_maf05.vcf` a formato plink.
    
    Se utilizó el siguiente código:
    
    ```
    plink --vcf CLG_Chr1_20-22Mb_maf.recode.vcf --make-bed --double-id --out maf_menor_005
    ```
    
    <img width="653" height="593" alt="Evidencia 13 tarea 2 2" src="https://github.com/user-attachments/assets/10a13436-a14d-4c82-a7e7-a11f90a3c901" />
    
    *Figura 13:* Se muestran los archivos .bed, .bim y .fam creados luego de aplicar el código propuesto.

#### Conclusiones:

* En relación al archivo `GATK_ChGdb_recalibrated.autosomes.12262013.snps.known.vcf` , solo 382,626 no tienen datos perdidos, lo que podría indicar que la gran mayoría de las variantes en el conjunto genómico original presentan datos faltantes en al menos un individuo.

* Al trabajar la región genómica elegida Cromosoma 1: 20–22 Mb, se podría decir que:
  
  * Se obtuvieron 2,933 SNPs.
  
  * Las 2,933 variantes presentes en esta ventana corresponden a variantes bialélicas.
  
  * Un total de 492 sitios (aproximadamente el 16.8%) presentan una frecuencia del alelo menor inferior a 0.05, quedando **2,441 variantes** tras filtrar las variantes de baja frecuencia.
  
  Además, al utilizar diversos comandos explicados en el manual de VCFtools fue posible realizar la tarea.
  
  - Evaluar la profundidad de cobertura promedio por individuo (`--depth`), la heterocigosidad (`--het`) y la diversidad nucleotídica por sitio (`--site-pi`)
