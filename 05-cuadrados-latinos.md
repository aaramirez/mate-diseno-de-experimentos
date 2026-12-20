---
titulo: "El diseño en cuadrados latinos y sus generalizaciones"
curso: "Diseño de experimentos"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El diseño en cuadrados latinos y sus generalizaciones

*Los hornos de la panadería no calientan igual y, además, cada día la humedad cambia. Bloquear solo por horno deja el día en el error; bloquear por horno y por día con un diseño en bloques pediría 16 bloques. El cuadrado latino lo resuelve con 16 panes: cuatro recetas en una cuadrícula de días por hornos, donde cada receta aparece una vez en cada fila y una vez en cada columna. Este capítulo lo construye con aritmética modular, cuenta cuántos hay, lo aleatoriza, lo analiza con tres sumas de cuadrados que se demuestran perpendiculares, estima una observación perdida y llega a los cuadrados ortogonales y grecolatinos: los que existen para todo orden salvo 2 y 6, como no supo Euler con sus 36 oficiales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) quitó del error la variación de los hornos. Pero la masa también leuda distinto un día húmedo que uno seco. Este capítulo bloquea horno y día a la vez, con el mínimo de panes. Usa el modelo de rango incompleto y las funciones estimables del [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html), la F del [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html), el teorema de Cochran de [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/03-normal-en-rn-y-cochran.html) y la aritmética módulo $p$ de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html).

## Descripción y condiciones para su uso: horno y día a la vez

> **Imagínalo así.** Un sudoku de 4 × 4 sin las cajas: en cada fila y cada columna van los números del 1 al 4, sin repetir. Si las filas son los días, las columnas los hornos y los números las recetas, cada receta pasa una vez por cada horno y una vez por cada día: si el horno 1 calienta de más o el martes fue húmedo, todas las recetas lo sufren una vez, y al compararlas se cancela.

**Observación 5.1** (La panadería). La panadería del curso tiene cuatro hornos (el 1 calienta más, el 4 menos) y quiere el pan más alto. En este capítulo compara **cuatro recetas**: las harinas panadera, de fuerza e integral y una cuarta, la **mezcla**. Hornea durante cuatro días, un pan por horno y por día: 16 panes. Los datos son ficticios; los genera `panaderia.py` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) con semilla 2026 (`cargar("latino")`). La altura del pan, en centímetros:

| día | horno 1 | horno 2 | horno 3 | horno 4 |
|---|---|---|---|---|
| 1 | mezcla 12,11 | panadera 10,61 | fuerza 10,79 | integral 8,52 |
| 2 | fuerza 12,13 | integral 9,72 | mezcla 9,65 | panadera 8,58 |
| 3 | panadera 11,57 | fuerza 11,35 | integral 8,72 | mezcla 9,08 |
| 4 | integral 10,76 | mezcla 10,26 | panadera 8,69 | fuerza 9,26 |

**Definición 5.2** (cuadrado latino). Un **cuadrado latino** (*Latin square*) de orden $p$ es una matriz de $p\times p$ con entradas en un conjunto de $p$ símbolos tal que cada símbolo aparece exactamente una vez en cada fila y exactamente una vez en cada columna.

El nombre viene de Euler, que usaba letras latinas. La matriz de recetas de la tabla es un cuadrado latino de orden 4. Un contraejemplo: con filas ABCD, BADC, CDAB y DCAB, la columna 3 tiene dos A y deja de serlo.

**Definición 5.3** (diseño en cuadrado latino). Un **diseño en cuadrado latino** (*Latin square design*) asigna $p$ tratamientos a $p^2$ unidades clasificadas por dos factores de bloqueo de $p$ niveles cada uno, las **filas** y las **columnas**, según un cuadrado latino elegido al azar: la unidad de la fila $i$ y la columna $k$ recibe el tratamiento que está en esa celda.

Cuándo conviene:

- Hay **dos fuentes de variación cruzadas**: cualquier día se puede usar cualquier horno. En el campo, la fertilidad que cambia en dos direcciones; en un laboratorio, el analista y el aparato.
- Las dos tienen **tantos niveles como tratamientos**: cuatro recetas, cuatro días y cuatro hornos.
- Ni el día ni el horno **interactúan** con el tratamiento: el horno 1 suma lo mismo a todas las recetas.
- El orden es moderado: con $p=3$ el error tiene 2 grados de libertad y con $p$ mayor que 8 cuesta hallar tantos días y hornos.

*Diagrama: **Qué diseño elegir según las fuentes de variación.** Un árbol de decisión que empieza en «¿qué varía además de la receta?». Si las unidades son parecidas, completamente aleatorizado ([cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html)). Si no caben todas las recetas en un grupo, bloques incompletos ([cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html)). Si caben, se cuentan las fuentes cruzadas: una (el horno), bloques completos; dos (horno y día), cuadrado latino, resaltado; tres (más el panadero), grecolatino. Abajo, la condición del latino: $p\times p$ y sin interacción con la receta.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-1))

*Diagrama: **El cuadrado latino de la panadería.** Cuatro filas (días) por cuatro columnas (hornos, con su color). Cada celda tiene el color de su receta (panadera azul, fuerza verde, integral roja, mezcla violeta) y la altura del pan. A la derecha, la media de cada día; abajo, la de cada horno: 11,64; 10,49; 9,46 y 8,86 cm. Se ve a simple vista que el horno pesa más que la receta, y que cada color aparece una vez por fila y por columna.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-2))

> **Laboratorio interactivo: Arma un cuadrado latino de 4 × 4 arrastrando letras: el laboratorio marca las repeticiones en filas y columnas**
>
> Arrastra las recetas (o toca una y luego la celda) para llenar la cuadrícula de días por hornos. Si activas «Marcar repeticiones», el laboratorio pinta en rojo cada celda que repite su receta en la fila o en la columna; si no, arma primero y pulsa «Comprobar». La lectura cuenta celdas llenas, repeticiones y, si el cuadrado está completo y es latino, dice si es el cíclico, si es reducido y en qué clase de las dos de orden 4 cae.
>
> Arrastra una receta a una celda, o tócala y luego toca la celda. La goma borra. Filas: días; columnas: hornos.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-lab-1

## Construcción y propiedades combinatorias de los cuadrados latinos

Siempre hay al menos un cuadrado latino de cada orden, y la aritmética módulo $n$ lo da.

**Proposición 5.4** (el cuadrado cíclico). Para todo $n\ge1$, la matriz $L(i,j)=(i+j)\bmod n$, con $i,j\in\{0,\dots,n-1\}$, es un cuadrado latino de orden $n$.

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-ciclico).** Fija la fila $i$. Si $L(i,j)=L(i,j')$, entonces $i+j\equiv i+j'\pmod n$, y restando $i$, $j\equiv j'$; como $0\le j,j'<n$, $j=j'$. Así, los $n$ valores de la fila son distintos y, al ser $n$ valores en un conjunto de $n$ símbolos, aparecen todos una vez. El mismo argumento, restando $j$, vale para cada columna. $\blacksquare$

∎

Cada fila del cíclico es la anterior corrida un lugar. Para contar todos los cuadrados conviene fijar una forma normal.

**Definición 5.5** (cuadrado reducido). Con los símbolos ordenados, un cuadrado latino es **reducido** (o estándar, *reduced* o *standard*) si su primera fila y su primera columna están en el orden natural.

**Proposición 5.6** (cuántos cuadrados hay). Si $R(n)$ es el número de cuadrados reducidos de orden $n$, el número total de cuadrados latinos de orden $n$ es

$$
L(n)=n!\,(n-1)!\,R(n).\tag{5.1}
$$

La idea: todo cuadrado se lleva a uno reducido de una sola manera, ordenando primero las columnas y luego las filas.

**Demostración · [Proposición 5.6](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-conteo).** Sea $S$ un cuadrado de orden $n$. Hay una única permutación $\pi$ de las columnas que deja su primera fila en orden natural; después, la primera columna empieza con el primer símbolo y hay una única permutación $\sigma$ de las filas $2,\dots,n$ que la ordena sin tocar la primera fila. Permutar no crea repeticiones ([Proposición 5.7](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-permutar)), así que el resultado $R_S$ es reducido. La función $S\mapsto(R_S,\pi,\sigma)$ es una biyección entre los cuadrados de orden $n$ y las ternas (reducido, permutación de $n$ columnas, permutación de $n-1$ filas): su inversa aplica $\sigma^{-1}$ y luego $\pi^{-1}$ a cualquier reducido, y da un cuadrado latino cuya terna es la original por la unicidad de $\pi$ y $\sigma$. Contando ternas, $L(n)=R(n)\cdot n!\cdot(n-1)!$. $\blacksquare$

∎

Con $n=4$ hay 4 reducidos y $4!\cdot3!\cdot4=576$ cuadrados; con $n=5$, 56 y 161 280. No hay fórmula cerrada para $R(n)$: se cuentan por computadora ([Matemáticas discretas, cap. 2](https://aaramirez.github.io/matematicas-discretas/02-conteo.html) tiene el conteo de permutaciones).

*Diagrama: **Construcción y conteo.** A la izquierda, el cíclico $i+j$ módulo 4, con flechas que muestran cada fila corrida un lugar. Al centro, los cuatro cuadrados reducidos de orden 4, uno con la tabla del grupo de Klein y tres con la estructura cíclica. A la derecha, la tabla de reducidos y totales de orden 2 a 6 y la fórmula $n!(n-1)!R(n)$. Abajo, la nota: los 9408 reducidos de orden 6 son los casos que hubo que revisar para resolver el problema de Euler.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-4))

Tres de los reducidos de orden 4 tienen la estructura de la suma módulo 4; el cuarto es la tabla del **grupo de Klein** (suma de pares de bits sin acarreo), y ninguna permutación de filas, columnas y símbolos lo lleva a los otros: hay dos **clases de isotopía** (*isotopy classes*). La tabla de todo grupo finito es un cuadrado latino ([Álgebra, cap. 1](https://aaramirez.github.io/mate-algebra/01-grupos.html)).

## Aleatorización: permutar filas, columnas y símbolos

El cuadrado no se elige a mano. El cíclico pone la misma receta en toda la diagonal: si algo creciera a lo largo de esa diagonal, esa receta quedaría favorecida sin que nadie lo notara. Aleatorizar protege contra lo que no se conoce, como en el [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html).

**Proposición 5.7** (permutar conserva lo latino). Si $S$ es un cuadrado latino, también lo son el que resulta de permutar sus filas, el de permutar sus columnas y el de aplicar una biyección a sus símbolos.

**Demostración · [Proposición 5.7](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-permutar).** Permutar las filas cambia el orden de las filas pero no su contenido: cada fila sigue teniendo los $p$ símbolos una vez; cada columna sigue teniendo las mismas entradas en otro orden, de nuevo todos los símbolos una vez. Lo mismo, cambiando los papeles, al permutar columnas. Una biyección $\phi$ de los símbolos manda $p$ símbolos distintos de una fila a $p$ símbolos distintos, y lo mismo en cada columna. $\blacksquare$

∎

La receta clásica, con las tablas de cuadrados de las *Statistical Tables* de Fisher y Yates (1938), es tomar un cuadrado y permutar al azar sus filas, sus columnas y los símbolos. Pero desde un solo cuadrado no se alcanzan todos: desde el cíclico de orden 4 se llega a 432 de los 576. La biyección de [Proposición 5.6](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-conteo) da la manera correcta.

**Corolario 5.8** (un cuadrado al azar, con todos igual de probables). Si se eligen al azar, independientes y uniformes, un cuadrado reducido, una permutación de las $p$ columnas y otra de las filas $2,\dots,p$, el cuadrado resultante es uniforme entre los $L(p)$ de orden $p$, y sigue siéndolo si además se permutan los símbolos al azar.

**Demostración · [Corolario 5.8](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-uniforme).** Por la biyección de [Proposición 5.6](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-conteo), cada cuadrado corresponde a una sola terna (reducido, $\pi$, $\sigma$), y la terna es uniforme entre las $R(p)\,p!\,(p-1)!$. Si $U$ es uniforme y $\phi$ permuta los símbolos, $\phi(U)$ es uniforme porque $\phi$ es una biyección del conjunto de cuadrados; promediando sobre $\phi$ independiente de $U$, también. $\blacksquare$

∎

En la práctica, la diferencia entre 432 y 576 casi nunca importa: permutar filas y columnas ya rompe la asociación con cualquier patrón. `panaderia.py` hace la receta simple con semilla 2026: el azar dio las filas en el orden 4, 2, 1, 3 y dejó columnas y símbolos como estaban (0 panadera, 1 fuerza, 2 integral, 3 mezcla). Que una permutación salga igual a la identidad tiene probabilidad $1/24$; prohibirlo sesgaría el sorteo.

*Diagrama: **De cíclico a cuadrado de la panadería.** Cuatro cuadrículas de izquierda a derecha unidas por flechas: el cíclico con símbolos 0 a 3; el mismo con las filas en el orden 4, 2, 1, 3; las columnas, que el azar dejó en su orden; y los símbolos convertidos en recetas, coloreadas (0 panadera, 1 fuerza, 2 integral, 3 mezcla). Abajo, la nota: permutar nunca crea repeticiones, y desde el cíclico se alcanzan 432 de los 576 cuadrados de orden 4.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-5))

> **Laboratorio interactivo: Aleatoriza un cuadrado latino: permuta filas, columnas y letras con la animación y mira que sigue siendo latino**
>
> Pulsa «Permutar filas», «Permutar columnas» o «Permutar letras» y mira moverse las celdas; «Las tres» hace la receta completa. Todas las permutaciones salen de un generador con semilla 2026 y «Otra semilla» cambia la tanda. La lectura dice qué permutación se aplicó, comprueba que el cuadrado sigue siendo latino y cuenta cuántos cuadrados distintos llevas, con una barra que los compara con los 432 que se alcanzan desde el cíclico y los 576 que hay. «Partir del de Klein» cambia el cuadrado de partida: mira qué pasa con el contador.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-lab-3

*Diagrama: **El cuadrado latino de la panadería, de principio a fin.** Seis pasos en columna, cada uno con su detalle a la derecha. Planear: 4 recetas, 4 días, 4 hornos, 16 panes, sin interacción con la receta. Aleatorizar: permutar filas, columnas y símbolos con una semilla anotada. Correr: cada día, cada receta en su horno, midiendo sin saber la receta si se puede. Analizar: ANOVA con día, horno y receta, F con 3 y 6 grados de libertad, Tukey con el CME del cuadrado. Verificar supuestos: residuos contra ajustados, gráfico normal, residuos por fila y columna. Decidir: la de fuerza es la más alta y la eficiencia frente al completamente aleatorizado es 44,7.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-3))

## Análisis confirmatorio: estimación y pruebas

En la notación del curso, la fila es $i$, el tratamiento $j$ y la columna $k$, todos de 1 a $p$. Solo hay $p^2$ observaciones: en la celda $(i,k)$ está el tratamiento $j=L(i,k)$ que dice el cuadrado, así que la terna $(i,j,k)$ queda determinada por dos de sus índices.

**Definición 5.9** (modelo del cuadrado latino)

$$
y_{ijk}=\mu+\alpha_i+\tau_j+\beta_k+\varepsilon_{ijk},\qquad \varepsilon_{ijk}\sim N(0,\sigma^2)\ \text{independientes},\tag{5.2}
$$

para las $p^2$ ternas del cuadrado, con $\alpha_i$ el efecto de la fila (el día), $\tau_j$ el del tratamiento (la receta) y $\beta_k$ el de la columna (el horno).

Tiene $1+3p$ parámetros y rango $1+3(p-1)$, porque las indicadoras de cada factor suman la columna de unos. Por el [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html), lo estimable son los contrastes dentro de cada factor; con las restricciones $\sum\alpha_i=\sum\tau_j=\sum\beta_k=0$, que no cambian lo estimable, los estimadores son las medias marginales menos la media general: $\hat\mu=\bar y_{\cdot\cdot\cdot}$, $\hat\alpha_i=\bar y_{i\cdot\cdot}-\bar y_{\cdot\cdot\cdot}$, $\hat\tau_j=\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot\cdot}$ y $\hat\beta_k=\bar y_{\cdot\cdot k}-\bar y_{\cdot\cdot\cdot}$. Cada media marginal promedia $p$ observaciones.

La pieza clave es que las tres clasificaciones son **ortogonales**: lo que una fila suma o resta se reparte por igual entre todos los tratamientos.

**Teorema 5.10** (la descomposición del cuadrado latino). En [(5.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-modelo), la suma de cuadrados total se parte en

$$
\text{SCT}=\text{SC}_{\text{fila}}+\text{SC}_{\text{trat}}+\text{SC}_{\text{col}}+\text{SCE},\tag{5.3}
$$

con $\text{SC}_{\text{trat}}=p\sum_j(\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot\cdot})^2$, y análogas para filas y columnas, con $p-1$ grados de libertad cada una, y $\text{SCE}=\sum(y_{ijk}-\bar y_{i\cdot\cdot}-\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot k}+2\bar y_{\cdot\cdot\cdot})^2$ con $(p-1)(p-2)$. Las cuatro, divididas por $\sigma^2$, son independientes; $\text{SCE}/\sigma^2\sim\chi^2_{(p-1)(p-2)}$,

$$
E\,\text{CM}_{\text{trat}}=\sigma^2+\frac{p\sum_j\tau_j^2}{p-1},\tag{5.4}
$$

y bajo $H_0:\tau_1=\dots=\tau_p$, $F=\text{CM}_{\text{trat}}/\text{CME}\sim F_{p-1,(p-1)(p-2)}$.

La idea: las indicadoras centradas de filas, tratamientos y columnas generan tres subespacios perpendiculares entre sí y a la constante, porque cada par de factores está balanceado; las sumas de cuadrados son las normas de las proyecciones sobre ellos y Cochran hace el resto.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-anova).** Mira el vector $y\in\mathbb R^{p^2}$, con una coordenada por celda. Sea $W_F$ el conjunto de vectores de la forma $(a_i)$ (el valor depende solo de la fila) con $\sum_ia_i=0$; $W_T$ y $W_C$ se definen igual con el tratamiento y la columna, y $V_0=\operatorname{span}(\mathbf 1)$. Cada uno de $W_F,W_T,W_C$ tiene dimensión $p-1$.

**Perpendicularidad.** Sean $a\in W_F$ y $t\in W_T$. En la fila $i$ aparecen todos los tratamientos una vez, así que

$$
\langle a,t\rangle=\sum_i\sum_k a_i\,t_{L(i,k)}=\sum_ia_i\sum_jt_j=0.
$$

El mismo argumento, con «en cada columna aparecen todos los tratamientos una vez» y «cada fila cruza cada columna una vez», da $W_T\perp W_C$ y $W_F\perp W_C$. Además cada $W$ es perpendicular a $\mathbf 1$ porque sus coordenadas suman $p\sum a_i=0$. El espacio columna de la matriz de diseño es $V_0\oplus W_F\oplus W_T\oplus W_C$, de dimensión $1+3(p-1)$.

**Proyecciones.** Proyectar $y$ sobre las funciones de la fila da las medias de fila; restando la proyección sobre $\mathbf 1$ queda $P_{W_F}y=(\bar y_{i\cdot\cdot}-\bar y_{\cdot\cdot\cdot})$, de norma al cuadrado $\text{SC}_{\text{fila}}$, y lo mismo con tratamientos y columnas. Como los subespacios son perpendiculares, la proyección sobre su suma es la suma de las proyecciones: el ajustado es $\bar y_{\cdot\cdot\cdot}+\hat\alpha_i+\hat\tau_j+\hat\beta_k$ y Pitágoras da [(5.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-sc). El residuo vive en el complemento, de dimensión $p^2-1-3(p-1)=(p-1)(p-2)$.

**Distribución.** La media $E\,y$ está en $V_0\oplus W_F\oplus W_T\oplus W_C$, así que $P_{W^\perp}y=P_{W^\perp}\varepsilon$ y, por el teorema de Cochran ([Modelos lineales, cap. 3](https://aaramirez.github.io/mate-modelos-lineales/03-normal-en-rn-y-cochran.html)), las normas al cuadrado de las proyecciones de $\varepsilon$ sobre subespacios perpendiculares, divididas por $\sigma^2$, son χ² independientes con las dimensiones como grados de libertad. Para el tratamiento, $P_{W_T}y=P_{W_T}Ey+P_{W_T}\varepsilon$, y $P_{W_T}Ey$ es el vector $(\tau_j-\bar\tau)$, que con la restricción vale $(\tau_j)$ y tiene norma al cuadrado $p\sum\tau_j^2$ (cada tratamiento ocupa $p$ celdas). Como $E\|P_{W_T}\varepsilon\|^2=(p-1)\sigma^2$ y el término cruzado tiene media cero, $E\,\text{SC}_{\text{trat}}=p\sum\tau_j^2+(p-1)\sigma^2$, que dividido entre $p-1$ es [(5.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-ecm). Bajo $H_0$, $P_{W_T}y=P_{W_T}\varepsilon$ y el cociente de las dos χ² independientes divididas por sus grados de libertad es $F_{p-1,(p-1)(p-2)}$ ([Probabilidad, cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html)). $\blacksquare$

∎

*Diagrama: **Por qué el error tiene $(p-1)(p-2)$ grados de libertad.** Una barra de 16 unidades partida en la media (1), los días (3), los hornos (3), las recetas (3) y el error (6). Debajo, la cuenta $p^2-1-3(p-1)=(p-1)(p-2)$ y tres cajas con los tres balances que dan la perpendicularidad: cada día cruza cada horno una vez, cada receta aparece una vez por día y una vez por horno. Al pie: con $p=3$ quedan 2 grados de libertad y con $p=2$, ninguno.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-7))

Con [(5.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-ecm), el parámetro de no centralidad de la F es $\lambda=p\sum\tau_j^2/\sigma^2$, el mismo del diseño de un factor del [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) con $p$ réplicas: lo que cambia es el $\sigma^2$, que ya no lleva la variación de días ni de hornos. La diferencia de dos tratamientos se estima con $\hat\tau_j-\hat\tau_{j'}=\bar y_{\cdot j\cdot}-\bar y_{\cdot j'\cdot}$, de varianza $2\sigma^2/p$.

**Ejemplo 5.11** (la ANOVA de la panadería)

| Fuente | gl | SC | CM | F | p |
|---|---|---|---|---|---|
| Días | 3 | 1,2242 | 0,4081 | 14,13 | 0,0040 |
| Hornos | 3 | 17,8837 | 5,9612 | 206,4 | $<10^{-5}$ |
| Recetas | 3 | 4,5904 | 1,5301 | 52,99 | 0,0001 |
| Error | 6 | 0,1733 | 0,0289 |  |  |
| Total | 15 | 23,8716 |  |  |  |

Medias: fuerza $10{,}8825$, mezcla $10{,}275$, panadera $9{,}8625$ e integral $9{,}43$. El error estándar de una diferencia es $\sqrt{2\cdot0{,}028875/4}=0{,}120$ cm. Con el método de Tukey ([Modelos lineales, cap. 6](https://aaramirez.github.io/mate-modelos-lineales/06-comparaciones-multiples.html)) y el CME del cuadrado, la diferencia honestamente significativa al 5 % es $q_{4,6;0{,}05}\sqrt{\text{CME}/p}=4{,}896\cdot0{,}085=0{,}416$ cm: todas las parejas difieren salvo mezcla contra panadera ($0{,}4125$, $p=0{,}052$). La de fuerza es la más alta.

*Diagrama: **La tabla ANOVA como barras.** Arriba, la suma de cuadrados total, 23,87 con 15 grados de libertad, partida en tramos proporcionales: hornos 17,88, recetas 4,59, días 1,22 y error 0,17. Abajo, los cuatro cuadrados medios en escala logarítmica: hornos 5,96, recetas 1,53, días 0,41 y error 0,0289. Al pie, las tres F con 3 y 6 grados de libertad: recetas 52,99, días 14,13 y hornos 206,4.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-6))

¿Cuánto ganó la panadería? Sin bloquear nada, la F de recetas con los mismos 16 panes es $0{,}95$ ($p=0{,}45$); bloqueando solo por horno, $9{,}86$. La **eficiencia relativa** del [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) se adapta así: un diseño completamente aleatorizado habría juntado en su error los días, los hornos y el error, con cuadrado medio estimado

$$
\hat\sigma^2_{\text{DCA}}=\frac{\text{CM}_{\text{fila}}+\text{CM}_{\text{col}}+(p-1)\,\text{CME}}{p+1}=\frac{0{,}4081+5{,}9612+3\cdot0{,}0289}{5}=1{,}291,
$$

(se suman las sumas de cuadrados de filas, columnas, error y tratamientos, estos con su esperanza bajo $H_0$, y se divide entre $p^2-1$). La eficiencia es $1{,}291/0{,}0289=44{,}7$: cada pan del cuadrado valió por casi 45. Frente a bloques solo por horno, la cuenta es $(\text{CM}_{\text{fila}}+(p-1)\text{CME})/(p\,\text{CME})=4{,}28$.

El precio es la aditividad: si la integral sufriera más en el horno frío, esa interacción no tiene fila en la tabla y se mezcla con el error y con la receta. Antes de creerle a la F se miran los residuos por fila y columna ([Modelos lineales, cap. 7](https://aaramirez.github.io/mate-modelos-lineales/07-diagnostico.html)); la prueba de Tukey del [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) se adapta al cuadrado.

## Estimación de observaciones perdidas

Supón que el primer día se cae la bandeja del horno 1 y se pierde el pan de mezcla. El cuadrado deja de ser balanceado y la tabla del teorema ya no vale tal cual. La solución clásica, de Yates (1933), es rellenar la celda con el valor que **menos** desajusta el modelo.

**Teorema 5.12** (la observación perdida en un cuadrado latino). Si falta la observación de la fila $i$, la columna $k$ y el tratamiento $j$, y $R$, $C$ y $T$ son los totales observados de esa fila, esa columna y ese tratamiento y $G$ el total general observado, el valor $x$ que minimiza la SCE del cuadrado completado es

$$
\hat x=\frac{p\,(R+C+T)-2G}{(p-1)(p-2)}.\tag{5.5}
$$

Con él, la SCE es la de mínimos cuadrados con los $p^2-1$ datos, con $(p-1)(p-2)-1$ grados de libertad.

La idea: la SCE es una parábola en $x$; se deriva y se iguala a cero. Y como el valor que minimiza queda exactamente sobre el ajuste, no aporta residuo.

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-perdida).** Por [(5.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-sc), con los totales $Y_{i\cdot\cdot}$, $Y_{\cdot j\cdot}$ y $Y_{\cdot\cdot k}$ y el total general $Y$ del cuadrado completo,

$$
\text{SCE}=\sum y^2-\frac1p\sum_iY_{i\cdot\cdot}^2-\frac1p\sum_jY_{\cdot j\cdot}^2-\frac1p\sum_kY_{\cdot\cdot k}^2+\frac{2Y^2}{p^2},
$$

porque $\text{SC}_{\text{fila}}=\frac1p\sum Y_{i\cdot\cdot}^2-Y^2/p^2$ y análogas, y $\text{SCT}=\sum y^2-Y^2/p^2$. Con el valor $x$ en la celda, solo dependen de $x$ los términos con $x^2$, $(R+x)^2$, $(C+x)^2$, $(T+x)^2$ y $(G+x)^2$. Derivando,

$$
\frac{d\,\text{SCE}}{dx}=2x-\frac2p(R+x)-\frac2p(C+x)-\frac2p(T+x)+\frac4{p^2}(G+x).
$$

Igualar a cero y multiplicar por $p^2/2$ da $x\,(p^2-3p+2)=p(R+C+T)-2G$, y $p^2-3p+2=(p-1)(p-2)>0$ para $p\ge3$. El coeficiente de $x^2$ en SCE es $1-3/p+2/p^2=(p-1)(p-2)/p^2>0$, así que es un mínimo.

Para cada $x$, $\text{SCE}(x)=\min_\theta\|y(x)-X\theta\|^2$, donde $y(x)$ es el vector completado. Entonces $\min_x\text{SCE}(x)=\min_\theta\min_x\|y(x)-X\theta\|^2$, y para $\theta$ fijo el mínimo en $x$ se alcanza con $x$ igual al ajustado $(X\theta)_{\text{celda}}$, que anula ese sumando. Queda $\min_\theta\sum_{\text{observadas}}(y-X\theta)^2$, la SCE con los $p^2-1$ datos, con un grado de libertad menos. $\blacksquare$

∎

**Ejemplo 5.13** (el pan de mezcla del día 1). Sin el pan del día 1 en el horno 1 (mezcla, 12,11 cm): el día 1 suma $R=29{,}92$, el horno 1 $C=34{,}46$, la mezcla $T=28{,}99$ y los 15 panes $G=149{,}69$. Entonces

$$
\hat x=\frac{4\,(29{,}92+34{,}46+28{,}99)-2\cdot149{,}69}{3\cdot2}=\frac{373{,}48-299{,}38}{6}=12{,}35.
$$

El real era 12,11. Con el cuadrado rellenado, la SCE es $0{,}1516$ y el error tiene 5 grados de libertad; la F de recetas sale $51{,}43$. La prueba exacta, que compara el modelo con y sin recetas sobre los 15 datos, da $F=50{,}58$ ($p=0{,}0004$).

La F con el valor rellenado sale un poco **inflada**: la SCE es correcta, pero la de tratamientos se calcula como si la tabla estuviera completa. Lo directo es comparar el modelo completo con el reducido sobre los datos que hay, como en [Modelos lineales, cap. 5](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html); con varias faltantes, igual.

*Diagrama: **Qué hacer si falta una observación.** Un flujo de arriba abajo. «Falta el pan del día $i$, horno $k$». ¿La falta depende de la receta (por ejemplo, la masa integral se pega y se rompe)? Si sí, no se estima: es un resultado y se informa. Si no, se estima con [(5.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-perdida), se analiza con el error de $(p-1)(p-2)-1$ grados de libertad y la F queda algo inflada, o se usa la exacta del modelo completo contra el reducido. Al costado: si faltan varias, ajustar el modelo a lo que hay. Al pie, el ejemplo: estimado 12,35, F 51,43 aproximada y 50,58 exacta.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-8))

La primera pregunta del diagrama es la importante: si la mezcla se derrumba en el horno caliente, el pan perdido dice algo de la mezcla, y rellenarlo borra justo lo que había que ver.

## Cuadrados latinos ortogonales y grecolatinos (y el problema de los 36 oficiales de Euler)

La panadería tiene cuatro panaderos que amasan distinto. Para bloquear también por panadero sin más panes, hace falta un segundo cuadrado, el de panaderos, en el que cada receta caiga una vez con cada panadero.

**Definición 5.14** (cuadrados ortogonales y grecolatinos). Dos cuadrados latinos $L_1$ y $L_2$ de orden $n$ son **ortogonales** (*orthogonal*) si, al superponerlos, cada uno de los $n^2$ pares ordenados de símbolos $(L_1(i,j),L_2(i,j))$ aparece exactamente una vez. Un conjunto de cuadrados es **mutuamente ortogonal** (*mutually orthogonal Latin squares*, MOLS) si lo son de dos en dos. Dos cuadrados ortogonales superpuestos, con letras latinas y griegas, forman un **cuadrado grecolatino** (*Graeco-Latin square*).

El **diseño grecolatino** agrega al modelo [(5.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-modelo) un cuarto factor, $y=\mu+\alpha_i+\tau_j+\beta_k+\gamma_l+\varepsilon$, con $p-1$ grados de libertad propios: al error le quedan $(p-1)(p-3)$, que con $p=4$ son solo 3. La demostración del [Teorema 5.10](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-anova) vale palabra por palabra, porque la ortogonalidad de los cuadrados es exactamente el balance entre el factor griego y el latino. Un contraejemplo de orden 4: el cíclico $i+j$ y $i+3j$ módulo 4 son latinos los dos, pero no ortogonales: en la celda $(0,0)$ y en la $(2,2)$ los dos dan $(0,0)$.

Para órdenes primos hay una construcción explícita.

**Teorema 5.15** (cuadrados ortogonales módulo un primo). Sea $p$ primo y, para $k\in\{1,\dots,p-1\}$, $L_k(i,j)=(i+kj)\bmod p$ con $i,j\in\{0,\dots,p-1\}$. Entonces cada $L_k$ es un cuadrado latino y, si $k\ne m$, $L_k$ y $L_m$ son ortogonales. Hay así $p-1$ cuadrados latinos mutuamente ortogonales de orden $p$. Lo mismo vale para un orden $q=p^n$, potencia de primo, reemplazando la aritmética módulo $p$ por la del cuerpo finito de $q$ elementos.

La idea: lo único que se usa es que cada número no nulo tiene inverso. Con eso, las ecuaciones lineales que definen «la misma entrada dos veces» tienen solución única.

**Demostración · [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp).** Como $p$ es primo, todo $c\not\equiv0$ tiene inverso módulo $p$ ([Matemáticas discretas, cap. 13](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html)).

**Latino.** En la fila $i$, si $i+kj\equiv i+kj'$, entonces $k(j-j')\equiv0$, y multiplicando por $k^{-1}$, $j\equiv j'$: los valores de la fila son distintos. En la columna $j$, si $i+kj\equiv i'+kj$, entonces $i\equiv i'$. Cada fila y cada columna tienen $p$ valores distintos de $p$ posibles: todos, una vez.

**Ortogonales.** Fija un par $(a,b)$ y busca las celdas con $L_k(i,j)=a$ y $L_m(i,j)=b$:

$$
i+kj\equiv a,\qquad i+mj\equiv b\pmod p.
$$

Restando, $(k-m)j\equiv a-b$, y como $k\ne m$ son distintos módulo $p$, $k-m$ tiene inverso: $j\equiv(k-m)^{-1}(a-b)$, único, y luego $i\equiv a-kj$, único. Cada par aparece exactamente una vez.

**Potencias de primo.** Todo el argumento usa solo que los elementos no nulos tienen inverso para la multiplicación y las reglas de la suma y el producto: vale en cualquier cuerpo. El cuerpo finito $\mathrm{GF}(q)$ tiene $q$ elementos ([Álgebra, cap. 12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html)); se numeran sus elementos de $0$ a $q-1$ y se toma $L_k(i,j)=i+k\cdot j$ en el cuerpo, con $k$ recorriendo los $q-1$ elementos no nulos. $\blacksquare$

∎

Con $q=4$ no sirve la aritmética módulo 4: el 2 no tiene inverso, y $i+2j$ ni siquiera es latino (en la fila 0, $j=0$ y $j=2$ dan lo mismo). El cuerpo de cuatro elementos es $\{0,1,x,x+1\}$ con $x^2=x+1$, donde la suma es el «o exclusivo» de dos bits y el producto se reduce con esa regla. Sus tres elementos no nulos dan los tres cuadrados mutuamente ortogonales de orden 4.

*Diagrama: **Un grecolatino de orden 4 con el cuerpo de cuatro elementos.** Tres cuadrículas: a la izquierda, $L_1=i+j$ con las recetas A a D coloreadas; al centro, $L_2=i+x\cdot j$ con los panaderos α a δ; a la derecha, los dos superpuestos, con las 16 parejas Aα, …, Dδ, cada una una vez. Abajo, el cuerpo $\{0,1,x,x+1\}$ con $x^2=x+1$, por qué falla el módulo 4 y el tercer cuadrado, $i+(x+1)j$, que completa los $n-1=3$ ortogonales.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-9))

> **Laboratorio interactivo: Superpón dos cuadrados latinos y mira si son ortogonales: cada par de letras debe aparecer una sola vez**
>
> Elige el orden y los dos cuadrados: los de la forma $i+kj$ módulo $p$, los del cuerpo de cuatro elementos y el de la panadería. La cuadrícula muestra los dos superpuestos, letra latina y letra griega, y al lado una tabla de $n\times n$ cuenta cuántas veces sale cada pareja: si todas valen 1, son ortogonales. Toca una celda de la tabla para ver dónde cae esa pareja. La lectura dice si los dos son latinos, si son ortogonales y, si no, qué pareja se repite.
>
> Ortogonales = cada casilla de la tabla vale 1. Las letras griegas α, β, γ, δ, ε son los símbolos del segundo cuadrado; en la panadería serían los panaderos.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-lab-2

¿Hasta cuántos se puede llegar? El teorema dice que con $p$ primo hay $p-1$, y no se puede más.

**Teorema 5.16** (a lo sumo n − 1 cuadrados mutuamente ortogonales). Si $L_1,\dots,L_m$ son cuadrados latinos de orden $n\ge2$ mutuamente ortogonales, entonces $m\le n-1$.

La idea: se renombran los símbolos para que todos tengan la misma primera fila; entonces la celda debajo de la esquina obliga a usar un símbolo distinto en cada cuadrado, y no hay suficientes.

**Demostración · [Teorema 5.16](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-cota).** Renombrar los símbolos de un cuadrado no cambia que sea latino ([Proposición 5.7](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-permutar)) ni que sea ortogonal a otro: una biyección de los símbolos de $L_1$ manda pares distintos a pares distintos. Renombra los de cada $L_s$ para que su primera fila sea $0,1,\dots,n-1$. Mira la celda $(2,1)$, en la segunda fila y la primera columna. Su símbolo $c_s=L_s(2,1)$ no es 0, porque la primera columna de $L_s$ ya tiene un 0 en la fila 1. Si dos cuadrados distintos tuvieran $c_s=c_t=c$, el par $(c,c)$ aparecería en la celda $(2,1)$ y también en la celda $(1,c+1)$ de la primera fila, donde los dos valen $c$: dos veces, contra la ortogonalidad de $L_s$ y $L_t$. Así, los $c_s$ son $m$ símbolos distintos entre los $n-1$ no nulos, y $m\le n-1$. $\blacksquare$

∎

Un conjunto de $n-1$ cuadrados mutuamente ortogonales es **completo** y existe exactamente cuando existe un **plano proyectivo** (*projective plane*) de orden $n$, la estructura del [cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html). Con potencias de primo siempre existe; el orden 10 se descartó en 1989 con una búsqueda por computadora y el 12 sigue abierto.

> **Laboratorio interactivo: Busca un grecolatino de orden 2 y mira por qué es imposible; para 3, 4 y 5 el laboratorio lo construye con aritmética modular, y para 6 cuenta el problema de los 36 oficiales**
>
> Elige el orden y apuesta primero: «Creo que existe» o «Creo que no existe». Después pulsa «Revelar». Con 2, el laboratorio prueba los dos únicos cuadrados de orden 2 y muestra la pareja que se repite; con 3 y 5, construye $L_1$ y $L_2$ módulo $p$; con 4, con el cuerpo de cuatro elementos, y con 6 cuenta la historia: Euler, Tarry y los 9408 reducidos. La lectura lleva tu marcador de aciertos.
>
> Un grecolatino de orden n: dos cuadrados latinos superpuestos en los que cada pareja de letra latina y letra griega aparece una sola vez.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-lab-4

Euler publicó en 1782 un trabajo sobre una «nueva especie de cuadrados mágicos» con el problema de los **36 oficiales**: seis regimientos, seis grados, un oficial de cada combinación; ¿se pueden formar en un cuadro de $6\times6$ sin repetir regimiento ni grado en ninguna fila ni columna? Es pedir un grecolatino de orden 6. Euler conjeturó que no existen para ningún orden $4k+2$. Para 6 tenía razón: Gaston Tarry lo demostró en 1900 revisando por clases todos los cuadrados de orden 6. Para los demás se equivocó.

**Teorema 5.17** (Bose, Shrikhande y Parker). Existe un cuadrado grecolatino de orden $n$ para todo $n\ge3$ salvo $n=6$. Para $n=2$ y $n=6$ no existe.

No se demuestra aquí. Las potencias de primo están en el [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp), y el producto de dos grecolatinos da uno del orden producto (ejercicio): eso cubre todo $n\not\equiv2\pmod4$. Para los órdenes $4k+2$, Bose y Shrikhande construyeron uno de orden 22, Parker uno de orden 10 con una computadora, y los tres anunciaron en 1959 la demostración para todo $n\ge10$ (el artículo salió en 1960). En 2022, un grupo de físicos resolvió una versión cuántica del problema de 6, con oficiales «entrelazados».

*Diagrama: **El problema de los 36 oficiales en el tiempo.** Arriba, la pregunta: 36 oficiales, 6 grados por 6 regimientos, en un cuadro de 6 × 6 sin repetir grado ni regimiento en filas ni columnas. Una línea de tiempo con cinco hitos: 1782, Euler plantea el problema y conjetura que no hay grecolatinos de orden $4k+2$; 1900, Tarry prueba que no hay de orden 6; 1938, Bose construye $n-1$ ortogonales con cuerpos finitos; 1959, Bose, Shrikhande y Parker muestran que hay para todo $n$ salvo 2 y 6; 2022, la versión cuántica. Al pie: Euler acertó en 2 y en 6 y se equivocó en 10, 14, 18…* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-10))

### Práctica (en la terminal): Cuadrados latinos con aritmética modular y la ANOVA de la panadería

Vas a construir los cuadrados $(i+kj)\bmod n$ para varios órdenes, comprobar cuáles son latinos y cuáles mutuamente ortogonales, y analizar el cuadrado de la panadería. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `cuadrados_latinos.py` dentro de `diseno-de-experimentos`.

```
"""Cuadrados latinos cíclicos y de la forma (i + k j) mod p: ¿son latinos?, ¿son ortogonales?
Al final, el análisis del cuadrado latino de la panadería.

Uso: python cuadrados_latinos.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
from itertools import combinations

import matplotlib.pyplot as plt
import numpy as np
import statsmodels.formula.api as smf
from scipy import stats
from statsmodels.stats.anova import anova_lm

from panaderia import cargar

def cuadrado(n, k):
    """L_k(i, j) = (i + k j) mod n."""
    i, j = np.indices((n, n))
    return (i + k * j) % n

def es_latino(L):
    n = len(L)
    filas = all(len(set(f)) == n for f in L)
    columnas = all(len(set(c)) == n for c in L.T)
    return filas and columnas

def ortogonales(L, M):
    """Cada par (L[i, j], M[i, j]) aparece una sola vez."""
    pares = set(zip(L.ravel(), M.ravel()))
    return len(pares) == L.size

for n in (4, 5, 6, 7):
    latinos = [k for k in range(1, n) if es_latino(cuadrado(n, k))]
    familia = [cuadrado(n, k) for k in latinos]
    orto = all(ortogonales(A, B) for A, B in combinations(familia, 2))
    print(f"n = {n}: k que dan latino = {latinos};"
          f" mutuamente ortogonales: {orto} ({len(latinos)} cuadrados)")

print("\nEl cíclico de orden 5 (k = 1) superpuesto con el de k = 2:")
L1, L2 = cuadrado(5, 1), cuadrado(5, 2)
for f1, f2 in zip(L1, L2):
    print("  ".join(f"{'ABCDE'[a]}{'abcde'[b]}" for a, b in zip(f1, f2)))

# El cuadrado latino de la panadería: días en filas, hornos en columnas
d = cargar("latino")
print("\n", d.pivot(index="dia", columns="horno", values="receta"))
m = smf.ols("altura ~ C(dia) + C(horno) + C(receta)", data=d).fit()
print(anova_lm(m).round(4))
print(d.groupby("receta")["altura"].mean().sort_values(ascending=False).round(4))

# Tukey con el error del cuadrado latino: (p - 1)(p - 2) = 6 gl
p, cme = 4, m.mse_resid
medias = d.groupby("receta")["altura"].mean()
for a, b in combinations(medias.index, 2):
    dif = medias[a] - medias[b]
    q = abs(dif) / np.sqrt(cme / p)
    print(f"{a:>8} - {b:<8} {dif:+.4f}  p Tukey = {stats.studentized_range.sf(q, p, m.df_resid):.4f}")

fig, ax = plt.subplots(figsize=(5, 4))
for r, g in d.groupby("receta"):
    ax.plot(g["horno"], g["altura"], "o-", label=r)
ax.set_xlabel("horno"); ax.set_ylabel("altura (cm)"); ax.set_xticks([1, 2, 3, 4]); ax.legend()
ax.set_title("Cada receta pasa una vez por cada horno")
plt.tight_layout()
plt.savefig("cuadrados_latinos.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python cuadrados_latinos.py
```

3. Cambia la lista `(4, 5, 6, 7)` por `(8, 9, 11, 13)` y vuelve a correrlo.

**Qué observar:** con $n=5$ y $n=7$ todos los $k$ dan cuadrados latinos mutuamente ortogonales: 4 y 6, la cota $n-1$ del [Teorema 5.16](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-cota). Con $n=4$ solo $k=1$ y $k=3$ dan latinos, y no ortogonales; con $n=6$, solo $k=1$ y $k=5$: módulo un compuesto la construcción falla. Las 25 parejas de orden 5 (Aa, Bc, Ce, …) son distintas. La ANOVA da recetas $F=52{,}99$, días $14{,}13$ y hornos $206{,}45$, y Tukey separa todas las parejas salvo mezcla contra panadera ($p=0{,}0517$). En la gráfica las cuatro líneas bajan juntas del horno 1 al 4.

## Ventajas y desventajas

**Ventajas.** Bloquea **dos fuentes de variación** con $p^2$ unidades, las mismas que pide un diseño en bloques de $p$ bloques que bloquea una sola: en la panadería, eficiencia 44,7 frente al diseño sin bloques. El análisis es tan simple como el de bloques, con sumas de cuadrados que no dependen del orden. Y se generaliza: el grecolatino bloquea tres fuentes.

**Desventajas.**

- **Pocos grados de libertad del error** con $p$ chico (6 con $p=4$). La solución es **replicar el cuadrado** con otros días y sumar los errores.
- Exige **tantos niveles** de fila y de columna como tratamientos. Con cuatro hornos y siete recetas no hay cuadrado: hay un **rectángulo de Youden**, incompleto por un lado y completo por el otro ([cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html)).
- Supone **aditividad**: una interacción con la fila o la columna sesga la comparación sin poder verse.

> **En la práctica.** **Cuadrados latinos fuera de la panadería.** El cuadrado latino nació en los ensayos de campo de Rothamsted. En los **ensayos clínicos cruzados** (*crossover trials*) paciente y periodo son las filas y las columnas, y los **diseños de Williams** eligen el cuadrado para que el efecto que arrastra el tratamiento anterior no sesgue la comparación. En la simulación por computadora, el **hipercubo latino** (*Latin hypercube sampling*), de McKay, Beckman y Conover (1979), reparte puntos en muchas dimensiones con la idea de «una vez por fila y por columna»; está en `scipy.stats.qmc.LatinHypercube` y `pyDOE3.lhs` y elige corridas de simuladores e hiperparámetros. En R, `agricolae::design.lsd` y `design.graeco` generan el cuadrado aleatorizado y `aov` lo analiza; en Python, `statsmodels`. Y todo sudoku resuelto es un cuadrado latino de orden 9.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Escribe un cuadrado latino de orden 5 y comprueba que es latino. ¿Cuántos cuadrados latinos de orden 3 hay? Escríbelos todos en forma reducida.

**Pista.** Para el de orden 3, la primera fila y la primera columna son $0,1,2$; mira qué queda para la celda $(1,1)$.

**Solución.** El cíclico $(i+j)\bmod5$ sirve: cada fila es la anterior corrida un lugar. En un reducido de orden 3, la segunda fila empieza con 1, así que su segunda celda no es 1; si fuera 0, la fila sería $1,0,2$ y la tercera columna tendría dos 2. Debe ser 2, y lo demás queda forzado: el único reducido es $\begin{smallmatrix}0&1&2\\1&2&0\\2&0&1\end{smallmatrix}$. Por [(5.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-conteo), hay $3!\cdot2!\cdot1=12$ cuadrados de orden 3.

**Ejercicio 5.2** ★★☆. Si el pan del día 3 en el horno 2 (fuerza, 11,35) se hubiera perdido, estima su valor con [(5.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-perdida).

**Pista.** Calcula los totales sin ese pan: el día 3 suma $40{,}72$ con él; el horno 2, $41{,}94$; la fuerza, $43{,}53$; el total, $161{,}8$.

**Solución.** $R=40{,}72-11{,}35=29{,}37$, $C=41{,}94-11{,}35=30{,}59$, $T=43{,}53-11{,}35=32{,}18$ y $G=161{,}8-11{,}35=150{,}45$. Entonces $\hat x=[4(29{,}37+30{,}59+32{,}18)-2\cdot150{,}45]/6=(368{,}56-300{,}9)/6=11{,}28$, cerca del real 11,35.

**Ejercicio 5.3** ★★☆. Demuestra que en el cuadrado latino $\operatorname{Var}(\bar y_{\cdot j\cdot}-\bar y_{\cdot j'\cdot})=2\sigma^2/p$ y que su esperanza es $\tau_j-\tau_{j'}$, sin restricciones sobre los parámetros. ¿Por qué no aparecen los $\alpha_i$ ni los $\beta_k$?

**Pista.** El tratamiento $j$ aparece una vez en cada fila y una vez en cada columna: escribe $\bar y_{\cdot j\cdot}$ con el modelo.

**Solución.** $\bar y_{\cdot j\cdot}=\mu+\bar\alpha+\tau_j+\bar\beta+\bar\varepsilon_{\cdot j\cdot}$, con $\bar\alpha$ y $\bar\beta$ las medias de todos los efectos de fila y de columna. En la diferencia, $\mu$, $\bar\alpha$ y $\bar\beta$ se cancelan y queda $\tau_j-\tau_{j'}+\bar\varepsilon_{\cdot j\cdot}-\bar\varepsilon_{\cdot j'\cdot}$. Las dos medias de error promedian $p$ errores distintos e independientes: varianza $\sigma^2/p+\sigma^2/p$.

**Ejercicio 5.4** ★★☆. Construye un cuadrado grecolatino de orden 3 con [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp) y escribe sus nueve parejas.

**Pista.** Toma $L_1=i+j$ y $L_2=i+2j$ módulo 3.

**Solución.** $L_1$ tiene filas $012$, $120$, $201$ y $L_2$, $021$, $102$, $210$. Superpuestos: $(0,0)(1,2)(2,1)$; $(1,1)(2,0)(0,2)$; $(2,2)(0,1)(1,0)$. Las nueve parejas son distintas.

**Ejercicio 5.5** ★★☆. Demuestra que no hay un cuadrado grecolatino de orden 2.

**Pista.** ¿Cuántos cuadrados latinos de orden 2 hay?

**Solución.** Solo dos: $\begin{smallmatrix}0&1\\1&0\end{smallmatrix}$ y $\begin{smallmatrix}1&0\\0&1\end{smallmatrix}$. Un cuadrado con sí mismo repite $(0,0)$ en la diagonal. Los dos distintos dan $(0,1)$ en las celdas $(1,1)$ y $(2,2)$: repetido. También sale del [Teorema 5.16](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-cota): con $n=2$, a lo sumo $n-1=1$ cuadrado.

**Ejercicio 5.6** ★★★. Demuestra que si existen dos cuadrados ortogonales de orden $a$ y dos de orden $b$, existen dos de orden $ab$. Con eso y [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp), muestra que hay grecolatinos de todo orden $n\not\equiv2\pmod4$, $n\ge3$.

**Pista.** Indexa las filas de orden $ab$ con pares $(i,i')$ y las columnas con $(j,j')$, y define $L((i,i'),(j,j'))=(A(i,j),B(i',j'))$.

**Solución.** Sean $A_1\perp A_2$ de orden $a$ y $B_1\perp B_2$ de orden $b$. Define $L_s((i,i'),(j,j'))=(A_s(i,j),B_s(i',j'))$, con símbolos en pares. $L_s$ es latino: en la fila $(i,i')$, si $(j,j')$ y $(k,k')$ dan lo mismo, $j=k$ y $j'=k'$ porque $A_s$ y $B_s$ son latinos; igual por columnas. Ortogonales: un par de símbolos $((x,y),(x',y'))$ pide $A_1(i,j)=x$, $A_2(i,j)=x'$, con $(i,j)$ única por la ortogonalidad de los $A$, y $(i',j')$ única por la de los $B$. Si $n\not\equiv2\pmod4$, cada potencia de primo de su factorización es impar o al menos 4, y tiene grecolatino por [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp); multiplicándolas, hay de orden $n$.

## Con la IA

### Prompt para la IA: Revisa mi cuadrado latino

```
Te pego un cuadrado latino que armé para un experimento. Revisa que sea latino, dime de qué reducido sale y propón cómo aleatorizarlo con una semilla. Antes de analizarlo, pregúntame si filas y columnas pueden interactuar con los tratamientos.
```

### Prompt para la IA: Revisa mi demostración de la cota n − 1

```
Te paso mi demostración de que hay a lo sumo n − 1 cuadrados latinos mutuamente ortogonales de orden n. Revisa dónde uso que renombrar conserva la ortogonalidad y por qué dos cuadrados no comparten el símbolo de la celda (2,1). Señala el primer paso flojo sin corregirlo.
```

## La idea clave

Un cuadrado latino pone cada tratamiento una vez en cada fila y en cada columna, y con eso las tres clasificaciones quedan perpendiculares: la suma de cuadrados se parte en filas, columnas, tratamientos y un error de $(p-1)(p-2)$ grados de libertad, y la F de tratamientos no ve ni el día ni el horno. La aritmética de los cuerpos finitos construye los cuadrados y sus familias ortogonales, que nunca pasan de $n-1$; los grecolatinos existen para todo orden salvo 2 y 6. **Un cuadrado latino bloquea dos fuentes de variación con tantas unidades como tratamientos al cuadrado.**

## Pruébate

### Pruébate

- **¿Cuántas unidades pide un cuadrado latino con 5 tratamientos, y cuántos grados de libertad tiene su error?**
  Respuesta: 25 unidades; el error tiene $(5-1)(5-2)=12$ grados de libertad.
- **¿Por qué la suma de cuadrados de tratamientos no depende de si se ajustan antes las filas o las columnas?**
  Respuesta: Porque cada tratamiento aparece una vez en cada fila y en cada columna: los tres subespacios centrados son perpendiculares.
- **¿Por qué no se puede usar $i+2j$ módulo 4 para construir un cuadrado latino?**
  Respuesta: Porque 2 no tiene inverso módulo 4: en una fila, $j$ y $j+2$ dan el mismo símbolo.
- **¿Qué supone el modelo del cuadrado latino sobre el horno y la receta?**
  Respuesta: Que no interactúan: el horno suma lo mismo a todas las recetas.
- **¿Para qué órdenes no existe un cuadrado grecolatino?**
  Respuesta: Solo para 2 y 6.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un diseño de Williams para ensayos cruzados y cómo se construye para un número par de tratamientos?
   Pista: busca «Williams design crossover balanced for first-order carryover».
2. ¿Qué es un rectángulo de Youden y en qué se diferencia de un cuadrado latino incompleto?
   Pista: busca «Youden square design».
3. ¿Cómo se demostró en 1989 que no existe un plano proyectivo de orden 10, y por qué hizo falta una computadora?
   Pista: busca «Lam projective plane of order 10».
4. ¿Cuántos cuadrados latinos reducidos de orden 11 se conocen, y con qué método se contaron?
   Pista: busca «number of reduced Latin squares order 11 McKay Wanless».

## Para saber más

### Para saber más

- [Latin square](https://en.wikipedia.org/wiki/Latin_square) · definición, conteo, clases y aplicaciones de los cuadrados latinos, en inglés
- [Mutually orthogonal Latin squares](https://en.wikipedia.org/wiki/Mutually_orthogonal_Latin_squares) · cuadrados ortogonales, grecolatinos y el problema de Euler, en inglés
- [Latin squares, NIST/SEMATECH e-Handbook](https://www.itl.nist.gov/div898/handbook/pri/section3/pri3321.htm) · el diseño en cuadrado latino en el manual de estadística de ingeniería del NIST, en inglés
- [Thirty-six officers problem, MathWorld](https://mathworld.wolfram.com/36OfficerProblem.html) · el problema de los 36 oficiales y sus referencias, en inglés
- [Latin hypercube sampling en SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.qmc.LatinHypercube.html) · el hipercubo latino para simulación, en inglés
- [design.lsd en agricolae](https://rdrr.io/cran/agricolae/man/design.lsd.html) · cómo genera R un cuadrado latino aleatorizado, en inglés
