# Tarea 3.3

### Unidad 3- Tarea: Predicción de afinidad y estructura del complejo GRB2-inhibidor.

#### Bioinformática e investigación reproducible para análisis genómicos

**Fecha: 09 de diciembre de 2026**

**Autora: Ana Ramírez Rivas**

1) La proteína adaptadora GRB2 es una proteína multidominio involucrada en numerosas cascadas de señalización celular. Prediga utilizando Boltz-2 (http://build.nvidia.com/mit/boltz2) la estructura del complejo de GRB2-inhibidor (ácido (4-{(10R,11E,14S,18S)-18-(2-amino-2-oxoetil)-14-[(naftalen-1-il)metil]-8,17,20-trioxo-7,16,19-triazaspiro[5.14]icos-11-en-10-il}fenil)acético. Utilice el código CCD: ZLY para el inhibidor y la secuencia proteica de GRB2 disponible en Uniprot (código: P62993).

**Responda:**

*a) Copie una captura de imagen de la predicción (5 pt):*

<img width="993" height="571" alt="Captura Boltz2" src="https://github.com/user-attachments/assets/9e44eb3b-3754-4390-950c-ab46d178001e" />

*Figura 1:* La captura corresponde a una simulación en la plataforma Boltz-2, se divide en dos secciones, la sección de la izquierda muestra los componentes involucrados en la simulación del complejo (secuencia de la proteína GRB2 y el inhibidor colocado como ligando cuyo código corresponde a ZLY); en la sección de la derecha se observa el complejo formado y datos referentes a la Potencia de unión y al Binding Affinity Likelihood.
*b) Explique brevemente si la predicción del complejo proteína-inhibidor es confiable basándose en el test de distancias locales (plddt) y en la probabilidad de unión (affinity likelihood) (2,5 pt):*

El color amarillo/verde en el modelo 3D indica un pLDDT entre 70 y 90, según lo pasado en clase, este valor de pLDDT indica un modelo confiable. Respecto al valor de binding affinity likelihood, este corresponde a 0,31 (31%) indica una probabilidad baja-moderada de que el modelo considere esta interacción como una unión estable en las condiciones simuladas, ya que lo deseable serían valores entre 0,5 y 0,7 para considerar a una predicción como confiable.



2) Prediga utilizando el servidor de Alphafold-3 (http://alphafoldserver.com/) solo la estructura de GRB2. Recuerde que el servidor tiene capacidad limitada para el modelado de algunos ligandos, por lo que no es posible modelar la estructura del inhibidor.

**Responda:**

*a) Copie una captura de imagen de la predicción de Alphafold3 (5 pt):*

<img width="973" height="527" alt="Captura AlphaFord 3" src="https://github.com/user-attachments/assets/415ba9c6-1255-4f75-9154-b1043eab8a5f" />

*Figura 2:* La captura corresponde a una simulación en la plataforma Alphafold3, se divide en dos secciones, la sección de la izquierda muestra el modelo 3D generado de la proteína GRB2; en la sección de la derecha se observa el gráfico correspondiente al puntaje PAE.

*b) Explique brevemente si los algoritmos de Alphafold3 y Boltz-2 predicen modelos confiables y similares para toda la estructura de la proteína. Fundamente su respuesta utilizando los parámetros plddt y PAE de Alphafold3 y plddt de Boltz-2. (1,5 pt):*

Con ambos algoritmos se predicen modelos confiables  y similares para casi toda la estructura de la proteína (en Boltz-2 representada en color amarillo y verde claro, y en Alphafold3 representada en color azul oscuro y celeste), solo las secciones en donde el valor de pLDDT es menor (en Boltz-2 representadas en color verde azulado y en Alphafold3 representadas en color amarillo) la estructura de la proteína es de menor confianza. El valor de puntaje PAE muestra 2 bloques de color verde oscuro (0 a 5 Å) que indican un error muy bajo para aquellos dominios que tienen un valor de pLDDT >90, y 1 bloque de color verde muy claro (20 a 30 Å) que indican un error alto para la sección de la proteína con un valor de pLDDT entre 70 y 50.
*c) Considerando la estructura y la calidad de la predicción del sitio de unión del inhibidor en GRB2 predicho por Boltz-2 y la confiablidad de la predicción de esa región en la estructura de GRB2 en Alphafold-3 ¿es ese sitio una región estructuralmente confiable para la unión del inhibidor a GRB2? (1 pt):*

Con Alphafold-3 ese sitio se observa como una región estructuralmente confiable sin embargo, con Boltz-2 se obtiene un valor de binding affinity likelihood (0,31) inferior a lo deseado para considerar a ese sitio como una región estructuralmente confiable para la unión del inhibidor a GRB2; es probable que los dominios flanqueantes alrededor de la región de unión dificulten que el modelo acople el inhibidor sin interferencias.

### Conclusiones

Con AlphaFold 3 se obtiene una estructura protéica con una alta confianza (pLDDT > 90, azul oscuro) y bajo error (puntaje PAE en su mayoría de 0 a 5 Å). Sin embargo, tiene un puntaje global moderado (pTM = 0.69) y algunas franjas con puntaje PAE alto (20 a 30 Å) que indican que el dominio SH3-C se mueve con libertad respecto al resto de la proteína debido a un bucle conector flexible. Con Boltz-2 se obtiene una estructura protéica de menor confianza (pLDDT 70–90, colores verde/amarillo), además de una probabilidad de unión con el inhibidor de 0.31, pues los dominios SH3 flanqueantes podrían dificultar que el algoritmo posicione con seguridad el inhibidor dentro del dominio SH2.


