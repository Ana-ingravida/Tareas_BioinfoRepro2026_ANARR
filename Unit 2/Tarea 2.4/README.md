# Tarea 2.4

### Unidad 2

#### Bioinformática e investigación reproducible para análisis genómicos

**Fecha: 5 de noviembre de 2026**

**Autora: Ana Ramírez Rivas**

### Proyecto 1: Do all present-day populations from Europe display the same 3-way admixture?

Poblaciones involucradas:

- GBR.DG: Población de Reino Unido moderna (NE).

- Austria_EN_LBK.AG: Población antigua, Europa del Oeste.

- Cretan.DG: Población moderna, Europa del Sur.

- Luxembourg_Mesolithic.DG: Población de Luxemburgo antigua.

- Russia_Samara_EBA_Yamnaya.AG (EE): Población Rusa antigua.

- Turkey_Marmara_Barcin_N.AG: Población Turca antigua.

*Estadístico Outgroup-F3*: Resultado

<img width="616" height="214" alt="Proyecto 1- F3" src="https://github.com/user-attachments/assets/43e371b8-2bc1-4607-b16d-1533b263199e" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es positivo.

Valor de Z: En este caso en todas las comparaciones el valor de Z es mayor a 3, lo que indica que los resultados son estadísticamente significativos.

**Conclusión:**

- Tanto la población Austria_EN_LBK.AG como la población Cretan.DG comparten más ascendencia con la población Turkey_Marmara_Barcin_N.AG, en 2do lugar con Luxembourg_Mesolithic.DG y en 3er lugar con Russia_Samara_EBA_Yamnaya.AG.

- La población GBR.DG, a diferencia de las anteriores, comparte más ascendencia con la población Luxembourg_Mesolithic.DG, en 2do lugar con Russia_Samara_EBA_Yamnaya.AG y en 3er lugar con Turkey_Marmara_Barcin_N.AG.

*Estadístico F4*: Resultados

<img width="797" height="92" alt="Proyecto 1- F4" src="https://github.com/user-attachments/assets/fef3120e-60a4-4f0d-8549-176a555a4a77" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico es positivo para las poblaciones Austria_EN_LBK.AG y Cretan.DG, lo que indica que la población 3 comparte más deriva genética con 1. El valor del estadístico para GBR.DG es menor a 0, lo que indica mayor afinidad de Pop 2 con Pop 3.

Valor de Z: En este caso el valor de Z es mayor a 3 para las poblaciones Austria_EN_LBK.AG y Cretan.DG, lo que indica evento significativo estadísticamente. El valor de Z es menor a -3 para para GBR.DG, lo que indica evento significativo estadísticamente.

**Conclusión:**

Todas las comparaciones fueron estadísticamente significativas y se condicen con el F3.

*qp-wave*: Resultado del rankdrop

GBR

<img width="568" height="94" alt="Proyecto 1- qpwave rankdrop GBR" src="https://github.com/user-attachments/assets/adc57dcc-0498-4d8c-9ee4-bb18d6db4627" />

El valor de p > 0,05 para 2 rangos (3 flujos génicos), se acepta la hipótesis nula.

Austria

<img width="569" height="93" alt="Proyecto 1- qpwave rankdrop Austria" src="https://github.com/user-attachments/assets/8940d344-404d-447a-b324-1ee51a257dc8" />

El valor de p > 0,05 para 2 rangos (3 flujos génicos), se acepta la hipótesis nula.

Cretan

<img width="561" height="91" alt="Proyecto 1- qpwave rankdrop Cretan" src="https://github.com/user-attachments/assets/9ec575ce-e53f-41ee-a112-b02df223cb98" />

El valor de p > 0,05 para 2 rangos (3 flujos génicos), se acepta la hipótesis nula.

**Conclusión:**

En los 3 casos resulta suficiente testear 3 flujos génicos, teniendo en cuenta la información demostrada en el F3 y el F4. Para las poblaciones Austria_EN_LBK.AG y Cretan.DG la hipótesis de que el flujo génico venga desde la población Russia_Samara_EBA_Yamnaya.AG se vuelve distante, y para GBR.DG la hipótesis de que el flujo génico venga desde la población Turkey_Marmara_Barcin_N.AG se vuelve distante.

*qp-Adm*: Resultado

GBR

<img width="479" height="89" alt="Proyecto 1- qpadm weight GBR" src="https://github.com/user-attachments/assets/04a57140-4606-49ad-bd51-8ba0691712da" />

El modelo planteado en el F3 y F4 no es factible debido a que existe una proporción de ancestría negativa.

GBR: Análisis con drop de poblaciones en `popdrop`

<img width="1357" height="172" alt="Proyecto 1- qpadm popdrop GBR" src="https://github.com/user-attachments/assets/9f243d66-2c45-4fe4-bd26-25314bf21ea4" />

En base a los resultados el mejor modelo de 2 poblaciones es aquel sin la población rusa. Por lo que en este contexto, el modelo que mejor explica un 3-way admixture es un flujo génico que incluye población turca (0.268) y luxemburguesa (0.731).

Austria

<img width="515" height="90" alt="Proyecto 1- qpadm weight Austria" src="https://github.com/user-attachments/assets/aab28b49-ed43-447a-8d9c-c33ea5b078ba" />

El modelo planteado en el F3 y F4 es factible debido a que coincide con que la población turca aporta una mayor proporción de ancestría.

Austria: Análisis con drop de poblaciones en `popdrop`

<img width="1357" height="174" alt="Proyecto 1- qpadm popdrop Austria" src="https://github.com/user-attachments/assets/5f0193d9-76ea-490e-a9ae-5916ae7a9c1e" />

En base a los resultados el mejor modelo de 2 poblaciones es aquel sin la población rusa.

Cretan

<img width="466" height="90" alt="Proyecto 1- qpadm weight Cretan" src="https://github.com/user-attachments/assets/6112f491-2190-4f6b-83a9-fd79cfb8ba6c" />

El modelo planteado en el F3 y F4 no es factible debido a que no coincide con que la población turca aporta una mayor proporción de ancestría.

Cretan: Análisis con drop de poblaciones en `popdrop`

<img width="1357" height="172" alt="Proyecto 1- qpadm popdrop Cretan" src="https://github.com/user-attachments/assets/16e303d4-43d8-4713-9ed6-a7efc2484045" />

En base a los resultados el mejor modelo de 2 poblaciones es aquel sin la población rusa.



### Proyecto 2: Steppe formation model

Poblaciones involucradas:

- Russia_MLBA_Sintashta.AG: Población antigua, cultura sintashta, región al norte de kazajistán.
- Kazakhstan_Maitan_MLBA_Alakul.AG: Población antigua, kazajistán (Asia central) al noreste del mar caspio.
- Russia_LBA_Srubnaya_Alakul.SG: Población antigua, cultura srubnaya, la región caucásica –al norte del mar negro y de países como Armenia, georgia o de la república chechena, y cuyo territorio abarcaba también a ucrania y kazjistán.
- Iran_GanjDareh_N.AG: Población antigua, Sur de Asia. DNA antiguo del neolítico, ubicado en el Ganj Dareh Iraní, al sur del mar caspio.
- Russia_Sidelkino_HG.SG: Población antigua, Europa del Este.

*Estadístico Outgroup-F3*: Resultado

<img width="665" height="156" alt="Proyecto 2- F3" src="https://github.com/user-attachments/assets/b2632b68-c534-40a8-8e95-5ae0cfe001a3" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es positivo.

Valor de Z: En este caso en todas las comparaciones el valor de Z es mayor a 3, lo que indica que los resultados son estadísticamente significativos.

**Conclusión:**

Los resultados evidencian que para todas las poblaciones target existe una mayor cercanía a la población Russia_Sidelkino_HG.SG que a la población Iran_GanjDareh_N.AG.

*Estadístico F4*: Resultados

<img width="831" height="97" alt="Proyecto 2- F4" src="https://github.com/user-attachments/assets/d2eed930-ba01-42e6-abe8-4b87f8cc4267" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es menor a 0, lo que indica mayor afinidad de Pop 2 con Pop 3.

Valor de Z: En este caso en todas las comparaciones el valor de Z es menor a -3, lo que indica evento significativo estadísticamente.

**Conclusión:**

Los resultados refuerzan lo evidenciado en el F3, es decir, que para todas las poblaciones target existe una mayor cercanía a la población Russia_Sidelkino_HG.SG que a la población Iran_GanjDareh_N.AG.

*qp-wave*: Resultado del rankdrop

Russia_MLBA

<img width="561" height="71" alt="Proyecto 2- qpwave rankdrop RussiaML" src="https://github.com/user-attachments/assets/cfe5eb38-b0f6-4f24-930c-9cc62ccd7b19" />

El valor de p > 0,05 para 1 rango (2 flujos génicos), se acepta la hipótesis nula.

Kazakhstan

<img width="563" height="71" alt="Proyecto 2- qpwave rankdrop Kazakh" src="https://github.com/user-attachments/assets/0389c208-7b2d-46d4-af5b-2624548ddff5" />

El valor de p > 0,05 para 1 rango (2 flujos génicos), se acepta la hipótesis nula.

Russia_LBA

<img width="560" height="71" alt="Proyecto 2- qpwave rankdrop RussiaLB" src="https://github.com/user-attachments/assets/56531b19-08c1-4869-9a6c-c36735f9a6f8" />

El valor de p > 0,05 para 1 rango (2 flujos génicos), se acepta la hipótesis nula.

**Conclusión:**

En los 3 casos no es necesario testear 2 flujos génicos, esto porque como se ha demostrado en el F3 y el F4, la hipótesis de que el flujo génico venga desde la población ancestral iraní se vuelve distante.

*qp-Adm*: Resultado

Russia_MLBA

<img width="510" height="76" alt="Proyecto 2- qpadm weight RussiaML" src="https://github.com/user-attachments/assets/72fcc67a-c207-4e2e-8640-b74dc05cc717" />

Los valores indican que la mayor contribución en términos de ancestría proviene de la población Russia_Sidelkino_HG.SG.

Kazakhstan

<img width="553" height="71" alt="Proyecto 2- qpadm weight Kazakh" src="https://github.com/user-attachments/assets/8daae41c-404d-4acd-8f6d-d97bffe52721" />

Los valores indican que la mayor contribución en términos de ancestría proviene de la población Russia_Sidelkino_HG.SG.

Russia_LBA

<img width="536" height="64" alt="Proyecto 2- qpadm weight RussiaLB" src="https://github.com/user-attachments/assets/d534e274-2e9f-4cbb-a529-24f7c94a5e14" />

Los valores indican que la mayor contribución en términos de ancestría proviene de la población Russia_Sidelkino_HG.SG.

**Conclusión:**

Los resultados del estadístico desmuestran de forma clara de que si hay un mestizaje proveniente de estas zonas, la población Russia_Sidelkino_HG.SG es mucho más probable de ser la candidata de mayor contribución en términos de ancestría a las poblaciones target.



### Project 3: Peopling of the Americas

Poblaciones involucradas:

- Belize_4900BP.AG: Población antigua de la región de latinoamérica y el caribe.
- Brazil_MG_C_Sumidouro_EH_HG_10100BP.SG: Población antigua de la región de latinoamérica y el caribe.
- Chile_Conchali_700BP.AG: Población antigua de la región de latinoamérica.
- Croatia_BA.AG: Población antigua al Sur de Europa.
- France_LN.AG: Población antigua al Oeste de Europa.
- China_AmurRiver_LPaleolithic.AG: Población antigua al Sur de Asia.
- USA_Anzick_realigned.SG: Población antigua norteamericana, cerca del estrecho de bering.
- USA_Ancient_Beringian.SG: Población antigua norteamericana, cerca del estrecho de bering.
- Russia_EastSiberia_UstKyakhta_UP.AG.SG: Población antigua al Este de Europa.

*Estadístico Outgroup-F3*: Resultado

<img width="783" height="402" alt="Proyecto 3- F3 1" src="https://github.com/user-attachments/assets/2a9cd0d8-10e1-4d7b-9c95-e0a9dddc6380" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es positivo.

Valor de Z: En este caso en todas las comparaciones el valor de Z es mayor a 3, lo que indica que los resultados son estadísticamente significativos.

**Conclusión:**

Los resultados indican que para todas las comparaciones para las poblaciones target las muestras de ADN con mayor flujo génico corresponden a aquellas de Norteamérica, en 2do lugar se encuentra el ADN de la región de Siberia, en 3er lugar el ADN Chino, y, como últimos pues, en menor medida, el ADN europeo. Con estos datos se podría descartar de manera preliminar un flujo génico desde Europa.

Debido a que se sospecha que las muestras de ADN de Norteamérica pueden provenir desde flujos migratorios desde siberia, se decide realizar un F3 para evaluar cercanía de las muestras:

<img width="713" height="114" alt="Proyecto 3- F3 2" src="https://github.com/user-attachments/assets/65393eec-bad9-4aab-a008-c79d348462d6" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es positivo.

Valor de Z: En este caso en todas las comparaciones el valor de Z es mayor a 3, lo que indica que los resultados son estadísticamente significativos.

**Conclusión:**

Con estos resultados se podría decir que efectivamente el flujo génico es más cercano desde Siberia que desde Europa.

*Estadístico F4*: Resultados

<img width="827" height="91" alt="Proyecto 3- F4 1" src="https://github.com/user-attachments/assets/39fc92be-a580-40d0-8d2c-87ec4398bcac" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es menor a 0, lo que indica mayor afinidad de Pop 2 con Pop 3.

Valor de Z: En este caso en todas las comparaciones el valor de Z es menor a -3, lo que indica evento significativo estadísticamente.

<img width="996" height="140" alt="Proyecto 3- F4 2" src="https://github.com/user-attachments/assets/02a98300-ec1d-4cdc-b92c-40c5dbec6909" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es menor a 0, lo que indica mayor afinidad de Pop 2 con Pop 3.

Valor de Z: En este caso en todas las comparaciones el valor de Z es menor a -3, lo que indica evento significativo estadísticamente.

<img width="900" height="93" alt="Proyecto 3- F4 3" src="https://github.com/user-attachments/assets/3eacee84-f2be-4b27-beb3-6597b658a8b4" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es menor a 0, lo que indica mayor afinidad de Pop 2 con Pop 3.

Valor de Z: En este caso en todas las comparaciones el valor de Z es menor a -3, lo que indica evento significativo estadísticamente.

**Conclusión:**

De acuerdo con los resultados, la población latina tiene mayor flujo génico con la población norteamericana, que con la población europea. Así mismo, la población latina tiene mayor flujo génico con la población siberiana, que con la población china. Finalmente la población latina tiene mayor flujo génico con la población siberiana, que con la población europea.

*qp-wave*: Resultado del rankdrop

Se construyó con las siguientes poblaciones del source para las left population ("Croatia_BA.AG", "China_AmurRiver_LPaleolithic.AG", "USA_Ancient_Beringian.SG", "Russia_EastSiberia_UstKyakhta_UP.AG.SG").

Brazil

<img width="565" height="114" alt="Proyecto 3- qpwave rankdrop Brazil" src="https://github.com/user-attachments/assets/0b3bdddc-0481-47fa-a527-7b6eba8c6f54" />

El valor de p > 0,05 para 2 rangos (3 flujos génicos), se acepta la hipótesis nula.

Chile

<img width="561" height="114" alt="Proyecto 3- qpwave rankdrop Chile" src="https://github.com/user-attachments/assets/0727e1a5-c568-400b-acf1-34a75075dfc2" />

El valor de p > 0,05 para 2 rangos (3 flujos génicos), se acepta la hipótesis nula.

Belize

<img width="559" height="112" alt="Proyecto 3- qpwave rankdrop Belize" src="https://github.com/user-attachments/assets/bf3c1e07-ad8d-4ea4-98f9-78c8e15f1af7" />

El valor de p > 0,05 para 2 rangos (3 flujos génicos), se acepta la hipótesis nula.

**Conclusión:**

En los 3 casos el valor de p no se pudo determinar al testear 4 flujos génicos, no obstante al testear 3 flujos génicos se obtuvo que sería una medida suficiente. Según lo demostrado en el F3 y el F4, la hipótesis de que el flujo génico viene principalmente de la región de Siberia (considerando que igual hubo flujo génico desde Siberia a norteamérica y a China) podría explicar este fenómeno.



### Project 4: Medieval / Iberian admixture

Poblaciones involucradas:

- Spain_Islamic.AG: Población antigua, península ibérica.
- Spain_Medieval.AG: Población antigua, península ibérica.
- Spain_NazariPeriod_Muslim.AG: Población antigua, península ibérica.
- Spain_Islamic_Zira.AG: Población antigua, península ibérica.
- Spain_Visigoth_Granada.AG: Población antigua, península ibérica.
- Spain_MLN.AG: Población antigua, península ibérica.
- Morocco_EN.WGC.SG: Población antigua al norte de África.
- Yoruba.DG: Población moderna ubicada en la África sub-sahariana occidental (en las actuales Nigeria, Benín y Togo).

*Estadístico Outgroup-F3*: Resultado

<img width="664" height="338" alt="Proyecto 4- F3" src="https://github.com/user-attachments/assets/149d6478-cf6c-4359-8770-7bc13b052d91" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es positivo.

Valor de Z: En este caso en todas las comparaciones el valor de Z es mayor a 3, lo que indica que los resultados son estadísticamente significativos.

**Conclusión:**

Los resultados evidencian que las muestras del target presentan un mayor flujo génico compartido con el ADN ancestral de España, en 2do lugar con el marroquí, y en 3er lugar con la región Yoruba. Se podría decir que puede haber flujo génico, sin embargo, la población habitante de la península ibérica ha permanecido durante milenios en dicha zona geográfica.

*Estadístico F4*: Resultados

<img width="742" height="131" alt="Proyecto 4- F4" src="https://github.com/user-attachments/assets/78a93a6a-0f27-4139-bae8-169506c55d45" />

**Interpretación:**

Valor del estadístico: En este caso el valor del estadístico para todas las comparaciones es menor a 0, lo que indica mayor afinidad de Pop 2 con Pop 3.

Valor de Z: En este caso en todas las comparaciones el valor de Z es menor a -3, lo que indica evento significativo estadísticamente.

**Conclusión:**

Todas las poblaciones del target comparten más deriva genética con la población Spain_MLN.AG que con la población marroquí y con la población de Yoruba.

*qp-wave*: Resultado del rankdrop

S.Islamic.AG

<img width="564" height="94" alt="Proyecto 4- qpwave rankdrop SIsla" src="https://github.com/user-attachments/assets/8352553e-c56e-4670-9dcc-2c171f368ad0" />

El valor de p < 0,05 para 2 rangos (3 flujos génicos), se rechaza la hipótesis nula.

S.Medieval.AG

<img width="567" height="94" alt="Proyecto 4- qpwave rankdrop SMedieval" src="https://github.com/user-attachments/assets/7b3d2689-acc4-4b5f-9a4e-a59db9bb823c" />

El valor de p < 0,05 para 2 rangos (3 flujos génicos), se rechaza la hipótesis nula.

S.NazariPeriod_Muslim.AG

<img width="566" height="93" alt="Proyecto 4- qpwave rankdrop SNaza" src="https://github.com/user-attachments/assets/be8ae782-26e9-4a58-8f43-ebbf82054a26" />

El valor de p < 0,05 para 2 rangos (3 flujos génicos), se rechaza la hipótesis nula.

S.Islamic_Zira.AG

<img width="559" height="94" alt="Proyecto 4- qpwave rankdrop SIslaZira" src="https://github.com/user-attachments/assets/faef18ac-4935-4612-8fdd-26f6792f210e" />

El valor de p < 0,05 para 2 rangos (3 flujos génicos), se rechaza la hipótesis nula.

S.Visigoth_Granada.AG

<img width="563" height="89" alt="Proyecto 4- qpwave rankdrop SVisi" src="https://github.com/user-attachments/assets/2679a6f9-8dc7-4602-95e0-71b1fbeb22c8" />

El valor de p < 0,05 para 2 rangos (3 flujos génicos), se rechaza la hipótesis nula.

**Conclusión:**

Para todas las comparaciones resulta insuficiente testear 3 flujos génicos; quizás si se retira la población Yoruba (población que probablemente aporte menor contribución de ancestría) para ejecutar este estadístico, se obtengan mejores resultados.

*qp-Adm*: Resultado

S.Islamic.AG

<img width="443" height="83" alt="Proyecto 4- qpadm weight SIsla" src="https://github.com/user-attachments/assets/1ab2b1ad-2ec0-4393-be16-d878ea095fc2" />

Modelo poco confiable.

S.Medieval.AG

<img width="455" height="88" alt="Proyecto 4- qpadm weight SMedieval" src="https://github.com/user-attachments/assets/95f96b07-1f80-4292-a66e-dcf4fc202ecd" />

Modelo inviable.

S.NazariPeriod_Muslim.AG

<img width="524" height="94" alt="Proyecto 4- qpadm weight SNaza" src="https://github.com/user-attachments/assets/f8c05bff-3639-4840-a6c3-b19af7cb417e" />

Los valores indican que la mayor contribución en términos de ancestría proviene de la población Spain_MLN.AG.

S.Islamic_Zira.AG

<img width="483" height="96" alt="Proyecto 4- qpadm weight SIslaZira" src="https://github.com/user-attachments/assets/a0fe9620-0011-4152-838f-85c531d4047f" />

Los valores indican que la mayor contribución en términos de ancestría proviene de la población Spain_MLN.AG.

S.Visigoth_Granada.AG

<img width="506" height="90" alt="Proyecto 4- qpadm weight SVisi" src="https://github.com/user-attachments/assets/4da47635-f7ac-4149-8c93-82459d621952" />

Los valores indican que la mayor contribución en términos de ancestría proviene de la población Spain_MLN.AG.

**Conclusión:**

Las muestras correspondientes a la población S.Islamic y S.Medieval se deben descartar debido a que para S.Medieval el modelo es infactible, al tener un peso mayor a 1 y debido a que para S.Islamic, el ADN marroquí tiene un peso cuyo valor |z| < 3, por lo que no es confiable.

Las muestras de las 3 poblaciones restantes tienen una proporción similar, que fluctúa entre 0.93 y 0.88 de peso del ADN de la península ibérica.



### Conclusiones

*Proyecto 1:* Los resultados de análisis del F3 y F4 resultan contradictorios con los análisis del qp-Adm para las poblaciones de GBR.DG y Cretan.DG, por lo que se concluye que el modelo planteado inicialmente no es válido (Cretan.DG comparte más ascendencia con la población Turkey_Marmara_Barcin_N.AG; GBR.DG comparte más ascendencia con la población Luxembourg_Mesolithic.DG). Los resultados de análisis del F3 y F4 coinciden con los análisis del qp-Adm para la población de Austria_EN_LBK.AG.

*Proyecto 2:* Todos los análisis indican una mayor cercanía del ADN de la población Russia_Sidelkino_HG.SG con las muestras de ADN objetivo. Se encuentra que no hay diferencias entre estas poblaciones de ADN antiguo, por lo que ante un escenario de mestizaje, la población que tendría una mayor posiblidad de contribución de ancestría sería Russia_Sidelkino_HG.SG. El qp-Wave apunta a que el ADN de Russia_Sidelkino_HG.SG es suficiente para explicar el ADN de las muestras del target, y que el ADN de la población iraní no aporta mucha información nueva, de modo que es poco probable un mestizaje desde esta zona, aún cuando estén geográficamente cercanas.

*Proyecto 3:* De acuerdo a lo reportado en los estadísticos, es posible que no se produjera un flujo génico desde Europa hacia América. Por otra parte aunque se produjera flujo génico desde siberia al norte de américa, diversos eventos han hecho que hayan diferencias importantes entre ambas poblaciones. Finalmente, es posible que hubiera un flujo migratorio desde China hacia zonas cercanas a la región de Siberia, luego esos individuos atravesaron el estrecho de Bering. 

Existe la posibilidad de que se produjeran varias migraciones durante los periodos en los que se pudo atravesar el estrecho de Bering, lo que aumenta la variabilidad genética, y pudiera explicar las diferencias en el ADN de las poblaciones de la región de Siberia y de América del Norte.

*Proyecto 4:* Todos los análisis indican una mayor cercanía del ADN de la población Spain_MLN.AG con las muestras de ADN objetivo (descartando 2 los análisis del qp-Adm antes mencionados). El ADN ancestral proveniente de la época medieval de la península ibérica se ha conservado desde la misma península ibérica.
