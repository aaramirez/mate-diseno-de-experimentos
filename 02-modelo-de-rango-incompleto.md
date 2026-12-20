---
titulo: "El modelo lineal asociado al diseño: rango incompleto y funciones estimables"
curso: "Diseño de experimentos"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El modelo lineal asociado al diseño: rango incompleto y funciones estimables

*Tres harinas, 18 panes y un modelo con cuatro parámetros: una media general y un efecto por harina. Las ecuaciones normales tienen infinitas soluciones, y cada programa elige una distinta: NumPy dice que el efecto de la harina panadera es 2,34 cm; R, que es 0; la restricción de suma cero, que es −0,20. Los tres tienen razón, porque ese efecto suelto no se puede estimar. Lo que sí se estima, y da lo mismo en los tres, es la diferencia entre dos harinas: 1,14 cm a favor de la de fuerza. Este capítulo demuestra por qué: las inversas generalizadas, las funciones estimables y su teorema de Gauss-Markov, las restricciones de identificación, la hipótesis lineal general en un diseño y la partición de la suma de cuadrados en contrastes ortogonales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html.

El material de Matemática está en proceso de curado: puede tener errores.

En [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/), la matriz $X$ tenía rango completo: $X^\top X$ era invertible y $\hat\beta=(X^\top X)^{-1}X^\top y$ era el único estimador. En un diseño experimental, el modelo natural tiene un parámetro de más, y esa comodidad desaparece. Este capítulo arma la teoría para ese caso: usa la proyección y la matriz sombrero del [cap. 2 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/02-modelo-lineal-como-proyeccion.html), el teorema de Gauss-Markov de rango completo de su [cap. 4](https://aaramirez.github.io/mate-modelos-lineales/04-gauss-markov.html) y la prueba F de su [cap. 5](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html), y los pasa al diseño.

**Observación 2.1** (La panadería). El ejemplo del capítulo es el experimento `dca` de `panaderia.py` (datos simulados con semilla 2026), que el [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) analiza a fondo: 18 panes, 6 de cada harina, en orden de horneado al azar. Con las harinas numeradas $i=1$ panadera, $i=2$ fuerza e $i=3$ integral, los totales son $y_{1\cdot}=59{,}66$, $y_{2\cdot}=66{,}50$ y $y_{3\cdot}=56{,}41$, con $y_{\cdot\cdot}=182{,}57$; las medias, $\bar y_{1\cdot}=9{,}9433$, $\bar y_{2\cdot}=11{,}0833$ y $\bar y_{3\cdot}=9{,}4017$, y la general, $\bar y_{\cdot\cdot}=10{,}1428$.

## El modelo con efectos de tratamiento y su matriz de diseño de rango incompleto

> **Imagínalo así.** Tres amigos se pesan en una balanza que puede tener un error de calibración. Pesan 61, 75 y 58 kilos. ¿Cuánto pesa cada uno y cuánto es el error de la balanza? No se puede saber: si la balanza suma 2 kilos, pesan 59, 73 y 56; si suma 10, pesan 51, 65 y 48. Cualquier reparto explica las lecturas. Pero hay cosas que sí se saben sin importar el reparto: el segundo pesa 14 kilos más que el primero. La diferencia no depende del error de calibración, porque se cancela.

El modelo de un factor con $a$ tratamientos y $r$ réplicas escribe cada respuesta como una media general más un efecto del tratamiento más un error:

$$
y_{ij}=\mu+\tau_i+\varepsilon_{ij},\qquad i=1,\dots,a,\quad j=1,\dots,r,\tag{2.1}
$$

con los $\varepsilon_{ij}$ independientes, de media cero y varianza $\sigma^2$. En forma matricial, $y=X\beta+\varepsilon$ con $\beta=(\mu,\tau_1,\dots,\tau_a)^\top$ de $p=a+1$ parámetros y $X$ de $N\times(a+1)$, $N=ar$: la primera columna es $\mathbf 1$ y la columna $i+1$ es la **indicadora** (*indicator*) del tratamiento $i$, que vale 1 en las filas de ese tratamiento y 0 en las demás.

**Proposición 2.2** (el rango de la matriz de diseño de un factor). La matriz $X=[\mathbf 1\;Z]$, donde $Z$ es la matriz $N\times a$ de las indicadoras de los tratamientos y cada tratamiento tiene al menos una unidad, tiene rango $a$. Su núcleo es la recta generada por $n=(1,-1,\dots,-1)^\top$.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-rango).** **Las indicadoras son independientes.** Cada fila de $Z$ tiene un solo 1, así que dos columnas distintas de $Z$ no tienen unos en la misma fila y su producto interno es cero; cada columna tiene al menos un 1, así que no es nula. Columnas no nulas y perpendiculares dos a dos son linealmente independientes, y $\operatorname{rango}Z=a$.

**La primera columna sobra.** Como cada fila tiene exactamente un 1 en $Z$, $Z\mathbf 1_a=\mathbf 1_N$: la columna de unos es la suma de las indicadoras. Entonces $\operatorname{col}(X)=\operatorname{col}(Z)$ y $\operatorname{rango}X=a$.

**El núcleo.** Por el teorema de la dimensión, el núcleo de $X$ tiene dimensión $(a+1)-a=1$. El vector $n=(1,-1,\dots,-1)^\top$ cumple $Xn=\mathbf 1_N-Z\mathbf 1_a=0$ y no es nulo, así que genera el núcleo. $\blacksquare$

∎

Con la panadería, $X$ es de $18\times4$ y tiene rango 3. El vector $n=(1,-1,-1,-1)^\top$ dice exactamente lo de la balanza: sumar una cantidad $t$ a $\mu$ y restarla a los tres $\tau_i$ no cambia ningún valor ajustado, porque $X(\beta+tn)=X\beta$. Los datos no pueden distinguir $\beta$ de $\beta+tn$.

*Diagrama: **La matriz de diseño del experimento de las tres harinas.** Una cuadrícula de 18 filas (los panes, agrupados por harina en tres franjas de seis) por 4 columnas: $\mathbf 1$, panadera, fuerza e integral. Los unos de cada indicadora se pintan del color de su harina (azul, verde, rojo); los ceros, en gris claro. A la derecha, la cuenta columna a columna: la primera columna es la suma de las otras tres, así que el rango es 3 y no 4. Debajo, el vector del núcleo $n=(1,-1,-1,-1)$ y la igualdad $Xn=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-1))

¿Por qué no quitar la columna que sobra? Se puede, y es lo que hace R por omisión, pero el modelo con $a+1$ parámetros es el que expresa la pregunta del diseño: una media general y lo que cada tratamiento se aparta de ella. Además, en diseños con varios factores (bloques, cuadrados latinos, factoriales) cada factor agrega su propia columna sobrante, y es más limpio tener una teoría que funcione con $X$ de cualquier rango que elegir a mano qué columnas borrar en cada caso.

## Ecuaciones normales sin solución única: inversas generalizadas

Las **ecuaciones normales** (*normal equations*) $X^\top Xb=X^\top y$ siguen caracterizando a los mínimos cuadrados: $b$ minimiza $\|y-Xb\|^2$ si y solo si las cumple ([cap. 2 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/02-modelo-lineal-como-proyeccion.html)). Siempre tienen solución, porque $X^\top y\in\operatorname{col}(X^\top)=\operatorname{col}(X^\top X)$. Lo que cambia es que $X^\top X$ es singular. Con la panadería,

$$
X^\top X=\begin{pmatrix}18&6&6&6\\6&6&0&0\\6&0&6&0\\6&0&0&6\end{pmatrix},\qquad X^\top y=\begin{pmatrix}182{,}57\\59{,}66\\66{,}50\\56{,}41\end{pmatrix},
$$

y la primera fila de $X^\top X$ es la suma de las otras tres.

**Definición 2.3** (inversa generalizada). Una **inversa generalizada** (*generalized inverse*, o inversa g) de una matriz $A$ es cualquier matriz $G$ con

$$
AGA=A.
$$

Se escribe $G=A^-$. Si $A$ es invertible, la única es $A^{-1}$. La **pseudoinversa de Moore-Penrose** (*Moore-Penrose pseudoinverse*) $A^+$ es la única que además cumple $GAG=G$ y que $AG$ y $GA$ son simétricas.

Para $A=X^\top X$ de un factor, una inversa generalizada se obtiene borrando una fila y la columna correspondiente, invirtiendo lo que queda y poniendo ceros en el lugar borrado. Si se borra la primera (la de $\mu$), queda $G_0=\operatorname{diag}(0,\tfrac16,\tfrac16,\tfrac16)$; si se borra la de la panadera, queda la inversa de la matriz de $3\times3$ del modelo con la panadera como referencia. La pseudoinversa se calcula con la descomposición en valores singulares ([Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html)).

**Lema 2.4** (las soluciones de las ecuaciones normales). Si $G$ es una inversa generalizada de $X^\top X$, entonces:

1. $b=GX^\top y$ resuelve las ecuaciones normales.
2. $XGX^\top X=X$, y la matriz $H=XGX^\top$ no depende de $G$: es simétrica, idempotente y es la proyección ortogonal sobre $\operatorname{col}(X)$.
3. Todas las soluciones son $b+t$, con $t$ en el núcleo de $X$.

**Demostración · [Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion).** **Un paso previo.** Si $X^\top XA=X^\top XB$, entonces $XA=XB$: en efecto, $(XA-XB)^\top(XA-XB)=(A-B)^\top(X^\top XA-X^\top XB)=0$, y una matriz $M$ con $M^\top M=0$ es nula, porque la diagonal de $M^\top M$ tiene las normas al cuadrado de sus columnas.

**Parte 2.** Por definición, $X^\top X(GX^\top X)=X^\top X\cdot I$, y el paso previo da $XGX^\top X=X$. Como $X^\top X$ es simétrica, trasponer $X^\top XGX^\top X=X^\top X$ muestra que $G^\top$ también es inversa generalizada, así que $XG^\top X^\top X=X$, y trasponiendo, $X^\top XGX^\top=X^\top$. Si $G_1$ y $G_2$ son dos inversas generalizadas, $XG_1X^\top=XG_1(X^\top XG_2X^\top)=(XG_1X^\top X)G_2X^\top=XG_2X^\top$. Tomando $G_2=G_1^\top$ sale $XG_1X^\top=XG_1^\top X^\top=(XG_1X^\top)^\top$: es simétrica. Es idempotente: $XGX^\top XGX^\top=(XGX^\top X)GX^\top=XGX^\top$. Su imagen está en $\operatorname{col}(X)$ y la contiene, porque $HX=X$. Una matriz simétrica e idempotente con imagen $\operatorname{col}(X)$ es la proyección ortogonal sobre $\operatorname{col}(X)$.

**Parte 1.** $X^\top Xb=X^\top XGX^\top y=X^\top y$, por la igualdad $X^\top XGX^\top=X^\top$ de la parte 2.

**Parte 3.** Si $b$ y $b'$ son soluciones, $X^\top X(b'-b)=0$, y el paso previo (con $A=b'-b$, $B=0$) da $X(b'-b)=0$. Al revés, si $Xt=0$, $X^\top X(b+t)=X^\top Xb=X^\top y$. $\blacksquare$

∎

La parte 2 es la buena noticia: aunque $b$ cambie con $G$, los valores ajustados $\hat y=Xb=Hy$ y los residuos $y-\hat y$ no cambian. La suma de cuadrados del error (*error sum of squares*, SCE), $\text{SCE}=\|y-Hy\|^2$, es la misma con cualquier solución, y con ella $s^2=\text{SCE}/(N-\operatorname{rango}X)$. Con la panadería, $\text{SCE}=5{,}2096$ con $18-3=15$ grados de libertad y $s^2=\text{CME}=0{,}3473$ (el cuadrado medio del error, *mean square error*, CME).

**Ejemplo 2.5** (tres soluciones, los mismos ajustados). Con la panadería, tres inversas generalizadas dan tres soluciones (en cm):

|  | $\mu$ | $\tau_1$ panadera | $\tau_2$ fuerza | $\tau_3$ integral |
|---|---|---|---|---|
| Moore-Penrose | 7,6071 | 2,3362 | 3,4762 | 1,7946 |
| $G_0$ (sin $\mu$) | 0 | 9,9433 | 11,0833 | 9,4017 |
| panadera de referencia | 9,9433 | 0 | 1,14 | −0,5417 |

Las tres difieren en un múltiplo de $n=(1,-1,-1,-1)$: de la primera a la tercera, $t=2{,}3362$. En las tres, $\mu+\tau_i$ es la media de la harina $i$ y $\tau_2-\tau_1=1{,}14$.

*Diagrama: **La recta de las soluciones.** Plano con $\mu$ en el eje horizontal (de −1 a 12) y $\tau_1$, el efecto de la panadera, en el vertical (de −1 a 11). Todas las soluciones de las ecuaciones normales proyectadas en ese plano forman la recta $\mu+\tau_1=9{,}9433$, de pendiente −1. Sobre ella, cuatro puntos: Moore-Penrose (7,61; 2,34), el más cercano al origen en $\mathbb R^4$; suma cero (10,14; −0,20); panadera de referencia (9,94; 0), y sin $\mu$ (0; 9,94). Rótulo: «$\mu$ y $\tau_1$ cambian a lo largo de la recta; su suma, no».* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-2))

*Diagrama: **Tres inversas generalizadas de $X^\top X$.** Tres matrices de $4\times4$ lado a lado. $G_0$: diagonal $(0,\tfrac16,\tfrac16,\tfrac16)$, la fila y la columna de $\mu$ en gris. $G_1$: la panadera de referencia, con la fila y la columna de $\tau_1$ en ceros y el bloque de $3\times3$ invertido. $(X^\top X)^+$: llena, simétrica, sin ceros. Debajo de cada una, la solución $b=GX^\top y$ y una marca verde en lo que coincide: $\tau_2-\tau_1=1{,}14$ y $\mu+\tau_1=9{,}9433$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-3))

> **Laboratorio interactivo: Cambia la inversa generalizada y mira cómo cambian las soluciones de las ecuaciones normales y no cambian las diferencias entre tratamientos**
>
> El laboratorio usa los 18 panes del experimento de las tres harinas. Elige la inversa generalizada (Moore-Penrose, sin $\mu$, panadera, fuerza o integral de referencia, suma cero) o recorre todas las soluciones con el deslizador $t$, que suma $t\,(1,-1,-1,-1)$. Las barras de la izquierda ($\mu$ y los tres $\tau_i$) se mueven; las de la derecha (las tres diferencias $\tau_i-\tau_k$ y las tres medias $\mu+\tau_i$) se quedan quietas. La lectura muestra $G$, la comprobación $X^\top XGX^\top X=X^\top X$, la solución $b$ y la SCE, que tampoco cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-lab-1

## Funciones estimables y el teorema de Gauss-Markov para ellas

Si el parámetro no está determinado por los datos, ¿qué se puede estimar? La respuesta es una definición y un teorema.

**Definición 2.6** (función estimable). Una combinación lineal $\lambda^\top\beta$ de los parámetros es **estimable** (*estimable*) si existe un estimador lineal insesgado de ella: un vector $c\in\mathbb R^N$ con $E(c^\top y)=\lambda^\top\beta$ para todo $\beta$.

**Teorema 2.7** (estimable si y solo si está en el espacio de filas). $\lambda^\top\beta$ es estimable si y solo si $\lambda$ está en el espacio de filas de $X$, es decir, $\lambda=X^\top c$ para algún $c$. Equivalentemente, si y solo si $\lambda$ es perpendicular al núcleo de $X$.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-espacio-filas).** $E(c^\top y)=c^\top X\beta=(X^\top c)^\top\beta$. Esto es igual a $\lambda^\top\beta$ para todo $\beta$ si y solo si $X^\top c=\lambda$ (tomando $\beta$ igual a cada vector de la base canónica). Así que existe tal $c$ si y solo si $\lambda\in\operatorname{col}(X^\top)$, el espacio de filas de $X$. La equivalencia final es el teorema fundamental del álgebra lineal: el espacio de filas es el complemento ortogonal del núcleo. $\blacksquare$

∎

En el modelo de un factor, el núcleo es la recta de $n=(1,-1,\dots,-1)$, así que $\lambda=(\lambda_0,\lambda_1,\dots,\lambda_a)$ es estimable si y solo si $\lambda^\top n=0$:

$$
\lambda_0=\lambda_1+\dots+\lambda_a.\tag{2.2}
$$

**Corolario 2.8** (los contrastes son estimables). En el modelo de un factor: $\mu+\tau_i$ es estimable para cada $i$; $\mu$ y cada $\tau_i$ por separado no lo son, y un **contraste** (*contrast*) $\sum_ic_i\tau_i$ con $\sum_ic_i=0$ siempre es estimable.

**Demostración · [Corolario 2.8](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-contrastes).** Se aplica [(2.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#eq:dde02-condicion). Para $\mu+\tau_i$, $\lambda_0=1$ y $\lambda_i=1$: se cumple. Para $\mu$, $\lambda_0=1\neq0$; para $\tau_i$, $\lambda_0=0\neq1$: no se cumple. Para el contraste, $\lambda_0=0=\sum_ic_i$: se cumple. Explícitamente, $\sum_ic_i\tau_i=\sum_ic_i(\mu+\tau_i)$ porque $\sum_ic_i\mu=0$, una combinación de filas de $X$. $\blacksquare$

∎

*Diagrama: **El espacio de filas y el núcleo.** Una vista en perspectiva de $\mathbb R^3$ que representa el espacio de los $\lambda$ (con $a=2$ tratamientos: $\lambda=(\lambda_0,\lambda_1,\lambda_2)$). Un plano azul es el espacio de filas, $\lambda_0=\lambda_1+\lambda_2$, generado por las filas $(1,1,0)$ y $(1,0,1)$. Una flecha roja perpendicular al plano es el núcleo, $n=(1,-1,-1)$. Sobre el plano, en verde, el contraste $\tau_2-\tau_1=(0,-1,1)$ y la media $\mu+\tau_1=(1,1,0)$: estimables. Fuera del plano, en rojo, $\tau_1=(0,1,0)$, con una línea punteada paralela a $n$ hasta su sombra en el plano: no es estimable, porque tiene componente en la dirección de $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-4))

**Teorema 2.9** (la estimación no depende de la inversa generalizada). Si $\lambda^\top\beta$ es estimable y $b=GX^\top y$ con $G$ cualquier inversa generalizada de $X^\top X$, entonces $\lambda^\top b$ es el mismo para toda $G$, es insesgado y $\operatorname{Var}(\lambda^\top b)=\sigma^2\lambda^\top G\lambda$, que tampoco depende de $G$. Si $\lambda^\top\beta$ no es estimable, $\lambda^\top b$ cambia con la solución elegida.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-invariancia).** Con $\lambda=X^\top c$, $\lambda^\top b=c^\top XGX^\top y=c^\top Hy$, y $H$ no depende de $G$ por el [Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion). Es insesgado: $E(c^\top Hy)=c^\top HX\beta=c^\top X\beta=\lambda^\top\beta$. Su varianza es $\sigma^2\|Hc\|^2=\sigma^2c^\top Hc=\sigma^2c^\top XGX^\top c=\sigma^2\lambda^\top G\lambda$, usando que $H$ es simétrica e idempotente.

Si $\lambda$ no está en el espacio de filas, no es perpendicular al núcleo: hay $t$ con $Xt=0$ y $\lambda^\top t\neq0$. Por el [Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion), $b+t$ también es solución, y $\lambda^\top(b+t)\neq\lambda^\top b$. $\blacksquare$

∎

Con la panadería, $\tau_2-\tau_1$ tiene $\lambda=(0,-1,1,0)$ y $\lambda^\top G_0\lambda=\tfrac16+\tfrac16=\tfrac13$: la varianza de la diferencia estimada es $\sigma^2/3=2\sigma^2/6$, la fórmula $2\sigma^2/r$ del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html).

**Teorema 2.10** (Gauss-Markov para funciones estimables). Si $E(y)=X\beta$ y $\operatorname{Var}(y)=\sigma^2I$, y $\lambda^\top\beta$ es estimable, entonces $\lambda^\top b$ es el **mejor estimador lineal insesgado** de $\lambda^\top\beta$ (MELI, *best linear unbiased estimator*, BLUE): cualquier otro estimador lineal insesgado $d^\top y$ tiene $\operatorname{Var}(d^\top y)\ge\operatorname{Var}(\lambda^\top b)$, con igualdad solo si $d^\top y=\lambda^\top b$.

La idea: todos los estimadores insesgados $d^\top y$ tienen la misma proyección $Hd$ sobre $\operatorname{col}(X)$; el mejor es el que no tiene nada fuera de $\operatorname{col}(X)$, porque lo de afuera solo agrega varianza.

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-gauss-markov).** Por el [Teorema 2.7](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-espacio-filas), $d^\top y$ es insesgado si y solo si $X^\top d=\lambda$. Sea $c$ con $X^\top c=\lambda$, de modo que $\lambda^\top b=c^\top Hy=(Hc)^\top y$. Como $H=XGX^\top$, $Hd=XG(X^\top d)=XG\lambda=XG(X^\top c)=Hc$. Escribe $d=Hd+(I-H)d=Hc+(I-H)d$. Los dos sumandos son perpendiculares, porque $H$ es la proyección ortogonal, así que

$$
\operatorname{Var}(d^\top y)=\sigma^2\|d\|^2=\sigma^2\|Hc\|^2+\sigma^2\|(I-H)d\|^2=\operatorname{Var}(\lambda^\top b)+\sigma^2\|(I-H)d\|^2.
$$

El último término es mayor o igual que cero, y es cero solo si $d=Hc$, es decir, si $d^\top y=\lambda^\top b$. $\blacksquare$

∎

*Diagrama: **Por qué el MELI vive en $\operatorname{col}(X)$.** En $\mathbb R^N$, dibujado como un plano: una recta horizontal azul es $\operatorname{col}(X)$. Los vectores $d$ de los estimadores insesgados ($X^\top d=\lambda$) forman una recta vertical punteada que corta a $\operatorname{col}(X)$ en el punto $Hc$. Tres vectores $d$ desde el origen hasta esa recta: el más corto termina en $Hc$ (verde, el MELI); los otros dos tienen la misma componente $Hc$ más un tramo rojo $(I-H)d$ perpendicular. Rótulo: varianza $=\sigma^2\|d\|^2=\sigma^2\|Hc\|^2+\sigma^2\|(I-H)d\|^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-5))

> **Laboratorio interactivo: Escribe una combinación lineal de los efectos y mira si es estimable: el laboratorio verifica si está en el espacio de filas de X**
>
> Elige los coeficientes de $\lambda^\top\beta=\lambda_0\mu+\lambda_1\tau_1+\lambda_2\tau_2+\lambda_3\tau_3$ con los botones de cada uno (de −3 a 3), o usa los ejemplos ($\tau_2-\tau_1$, $\mu+\tau_2$, $\tau_1$, $\mu$, $2\tau_2-\tau_1-\tau_3$). Antes de comprobar, apuesta si es estimable. El laboratorio escalona la matriz $X$ con la fila $\lambda$ agregada y compara rangos: si el rango no sube, $\lambda$ está en el espacio de filas. La gráfica muestra $\lambda^\top b$ calculado con cinco soluciones distintas de las ecuaciones normales: cinco barras iguales si es estimable, cinco distintas si no; la lectura da además $\lambda^\top n$ y, si es estimable, el valor, su error estándar $s\sqrt{\lambda^\top G\lambda}$ y su intervalo del 95 %.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-lab-2

> **Laboratorio interactivo: La matriz de diseño construida: agrega tratamientos y réplicas y mira la columna que es suma de las otras, el rango y la dimensión del espacio de funciones estimables**
>
> Mueve el número de tratamientos $a$ (de 2 a 6) y de réplicas $r$ (de 1 a 6), o desbalancea quitando unidades a un tratamiento. La gráfica dibuja $X$ como una cuadrícula de colores, con la columna $\mathbf 1$ partida en los tramos de cada indicadora para que se vea que es su suma, y $X^\top X$ al lado. La lectura da $N$, el número de columnas, el rango (calculado por eliminación), la dimensión del núcleo, la de las funciones estimables (el rango) y la de los contrastes ($a-1$), y los grados de libertad del error, $N-a$. Prueba $r=1$: todo sigue estimable, pero el error se queda sin grados de libertad.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-lab-3

*Diagrama: **¿Se puede estimar esto?** Un flujo de arriba abajo. Escribir la pregunta como $\lambda^\top\beta$. ¿$\lambda$ está en el espacio de filas de $X$ (en un factor: ¿$\lambda_0=\sum\lambda_i$?)? Si no: no es estimable; ningún programa la estima, aunque imprima un número; reformular como contraste o agregar una restricción solo para fijar la escala. Si sí: tomar cualquier solución $b=GX^\top y$; informar $\lambda^\top b$ con su error estándar $s\sqrt{\lambda^\top G\lambda}$ y su intervalo $t_{N-\operatorname{rango}X}$; si son varias a la vez, pasar a la sección de inferencia simultánea.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-6))

## Restricciones de identificación y por qué no cambian lo estimable

Los programas no muestran infinitas soluciones: eligen una agregando una **restricción de identificación** (*identifiability constraint*), una condición lineal que deja una sola. Las tres más comunes en un factor son la de **suma cero** (*sum-to-zero*), $\sum_i\tau_i=0$, en la que $\mu$ es la media general y $\tau_i$ es lo que cada tratamiento se aparta de ella; la de **tratamiento de referencia** (*treatment coding*), $\tau_1=0$, que usa R por omisión y en la que $\mu$ es la media de la referencia, y la de **último nivel cero**, $\tau_a=0$, la de algunos programas comerciales como SAS (un paquete estadístico comercial). El [cap. 10 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/10-variables-cualitativas.html) las trata como codificaciones de las indicadoras; aquí interesa por qué ninguna cambia lo que se puede estimar.

**Teorema 2.11** (restricciones de identificación). Sea $X$ de $N\times p$ con rango $k<p$ y sea $R$ una matriz de $(p-k)\times p$ tal que la matriz apilada $\binom XR$ tiene rango $p$. Entonces hay exactamente una solución de las ecuaciones normales que cumple $Rb=0$, y para toda función estimable $\lambda^\top\beta$, $\lambda^\top b$ es el mismo que con cualquier otra solución.

**Demostración · [Teorema 2.11](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-identificacion).** Sea $b_0$ una solución. Por el [Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion), las soluciones son $b_0+t$ con $t\in\mathcal N(X)$, el núcleo de $X$, de dimensión $p-k$. Considera la función lineal $t\mapsto Rt$ de $\mathcal N(X)$ en $\mathbb R^{p-k}$. Es inyectiva: si $t\in\mathcal N(X)$ y $Rt=0$, entonces $\binom XRt=0$ y $t=0$, porque la matriz apilada tiene rango $p$. Una función lineal inyectiva entre espacios de la misma dimensión $p-k$ es biyectiva, así que hay un único $t$ con $Rt=-Rb_0$, y $b_0+t$ es la única solución con $Rb=0$. La segunda parte es el [Teorema 2.9](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-invariancia). $\blacksquare$

∎

La condición sobre $R$ dice que la restricción no debe ser estimable: si una fila de $R$ estuviera en el espacio de filas de $X$, la restricción le pondría un valor a algo que los datos sí determinan, y la apilada no ganaría rango. En un factor, $R=(0,1,\dots,1)$ (suma cero) funciona porque $R\,n=-a\neq0$: la restricción corta la recta de soluciones en un punto.

*Diagrama: **Cuatro restricciones, los mismos contrastes.** Una tabla de cuatro columnas: sin $\mu$ ($\mu=0$), suma cero, panadera de referencia (R) e integral de referencia (último nivel). Filas de arriba, en gris: $\mu$, $\tau_1$, $\tau_2$, $\tau_3$, con valores distintos en cada columna (por ejemplo, $\mu$ = 0; 10,1428; 9,9433; 9,4017). Filas de abajo, en verde, idénticas en las cuatro: $\tau_2-\tau_1=1{,}14$, $\tau_2-\tau_3=1{,}6817$, $\tau_1-\tau_3=0{,}5417$, $\mu+\tau_2=11{,}0833$. Una línea separa lo que depende de la restricción de lo que no.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-7))

### Práctica (en la terminal): Dos soluciones de las ecuaciones normales con NumPy

Vas a resolver las ecuaciones normales del experimento de las tres harinas con la pseudoinversa de `numpy.linalg.pinv`, con la restricción de suma cero y con la panadera de referencia, y a comparar. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `inversas_generalizadas.py` dentro de `diseno-de-experimentos`.

```
"""Las ecuaciones normales del diseño de un factor (los 18 panes de dca), sin solución única.

Uso: python inversas_generalizadas.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
import matplotlib.pyplot as plt
import numpy as np
from panaderia import cargar

d = cargar("dca")
HARINAS = ["panadera", "fuerza", "integral"]
y = d["altura"].to_numpy()
X = np.column_stack([np.ones(len(d))] + [(d["harina"] == h).to_numpy(float) for h in HARINAS])
print("X es de", X.shape, "y tiene rango", np.linalg.matrix_rank(X))
XtX, Xty = X.T @ X, X.T @ y

# 1. Moore-Penrose: la solución de norma mínima
b_mp = np.linalg.pinv(X) @ y

# 2. Restricción de suma cero: agregar la fila (0, 1, 1, 1) con respuesta 0 da rango completo
Xr = np.vstack([X, [0, 1, 1, 1]])
b_sc = np.linalg.solve(Xr.T @ Xr, Xr.T @ np.append(y, 0))

# 3. Otra inversa generalizada: invertir el bloque sin la columna de panadera (la de R)
G = np.zeros((4, 4))
quedan = [0, 2, 3]
G[np.ix_(quedan, quedan)] = np.linalg.inv(XtX[np.ix_(quedan, quedan)])
print("G cumple X'X G X'X = X'X:", np.allclose(XtX @ G @ XtX, XtX))
b_r = G @ Xty

nombres = ["mu", "tau panadera", "tau fuerza", "tau integral"]
print(f"\n{'':14s}{'pinv':>10s}{'suma cero':>11s}{'panadera=0':>12s}")
for k, n in enumerate(nombres):
    print(f"{n:14s}{b_mp[k]:10.4f}{b_sc[k]:11.4f}{b_r[k]:12.4f}")

# Lo que no cambia: las funciones estimables
for b, rotulo in ((b_mp, "pinv"), (b_sc, "suma cero"), (b_r, "panadera=0")):
    print(f"{rotulo:11s} tau1 - tau2 = {b[1] - b[2]:.4f}   mu + tau2 = {b[0] + b[2]:.4f}"
          f"   ajustados iguales: {np.allclose(X @ b, X @ b_mp)}")

# Todas las soluciones: b_mp + t (1, -1, -1, -1), la dirección del núcleo de X
n = np.array([1, -1, -1, -1])
print("mayor |X n| =", np.abs(X @ n).max(), "(cero: n esta en el nucleo de X)")
t = np.linspace(-8, 4, 100)
plt.plot(b_mp[0] + t, b_mp[1] - t, label="soluciones: (mu, tau panadera)")
for b, rotulo in ((b_mp, "pinv"), (b_sc, "suma cero"), (b_r, "panadera = 0")):
    plt.plot(b[0], b[1], "o", label=rotulo)
plt.xlabel("mu")
plt.ylabel("tau panadera")
plt.title("En toda la recta, mu + tau panadera = 9,9433")
plt.legend()
plt.savefig("inversas_generalizadas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python inversas_generalizadas.py
```

**Qué observar:** $X$ es de $18\times4$ con rango 3. La tabla muestra tres soluciones distintas: $\mu$ vale $7{,}6071$ con la pseudoinversa, $10{,}1428$ con suma cero y $9{,}9433$ con la panadera de referencia, y el efecto de la panadera, $2{,}3362$, $-0{,}1994$ y $0$. Pero las tres líneas siguientes dan lo mismo: $\tau_1-\tau_2=-1{,}1400$ y $\mu+\tau_2=11{,}0833$ (la media de la harina de fuerza), y los ajustados son idénticos. La gráfica pone las tres soluciones sobre una misma recta de pendiente −1: es el núcleo de $X$ visto en el plano de $\mu$ y $\tau_1$.

## La hipótesis lineal general en un diseño

La prueba F del [cap. 5 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html) suponía $X$ de rango completo. Con rango incompleto funciona igual, con una condición: que la hipótesis hable solo de cosas estimables.

**Definición 2.12** (hipótesis contrastable). Una hipótesis $H_0:C\beta=0$, con $C$ de $q\times p$ y rango $q$, es **contrastable** (*testable*) si cada fila de $C$ está en el espacio de filas de $X$, es decir, si cada $c_j^\top\beta$ es estimable.

**Teorema 2.13** (la prueba F con rango incompleto). Sea $y\sim N_N(X\beta,\sigma^2I)$, con $X$ de rango $k$, y $H_0:C\beta=0$ contrastable con $C$ de rango $q$. Con cualquier inversa generalizada $G$ de $X^\top X$ y $b=GX^\top y$, la matriz $CGC^\top$ es invertible, no depende de $G$, y bajo $H_0$

$$
F=\frac{(Cb)^\top(CGC^\top)^{-1}(Cb)/q}{\text{SCE}/(N-k)}\sim F_{q,\,N-k}.\tag{2.3}
$$

El numerador es la diferencia $\text{SCE}_0-\text{SCE}$ entre el modelo restringido por $H_0$ y el completo.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-f).** **No depende de $G$.** Como las filas de $C$ están en el espacio de filas, $C=LX$ para alguna $L$ de $q\times N$. Entonces $Cb=LHy$ y $CGC^\top=LXGX^\top L^\top=LHL^\top$, y $H$ no depende de $G$ ([Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion)).

**Es invertible.** $CGC^\top=LHL^\top=(HL^\top)^\top(HL^\top)$, porque $H$ es simétrica e idempotente, y $HL^\top=XGX^\top L^\top=XGC^\top$. Su rango es el de $HL^\top$. Si $HL^\top a=0$, entonces $C^\top a=X^\top L^\top a=X^\top HL^\top a=0$ (porque $X^\top H=X^\top$), y $a=0$ porque las filas de $C$ son independientes. Luego $HL^\top$ tiene rango $q$ y $CGC^\top$, de $q\times q$, es invertible.

**Se reduce al caso de rango completo.** Elige $k$ columnas independientes de $X$ y llama $X_1$ a la matriz que forman: $\operatorname{col}(X_1)=\operatorname{col}(X)$ y cada columna de $X$ es $X_1$ por algo, así que $X=X_1T$ con $T$ de $k\times p$ y rango $k$. El modelo es $y=X_1\gamma+\varepsilon$ con $\gamma=T\beta$, de rango completo. Como $C=LX=(LX_1)T$, la hipótesis es $C_1\gamma=0$ con $C_1=LX_1$ de rango $q$ (porque $C$ lo tiene). Para ese modelo, el [cap. 5 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html) prueba que $(C_1\hat\gamma)^\top(C_1(X_1^\top X_1)^{-1}C_1^\top)^{-1}(C_1\hat\gamma)=\text{SCE}_0-\text{SCE}$ y que la F tiene distribución $F_{q,N-k}$. Y $C_1\hat\gamma=LX_1\hat\gamma=LHy=Cb$, $C_1(X_1^\top X_1)^{-1}C_1^\top=LX_1(X_1^\top X_1)^{-1}X_1^\top L^\top=LHL^\top=CGC^\top$, porque la proyección sobre $\operatorname{col}(X_1)=\operatorname{col}(X)$ es $H$. $\blacksquare$

∎

**Ejemplo 2.14** (las tres harinas valen lo mismo). $H_0:\tau_1=\tau_2=\tau_3$ se escribe con dos filas estimables, $C=\begin{pmatrix}0&1&-1&0\\0&1&0&-1\end{pmatrix}$, de rango $q=2$. Con $G_0$, $Cb=(\bar y_{1\cdot}-\bar y_{2\cdot},\,\bar y_{1\cdot}-\bar y_{3\cdot})=(-1{,}14;\,0{,}5417)$ y $CG_0C^\top=\tfrac16\begin{pmatrix}2&1\\1&2\end{pmatrix}$, cuya inversa es $2\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$. El numerador sin dividir vale $(Cb)^\top(CG_0C^\top)^{-1}Cb=8{,}842$, la suma de cuadrados de las harinas, y

$$
F=\frac{8{,}842/2}{5{,}2096/15}=\frac{4{,}421}{0{,}3473}=12{,}73
$$

con 2 y 15 grados de libertad, valor p $0{,}0006$: las harinas no dan la misma altura. Es la tabla ANOVA (*analysis of variance*, análisis de varianza) del [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html).

¿Y si la hipótesis no es contrastable? «$\tau_1=0$» no lo es: imponerla es solo elegir la restricción de la panadera de referencia, que no cambia los ajustados, así que $\text{SCE}_0=\text{SCE}$ y no hay nada que probar. Un programa que acepte la hipótesis y devuelva un número está contestando otra pregunta, la que implica su codificación (en R, «la panadera vale lo mismo que la referencia»), y conviene saber cuál.

## Contrastes ortogonales y la partición de la suma de cuadrados

Un contraste $L=\sum_ic_i\tau_i$ se estima con $\hat L=\sum_ic_i\bar y_{i\cdot}$, que con $r$ réplicas tiene varianza $\sigma^2\sum_ic_i^2/r$. Su suma de cuadrados (*sum of squares*, SC) es el numerador de su F con un grado de libertad:

$$
\text{SC}(L)=\frac{\hat L^2}{\sum_ic_i^2/r}.\tag{2.4}
$$

**Definición 2.15** (contrastes ortogonales). Dos contrastes $\sum c_i\tau_i$ y $\sum d_i\tau_i$ de un diseño balanceado son **ortogonales** (*orthogonal*) si $\sum_ic_id_i=0$. (Con $n_i$ réplicas distintas, la condición es $\sum_ic_id_i/n_i=0$.)

Bajo normalidad, dos contrastes ortogonales tienen estimadores independientes: $\operatorname{Cov}(\hat L_c,\hat L_d)=\sigma^2\sum_ic_id_i/r=0$, y dos normales conjuntas sin correlación son independientes. Por eso sus sumas de cuadrados se pueden sumar.

**Teorema 2.16** (la partición de la suma de cuadrados de tratamientos). En el diseño de un factor con $a$ tratamientos y $r$ réplicas, si $c_1,\dots,c_{a-1}$ son contrastes ortogonales dos a dos y no nulos, entonces

$$
\text{SC}_{\text{trat}}=r\sum_{i=1}^a(\bar y_{i\cdot}-\bar y_{\cdot\cdot})^2=\sum_{k=1}^{a-1}\text{SC}(c_k).\tag{2.5}
$$

La idea: los contrastes normalizados son una base ortonormal del plano de los vectores que suman cero, y la suma de cuadrados de tratamientos es la norma al cuadrado de un vector de ese plano; Pitágoras hace el resto.

**Demostración · [Teorema 2.16](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-particion).** Sea $S=\{v\in\mathbb R^a:\sum_iv_i=0\}$, de dimensión $a-1$, y sea $v=\sqrt r\,(\bar y_{1\cdot}-\bar y_{\cdot\cdot},\dots,\bar y_{a\cdot}-\bar y_{\cdot\cdot})^\top$. Como el diseño es balanceado, $\bar y_{\cdot\cdot}$ es el promedio de las $\bar y_{i\cdot}$, así que $v\in S$ y $\|v\|^2=\text{SC}_{\text{trat}}$. Cada $c_k$ está en $S$ y los $u_k=c_k/\|c_k\|$ son ortonormales; $a-1$ vectores ortonormales en un espacio de dimensión $a-1$ son una base. Por Pitágoras, $\|v\|^2=\sum_k(u_k^\top v)^2$. Y como $\sum_ic_{ki}=0$, el término $\bar y_{\cdot\cdot}$ se cancela:

$$
u_k^\top v=\frac{\sqrt r}{\|c_k\|}\sum_ic_{ki}\bar y_{i\cdot}=\frac{\sqrt r\,\hat L_k}{\|c_k\|},\qquad(u_k^\top v)^2=\frac{\hat L_k^2}{\sum_ic_{ki}^2/r}=\text{SC}(c_k).\qquad\blacksquare
$$

∎

**Ejemplo 2.17** (fuerza contra las demás). Con las harinas en el orden panadera, fuerza, integral, dos preguntas naturales son «¿la de fuerza supera al promedio de las otras dos?», $c_1=(-1,2,-1)$, y «¿difieren la panadera y la integral?», $c_2=(1,0,-1)$. Son ortogonales: $-1+0+1=0$. Con $r=6$:

- $\hat L_1=-9{,}9433+2\cdot11{,}0833-9{,}4017=2{,}8217$, $\text{SC}(c_1)=2{,}8217^2/(6/6)=7{,}9618$, $F=7{,}9618/0{,}3473=22{,}93$, valor p $0{,}0002$.
- $\hat L_2=9{,}9433-9{,}4017=0{,}5417$, $\text{SC}(c_2)=0{,}5417^2/(2/6)=0{,}8802$, $F=2{,}53$, valor p $0{,}13$.

Y $7{,}9618+0{,}8802=8{,}8420$, la SC de las harinas. Toda la diferencia entre harinas está en la de fuerza; la panadera y la integral no se distinguen con estos datos. Con dos contrastes no ortogonales, como fuerza − panadera, $(−1,1,0)$, con $\text{SC}=3{,}8988$, y panadera − integral, $\text{SC}=0{,}8802$, la suma da $4{,}779$, no $8{,}842$: comparten información y la partición se rompe.

*Diagrama: **Contrastes en el plano de suma cero.** El plano $S=\{c\in\mathbb R^3:c_1+c_2+c_3=0\}$ visto de frente, con los tres ejes del triángulo (panadera, fuerza, integral) a 120°. Dos flechas verdes en ángulo recto: $c_1=(-1,2,-1)$, «fuerza contra las demás», y $c_2=(1,0,-1)$, «panadera contra integral». Una flecha roja, $(-1,1,0)$, «fuerza contra panadera», a 30° de $c_1$ y 120° de $c_2$: no es perpendicular a $c_2$. Rótulo: un par ortogonal es una base del plano y reparte la SC sin sobrantes.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-8))

*Diagrama: **La partición de la suma de cuadrados de harinas.** Arriba, una barra de largo 8,8420 (SC de harinas, 2 gl). En el medio, la misma barra partida en dos tramos ortogonales: 7,9618 (fuerza contra las demás, verde) y 0,8802 (panadera contra integral, azul), que llenan la barra exacta. Abajo, dos tramos no ortogonales: 3,8988 (fuerza − panadera) y 0,8802 (panadera − integral), que suman 4,779 y dejan un hueco rayado: la suma no es la SC de harinas.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-9))

> **Laboratorio interactivo: Contrastes ortogonales: elige dos contrastes entre tres harinas y mira cómo sus sumas de cuadrados suman exactamente la de tratamientos; prueba unos no ortogonales y mira que ya no**
>
> Con los 18 panes del experimento de las tres harinas, elige los coeficientes de dos contrastes (el tercero de cada uno se ajusta solo para que sumen cero) o usa los pares guardados: Helmert (fuerza contra las demás y panadera contra integral), polinomial, y uno no ortogonal. La gráfica dibuja los dos contrastes como flechas en el plano de suma cero, con el ángulo entre ellos, y una barra con sus dos SC frente a la SC de harinas, 8,8420. La lectura da cada $\hat L$, su SC, su F y su valor p, el producto $\sum c_id_i$ y la diferencia entre la suma de las SC y la SC de harinas.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-lab-4

Si los dos contrastes se eligen después de mirar los datos (por ejemplo, porque la fuerza salió la más alta), la F de cada uno ya no tiene la distribución que dice la tabla: el valor p está sesgado hacia abajo. Para preguntas planeadas antes del experimento, los contrastes ortogonales son la herramienta natural. Para preguntas sugeridas por los datos, se necesita la inferencia simultánea de la sección siguiente.

## Inferencia simultánea en el diseño (los métodos de Tukey y Scheffé están en Modelos lineales)

Los métodos de comparaciones múltiples (Bonferroni, Tukey, Scheffé) están demostrados en el [cap. 6 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/06-comparaciones-multiples.html). Lo que el diseño agrega es qué familia de comparaciones tiene sentido, y eso lo dice este capítulo: solo las funciones estimables. En un factor, la familia natural son los contrastes, que forman un espacio de dimensión $a-1$, y esa dimensión es la que aparece en la constante de Scheffé.

**Proposición 2.18** (Scheffé sobre los contrastes estimables). En el modelo de un factor con $a$ tratamientos, $r$ réplicas y errores normales, con probabilidad $1-\alpha$, simultáneamente para todos los contrastes $\sum c_i\tau_i$,

$$
\sum_ic_i\tau_i\in\sum_ic_i\bar y_{i\cdot}\pm\sqrt{(a-1)F_{a-1,N-a;\alpha}}\;s\sqrt{\textstyle\sum_ic_i^2/r}.
$$

La justificación es la del [cap. 6 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/06-comparaciones-multiples.html) con el espacio de contrastes en el lugar del espacio de coeficientes: por Cauchy-Schwarz, el máximo de la $t$ de un contraste, sobre todos los contrastes, es la raíz de $(a-1)$ veces la F de la [Teorema 2.13](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-f) con $q=a-1$, así que el intervalo de Scheffé falla para algún contraste exactamente cuando esa F rechaza.

**Ejemplo 2.19** (las tres diferencias de harinas a la vez). Con $s^2=0{,}3473$, 15 grados de libertad y error estándar de una diferencia $s\sqrt{2/6}=0{,}3402$, los semianchos de los intervalos del 95 % para las tres diferencias son:

| método | constante | semiancho |
|---|---|---|
| $t$ individual (sin corregir) | $t_{15;0{,}025}=2{,}131$ | 0,725 |
| Tukey | $q_{3,15;0{,}05}/\sqrt2=2{,}597$ | 0,884 |
| Bonferroni (3 comparaciones) | $t_{15;0{,}05/6}=2{,}694$ | 0,917 |
| Scheffé (todos los contrastes) | $\sqrt{2F_{2,15;0{,}05}}=2{,}714$ | 0,923 |

Con Tukey: fuerza − panadera $1{,}14\pm0{,}884$, de $0{,}256$ a $2{,}024$; fuerza − integral $1{,}6817\pm0{,}884$, de $0{,}798$ a $2{,}566$; panadera − integral $0{,}5417\pm0{,}884$, que contiene el cero. La de fuerza supera a las dos y las otras dos no se distinguen, como dijo la partición. Scheffé es el más ancho para pares, pero cubre además cualquier contraste: «fuerza contra el promedio de las otras dos», $1{,}4108\pm0{,}800$, que no estaba en la lista de Tukey.

*Diagrama: **Cuatro maneras de proteger tres comparaciones.** Un gráfico de intervalos con las tres diferencias en filas (fuerza − panadera 1,14; fuerza − integral 1,68; panadera − integral 0,54) y el eje horizontal de −0,5 a 2,8 cm con una línea vertical en el cero. En cada fila, cuatro intervalos apilados con el mismo centro: $t$ individual (±0,725, gris), Tukey (±0,884, verde), Bonferroni (±0,917, azul) y Scheffé (±0,923, rojo). Solo los de panadera − integral cruzan el cero.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-10))

La regla práctica: si las comparaciones son todas las parejas, Tukey; si son unas pocas planeadas, Bonferroni o contrastes ortogonales con su F; si se buscan en los datos, Scheffé. Y en cualquier caso, solo funciones estimables: un intervalo para «el efecto de la panadera» no tiene sentido, porque depende de la restricción que eligió el programa.

> **En la práctica.** **El rango incompleto en el software.** NumPy resuelve con `numpy.linalg.lstsq` o `pinv`, que dan la solución de Moore-Penrose; `statsmodels` con fórmulas (`ols("altura ~ C(harina)")`) quita una columna con la codificación de referencia, y `C(harina, Sum)` usa la de suma cero; R hace lo mismo con `contrasts(f) <- contr.sum`, y `lm` marca con `NA` los coeficientes de las columnas que sobran si la matriz tiene más dependencias de las previstas. SAS usa una inversa generalizada que pone en cero el último nivel e imprime la advertencia «the X'X matrix has been found to be singular»: es la forma de avisar que los coeficientes sueltos no son estimables. Las bibliotecas de aprendizaje automático tienen el mismo problema con la **codificación one-hot** (*one-hot encoding*) completa más un intercepto, la «trampa de las variables ficticias», y la resuelven con `drop="first"` o con regularización, que elige la solución de norma mínima como la pseudoinversa.

## Ejercicios

**Ejercicio 2.1** ★☆☆. En el modelo de un factor con $a=4$ tratamientos, ¿cuáles son estimables? (a) $\tau_1-\tau_3$; (b) $\mu+\tfrac14\sum_i\tau_i$; (c) $\tau_1+\tau_2$; (d) $2\mu+\tau_1+\tau_4$.

**Pista.** Usa [(2.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#eq:dde02-condicion): $\lambda_0=\lambda_1+\lambda_2+\lambda_3+\lambda_4$.

**Solución.** (a) Sí: $0=1-1$. (b) Sí: $1=4\cdot\frac14$; es la media de las cuatro medias de tratamiento. (c) No: $0\neq2$. (d) Sí: $2=1+1$; es $(\mu+\tau_1)+(\mu+\tau_4)$.

**Ejercicio 2.2** ★☆☆. Con los datos de la panadería, calcula $\text{SC}$ y $F$ del contraste «fuerza contra integral», $(0,1,-1)$, y di si es ortogonal a «fuerza contra panadera», $(-1,1,0)$.

**Pista.** $\text{SC}=\hat L^2/(\sum c_i^2/r)$ con $r=6$, y la ortogonalidad es $\sum c_id_i=0$.

**Solución.** $\hat L=11{,}0833-9{,}4017=1{,}6817$, $\text{SC}=1{,}6817^2/(2/6)=8{,}484$ y $F=8{,}484/0{,}3473=24{,}43$. El producto es $0\cdot(-1)+1\cdot1+(-1)\cdot0=1\neq0$: no son ortogonales.

**Ejercicio 2.3** ★★☆. Verifica que $G_0=\operatorname{diag}(0,\tfrac16,\tfrac16,\tfrac16)$ es una inversa generalizada de la $X^\top X$ de la panadería, calcula $b=G_0X^\top y$ y comprueba que no es la de Moore-Penrose.

**Pista.** Multiplica $X^\top XG_0$ primero: sus columnas son fáciles.

**Solución.** $X^\top XG_0$ tiene primera columna nula y las otras tres son las columnas 2 a 4 de $X^\top X$ divididas entre 6: $(1,1,0,0)^\top$, $(1,0,1,0)^\top$ y $(1,0,0,1)^\top$. Multiplicada por $X^\top X$, la primera columna del producto es $(1,1,0,0)^\top6+(1,0,1,0)^\top6+(1,0,0,1)^\top6=(18,6,6,6)^\top$ y las otras dan las columnas 2 a 4 de $X^\top X$: se recupera $X^\top X$. $b=G_0X^\top y=(0;\,9{,}9433;\,11{,}0833;\,9{,}4017)$. No es la de Moore-Penrose, porque esa exige que $X^\top XG$ sea simétrica, y $X^\top XG_0$ tiene la primera columna nula y la primera fila igual a $(0,1,1,1)$.

**Ejercicio 2.4** ★★☆. Encuentra un tercer contraste ortogonal a $c_1=(-1,2,-1)$ en el caso de las tres harinas, distinto de múltiplos de $c_2=(1,0,-1)$, o demuestra que no existe.

**Pista.** El plano de suma cero tiene dimensión 2.

**Solución.** No existe. Los contrastes viven en $S$, de dimensión $a-1=2$; los perpendiculares a $c_1$ dentro de $S$ forman una recta, que es la de $c_2$. Por eso la partición [(2.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#eq:dde02-particion) usa exactamente $a-1$ contrastes.

**Ejercicio 2.5** ★★☆. Demuestra que si $\lambda^\top\beta$ y $\gamma^\top\beta$ son estimables, $\operatorname{Cov}(\lambda^\top b,\gamma^\top b)=\sigma^2\lambda^\top G\gamma$, sin importar $G$.

**Pista.** Escribe $\lambda=X^\top c$ y $\gamma=X^\top e$, y usa que $\lambda^\top b=c^\top Hy$.

**Solución.** $\operatorname{Cov}(c^\top Hy,e^\top Hy)=\sigma^2c^\top HHe=\sigma^2c^\top He=\sigma^2c^\top XGX^\top e=\sigma^2\lambda^\top G\gamma$. Como $H$ no depende de $G$, tampoco el resultado.

**Ejercicio 2.6** ★★☆. Con réplicas desiguales $n_1,\dots,n_a$, demuestra que $\operatorname{Var}(\sum c_i\bar y_{i\cdot})=\sigma^2\sum c_i^2/n_i$ y que dos contrastes tienen estimadores incorrelacionados si y solo si $\sum c_id_i/n_i=0$.

**Pista.** Las medias de tratamientos distintos son independientes, con varianza $\sigma^2/n_i$.

**Solución.** $\operatorname{Var}(\sum c_i\bar y_{i\cdot})=\sum c_i^2\sigma^2/n_i$ por independencia. $\operatorname{Cov}(\sum c_i\bar y_{i\cdot},\sum d_i\bar y_{i\cdot})=\sum_ic_id_i\operatorname{Var}\bar y_{i\cdot}=\sigma^2\sum c_id_i/n_i$, que es cero si y solo si $\sum c_id_i/n_i=0$.

**Ejercicio 2.7** ★★★. Demuestra que la pseudoinversa da la solución de norma mínima: si $b^+=X^+y$ y $b$ es otra solución de las ecuaciones normales, $\|b\|\ge\|b^+\|$. Úsalo para explicar por qué, en la panadería, $\mu^+=\tfrac34\bar y_{\cdot\cdot}$.

**Pista.** $b^+$ está en el espacio de filas de $X$ y $b-b^+$ en el núcleo. Para la segunda parte, minimiza $\|b^++tn\|^2$ en $t$.

**Solución.** $X^+=X^\top(XX^\top)^+$, así que $b^+=X^\top w$ está en el espacio de filas, perpendicular al núcleo, y $b-b^+\in\mathcal N(X)$. Por Pitágoras $\|b\|^2=\|b^+\|^2+\|b-b^+\|^2\ge\|b^+\|^2$. En la panadería, las soluciones son $(t,\bar y_{1\cdot}-t,\bar y_{2\cdot}-t,\bar y_{3\cdot}-t)$; la norma al cuadrado $t^2+\sum_i(\bar y_{i\cdot}-t)^2$ tiene derivada $2t-2\sum_i(\bar y_{i\cdot}-t)=8t-6\bar y_{\cdot\cdot}$, que se anula en $t=\tfrac34\bar y_{\cdot\cdot}=\tfrac34\cdot10{,}1428=7{,}6071$.

**Ejercicio 2.8** ★★★. En un diseño en bloques completos, $y_{ij}=\mu+\tau_i+\beta_j+\varepsilon_{ij}$ con $a$ tratamientos y $b$ bloques. Demuestra que el rango de $X$ es $a+b-1$ y que $\tau_1-\tau_2$ es estimable pero $\tau_1+\beta_1$ no.

**Pista.** Hay dos columnas sobrantes: $\mathbf 1$ es la suma de las indicadoras de tratamiento y también la suma de las de bloque. El núcleo lo generan $(1,-\mathbf 1_a,0)$ y $(1,0,-\mathbf 1_b)$.

**Solución.** $X=[\mathbf 1\;Z_\tau\;Z_\beta]$ con $1+a+b$ columnas. Los vectores $n_1=(1,-\mathbf 1_a,\mathbf 0_b)$ y $n_2=(1,\mathbf 0_a,-\mathbf 1_b)$ están en el núcleo y son independientes. Si $X(\mu,\tau,\beta)=0$, la celda $(i,j)$ da $\mu+\tau_i+\beta_j=0$ para todo $i,j$; restando celdas, $\tau_i=\tau_1$ y $\beta_j=\beta_1$, y el vector es $(\mu,\tau_1\mathbf 1,\beta_1\mathbf 1)$ con $\mu=-\tau_1-\beta_1$, una combinación de $n_1$ y $n_2$. El núcleo tiene dimensión 2 y el rango es $a+b-1$. $\tau_1-\tau_2$, con $\lambda=(0,1,-1,0,\dots,0)$, es perpendicular a $n_1$ y a $n_2$: estimable. $\tau_1+\beta_1$ tiene $\lambda^\top n_1=-1\neq0$: no. El [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) usa este modelo.

## Con la IA

### Prompt para la IA: ¿Es estimable?

```
Dame funciones lineales de los parámetros de un modelo de un factor o de bloques completos (por ejemplo, $\mu+\tau_2$, $\tau_1-\beta_2$, $\tau_1+\tau_2-2\tau_3$) de a una. Yo diré si son estimables y por qué, usando el espacio de filas o el núcleo. Corrígeme sin darme la respuesta antes de que conteste.
```

### Prompt para la IA: Revisa mi demostración

```
Te voy a pasar mi demostración de que $\lambda^\top b$ no depende de la inversa generalizada cuando $\lambda^\top\beta$ es estimable. Revisa dónde uso que $XGX^\top$ no depende de $G$ y si probé eso o lo supuse. Señala el primer paso flojo sin darme la demostración.
```

## La idea clave

En un diseño, el modelo con una media y un efecto por tratamiento tiene una columna de más: la de unos es la suma de las indicadoras, y la matriz $X$ pierde rango. Las ecuaciones normales tienen infinitas soluciones, una por cada inversa generalizada o por cada restricción de identificación, y todas dan los mismos ajustados, porque $XGX^\top$ es siempre la proyección sobre $\operatorname{col}(X)$. Lo que los datos determinan son las funciones estimables, las que están en el espacio de filas de $X$: en un factor, las medias de tratamiento y los contrastes. Para ellas el estimador no depende de la solución, es el mejor lineal insesgado y entra en las pruebas F y en los intervalos simultáneos. **En un diseño solo se estima lo que está en el espacio de filas de X: los contrastes, no los efectos sueltos.**

## Pruébate

### Pruébate

- **¿Por qué la matriz de diseño de un factor con intercepto no tiene rango completo?**
  Respuesta: Porque la columna de unos es la suma de las indicadoras de los tratamientos.
- **¿Qué cosas no cambian al cambiar la inversa generalizada?**
  Respuesta: Los ajustados, los residuos, la SCE y toda función estimable con su varianza.
- **¿Cómo se reconoce una función estimable en un factor?**
  Respuesta: $\lambda_0=\lambda_1+\dots+\lambda_a$: el coeficiente de $\mu$ es la suma de los de los $\tau_i$.
- **¿Por qué el efecto $\tau_1$ de la panadera no es estimable?**
  Respuesta: Porque sumar $t$ a $\mu$ y restarlo a todos los $\tau_i$ no cambia los ajustados, y $\tau_1$ cambia.
- **¿Cuántos contrastes ortogonales parten la SC de tratamientos con $a$ tratamientos?**
  Respuesta: $a-1$, los grados de libertad de los tratamientos.
- **¿Por qué Scheffé usa $a-1$ en su constante?**
  Respuesta: Porque es la dimensión del espacio de contrastes estimables.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la descomposición en valores singulares (SVD, *singular value decomposition*) y cómo se usa para calcular la pseudoinversa en la práctica numérica?
   Pista: busca «SVD pseudoinverse numerical rank tolerance».
2. ¿Qué es la inversa generalizada reflexiva y en qué se diferencia de la de mínimos cuadrados?
   Pista: busca «reflexive generalized inverse least squares g-inverse Rao».
3. ¿Por qué la regularización de cresta da, en el límite de penalización cero, la solución de Moore-Penrose?
   Pista: busca «ridge regression limit minimum norm solution».
4. ¿Qué son las funciones estimables en los modelos de efectos aleatorios y cómo cambia la pregunta en un modelo mixto?
   Pista: busca «estimable functions mixed models SAS ESTIMATE statement».
5. ¿Qué son las codificaciones de Helmert y polinomial en R y cómo se relacionan con contrastes ortogonales?
   Pista: busca «contr.helmert contr.poly orthogonal».

## Para saber más

### Para saber más

- [Generalized inverse](https://en.wikipedia.org/wiki/Generalized_inverse) · tipos de inversas generalizadas y sus propiedades, en inglés
- [Moore–Penrose inverse](https://en.wikipedia.org/wiki/Moore%E2%80%93Penrose_inverse) · la pseudoinversa y la solución de norma mínima, en inglés
- [Contrast (statistics)](https://en.wikipedia.org/wiki/Contrast_%28statistics%29) · contrastes y contrastes ortogonales, en inglés
- [Scheffé's method](https://en.wikipedia.org/wiki/Scheff%C3%A9%27s_method) · intervalos simultáneos para todos los contrastes, en inglés
- [numpy.linalg.pinv](https://numpy.org/doc/stable/reference/generated/numpy.linalg.pinv.html) · la pseudoinversa en NumPy, en inglés
- [Contrasts en statsmodels](https://www.statsmodels.org/stable/contrasts.html) · codificaciones de tratamiento, suma, Helmert y polinomial, en inglés
