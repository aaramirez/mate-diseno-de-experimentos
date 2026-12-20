---
titulo: "Diseños factoriales 2ⁿ, 3ⁿ y pⁿ"
curso: "Diseño de experimentos"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diseños factoriales 2ⁿ, 3ⁿ y pⁿ

*Cuando cada factor tiene solo dos niveles, el factorial se vuelve álgebra de signos: cada receta es un vértice de un cubo, cada efecto es la diferencia entre dos caras y cada interacción, el producto de columnas de ±1. Este capítulo fija la notación (1), a, b, ab…, demuestra que los 2ⁿ − 1 efectos son contrastes ortogonales con la misma varianza, deduce el algoritmo de Yates como un producto de Kronecker, analiza el 2⁴ de una réplica de la panadería con el gráfico normal de Daniel y pasa a tres niveles, donde la interacción de un 3² se parte en dos componentes, AB y AB², con aritmética módulo 3, que se generaliza a cualquier primo p.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 7](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html) cruzó factores con cualquier número de niveles y analizó el resultado con la tabla ANOVA. Aquí se especializa en el caso que domina la práctica: $n$ factores de dos niveles, el **factorial 2ⁿ** (*2ⁿ factorial design*). Con dos niveles cada efecto tiene un grado de libertad y es un contraste, y todo el análisis cabe en una tabla de signos. Al final se pasa a tres niveles y a $p$ niveles con $p$ primo, donde la aritmética modular de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html) ordena las interacciones. Los capítulos [9](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html) y [10](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html), confusión y fracciones, descansan sobre lo de este.

## Sistemas de notación: (1), a, b, ab… y los signos ±1

> **Imagínalo así.** Un interruptor de luz tiene dos posiciones. Con tres interruptores hay $2^3=8$ combinaciones, y se pueden nombrar diciendo solo cuáles están encendidos: «ninguno», «el primero», «el primero y el segundo»… Así nombra Yates los tratamientos de un 2ⁿ.

Cada factor tiene un nivel **bajo** y uno **alto**. Para un factor cuantitativo se usa la **variable codificada** (*coded variable*) $x=(\text{nivel}-\text{centro})/\text{semiamplitud}$, que vale $-1$ en el bajo y $+1$ en el alto. Para uno cualitativo, la asignación es una convención.

**Observación 8.1** (La panadería). El experimento `f2a3`, el mismo del [cap. 7](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html), con 2 réplicas: A, la harina (panadera $-1$, de fuerza $+1$); B, la levadura, $x_B=(\text{g/kg}-20)/5$ (15 y 25 g/kg), y C, la temperatura, $x_C=(°\text{C}-200)/20$ (180 y 220 °C). La respuesta es la altura del pan en centímetros. En los CSV que deja `panaderia.py`, las columnas codificadas son `a`, `b` y `c`, en minúscula. Los datos son ficticios.

En la **notación de Yates** (*Yates notation*), cada tratamiento se nombra con las letras minúsculas de los factores que están en el nivel alto, y $(1)$ es el que tiene todos en el bajo. El símbolo nombra también el **total** de las $r$ observaciones de ese tratamiento. El **orden estándar** (*standard order*) agrega cada factor nuevo multiplicando por su letra lo que ya había: $(1), a$; luego $b, ab$; luego $c, ac, bc, abc$. Equivale a contar en binario con A como el dígito de las unidades.

| tratamiento | $x_A$ | $x_B$ | $x_C$ | receta | total (2 panes) |
|---|---|---|---|---|---|
| $(1)$ | $-$ | $-$ | $-$ | panadera, 15 g, 180 °C | 19,07 |
| $a$ | $+$ | $-$ | $-$ | fuerza, 15 g, 180 °C | 20,91 |
| $b$ | $-$ | $+$ | $-$ | panadera, 25 g, 180 °C | 18,83 |
| $ab$ | $+$ | $+$ | $-$ | fuerza, 25 g, 180 °C | 23,47 |
| $c$ | $-$ | $-$ | $+$ | panadera, 15 g, 220 °C | 17,73 |
| $ac$ | $+$ | $-$ | $+$ | fuerza, 15 g, 220 °C | 18,75 |
| $bc$ | $-$ | $+$ | $+$ | panadera, 25 g, 220 °C | 18,84 |
| $abc$ | $+$ | $+$ | $+$ | fuerza, 25 g, 220 °C | 22,17 |

Para los factoriales de tres niveles se usa otra notación: los niveles se numeran 0, 1 y 2 y un tratamiento es una cadena de dígitos, como $021$. Con dos niveles, 0 y 1 equivalen a $-1$ y $+1$.

*Diagrama: **El cubo del 2³.** Un cubo en perspectiva con los ejes A (harina, hacia la derecha), B (levadura, hacia el fondo) y C (temperatura, hacia arriba). En cada vértice, el nombre del tratamiento y su total: $(1)$ 19,07 en el origen, $a$ 20,91, $b$ 18,83, $ab$ 23,47 abajo; $c$ 17,73, $ac$ 18,75, $bc$ 18,84, $abc$ 22,17 arriba. Los vértices de la cara derecha ($x_A=+1$, harina de fuerza) en verde y los de la izquierda en azul.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-1))

## Efectos principales e interacciones como contrastes ortogonales

El **efecto** de A es la media de los panes con A alto menos la de los panes con A bajo: la cara derecha del cubo contra la izquierda. Con los totales,

$$
A=\frac{a+ab+ac+abc-(1)-b-c-bc}{4r}=\frac{85{,}30-74{,}47}{8}=1{,}3538 .
$$

La interacción AB es la mitad de la diferencia entre el efecto de A con B alto y con B bajo; desarrollada, sus signos son el producto de las columnas de A y de B. Así se arma la **tabla de signos** (*table of signs*): la columna de una interacción es el producto, entrada por entrada, de las columnas de sus letras.

**Definición 8.2** (contraste y efecto de un 2ⁿ). Sea $S$ un conjunto no vacío de factores de un $2^n$ con $r$ réplicas, y para cada tratamiento $t$ sea $s_S(t)=\prod_{k\in S}x_k(t)$ su signo en la columna de $S$. El **contraste** de $S$ es $L_S=\sum_ts_S(t)\,y_t$, con $y_t$ el total del tratamiento $t$; el **efecto** de $S$ es $L_S/(r2^{n-1})$, y su **suma de cuadrados**, $\text{SC}_S=L_S^2/(r2^n)$.

*Diagrama: **La tabla de signos del 2³.** Ocho filas en orden estándar, de $(1)$ a $abc$, y ocho columnas: I (todo $+$), A, B, AB, C, AC, BC, ABC. Los $+$ en celdas verdes y los $-$ en celdas naranjas. Cada columna salvo I tiene cuatro de cada uno; la columna AB es el producto de A por B, fila por fila. Debajo de cada columna, su contraste con los totales de la panadería: 159,77; 10,83; 6,85; 5,11; −4,79; −2,13; 2,21 y −0,49.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-2))

**Teorema 8.3** (los efectos de un 2ⁿ son ortogonales). En un $2^n$ con $r$ réplicas y observaciones independientes de varianza $\sigma^2$:

1. Cada columna de signos de un $S\ne\varnothing$ suma cero, y dos columnas distintas son ortogonales.
2. Cada efecto se estima con varianza $\sigma^2/(r2^{n-2})$, y los efectos de conjuntos distintos no están correlacionados.
3. En la regresión de $y$ sobre las $2^n$ columnas de signos (incluida la de unos), el coeficiente de $S$ es $L_S/(r2^n)$: el efecto es el doble del coeficiente.
4. $\text{SC}_S$ es la suma de cuadrados del contraste de un grado de libertad, y las $2^n-1$ sumas suman la SC de tratamientos.

La idea: multiplicar dos columnas de signos da la columna de la diferencia simétrica de sus letras, porque $x_k^2=1$; y toda columna no vacía suma cero porque cada factor está la mitad de las veces arriba.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#dde08-ortogonales).** **Punto 1.** Si $k\in S$, se agrupan los tratamientos en pares que solo difieren en el factor $k$; en cada par, $s_S$ toma valores opuestos, así que $\sum_ts_S(t)=0$. Para $S\ne T$, $s_S(t)s_T(t)=\prod_{k\in S}x_k\prod_{k\in T}x_k=\prod_{k\in S\triangle T}x_k=s_{S\triangle T}(t)$, porque los factores de $S\cap T$ aparecen al cuadrado y $x_k^2=1$. Como $S\triangle T\ne\varnothing$, el producto escalar $\sum_ts_S(t)s_T(t)=\sum_ts_{S\triangle T}(t)=0$.

**Punto 2.** El total $y_t$ es suma de $r$ observaciones independientes: $\operatorname{Var}y_t=r\sigma^2$, y los totales de tratamientos distintos son independientes. Entonces $\operatorname{Var}L_S=\sum_ts_S(t)^2r\sigma^2=2^nr\sigma^2$ y

$$
\operatorname{Var}\Bigl(\frac{L_S}{r2^{n-1}}\Bigr)=\frac{2^nr\sigma^2}{r^22^{2n-2}}=\frac{\sigma^2}{r2^{n-2}} .
$$

Para $S\ne T$, $\operatorname{Cov}(L_S,L_T)=r\sigma^2\sum_ts_S(t)s_T(t)=0$ por el punto 1.

**Punto 3.** La matriz $X$ de la regresión tiene una fila por observación ($r2^n$ filas) y las columnas de signos; por el punto 1, sus columnas son ortogonales y cada una tiene norma al cuadrado $r2^n$. Entonces $X^\top X=r2^nI$ y $\hat\beta=X^\top y/(r2^n)$, cuya entrada de $S$ es $\sum_ts_S(t)y_t/(r2^n)=L_S/(r2^n)$, la mitad del efecto.

**Punto 4.** La proyección de $y$ sobre la columna $X_S$ tiene norma al cuadrado $(X_S^\top y)^2/\|X_S\|^2=L_S^2/(r2^n)$. Las $2^n-1$ columnas no constantes son ortogonales entre sí y a $\mathbf 1$, y generan el espacio de los contrastes entre tratamientos, de dimensión $2^n-1$; por Pitágoras, sus proyecciones suman la de ese espacio, que es la SC de tratamientos. $\blacksquare$

∎

Con la panadería, $r=2$ y $n=3$: cada efecto tiene varianza $\sigma^2/4$. Con $\text{CME}=0{,}0979$ (8 gl), su error estándar es $\sqrt{0{,}0979/4}=0{,}1565$, y el efecto de A da $t=1{,}3538/0{,}1565=8{,}65$, el mismo $F=t^2=74{,}9$ de la tabla ANOVA del [cap. 7](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html). Los siete efectos son A 1,3538; B 0,8562; AB 0,6388; C −0,5987; AC −0,2662; BC 0,2763 y ABC −0,0612.

*Diagrama: **Cada efecto es una diferencia entre dos mitades del cubo.** Cuatro cubos pequeños. A: la cara derecha (vértices $+$, verdes) contra la izquierda (naranjas). C: la cara de arriba contra la de abajo. AB: los dos planos diagonales que contienen la arista vertical, uno con $(1)$, $ab$, $c$, $abc$ y el otro con $a$, $b$, $ac$, $bc$. ABC: los cuatro vértices con un número impar de letras ($a$, $b$, $c$, $abc$) contra los cuatro con un número par, que forman dos tetraedros encajados. En todos los casos, cuatro vértices contra cuatro.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-3))

> **Laboratorio interactivo: El cubo del 2³: pinta las ocho recetas en los vértices y mira cada efecto como la diferencia entre dos caras**
>
> El cubo muestra las ocho recetas del $2^3$ de la panadería con la media de sus dos panes. Elige un efecto (A, B, C, AB, AC, BC o ABC): los vértices con signo $+$ se pintan de verde, los de signo $-$ de naranja, y el plano o las caras que los separan se sombrean. Gira el cubo con el dedo, el ratón o el deslizador «Girar la vista». Para pintar una receta, elígela y mueve su altura: la lectura recalcula la media de los cuatro vértices $+$, la de los cuatro $-$, el efecto y los otros seis, y muestra que solo cambian los efectos en cuya columna está esa receta… que son todos, con el signo de su fila.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-lab-1

## El algoritmo de Yates para estimar los efectos

Calcular $2^n-1$ contrastes de $2^n$ términos cada uno cuesta del orden de $4^n$ sumas. Frank Yates publicó en 1937 un atajo que lo hace en $n2^n$, con una tabla de lápiz y papel.

**Definición 8.4** (algoritmo de Yates). Se escriben los $2^n$ totales en orden estándar en una columna. Una **pasada** forma una columna nueva: su primera mitad son las sumas de los pares consecutivos $(y_1+y_2,\ y_3+y_4,\dots)$ y su segunda mitad, las diferencias, el segundo menos el primero, de los mismos pares $(y_2-y_1,\ y_4-y_3,\dots)$. Después de $n$ pasadas, la entrada del tratamiento $t$ es el contraste del efecto que tiene sus mismas letras (la primera es el gran total).

**Ejemplo 8.5** (Yates en el 2³ de la panadería)

| tratamiento | total | pasada 1 | pasada 2 | pasada 3 | efecto | SC |
|---|---|---|---|---|---|---|
| $(1)$ | 19,07 | 39,98 | 82,28 | 159,77 |  |  |
| $a$ | 20,91 | 42,30 | 77,49 | 10,83 | A 1,3538 | 7,3306 |
| $b$ | 18,83 | 36,48 | 6,48 | 6,85 | B 0,8562 | 2,9327 |
| $ab$ | 23,47 | 41,01 | 4,35 | 5,11 | AB 0,6388 | 1,6320 |
| $c$ | 17,73 | 1,84 | 2,32 | −4,79 | C −0,5987 | 1,4340 |
| $ac$ | 18,75 | 4,64 | 4,53 | −2,13 | AC −0,2662 | 0,2836 |
| $bc$ | 18,84 | 1,02 | 2,80 | 2,21 | BC 0,2763 | 0,3053 |
| $abc$ | 22,17 | 3,33 | 2,31 | −0,49 | ABC −0,0612 | 0,0150 |

El efecto es la pasada 3 dividida entre $r2^{n-1}=8$ y la SC, su cuadrado dividido entre $r2^n=16$. La primera fila dividida entre 16 es la media general, 9,9856.

*Diagrama: **Una pasada del algoritmo de Yates.** A la izquierda, la columna de ocho totales en orden estándar. Flechas que salen de cada par consecutivo: una flecha verde hacia la mitad de arriba de la columna siguiente (la suma) y una naranja hacia la mitad de abajo (la diferencia, el segundo menos el primero). Tres columnas así, una por pasada, hasta los contrastes. Debajo, la misma pasada como matriz: $I_4\otimes\begin{pmatrix}1&1\end{pmatrix}$ arriba y $I_4\otimes\begin{pmatrix}-1&1\end{pmatrix}$ abajo, y la conclusión: tres pasadas $=H\otimes H\otimes H$ con $H=\begin{pmatrix}1&1\\-1&1\end{pmatrix}$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-4))

**Teorema 8.6** (Yates calcula los contrastes). Sea $H=\begin{pmatrix}1&1\\-1&1\end{pmatrix}$, con filas y columnas indexadas por 0 y 1. Numera los tratamientos en orden estándar con $u=\sum_{k=1}^nu_k2^{k-1}$, donde $u_k=1$ si el factor $k$ está alto. Entonces $n$ pasadas de Yates aplican al vector de totales la matriz $H^{\otimes n}$ con entradas $(H^{\otimes n})_{s,u}=\prod_kH_{s_k,u_k}$, y la entrada $s$ del resultado es el contraste $L_S$ del conjunto $S=\{k:s_k=1\}$.

La idea: una pasada aplica $H$ al dígito binario de A y rota los dígitos, de modo que, después de $n$ pasadas, cada factor recibió su $H$ una vez y los dígitos volvieron a su lugar.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#dde08-kronecker).** **Una pasada.** Escribe la posición de salida como $t=t'+s\,2^{n-1}$, con $s\in\{0,1\}$ su dígito más alto. La salida es $z_t=y_{2t'+1}+y_{2t'}$ si $s=0$ y $z_t=y_{2t'+1}-y_{2t'}$ si $s=1$; en las dos, $z_t=\sum_{u_1\in\{0,1\}}H_{s,u_1}\,y_{2t'+u_1}$. En dígitos: la entrada tiene $(u_1,u_2,\dots,u_n)$ con $u_1$ el de las unidades, y la salida tiene $(u_2,\dots,u_n,s)$. Una pasada aplica $H$ al dígito de las unidades, guarda el resultado $s$ en el dígito más alto y corre los demás un lugar hacia abajo.

**$n$ pasadas.** En la pasada $k$, el dígito original $u_k$ está en las unidades (las $k-1$ pasadas anteriores lo bajaron $k-1$ lugares) y recibe su $H$, que produce $s_k$ en el dígito más alto; las $n-k$ pasadas siguientes lo bajan hasta el lugar $k$. Al final, el dígito $k$ de la salida es $s_k$, obtenido con $H_{s_k,u_k}$ a partir del dígito $k$ de la entrada, y la salida completa es $z_s=\sum_u\prod_kH_{s_k,u_k}\,y_u$, es decir, $H^{\otimes n}$.

**Los signos.** $H_{0,u}=1$ y $H_{1,u}=-1$ si $u=0$, $+1$ si $u=1$: $H_{1,u_k}=x_k(u)$. Luego $\prod_kH_{s_k,u_k}=\prod_{k:s_k=1}x_k(u)=s_S(u)$ y $z_s=\sum_us_S(u)y_u=L_S$. La posición $s$ de $S$ en orden estándar es la del tratamiento con las mismas letras. $\blacksquare$

∎

$H^{\otimes n}$ es, salvo el orden y los signos, la **matriz de Hadamard** de Sylvester, y el algoritmo de Yates es la **transformada rápida de Walsh-Hadamard** (*fast Walsh-Hadamard transform*), primo de la transformada rápida de Fourier: las dos factorizan una matriz grande en $n$ pasadas de cuentas locales.

> **Laboratorio interactivo: El algoritmo de Yates columna por columna sobre tus propios datos**
>
> Elige $n=2$, 3 o 4 y los datos: los totales del $2^3$ de la panadería, las alturas del $2^4$ de una réplica o tus propios números (escríbelos en las casillas). Pulsa «Siguiente pasada» y mira cómo cada par consecutivo se suma hacia arriba y se resta hacia abajo; las flechas del par que señalas se iluminan. Después de $n$ pasadas, la lectura divide entre $r2^{n-1}$ y $r2^n$ y da los efectos y las sumas de cuadrados, y la gráfica dibuja los efectos ordenados por tamaño. Comprueba que coinciden con la cuenta directa por la tabla de signos.
>
> Toca o pasa el puntero sobre una fila de la última columna calculada para iluminar el par del que sale.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-lab-2

## Una sola réplica: el gráfico de probabilidad normal de Daniel

Con cuatro factores, un $2^4$ tiene 16 recetas. Si cada una se hornea una sola vez, $r=1$, los 15 grados de libertad se los llevan los 15 efectos y no queda ninguno para el error: no hay CME ni F. La salida es apostar a que la mayoría de los efectos son nulos (el principio de **esparcidad de efectos** del [cap. 10](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html)) y usar los nulos como estimación del ruido.

**Observación 8.7** (La panadería en cuatro factores). El experimento `f2a4` agrega D, el tiempo de fermentación (60 y 90 minutos), a los tres factores del `f2a3`, con un pan por receta. Las alturas en orden estándar: $(1)$ 8,60; $a$ 9,36; $b$ 8,33; $ab$ 9,65; $c$ 9,86; $ac$ 10,13; $bc$ 9,62; $abc$ 10,28; $d$ 9,03; $ad$ 10,94; $bd$ 9,28; $abd$ 11,13; $cd$ 9,98; $acd$ 11,88; $bcd$ 10,04; $abcd$ 11,75. En este experimento, otro día y con otra masa, la temperatura alta sube el pan en lugar de bajarlo; los datos son ficticios, pero en una panadería real ese cambio de signo pediría averiguar qué cambió entre los dos ensayos.

**Proposición 8.8** (los efectos nulos son una muestra normal). En un $2^n$ con errores independientes $N(0,\sigma^2)$, los $2^n-1$ efectos estimados son normales e independientes, cada uno con varianza $\sigma^2/(r2^{n-2})$ y media igual a su efecto verdadero. En particular, los efectos verdaderamente nulos forman una muestra de una $N(0,\sigma^2/(r2^{n-2}))$.

**Demostración · [Proposición 8.8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#dde08-daniel).** Cada efecto es una función lineal del vector de observaciones, que es normal; el vector de los $2^n-1$ efectos es normal multivariado. Por el [Teorema 8.3](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#dde08-ortogonales), sus covarianzas son cero y sus varianzas, $\sigma^2/(r2^{n-2})$. Un vector normal con covarianzas nulas tiene componentes independientes. La media de cada estimación es la columna de signos aplicada a las medias, que da el efecto verdadero. $\blacksquare$

∎

Cuthbert Daniel propuso en 1959 dibujar los efectos ordenados contra los cuantiles de la normal, el **gráfico de probabilidad normal** (*normal probability plot*): si casi todos son nulos, caen sobre una recta que pasa por el origen con pendiente $1/\sigma_{\text{ef}}$, y los activos se separan de ella. Daniel usó originalmente el **gráfico seminormal** (*half-normal plot*), con los valores absolutos, que no depende del signo que se le dé a cada nivel.

**Ejemplo 8.9** (el 2⁴ de la panadería). Yates sobre las 16 alturas, con divisor $r2^{n-1}=8$, da A 1,2975; D 1,025; C 0,9025; AD 0,545, y los otros once entre $-0{,}1625$ (AC) y $0{,}125$ (ACD). Ordenados, los once caen sobre una recta y los cuatro grandes se apartan a la derecha. El modelo con A, C, D y AD (y B fuera, porque no aparece en ningún efecto activo) deja 11 grados de libertad para el error: CME $=0{,}0341$, $R^2=0{,}976$, y las F son A 197,5; D 123,2; C 95,5 y AD 34,8. La harina de fuerza aprovecha la fermentación larga: el efecto de D es $1{,}025+0{,}545=1{,}57$ cm con la de fuerza y $1{,}025-0{,}545=0{,}48$ con la panadera.

*Diagrama: **El gráfico de Daniel del 2⁴.** Los 15 efectos en el eje horizontal, de −0,2 a 1,4 cm, contra los cuantiles normales $\Phi^{-1}((i-0{,}5)/15)$ en el vertical. Once puntos grises sobre una recta discontinua que pasa por el origen; cuatro puntos rojos, rotulados AD 0,545, C 0,9025, D 1,025 y A 1,2975, muy a la derecha de la recta. Una franja sombreada de ±0,30 alrededor de cero, el margen de Lenth.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-5))

Mirar el gráfico es subjetivo. El **método de Lenth** (*Lenth's method*, 1989) lo vuelve una regla: con los efectos $c_j$, calcula $s_0=1{,}5\,\operatorname{mediana}|c_j|$, el **seudoerror estándar** (*pseudo standard error*) $\text{PSE}=1{,}5\,\operatorname{mediana}\{|c_j|:|c_j|<2{,}5s_0\}$ y el margen $t_{0{,}975;m/3}\cdot\text{PSE}$, con $m$ el número de efectos. En el $2^4$, $\text{PSE}=0{,}116$ y el margen es $0{,}30$: los cuatro efectos grandes lo superan y el más grande de los otros, $|-0{,}1625|$, no.

Hay otra lectura útil. Si B no tiene ningún efecto, el $2^4$ es un $2^3$ en A, C y D con **dos réplicas**: cada receta de A, C y D aparece una vez con 15 g y otra con 25 g de levadura. Un factorial sin réplicas se **proyecta** (*projects*) así sobre los factores activos, y las diferencias entre los pares dan el error que faltaba.

*Diagrama: **Proyectar el 2⁴ en un 2³ replicado.** A la izquierda, el $2^4$ dibujado como dos cubos A, C, D, uno para B bajo y otro para B alto, con una altura en cada vértice. Flechas que juntan cada vértice del primer cubo con el mismo vértice del segundo. A la derecha, un solo cubo A, C, D con dos alturas en cada vértice, por ejemplo $(1)$: 8,60 y 8,33; $ad$: 10,94 y 11,13. Rótulo: «si B es inerte, el $2^4$ sin réplicas es un $2^3$ con dos réplicas».* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-6))

> **Laboratorio interactivo: El gráfico de Daniel: en un 2⁴ de una réplica, mueve el tamaño de dos efectos reales y mira cómo se separan de la recta que forman los efectos nulos**
>
> Un $2^4$ simulado con semilla: la altura es 10 cm más los dos efectos que eliges, A y D (entre 0 y 2 cm), más un ruido normal de la desviación estándar que elijas. Los otros trece efectos son nulos. El gráfico normal muestra los 15 efectos estimados, la recta de los nulos con pendiente dada por el PSE de Lenth y la franja de su margen. Sube un efecto desde cero y mira en qué momento sale de la recta; sube el ruido y mira cómo un efecto real se esconde. «Datos de la panadería» dibuja el $2^4$ de la panadería. La semilla aparece en la lectura.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-lab-3

### Práctica (en la terminal): Yates contra mínimos cuadrados en el 2⁴

Vas a escribir el algoritmo de Yates, compararlo con los coeficientes de `OLS` sobre la matriz de signos y dibujar el gráfico de Daniel. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `yates.py` en esa carpeta.

```
"""El algoritmo de Yates y el gráfico normal de Daniel en el 2^4 de la panadería.

Uso: python yates.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
from itertools import combinations

import matplotlib.pyplot as plt
import numpy as np
import pyDOE3
import statsmodels.api as sm
import statsmodels.formula.api as smf
from scipy import stats
from panaderia import cargar

def yates(y):
    """n pasadas: sumas de pares consecutivos arriba, diferencias (segundo - primero) abajo."""
    col = np.asarray(y, dtype=float)
    n = int(np.log2(len(col)))
    for _ in range(n):
        pares = col.reshape(-1, 2)
        col = np.concatenate([pares.sum(axis=1), pares[:, 1] - pares[:, 0]])
    return col

d = cargar("f2a4")                       # 16 panes en orden estándar: (1), a, b, ab, c, ...
y = d["altura"].to_numpy()
contrastes = yates(y)
letras = "ABCD"
nombres = ["I"] + ["".join(c for k, c in enumerate(letras) if (t >> k) & 1) for t in range(1, 16)]
efectos = contrastes[1:] / 8             # efecto = contraste / (r 2^(n-1)), con r = 1 y n = 4

# La matriz de signos: pyDOE3.ff2n cambia más rápido la última columna; al revés queda el orden estándar
X1 = pyDOE3.ff2n(4)[:, ::-1]
cols, etiquetas = [np.ones(16)], ["I"]
for m in range(1, 5):
    for S in combinations(range(4), m):
        cols.append(np.prod(X1[:, S], axis=1))
        etiquetas.append("".join(letras[k] for k in S))
coef = sm.OLS(y, np.column_stack(cols)).fit().params
dos_coef = dict(zip(etiquetas[1:], 2 * coef[1:]))

print("efecto   Yates     2 x coeficiente OLS")
for nom, ef in sorted(zip(nombres[1:], efectos), key=lambda t: -abs(t[1])):
    print(f"{nom:6s} {ef:8.4f}   {dos_coef[nom]:8.4f}")

# Lenth: seudoerror estándar con la mediana de los efectos chicos
a = np.abs(efectos)
s0 = 1.5 * np.median(a)
pse = 1.5 * np.median(a[a < 2.5 * s0])
me = stats.t.ppf(0.975, 15 / 3) * pse
print(f"\nLenth: PSE = {pse:.4f}, margen de error = {me:.4f}")

# El modelo con los efectos que se separan de la recta
m = smf.ols("altura ~ a + c + d + a:d", data=d).fit()
print(f"Modelo A + C + D + AD: CME = {m.mse_resid:.4f} con {m.df_resid:.0f} gl, R2 = {m.rsquared:.3f}")

# Gráfico normal de Daniel
orden = np.argsort(efectos)
z = stats.norm.ppf((np.arange(1, 16) - 0.5) / 15)
plt.figure(figsize=(6, 4.5))
plt.scatter(efectos[orden], z)
for e, q, i in zip(efectos[orden], z, orden):
    plt.annotate(nombres[i + 1], (e, q), textcoords="offset points", xytext=(5, -3), fontsize=8)
zz = np.array([-2.2, 2.2])
plt.plot(pse * zz, zz, "k--", lw=1)        # la recta de los efectos nulos: efecto = PSE x cuantil
plt.xlabel("efecto estimado (cm)")
plt.ylabel("cuantil normal")
plt.title("Gráfico de Daniel del 2^4")
plt.tight_layout()
plt.savefig("yates_daniel.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python yates.py
```

**Qué observar:** las dos columnas son idénticas: cada efecto de Yates es el doble del coeficiente de mínimos cuadrados sobre la matriz de signos (A 1,2975; D 1,0250; C 0,9025; AD 0,5450, y los demás por debajo de 0,17 en valor absoluto). El PSE de Lenth es 0,1163 y el margen, 0,2988. En el gráfico, once efectos se alinean sobre la recta discontinua y A, D, C y AD quedan lejos a la derecha. El modelo con esos cuatro términos da CME 0,0341 con 11 gl y $R^2=0{,}976$.

## El factorial 3ⁿ y la partición de las interacciones en componentes

Con tres niveles, un factor cuantitativo deja ver la curvatura, que dos niveles no ven. Los niveles se escriben 0, 1 y 2, y el $3^2$ tiene nueve tratamientos, $00,10,20,01,\dots,22$, con el primer dígito para A. A y B tienen 2 grados de libertad cada uno y la interacción AB, 4. Esos 4 se pueden partir en dos piezas de 2 con la aritmética módulo 3.

**Definición 8.10** (componentes de un 3ⁿ). Sea $\alpha=(\alpha_1,\dots,\alpha_n)$ un vector no nulo de dígitos módulo 3. La **componente** $A^{\alpha_1}B^{\alpha_2}\cdots$ parte los $3^n$ tratamientos $x$ en tres grupos de $3^{n-1}$ según el valor de $\alpha\cdot x\bmod 3$. Con $r$ réplicas y $T_0,T_1,T_2$ los totales de los grupos, su suma de cuadrados es

$$
\text{SC}_\alpha=\frac{T_0^2+T_1^2+T_2^2}{r3^{n-1}}-\frac{T^2}{r3^n},\tag{8.1}
$$

con 2 grados de libertad. Como $\alpha$ y $2\alpha$ dan la misma partición (con los grupos 1 y 2 intercambiados), se elige el representante cuyo primer exponente no nulo es 1: se escribe $AB^2$, no $A^2B$.

En un $3^2$ hay cuatro componentes: $A$ ($x_1$), $B$ ($x_2$), $AB$ ($x_1+x_2$) y $AB^2$ ($x_1+2x_2$). Cada una tiene 2 gl y juntas suman los 8 de los tratamientos.

*Diagrama: **La partición del 3² en AB y AB².** Dos cuadrículas de 3 × 3, con $x_1$ (harina) en las filas y $x_2$ (levadura) en las columnas. En la de la izquierda, cada casilla se pinta según $x_1+x_2\bmod 3$: los tres grupos son diagonales que bajan hacia la izquierda, cada una con tres casillas. En la de la derecha, según $x_1+2x_2\bmod 3$: diagonales en la otra dirección. Una casilla de la izquierda y una de la derecha con el mismo color nunca comparten más de un tratamiento: cada grupo de AB corta a cada grupo de AB² en exactamente una casilla, como las filas y las columnas de un cuadrado latino.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-7))

**Ejemplo 8.11** (la interacción harina × levadura partida en dos). El factorial de harina por levadura del [cap. 7](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html) es un $3^2$ con 3 réplicas. Numera la harina panadera 0, fuerza 1, integral 2, y la levadura 15, 20 y 25 g como 0, 1 y 2. Los totales de los grupos de $AB$ ($x_1+x_2\bmod3=0,1,2$) son 90,44; 87,61 y 90,00, y los de $AB^2$, 87,62; 87,71 y 92,72. Con $T=268{,}05$ y $r3^{n-1}=9$, [(8.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#eq:dde08-sc3) da $\text{SC}_{AB}=0{,}5154$ y $\text{SC}_{AB^2}=1{,}8933$, que suman 2,4087, la SC de la interacción del [cap. 7](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html) (2,4086 con el redondeo).

Con un factor cualitativo como la harina, las componentes por separado no significan nada: si se numeran las harinas en otro orden, AB y AB² se intercambian (con fuerza 0, panadera 1, integral 2 sale $\text{SC}_{AB}=1{,}8933$). Su suma es la que no cambia. Las componentes valen como álgebra: con ellas se eligen qué grados de libertad sacrificar cuando un $3^n$ se reparte en bloques ([cap. 9](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html)) o se fracciona ([cap. 10](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html)). Para leer la interacción de dos factores cuantitativos se usan los componentes polinomiales (lineal × lineal, lineal × cuadrático…), como en el [cap. 7](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html).

**Teorema 8.12** (las componentes parten las sumas de cuadrados). Sea $p$ primo y considera un $p^n$: $n$ factores con niveles en $\mathbb Z_p=\{0,\dots,p-1\}$ y $r$ réplicas. Para $\alpha\ne0$ en $\mathbb Z_p^n$, la componente $\alpha$ parte los tratamientos en $p$ grupos según $\alpha\cdot x\bmod p$, y su SC es la de esos grupos, con $p-1$ grados de libertad. Entonces:

1. $\alpha$ y $\lambda\alpha$, con $\lambda\ne0$, definen la misma componente, y hay $(p^n-1)/(p-1)$ componentes distintas.
2. Los subespacios de contrastes de dos componentes distintas son ortogonales, y la SC de tratamientos es la suma de las SC de todas las componentes.
3. La interacción de un conjunto $S$ de factores está formada por las componentes con $\{k:\alpha_k\ne0\}=S$: son $(p-1)^{|S|-1}$, con $(p-1)^{|S|}$ grados de libertad en total.

La idea: dos componentes distintas cortan los tratamientos como las filas y las columnas de una cuadrícula, con el mismo número de tratamientos en cada cruce, y eso basta para que sus contrastes sean ortogonales.

**Demostración · [Teorema 8.12](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#dde08-particion).** **Punto 1.** Como $p$ es primo, $\mathbb Z_p$ es un cuerpo: $\lambda\ne0$ tiene inverso y $\lambda\alpha\cdot x=\lambda c$ equivale a $\alpha\cdot x=c$, así que $\lambda\alpha$ produce los mismos grupos con otros rótulos. Los vectores no nulos son $p^n-1$ y cada clase $\{\lambda\alpha:\lambda\ne0\}$ tiene $p-1$ elementos distintos, de modo que hay $(p^n-1)/(p-1)$ clases.

**El espacio de una componente.** Sea $W_\alpha$ el conjunto de vectores indexados por los tratamientos que son constantes en cada grupo de $\alpha$ y suman cero: tiene dimensión $p-1$. La SC de [(8.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#eq:dde08-sc3) (con $p$ en lugar de 3) es la norma al cuadrado de la proyección de las observaciones sobre $W_\alpha$, repetido $r$ veces, porque esa proyección reemplaza cada dato por la media de su grupo menos la media general.

**Punto 2.** Sean $\alpha,\beta$ de clases distintas, es decir, linealmente independientes. La aplicación $x\mapsto(\alpha\cdot x,\beta\cdot x)$ de $\mathbb Z_p^n$ en $\mathbb Z_p^2$ es lineal y tiene rango 2, así que es sobreyectiva y cada pareja $(c,c')$ tiene exactamente $p^{n-2}$ preimágenes. Si $f\in W_\alpha$ vale $f_c$ en el grupo $c$ y $g\in W_\beta$ vale $g_{c'}$ en el grupo $c'$,

$$
\sum_xf(x)g(x)=p^{n-2}\sum_c\sum_{c'}f_cg_{c'}=p^{n-2}\Bigl(\sum_cf_c\Bigr)\Bigl(\sum_{c'}g_{c'}\Bigr)=0 .
$$

Los $(p^n-1)/(p-1)$ subespacios son ortogonales y cada uno tiene dimensión $p-1$: su suma tiene dimensión $p^n-1$, la del espacio de contrastes entre los $p^n$ tratamientos. Ese espacio es entonces su suma directa ortogonal, y por Pitágoras la SC de tratamientos es la suma de las SC de las componentes.

**Punto 3.** Los efectos principales y las interacciones de los factores de un conjunto $S$ generan los contrastes que solo dependen de las coordenadas $x_k$, $k\in S$; esos son las componentes con $\alpha_k=0$ fuera de $S$. Quitando las de soportes más chicos, que son de interacciones de orden menor, quedan las de soporte exactamente $S$. Hay $(p-1)^{|S|}$ vectores con ese soporte, y en cada clase hay $p-1$: son $(p-1)^{|S|-1}$ componentes, cada una con $p-1$ gl. $\blacksquare$

∎

Para el $3^3$: 13 componentes de 2 gl, A, B y C; AB, AB², AC, AC², BC y BC², y las cuatro de la interacción triple, ABC, ABC², AB²C y AB²C², con 8 gl en total.

*Diagrama: **Los grados de libertad del 3² y del 3³.** Dos árboles. Arriba, el $3^2$: los 8 gl de tratamientos se abren en A (2), B (2) y la interacción AB (4), que a su vez se abre en $AB$ (2) y $AB^2$ (2). Abajo, el $3^3$: 26 gl en tres efectos principales de 2, tres interacciones dobles de 4 (cada una partida en dos componentes) y la interacción triple de 8, partida en ABC, ABC², AB²C y AB²C², de 2 gl cada una.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-8))

> **Laboratorio interactivo: El 3² y sus componentes: mira la interacción AB partida en AB y AB², con los nueve tratamientos agrupados según x₁ + x₂ y x₁ + 2x₂ módulo 3**
>
> La cuadrícula muestra las nueve recetas de harina por levadura con sus totales de tres panes. Elige la componente (A, B, AB o AB²): cada casilla se pinta según el valor de $\alpha\cdot x\bmod 3$ y la lectura da los tres totales de los grupos, la suma de cuadrados con [(8.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#eq:dde08-sc3) y su parte en la barra de la SC de tratamientos. Después cambia el orden de las harinas con el selector y mira que A, B y la suma $AB+AB^2$ no cambian, pero AB y AB² sí. La casilla «Mostrar las dos particiones» pinta AB y AB² a la vez para ver que cada grupo de una corta a cada grupo de la otra en una sola casilla.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-lab-4

## La generalización a pⁿ con aritmética módulo p

El [Teorema 8.12](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#dde08-particion) ya está escrito para cualquier primo $p$. Con $p=2$ se recupera el $2^n$: cada clase tiene un solo vector no nulo, hay $2^n-1$ componentes de un grado de libertad, y el grupo de $\alpha\cdot x\equiv0$ contra el de $\alpha\cdot x\equiv1$ es el contraste de signos de la tabla. Con $p=5$, un $5^2$ tiene $(25-1)/4=6$ componentes de 4 gl: $A$, $B$, $AB$, $AB^2$, $AB^3$ y $AB^4$; las cuatro últimas parten los 16 gl de la interacción.

*Diagrama: **Las seis direcciones del 5².** Una cuadrícula de 5 × 5 con $x_1$ y $x_2$ de 0 a 4. A su lado, seis cuadrículas chicas, una por componente ($A$, $B$, $AB$, $AB^2$, $AB^3$, $AB^4$), cada una pintada con cinco colores según $\alpha\cdot x\bmod 5$: líneas horizontales, verticales y cuatro familias de «diagonales» que dan la vuelta por los bordes, con pendientes que son las cuatro unidades de $\mathbb Z_5$. Rótulo: «6 componentes × 4 gl = 24 gl = 25 − 1».* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-9))

¿Por qué primo? Porque la demostración necesita dividir: que $\lambda\ne0$ tenga inverso y que dos vectores independientes den una aplicación sobreyectiva. Con cuatro niveles y aritmética módulo 4, $2\cdot2\equiv0$, el vector $(2,0)$ produce solo dos grupos y las componentes dejan de partir la SC en piezas iguales. Hay dos salidas: tomar los niveles en el cuerpo finito $\text{GF}(4)$, que tiene cuatro elementos con suma y producto bien portados ([Álgebra cap. 12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html)), o escribir cada factor de cuatro niveles como dos **seudofactores** (*pseudo-factors*) de dos niveles y trabajar en un $2^n$. La misma álgebra de cuerpos finitos construye los cuadrados latinos ortogonales del [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html); no es casualidad: las dos particiones de la figura del $3^2$ forman un cuadrado latino.

*Diagrama: **Cómo analizar un 2ⁿ.** Un flujo de arriba abajo. Correr las $2^n$ recetas en orden aleatorio. ¿Hay réplicas? Si sí: Yates o regresión sobre los signos, tabla ANOVA con el CME y una F por efecto. Si no: Yates, gráfico de Daniel y margen de Lenth para separar los efectos activos; proyectar sobre los factores activos y ajustar el modelo reducido, cuyo error son los efectos descartados. En las dos ramas: respetar la jerarquía (si entra AD, entran A y D), revisar los residuos y traducir los efectos a recetas con las medias de los vértices.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#08-diagrama-10))

> **En la práctica.** **Factoriales de dos y tres niveles en el software y en la industria.** `pyDOE3.ff2n(n)` genera la matriz $\pm1$ de un $2^n$ (con la última columna variando más rápido) y `fullfact([3, 3])` un $3^2$ con niveles 0, 1 y 2; en R, `FrF2::FrF2(nruns = 16, nfactors = 4)` arma un $2^4$ completo con su aleatorización y `DanielPlot` dibuja el gráfico de Daniel, y `BsMD` calcula el método de Lenth. En la industria, el $2^k$ es el caballo de batalla de los proyectos de mejora (Six Sigma, la planta piloto) para el **tamizado** (*screening*) de factores. La transformada de Walsh-Hadamard que hace el algoritmo de Yates aparece en otros lugares de la tecnología: en los códigos de Walsh que separan los canales de la telefonía celular **CDMA** (*Code Division Multiple Access*, acceso múltiple por división de código) y en la computación cuántica, donde la compuerta de Hadamard sobre $n$ qubits es exactamente $H^{\otimes n}$ normalizada.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Con los totales del $2^3$ de la panadería, calcula el contraste de BC y su efecto.

**Pista.** La columna de BC tiene $+$ donde B y C tienen el mismo signo: $(1)$, $a$, $bc$, $abc$.

**Solución.** $L_{BC}=(19{,}07+20{,}91+18{,}84+22{,}17)-(18{,}83+23{,}47+17{,}73+18{,}75)=80{,}99-78{,}78=2{,}21$, y el efecto es $2{,}21/8=0{,}2763$.

**Ejercicio 8.2** ★☆☆. Escribe el orden estándar de un $2^4$ y di en qué posición queda $acd$.

**Pista.** Cuenta en binario con A como dígito de las unidades: $acd$ es $1101$ leído de D a A.

**Solución.** $(1),a,b,ab,c,ac,bc,abc,d,ad,bd,abd,cd,acd,bcd,abcd$. $acd$ es $1+4+8=13$: la posición 14 contando desde 1.

**Ejercicio 8.3** ★★☆. Aplica el algoritmo de Yates a un $2^2$ con totales $(1)=10$, $a=14$, $b=11$, $ab=19$ y una réplica, y comprueba los efectos con la tabla de signos.

**Pista.** Dos pasadas; el divisor del efecto es $r2^{n-1}=2$.

**Solución.** Pasada 1: $24,30,4,8$. Pasada 2: $54,12,6,4$. Efectos: A $12/2=6$, B $6/2=3$, AB $4/2=2$. Con signos: $A=(14+19-10-11)/2=6$, $B=(11+19-10-14)/2=3$, $AB=(10+19-14-11)/2=2$.

**Ejercicio 8.4** ★★☆. En el $2^4$ de la panadería, calcula el efecto de D con la harina panadera y con la de fuerza a partir de los efectos D y AD, y explica por qué B puede salir del modelo.

**Pista.** Con A fijo en $\pm1$, el efecto de D es $D\pm AD$.

**Solución.** Con fuerza ($x_A=+1$): $1{,}025+0{,}545=1{,}57$ cm; con panadera: $1{,}025-0{,}545=0{,}48$ cm. B no aparece en ningún efecto activo (su efecto, 0,0375, y todas sus interacciones están en la recta de los nulos); por la jerarquía, no hace falta como efecto principal.

**Ejercicio 8.5** ★★☆. Con los totales de los grupos de AB del ejemplo del $3^2$, verifica $\text{SC}_{AB}=0{,}5154$.

**Pista.** $T=90{,}44+87{,}61+90{,}00$ y el divisor de cada grupo es $r3^{n-1}=9$.

**Solución.** $T=268{,}05$; $(90{,}44^2+87{,}61^2+90{,}00^2)/9=23954{,}9057/9=2661{,}6562$ y $T^2/27=71850{,}8025/27=2661{,}1408$. La diferencia es $0{,}5154$.

**Ejercicio 8.6** ★★☆. ¿Cuántas componentes, de cuántos grados de libertad, tiene la interacción de cuatro factores de un $3^4$? ¿Y la de dos factores de un $5^3$?

**Pista.** Usa el punto 3 del [Teorema 8.12](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html#dde08-particion).

**Solución.** En el $3^4$, la interacción ABCD tiene $(3-1)^{4-1}=8$ componentes de 2 gl, 16 gl en total. En el $5^3$, cada interacción de dos factores tiene $(5-1)^{2-1}=4$ componentes de 4 gl: 16 gl.

**Ejercicio 8.7** ★★★. Demuestra que el efecto de una interacción AB de un $2^n$, $L_{AB}/(r2^{n-1})$, es la mitad de la diferencia entre el efecto de A con B alto y el efecto de A con B bajo, cada uno calculado con la mitad de los datos.

**Pista.** Separa los tratamientos por el signo de $x_B$ y escribe $s_{AB}=x_Ax_B$.

**Solución.** Con B alto ($x_B=+1$), $s_{AB}=x_A$; con B bajo, $s_{AB}=-x_A$. Entonces $L_{AB}=\sum_{x_B=+}x_Ay_t-\sum_{x_B=-}x_Ay_t=L_A^+-L_A^-$, donde $L_A^\pm$ es el contraste de A en cada mitad. El efecto de A en una mitad, con $r2^{n-2}$ observaciones por nivel, es $L_A^\pm/(r2^{n-2})$. Luego $\frac12\big(L_A^+/(r2^{n-2})-L_A^-/(r2^{n-2})\big)=L_{AB}/(r2^{n-1})$.

**Ejercicio 8.8** ★★★. Demuestra que en un $3^2$ los grupos de AB y los de AB² forman un cuadrado latino: si se pone en la casilla $(x_1,x_2)$ la letra $x_1+x_2\bmod3$, cada fila y cada columna tienen las tres letras; y que los grupos de AB² dan otro cuadrado latino ortogonal al primero.

**Pista.** Fija $x_1$ y mira $x_2\mapsto x_1+x_2$; para la ortogonalidad, resuelve el sistema $x_1+x_2=c$, $x_1+2x_2=c'$ módulo 3.

**Solución.** Con $x_1$ fijo, $x_2\mapsto x_1+x_2$ es una biyección de $\mathbb Z_3$: la fila tiene las tres letras; lo mismo con $x_2$ fijo. Para $x_1+2x_2$, con $x_1$ fijo, $x_2\mapsto 2x_2$ es biyectiva porque 2 es invertible módulo 3 ($2\cdot2=4\equiv1$). El sistema $x_1+x_2=c$, $x_1+2x_2=c'$ tiene determinante $2-1=1\ne0$, así que tiene solución única: cada par de letras aparece en una sola casilla, que es la definición de ortogonalidad del [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html).

## Con la IA

### Prompt para la IA: Practica la tabla de signos conmigo

```
Dame los totales de un factorial 2³ inventado, con 2 réplicas, en orden estándar. Yo calculo con la tabla de signos y con el algoritmo de Yates los siete efectos y sus sumas de cuadrados. Después revisa mis cuentas, dime cuál efecto calculé mal, si alguno, y por qué, sin darme las respuestas antes de que yo las escriba.
```

### Prompt para la IA: Revisa mi demostración del algoritmo de Yates

```
Te voy a pasar mi demostración de que n pasadas del algoritmo de Yates aplican la matriz H⊗…⊗H a los totales en orden estándar. Revisa cómo numero los tratamientos, cómo describo una pasada en términos de los dígitos binarios y por qué al final cada factor recibió su H una sola vez. Señala el primer paso flojo sin darme la demostración correcta.
```

## La idea clave

En un $2^n$ cada tratamiento es un vértice de un cubo y cada efecto es la diferencia entre dos mitades del cubo: un contraste cuyos signos son el producto de las columnas de sus letras. Como el producto de dos columnas es la columna de la diferencia simétrica y toda columna no vacía suma cero, los $2^n-1$ contrastes son ortogonales, cada efecto tiene varianza $\sigma^2/(r2^{n-2})$ y es el doble del coeficiente de regresión, y el algoritmo de Yates los calcula todos con $n$ pasadas, porque es el producto de Kronecker $H^{\otimes n}$. Sin réplicas, los efectos nulos son una muestra normal y el gráfico de Daniel separa los activos. Con $p$ niveles, $p$ primo, la aritmética módulo $p$ parte las interacciones en componentes ortogonales de $p-1$ grados de libertad. **En un 2ⁿ cada efecto es un contraste de signos ±1, y todos son ortogonales entre sí.**

## Pruébate

### Pruébate

- **¿Qué tratamiento es $bc$ en el $2^3$ de la panadería?**
  Respuesta: Harina panadera (A bajo), 25 g de levadura y 220 °C.
- **¿Cómo se obtiene la columna de signos de ABC?**
  Respuesta: Multiplicando, fila por fila, las columnas de A, B y C.
- **¿Por qué cada efecto de un 2ⁿ tiene la misma varianza?**
  Respuesta: Porque todos son contrastes de $\pm1$ sobre los $2^n$ totales: $\operatorname{Var}L_S=2^nr\sigma^2$ para todo $S$.
- **¿Qué relación hay entre un efecto y el coeficiente de regresión de su columna?**
  Respuesta: El efecto es el doble del coeficiente, porque la columna va de $-1$ a $+1$, dos unidades.
- **¿Por qué con una réplica no hay prueba F en un 2⁴?**
  Respuesta: Porque los 15 grados de libertad se los llevan los 15 efectos y no queda ninguno para el error.
- **¿Qué tratamientos forman el grupo 0 de $AB^2$ en un $3^2$?**
  Respuesta: Los que cumplen $x_1+2x_2\equiv0\pmod3$: $00$, $11$ y $22$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona el procedimiento de Box y Meyer para estimar la probabilidad de que cada efecto de un factorial sin réplicas esté activo?
   Pista: busca «Box Meyer 1986 posterior probability active effects».
2. ¿Qué es la transformada de Walsh-Hadamard y para qué se usa en el tratamiento de señales y en la compresión?
   Pista: busca «Walsh-Hadamard transform applications».
3. ¿Por qué un factorial 3ⁿ con factores cuantitativos suele reemplazarse por un diseño central compuesto?
   Pista: busca «3^k factorial versus central composite design efficiency».
4. ¿Qué son las matrices de Hadamard que no son potencias de 2 y por qué se conjetura que existen para todo múltiplo de 4?
   Pista: busca «Hadamard conjecture order 4k».
5. ¿Cómo se agregan puntos centrales a un 2ⁿ para estimar el error y detectar curvatura sin replicar todas las recetas?
   Pista: busca «center points 2^k factorial pure error».

## Para saber más

### Para saber más

- [Yates analysis (NIST)](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35i.htm) · el análisis de Yates de un 2ⁿ en el manual de ingeniería estadística del NIST, en inglés
- [Normal probability plot](https://en.wikipedia.org/wiki/Normal_probability_plot) · el gráfico de probabilidad normal, en inglés
- [Hadamard transform](https://en.wikipedia.org/wiki/Hadamard_transform) · la transformada de Hadamard y su versión rápida, en inglés
- [pyDOE3: factorial designs](https://pydoe3.readthedocs.io/en/latest/reference/factorial/) · ff2n y fullfact en Python, en inglés
- [STAT 503: the 2^k factorial design](https://online.stat.psu.edu/stat503/lesson/6) · la lección del 2ᵏ del curso de diseño de experimentos de Penn State, en inglés
- [STAT 503: 3^k designs](https://online.stat.psu.edu/stat503/lesson/9) · los factoriales de tres niveles y sus componentes, en inglés
