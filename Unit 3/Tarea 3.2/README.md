# Tarea 3.2

### Unidad 3- Práctica: genómica del cáncer de mama antes y después del tratamiento preoperatorio

#### Bioinformática e investigación reproducible para análisis genómicos

**Fecha: 04 de diciembre de 2026**

**Autora: Ana Ramírez Rivas**

Muestra de paciente elegida para trabajar: **PAC02**

*Pregunta 1.1 En la primera variante, ¿cuántas lecturas apoyan el alelo alternativo en el **tumor** y cuántas en el **normal**? ¿Por qué es importante que el normal tenga casi 0 lecturas alternativas?*

<img width="894" height="218" alt="Figura 0" src="https://github.com/user-attachments/assets/cb6334f0-d81f-4930-bb3e-83613caa9e25" />

*Figura 1:* Se muestra la información referente a la primera variante reportada en el archivo VCF tanto para la muestra normal como para la muestra de tumor.

-En el tumor 79 lecturas reportan el alelo de referencia de un total de 89 lecturas, por lo tanto 10 lecturas apoyan el alelo alternativo.

-En el normal 47 lecturas tienen el alelo de referencia de un total de 47 lecturas, por lo tanto 0 lecturas apoyan el alelo alternativo.

Es importante que el normal tenga 0 lecturas alternativas debido a que en este tipo de estudios (estudios pareados muestra tumor - muestra normal), la muestra normal actúa como una guía para confirmar que la mutación sea somática, es decir, exclusiva del tumor, y no germinal, es decir, heredada y presente en todas las células del paciente. En el caso de que el tejido normal tuviera un valor del 50 o 100% de lecturas alternativas, esto podría indicar una variante hereditaria sin relación directa con el desarrollo del cáncer.



*Pregunta 2.2 En la Fig. 2B, ¿qué pacientes muestran una persistencia por encima del ruido de fondo que definen las muestras con 0 % de tumor? ¿Por qué PAC05 es tan distinto?*

<img width="388" height="151" alt="Tabla 1" src="https://github.com/user-attachments/assets/f08bcc54-000f-4266-b2d5-acedeaa212da" />

*Tabla 1:* En esta tabla se muestra la persistencia de la cohorte, con estos datos se construye el panel B de la Figura 2, que se muestra a continuación.

<img width="1229" height="655" alt="Figura 2_Pac02  Persistencia clonal y límites de detección" src="https://github.com/user-attachments/assets/9945bf2a-c595-45ac-bc27-734312bcbba8" />

*Figura 2:* En este gráfico se muestran 3 paneles, los cuales corresponden a: A) Frecuencia Alélica de la Variante (VAF) en diagnóstico (D) y mastectomía (M), B) Persistencia y C) Potencia.

Las muestras con 0 % de pureza  son PAC02 (2,42%), PAC06 (1,78%) y PAC07 (7,44%), conociendo estos datos se podría decir que el ruido de fondo es de 7,44%.

Los pacientes que muestran una persistencia por encima del ruido de fondo que definen las muestras con 0% de tumor son PAC05 (53,49%) y PAC04 (9,21%), ya que superan el máximo ruido de fondo registrado en la cohorte (7,44%).

Al comparar al PAC05 con el PAC01 y el PAC04, a pesar de tener una pureza histológica similar (~4% de PAC05 en comparación con ~4,8% de PAC04 y 5,1% de PAC01), PAC05 tiene más de cuatro veces el número de variantes llamadas en la muestra quirúrgica (606) en comparación con PAC01 (142) y PAC04 (139); esto sugiere una carga mutacional mucho mayor que facilita el rescate de variantes.
También se podría decir que aunque se estimó un 3,97% de pureza en PAC05, la persistencia del 53,49% de las mutaciones del diagnóstico indica que la muestra podría haber tenido en realidad una fracción tumoral efectiva mucho más alta que la estimada visualmente por anatomía patológica.



*Pregunta 3.1 El umbral de TMB alto aprobado por la FDA para pembrolizumab, de forma agnóstica al tumor, es **≥ 10 mut/Mb** (medido con el panel FoundationOne CDx). ¿Alguno de estos tumores lo alcanza? ¿Por qué no es trivial comparar una TMB de WES con una de panel?*

<img width="301" height="136" alt="Tabla 2" src="https://github.com/user-attachments/assets/8d5fb1ca-6077-4448-9ea0-4e96cde2ec15" />

*Tabla 2:* En esta tabla se muestra el subtipo de cancer de mama (tumor) de cada paciente y consecuencias funcionales y carga mutacional (TMB).

Ninguno de estos tumores alcanza el umbral de TMB alto, ya que el valor más elevado de la cohorte es de 3,79 mut/Mb correspondiente a PAC05.

Los datos de la cohorte provienen de secuenciación de exoma completo (WES), mientras que el umbral de 10 mut/Mb de la FDA fue calibrado para un panel dirigido (FoundationOne CDx). Comparar ambas mediciones de forma directa no es trivial debido a que:

-Un panel dirigido captura aproximadamente 1 Mb enriquecido en genes frecuentemente mutados en cáncer (hotspots y genes driver), lo que tiende a inflar la estimación de TMB en comparación con el promedio de todo el exoma (de aproximadamente 50 Mb, reportado en la Tabla 2), que incluye genes passenger con menor tasa de mutación.

-El cálculo estándar en WES incluye variantes no sinónimas en regiones codificantes, mientras que paneles como FoundationOne CDx incluyen variantes sinónimas e intrónicas/no codificantes seleccionadas (y excluyen variantes driver conocidas para evitar sesgos de enriquecimiento), lo que altera tanto el numerador como el denominador.


*Pregunta 3.7 El WES captura ~1–2 % del genoma. ¿Por qué Manta detecta tan pocas SV en estos exomas, y qué tecnología usarías para caracterizarlas (WGS, lecturas largas)? Las fusiones de Arriba vienen del **ARN**: ¿qué evidencia mínima pedirías para considerar una fusión real y "accionable" (por ejemplo, NTRK)?*

<img width="168" height="156" alt="Tabla 3" src="https://github.com/user-attachments/assets/214924fe-dc09-4f2d-9e82-33895d67ca41" />

*Tabla 3:* En esta tabla se muestran las variantes estructurales identificadas en cada paciente (se consideran las muestras M, que corresponden a mastectomía y las muestras D, que corresponden a diagnóstico).

<img width="693" height="260" alt="Tabla 4 Pac02" src="https://github.com/user-attachments/assets/e5ed5c68-dbce-4ad4-9cc8-21da2d43dd62" />

*Tabla 4:* Esta tabla corresponde a un subconjunto filtrado (PAC02) del objeto fus (las fusiones génicas detectadas por Arriba, de la Tabla 3). 

Manta detecta muy pocas variantes estructurales en estos exomas debido a que al trabajar con WES se tienen las siguientes limitaciones:

-Los intrones son más largos que los exones, por lo cual es más probable que para la gran mayoría de las translocaciones, deleciones y duplicaciones el punto de corte ocurra dentro de intrones o regiones intergénicas. Como el WES solo captura ~1–2% del genoma, es decir, los exones, Manta no recibe lecturas que crucen el punto de unión (split reads) ni pares discordantes (discordant read pairs) alrededor de la ruptura.
-Las deleciones o duplicaciones pequeñas que ocurren dentro de un mismo exón pueden detectarse, pero las variantes estructurales que abarcan múltiples genes o cromosomas, suelen pasar desapercibidas a menos que el punto de corte caiga exactamente dentro de un exón capturado.

Para caracterizar este tipo de variantes usaría Secuenciación de genoma completo (WGS) de lecturas cortas debido a que al secuenciar de forma uniforme tanto exones como intrones y regiones intergénicas, Manta podría recuperar los puntos de corte intrónicos y así poder mapear con exactitud el inicio y fin de cada deleción, duplicación o translocación.

Para validar una fusión de ARN pediría:

-Un mínimo de lecturas divididas que crucen el punto de unión (lecturas split, idealmente ≥ 3–5 junto con lecturas pareadas discordantes), esto para dar un soporte robusto a las lecturas.

-Un marco de lectura conservado, ya que es fundamental para que el transcrito se traduzca en una proteína quimérica funcional y no se degrade por nonsense-mediated decay. 

-Confirmar la fusión mediante un ensayo clínico validado como NGS dirigido de ARN/ADN, FISH o RT-PCR.



*Pregunta 4.1 La CYT baja de D a M en casi todos los pacientes. ¿Es "inmunosupresión por el tratamiento"? Mira EPCAM y COL1A1: ¿cómo cambia la composición del tejido? ¿Qué método usarías para separar composición de estado celular (deconvolución, scRNA-seq, transcriptómica espacial).*

<img width="564" height="189" alt="Tabla 5" src="https://github.com/user-attachments/assets/b5b140f1-99af-41db-a0f7-a1546e8f878d" />

*Tabla 5:*  En esta tabla se integran los datos clínicos, histopatológicos y de expresión génica (firmas transcriptómicas) pareados al diagnóstico (D) y a la mastectomía (M) para 6 pacientes de la cohorte.

<img width="1229" height="655" alt="Figura 5" src="https://github.com/user-attachments/assets/4700e1f8-4b45-47e9-966e-401820b9df55" />

*Figura 3:* Esta figura complementa los datos transcriptómicos de la Tabla 5, mostrando la evolución pareada entre D y M, y la comparación basal entre grupos de respuesta.

La actividad citolítica (CYT) cae de D a M en 5 de los 6 pacientes aunque esto no necesariamente representa una "inmunosupresión inducida por el tratamiento"; en gran medida refleja un cambio en la composición celular del tejido. 

En bulk RNA-seq se extrae ARN de todo el fragmento de tejido mezclado. Si la cantidad total de linfocitos T y de células infiltrantes disminuye drásticamente tras el tratamiento, el ARN de estas células queda diluido frente al ARN del estroma, lo que hace que CYT e IFNG6 parezcan caer aunque las células T restantes no se encuentren necesariamente suprimidas. Además, al desaparecer las células tumorales desaparece el estímulo antigénico y se resuelve la inflamación aguda, lo que reduce tanto el infiltrado como la expresión citolítica sin que eso signifique inmunosupresión patológica. 

Al analizar conjuntamente EPCAM (marcador de células epiteliales/tumorales) y COL1A1 (marcador de fibroblastos y matriz extracelular/colágeno) se encuentra que EPCAM disminuye de D a M en el 100 % de los pacientes, lo que refleja la destrucción del parénquima tumoral por la terapia. Simultáneamente, COL1A1 aumenta en 5 de los 6 pacientes. En base a estas observaciones se podría decir que el tejido muestreado en la mastectomía sufre una remodelación tisular profunda, donde el tumor y su infiltrado inflamatorio original son reemplazados por tejido conectivo denso (fibrosis o cicatriz del lecho tumoral), lo que pudiera alterar las proporciones relativas de cada tipo celular en el extracto de ARN.

El método que usaría para separar composición de estado celular sería la secuenciación de ARN de célula única (scRNA-seq) ya que permite contar exactamente qué porcentaje de células son linfocitos T CD8+ (composición) y, dentro de esa población específica de CD8+, medir si expresan niveles altos o bajos de GZMA, PRF1 o marcadores de agotamiento como PDCD1/TOX, sin contaminación del ARN de fibroblastos.



### Conclusiones

*Redacta en tres líneas una conclusión molecular sobre PAC02 y propón un experimento o dato adicional que podría cambiarla (por ejemplo, secuenciación profunda dirigida de M, ctDNA, WGS o la prueba de PD-L1).*

PAC02 es un tumor HER2+ con duplicación del genoma completo, baja TMB, firmas de APOBEC (SBS2/SBS13) y un microambiente basal inflamatorio. Tras el tratamiento neoadyuvante, logra una respuesta patológica completa con normalización diploide, pérdida de mutaciones clonales y reemplazo del tumor por fibrosis (COL1A1 alto y caída de EPCAM).

Realizar una secuenciación profunda dirigida podría cambiar la conclusión si detectara enfermedad mínima residual molecular por debajo del límite de detección de la patología estándar y del WES convencional. Además, identificar mutaciones clonales persistentes de PAC02D podría demostrar que el 2,42% de variantes compartidas en M no se debe a ruido técnico, reclasificando la respuesta como incompleta a nivel molecular y justificando terapia adyuvante intensificada.
