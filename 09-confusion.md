---
titulo: "Diseños factoriales confundidos"
curso: "Diseño de experimentos"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diseños factoriales confundidos

*El 2³ de la panadería pide ocho panes por réplica, pero un horno solo tiene cuatro bandejas. Si se reparten las ocho recetas en dos hornos sin pensar, la diferencia entre hornos se mezcla con el efecto de la harina. Este capítulo enseña a repartirlas para que el horno caiga sobre una sola interacción, la que menos importa: el contraste definidor dice qué recetas van juntas, la aritmética de los efectos es un grupo sobre GF(2) que avisa qué más se pierde, la confusión parcial recupera en una réplica lo que se sacrificó en la otra, y el análisis de los panes de los cuatro hornos muestra que el error baja de 1,95 a 0,11.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html) escribió cada efecto de un 2ⁿ como un contraste de signos ±1, todos ortogonales, y el [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) quitó del error la variación entre hornos poniendo todos los tratamientos en cada horno. Este capítulo junta las dos ideas cuando el factorial no cabe en un bloque. Usa la notación $(1)$, $a$, $b$, $ab$… y las columnas $x_A=\pm1$ del cap. 8, y la tabla ANOVA (análisis de la varianza) de [Modelos lineales cap. 5](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html).

## Cuando el factorial no cabe en un bloque

> **Imagínalo así.** Una familia compara ocho recetas de galletas en dos hornos de cuatro bandejas, uno más caliente. Si pone las cuatro con mantequilla en el horno caliente, nunca sabrá si salen mejores por la mantequilla o por el horno. Si reparte de modo que cada ingrediente tenga dos bandejas en cada horno, el horno favorece por igual a las dos versiones y la comparación queda limpia. Con dos hornos, una sola comparación queda pegada al horno: el arte es elegir cuál.

El 2³ de la panadería cruza la harina (A: panadera o de fuerza), la levadura (B: 15 o 25 g/kg) y la temperatura (C: 180 o 220 °C). Una réplica son ocho panes. Los hornos tienen cuatro bandejas, y sabemos desde el [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) que no calientan igual: el 1 es el más caliente y el 4 el más frío. Un diseño en bloques completos pide ocho panes por horno: no cabe. Un diseño en bloques incompletos balanceado del [cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html) pediría muchos más hornos ($v=8$ y $k=4$ obligan a $3r=7\lambda$: 7 réplicas y 14 hornadas) y trataría igual la interacción triple que la harina.

La salida es aprovechar la estructura factorial. La interacción triple ABC es la que menos interesa y la que más probablemente es nula. Si las recetas de un horno son las que tienen $-1$ en la columna de ABC, la diferencia entre hornos se suma al contraste de ABC y los otros seis efectos quedan intactos. Eso es **confundir** (*to confound*) ABC con los bloques.

*Diagrama: **Ocho recetas en dos hornos de cuatro bandejas.** A la izquierda, las ocho recetas del 2³. El reparto pone en el horno 1 las que tienen ABC $=-1$, $(1)$, $ab$, $ac$ y $bc$, y en el horno 2 las de ABC $=+1$, $a$, $b$, $c$ y $abc$. La diferencia entre hornos es exactamente el contraste de ABC; cada uno de los otros seis efectos tiene dos bandejas con $+$ y dos con $-$ en cada horno, así que el horno los empuja por igual hacia arriba y hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-1))

**Definición 9.1** (efecto confundido con los bloques). En un 2ⁿ repartido en bloques, un efecto está **confundido** (*confounded*) con los bloques si su columna de signos es constante dentro de cada bloque. Entonces su contraste es una combinación de los totales de bloque, y la diferencia entre bloques no se puede separar de él. Un diseño así es un **factorial confundido** (*confounded factorial design*).

Un contraejemplo: si en el horno 1 van $(1)$, $a$, $b$ y $ab$ (todas a 180 °C), la columna constante es la de C, y la temperatura queda confundida con el horno. Es el peor reparto, y el que sale solo si se agrupan las recetas «por comodidad».

**Observación 9.2** (La panadería). El experimento **confundido** tiene dos réplicas del 2³ de la panadería: la réplica 1 en los hornos 1 y 2 con ABC confundido, y la réplica 2 en los hornos 3 y 4 con AB confundido. Las alturas (en cm) son ficticias: se generaron sumando a los panes del 2³ del [cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html) el empujón de cada horno, $+1{,}5$, $+0{,}3$, $-0{,}6$ y $-1{,}2$ cm. Por eso aquí se puede comprobar algo que en la vida real no se ve: qué parte de cada estimación es receta y qué parte es horno.

| réplica | horno | recetas y alturas |
|---|---|---|
| 1 | 1 | $(1)$ 10,93 · $ab$ 13,41 · $ac$ 10,83 · $bc$ 10,83 |
| 1 | 2 | $a$ 10,85 · $b$ 9,19 · $c$ 9,31 · $abc$ 11,57 |
| 2 | 3 | $a$ 9,76 · $b$ 9,34 · $ac$ 8,82 · $bc$ 8,91 |
| 2 | 4 | $(1)$ 8,44 · $ab$ 10,36 · $c$ 7,52 · $abc$ 9,70 |

## Construcción de diseños confundidos: el contraste definidor

Para repartir sin errores se necesita una regla. Codifica cada tratamiento con los niveles $x_i\in\{0,1\}$ (0 el bajo, 1 el alto): $ab$ es $(1,1,0)$ y $c$ es $(0,0,1)$. Cada efecto $A^{\alpha_1}B^{\alpha_2}C^{\alpha_3}\cdots$ corresponde a un vector de exponentes $\alpha\in\{0,1\}^n$: AB es $(1,1,0)$, ABC es $(1,1,1)$.

**Definición 9.3** (contraste definidor). El **contraste definidor** (*defining contrast*) de un efecto con exponentes $\alpha$ es la forma lineal

$$
L_\alpha(x)=\alpha_1x_1+\alpha_2x_2+\cdots+\alpha_nx_n \pmod 2.\tag{9.1}
$$

Partir el 2ⁿ en dos bloques con el efecto $\alpha$ es poner juntos los tratamientos con $L_\alpha=0$ y juntos los de $L_\alpha=1$. El bloque que contiene a $(1)$ se llama **bloque principal** (*principal block*).

Con ABC, $L=x_1+x_2+x_3$: vale 0 en $(1)$, $ab$, $ac$ y $bc$ (un número par de letras) y 1 en $a$, $b$, $c$ y $abc$. Es el reparto de la réplica 1. Con AB, $L=x_1+x_2$: vale 1 en $a$, $b$, $ac$ y $bc$ y 0 en las otras cuatro; es el de la réplica 2.

La relación con los signos del cap. 8 es directa. El signo de un tratamiento en la columna de A es $x_A=2x_1-1=-(-1)^{x_1}$, y el de la columna de un efecto $W$ es el producto $x_W=\prod_{i\in W}x_{A_i}$, así que

$$
x_W=(-1)^{|W|}(-1)^{L_W},\tag{9.2}
$$

con $|W|$ el número de letras. Dentro de cada bloque $L_W$ es constante, y por eso también $x_W$: el efecto que define los bloques queda confundido. Para ABC, $|W|=3$ y el bloque principal tiene $x_{ABC}=-1$, como dice la tabla de signos.

*Diagrama: **Los dos repartos en el cubo.** Los ocho tratamientos en los vértices del cubo del 2³ (A a la derecha, B hacia arriba, C al fondo), pintados por horno. A la izquierda, la réplica 1: los vértices del horno 1 no son vecinos entre sí; forman un tetraedro encajado en el del horno 2, y cada cara del cubo tiene dos vértices de cada horno. A la derecha, la réplica 2: los hornos 3 y 4 son dos planos diagonales, y las caras de A, B y C siguen teniendo dos vértices de cada horno.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-2))

**Proposición 9.4** (dos bloques con un contraste). Sea $W$ un efecto no nulo de un 2ⁿ y sean $B_0=\{x:L_W(x)=0\}$ y $B_1=\{x:L_W(x)=1\}$. Entonces:

1. Cada bloque tiene $2^{n-1}$ tratamientos, y $B_0$ es un subgrupo de $\{0,1\}^n$ con la suma módulo 2; $B_1$ se obtiene sumando a cada tratamiento de $B_0$ uno cualquiera de $B_1$.
2. Para todo efecto $V\neq W$, la columna $x_V$ tiene $2^{n-2}$ signos $+$ y $2^{n-2}$ signos $-$ dentro de cada bloque.
3. Con el modelo $y=\mu+\delta_{\text{bloque}}+\tfrac12\sum_U E_Ux_U+\varepsilon$, donde $E_U$ es el efecto de $U$, la estimación $l_V=\frac{1}{2^{n-1}}\sum x_Vy$ cumple $E\,l_V=E_V$ para $V\ne W$, mientras que $E\,l_W=E_W\pm(\delta_1-\delta_0)$.

La idea: sobre GF(2), el cuerpo de dos elementos, dos vectores distintos y no nulos son linealmente independientes, así que el par $(L_V,L_W)$ recorre sus cuatro valores el mismo número de veces.

**Demostración · [Proposición 9.4](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-prop-dos).** **1.** $L_W:\{0,1\}^n\to\{0,1\}$ es lineal sobre GF(2) y no nula, porque $W$ tiene al menos una letra; su imagen es todo GF(2) y su núcleo $B_0$ es un subespacio de dimensión $n-1$, con $2^{n-1}$ elementos. $B_1$ es el otro coset: si $t\in B_1$, $L_W(s+t)=L_W(s)+1=1$ para todo $s\in B_0$, y la suma por $t$ es una biyección de $B_0$ en $B_1$. Sumar vectores de niveles es multiplicar tratamientos con los exponentes módulo 2: $ab\cdot a=a^2b=b$.

**2.** Sea $\varphi(x)=(L_V(x),L_W(x))\in\mathrm{GF}(2)^2$. Los vectores de exponentes de $V$ y de $W$ son distintos y no nulos; sobre GF(2) los únicos escalares son 0 y 1, así que ninguno es múltiplo del otro y son independientes. Entonces $\varphi$ tiene rango 2, es sobreyectiva, y cada uno de los cuatro valores tiene como preimagen un coset de $\ker\varphi$, de tamaño $2^{n-2}$. Dentro de $B_c$ ($L_W=c$) hay $2^{n-2}$ tratamientos con $L_V=0$ y $2^{n-2}$ con $L_V=1$, y por [(9.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#eq:dde09-signo) son mitad $+$ y mitad $-$ en la columna de $V$.

**3.** Por el cap. 8, las columnas son ortogonales: $\sum_xx_Vx_U=2^n$ si $U=V$ y 0 si no, y $\sum_xx_V=0$. Entonces

$$
E\,l_V=\frac1{2^{n-1}}\Bigl(\mu\sum_xx_V+\sum_c\delta_c\sum_{x\in B_c}x_V+\tfrac12\sum_UE_U\sum_xx_Vx_U\Bigr)=\frac1{2^{n-1}}\Bigl(0+\sum_c\delta_c\sum_{x\in B_c}x_V+\tfrac12E_V2^n\Bigr).
$$

Si $V\neq W$, la suma de $x_V$ en cada bloque es cero por el punto 2 y queda $E_V$. Si $V=W$, $x_W$ vale una constante $s_c=\pm1$ en $B_c$ y $\sum_{x\in B_c}x_W=s_c2^{n-1}$; el término del bloque es $s_0\delta_0+s_1\delta_1=\pm(\delta_1-\delta_0)$ porque $s_1=-s_0$. $\blacksquare$

∎

**Ejemplo 9.5** (lo que el horno hace con ABC en la réplica 1). En la réplica 1, el horno 1 promedia $(10{,}93+13{,}41+10{,}83+10{,}83)/4=11{,}50$ cm y el horno 2, $10{,}23$. Como el bloque principal tiene $x_{ABC}=-1$, la estimación de ABC en esa réplica es $l_{ABC}=10{,}23-11{,}50=-1{,}27$. Los datos se hicieron con ABC nula y el horno 1 calentando $1{,}2$ cm más que el 2: ese $-1{,}27$ es casi todo horno. La harina, en cambio, da $l_A=1{,}60$ con o sin restar los empujones de los hornos.

*Diagrama: **La tabla de signos ordenada por horno.** Las ocho recetas de la réplica 1, primero las del horno 1 y después las del horno 2, con las columnas A, B, C, AB, AC, BC y ABC. La columna ABC, resaltada, es toda $-$ en el horno 1 y toda $+$ en el horno 2. Cualquier otra columna tiene dos $+$ y dos $-$ en cada horno: sumar una constante a un horno no cambia su contraste. A la derecha, las alturas de la réplica 1.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-3))

El bloque principal es un subgrupo, y eso da un atajo para armar los demás: se encuentra el principal resolviendo $L=0$ y se multiplica por un tratamiento que falte. Con ABC, el principal es $\{(1),ab,ac,bc\}$; multiplicado por $a$ da $\{a,b,c,abc\}$, porque $ab\cdot a=b$, $ac\cdot a=c$ y $bc\cdot a=abc$.

> **Laboratorio interactivo: Elige la interacción que se confunde con los hornos y mira cómo se reparten las ocho recetas en dos bloques**
>
> El laboratorio toma los ocho panes de la réplica 1 sin el horno (las alturas del 2³ del cap. 8) y los hornea en dos hornos según el efecto que elijas confundir: las recetas con signo $-$ van al horno 1, que suma $\delta$ cm más que el horno 2. Mueve $\delta$ y mira las siete estimaciones: solo la barra del efecto confundido se mueve, y se mueve exactamente $-\delta$. Con ABC y $\delta=1{,}2$ salen las alturas reales de la réplica 1. Elige un efecto principal y mira cómo la harina, la levadura o la temperatura queda pegada al horno.
>
> Las alturas sin horno son las de la réplica 1 del 2³ del cap. 8; el horno 2 suma 0,3 cm y el horno 1, 0,3 + δ. Las recetas con signo − en la columna elegida van al horno 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-lab-1

*Diagrama: **Cómo construir un factorial confundido.** Un flujo de arriba abajo: elegir $p$ contrastes definidores entre las interacciones altas; agregar todos sus productos, que también quedan confundidos ($2^p-1$ efectos); si alguno es un efecto principal o una interacción doble importante, volver a elegir; armar el bloque principal con $L_1=\dots=L_p=0$; obtener los otros bloques multiplicando el principal por un tratamiento que no esté en él; sortear qué bloque va a qué horno y el orden dentro de cada uno, y analizar con el bloque en el modelo. Al costado, el ejemplo del 2³ en dos hornos.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-4))

Se aleatoriza en dos pasos, como en el [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html): qué bloque va a qué horno y qué bandeja recibe cada receta. Qué recetas van juntas no se sortea: lo fija el contraste definidor.

## La aritmética de los efectos: un grupo sobre GF(2)

Con cuatro hornos hacen falta dos contrastes definidores, y aparece una sorpresa: se pierde un tercer efecto que nadie eligió. Lo explica la aritmética de multiplicar efectos borrando las letras repetidas: $AB\cdot BC=AB^2C=AC$.

**Teorema 9.6** (el grupo de los efectos y la interacción generalizada). 1. Los $2^n$ efectos de un 2ⁿ, incluido el neutro $I$ (la media), con el producto que suma los exponentes módulo 2, forman un grupo abeliano isomorfo a $(\mathbb Z_2)^n$, en el que cada efecto es su propio inverso. Las columnas de signos respetan el producto: $x_Vx_W=x_{VW}$ casilla por casilla.
2. Si el 2ⁿ se reparte en $2^p$ bloques según los valores de $(L_{W_1},\dots,L_{W_p})$, con $W_1,\dots,W_p$ independientes (ninguno es producto de los otros), los efectos confundidos con los bloques son exactamente los $2^p-1$ elementos distintos de $I$ del subgrupo generado por $W_1,\dots,W_p$. En particular, con dos contrastes definidores también se confunde su producto $W_1W_2$, la **interacción generalizada** (*generalized interaction*).

La idea: el producto de efectos es la suma de vectores de exponentes, así que $L_{W_1W_2}=L_{W_1}+L_{W_2}$ es constante donde las dos lo son; y un efecto fuera del subgrupo es independiente de los generadores, y se equilibra dentro de cada bloque como en la proposición anterior.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-teo-grupo).** **1.** La correspondencia efecto $\leftrightarrow$ vector de exponentes $\alpha\in\mathrm{GF}(2)^n$ es biyectiva, y el producto de efectos con exponentes módulo 2 corresponde a la suma de vectores. $(\mathrm{GF}(2)^n,+)$ es un grupo abeliano con neutro $0$ (el efecto $I$) y $\alpha+\alpha=0$; la biyección transporta esa estructura. Para las columnas, con $x_{A_i}^2=1$,

$$
x_Vx_W=\prod_{i\in V}x_{A_i}\prod_{i\in W}x_{A_i}=\prod_{i\in V\triangle W}x_{A_i}\prod_{i\in V\cap W}x_{A_i}^2=x_{V\triangle W}=x_{VW},
$$

donde $V\triangle W$ es la diferencia simétrica, las letras que están en uno solo.

**2. Lo del subgrupo está confundido.** Un elemento $U\neq I$ del subgrupo generado es un producto de algunos $W_j$, y su vector de exponentes es la suma de los de esos $W_j$; por linealidad, $L_U=\sum_jL_{W_j}\pmod 2$. Dentro de un bloque cada $L_{W_j}$ es constante, así que $L_U$ también, y por [(9.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#eq:dde09-signo) $x_U$ es constante: $U$ está confundido.

**Lo de afuera no.** Si $U$ no está en el subgrupo, su vector no está en el espacio generado por los de $W_1,\dots,W_p$, y los $p+1$ vectores son independientes. La aplicación $x\mapsto(L_{W_1},\dots,L_{W_p},L_U)$ tiene rango $p+1$, es sobreyectiva sobre $\mathrm{GF}(2)^{p+1}$ y cada valor tiene $2^{n-p-1}$ preimágenes. Dentro de cada bloque (un valor fijo de las primeras $p$ coordenadas) hay $2^{n-p-1}$ tratamientos con $L_U=0$ y otros tantos con $L_U=1$: la columna de $U$ es mitad $+$ y mitad $-$, y el argumento del punto 3 de [Proposición 9.4](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-prop-dos) muestra que los bloques se cancelan en $l_U$.

**Cuenta.** El subgrupo generado por $p$ vectores independientes tiene $2^p$ elementos, así que hay $2^p-1$ confundidos: uno por cada grado de libertad entre los $2^p$ bloques. $\blacksquare$

∎

*Diagrama: **La tabla de multiplicar de los efectos del 2³.** Filas y columnas $I$, A, B, AB, C, AC, BC y ABC; cada casilla es el producto con las letras repetidas borradas. La diagonal es toda $I$: cada efecto es su propio inverso. Resaltada, la casilla $AB\cdot BC=AC$. Sombreado, el subgrupo $\{I,AB,AC,BC\}$, cerrado bajo el producto: es lo que se confunde al partir el 2³ en cuatro bloques de dos con AB y AC.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-5))

Para partir el 2³ en cuatro bloques de dos con AB y AC se pierde también $AB\cdot AC=A^2BC=BC$: las tres dobles. Con ABC y AB, el tercero sería $ABC\cdot AB=C$, un efecto principal. En un 2³ no hay otra salida: el único subgrupo de orden 4 sin efectos principales es $\{I,AB,AC,BC\}$.

> **Laboratorio interactivo: El grupo de los efectos: multiplica letras (AB · BC = AC) en la tabla y mira que la interacción generalizada confundida sale sola al elegir dos contrastes definidores**
>
> La tabla de multiplicar del 2³ en un lienzo: toca una fila y una columna (o elige dos efectos en las listas) y mira su producto, con la cuenta de exponentes módulo 2. Después elige dos contrastes definidores: el laboratorio sombrea el subgrupo que generan, nombra la interacción generalizada y arma los cuatro bloques de dos recetas. Busca un par que no confunda ningún efecto principal.
>
> Toca una casilla de la tabla (o usa las listas) para multiplicar su fila por su columna. El producto suma los exponentes módulo 2: las letras repetidas se borran.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-lab-3

## Confusión completa y confusión parcial

Si se corren varias réplicas, cada una en sus propios hornos, hay dos opciones. Confundir el mismo efecto en todas es la **confusión completa** (*complete confounding*): ese efecto no se puede estimar dentro de los bloques en ninguna réplica. Confundir un efecto distinto en cada réplica es la **confusión parcial** (*partial confounding*): cada efecto se estima en las réplicas donde no está confundido. La panadería eligió la parcial: ABC en la réplica 1 y AB en la réplica 2.

**Proposición 9.7** (precisión bajo confusión parcial). Se corren $r$ réplicas de un 2ⁿ, cada una en dos bloques, y en la réplica $k$ se confunde el efecto $W_k$. Para cada efecto $V$, sea $R_V$ el conjunto de réplicas donde $V$ no está confundido y $r_V=|R_V|$. Si $r_V\ge1$, la estimación

$$
\hat E_V=\frac1{r_V}\sum_{k\in R_V}l_V^{(k)}\tag{9.3}
$$

es insesgada, tiene varianza $\sigma^2/(r_V2^{n-2})$ y su suma de cuadrados es $\text{SC}_V=\bigl(\sum_{k\in R_V}c_V^{(k)}\bigr)^2/(r_V2^n)$, donde $c_V^{(k)}=\sum x_Vy$ es el contraste de $V$ en la réplica $k$. La información relativa sobre $V$ respecto de un diseño sin confusión es $r_V/r$.

**Demostración · [Proposición 9.7](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-prop-parcial).** Por [Proposición 9.4](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-prop-dos), cada $l_V^{(k)}$ con $k\in R_V$ es insesgada para $E_V$, y el promedio también. Cada una es $c_V^{(k)}/2^{n-1}$, una combinación de $2^n$ observaciones independientes con coeficientes $\pm1/2^{n-1}$, así que $\operatorname{Var}l_V^{(k)}=2^n\sigma^2/2^{2(n-1)}=\sigma^2/2^{n-2}$. Las réplicas usan panes distintos y son independientes: el promedio de $r_V$ de ellas tiene varianza $\sigma^2/(r_V2^{n-2})$. Sin confusión, $r_V=r$; el cociente de las varianzas es $r_V/r$. La suma de cuadrados de un contraste $\sum_jc_jy_j$ es $(\sum c_jy_j)^2/\sum c_j^2$ ([cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html)); aquí el contraste juntado tiene $r_V2^n$ coeficientes $\pm1$. $\blacksquare$

∎

**Ejemplo 9.8** (lo que recupera cada réplica). En la panadería, $n=3$ y $r=2$. A, B, C, AC y BC se estiman en las dos réplicas, con varianza $\sigma^2/4$. AB solo en la réplica 1 y ABC solo en la 2, con varianza $\sigma^2/2$: la mitad de la información. Las estimaciones son A $1{,}3538$, B $0{,}8562$, C $-0{,}5987$, AC $-0{,}2662$ y BC $0{,}2762$ (las mismas cifras del 2³ del cap. 8: los hornos se cancelan del todo), AB $0{,}88$ (de la réplica 1) y ABC $-0{,}0525$ (de la réplica 2). Las réplicas confundidas dicen otra cosa: en la réplica 1, $l_{ABC}=-1{,}27$, y en la 2, $l_{AB}=-0{,}2025$, con un AB verdadero de $0{,}5$ y el horno 4 calentando $0{,}6$ menos que el 3. Si se promediara AB sobre las dos réplicas, la estimación sería $0{,}339$: la mitad contaminada por el horno.

*Diagrama: **Confusión parcial en la panadería.** Arriba, las dos réplicas con sus hornos y el efecto confundido en cada una: ABC en la réplica 1 (hornos 1 y 2) y AB en la réplica 2 (hornos 3 y 4). Abajo, la información relativa sobre cada efecto: barras completas para A, B, C, AC y BC, con varianza $\sigma^2/4$, y barras a la mitad para AB y ABC, con varianza $\sigma^2/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-7))

> **Laboratorio interactivo: Confusión parcial: en cada réplica confunde una interacción distinta y mira qué información se recupera de cada una**
>
> Elige cuántas réplicas tiene el experimento (de 1 a 4) y, para cada una, qué efecto se confunde con sus dos hornos. Las barras dan la información relativa $r_V/r$ y la varianza de cada estimación en unidades de $\sigma^2$; la lectura cuenta los grados de libertad de hornos, efectos y error. El botón «La panadería» pone ABC y AB y muestra las estimaciones de los datos, réplica por réplica, con las que quedan pegadas al horno tachadas. Prueba a confundir ABC en todas las réplicas: es la confusión completa.
>
> Cada réplica es un 2³ en dos hornos de cuatro bandejas. Un efecto se estima con las réplicas donde no está confundido: información r_V/r y varianza σ²/(2r_V).
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-lab-2

La confusión parcial no es gratis: bloques y efectos dejan de ser ortogonales, y el orden en la tabla importa. Lo que se pierde de AB en la réplica 2 queda en la diferencia entre los hornos 3 y 4; si los hornos se tratan como aleatorios, esa información **interbloque** (*interblock information*) se puede recuperar, como en el [cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html).

## Confusión en factoriales 2ⁿ y 3ⁿ

En un 2ⁿ con $2^p$ bloques de $2^{n-p}$ unidades se eligen $p$ generadores, y el teorema dice que se pierden $2^p-1$ efectos. La elección busca que ninguno de ellos sea un efecto principal ni una interacción doble que importe. La cuenta de letras ayuda: si $W_1$ y $W_2$ comparten $m$ letras, $|W_1W_2|=|W_1|+|W_2|-2m$.

**Ejemplo 9.9** (un 2⁴ en cuatro hornos). Con la fermentación (D: 60 o 90 minutos) hay dieciséis recetas para cuatro hornos de cuatro. Con ABC y BCD, que comparten B y C, el tercero es $ABC\cdot BCD=AD$, una doble. Con ABCD y ABC es D, un efecto principal. No hay escape ([Ejercicio 9.5](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-ejr-5)): lo mejor son dos triples y una doble nula. Con cinco factores sí se salva todo: ABC y CDE dan ABDE, y ninguno de los tres tiene menos de tres letras.

*Diagrama: **Un 2⁴ en cuatro bloques con ABC y BCD.** Los dieciséis tratamientos en cuatro bloques de cuatro, según los valores de $(L_1,L_2)$ con $L_1=x_1+x_2+x_3$ y $L_2=x_2+x_3+x_4$ módulo 2. El bloque principal es $\{(1),bc,abd,acd\}$; los otros tres son sus productos por $a$, $b$ y $d$. Abajo, los tres confundidos: ABC y BCD, elegidos, y AD, su producto, que nadie eligió.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-6))

> **Laboratorio interactivo: Un 2⁴ en cuatro bloques: elige dos contrastes definidores, predice cuál es el tercero que queda confundido y compruébalo**
>
> Elige dos interacciones del 2⁴ como contrastes definidores y apuesta, en la lista de los quince efectos, cuál será el tercero que se pierde. «Comprobar» pinta los dieciséis tratamientos en sus cuatro bloques, muestra la cuenta de letras y te dice si acertaste; la lectura avisa si quedó confundido un efecto principal o una interacción doble y lleva tu marcador. Busca el par que menos daño hace.
>
> Primero apuesta; «Comprobar» reparte las dieciséis recetas en cuatro hornos según (L₁, L₂) y revela el tercer efecto confundido. Al cambiar los contrastes, la respuesta se vuelve a ocultar.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-lab-4

En un **3ⁿ** cada interacción se parte en componentes de dos grados de libertad, como en el [cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html): AB se parte en AB y AB². La regla es la misma con aritmética módulo 3. Para la componente con exponentes $\alpha\in\{0,1,2\}^n$ (el primero no nulo igual a 1),

$$
L_\alpha(x)=\alpha_1x_1+\cdots+\alpha_nx_n\pmod 3
$$

toma los valores 0, 1 y 2 en $3^{n-1}$ tratamientos cada uno, y define tres bloques. La componente queda confundida con sus dos grados de libertad, que son exactamente los dos grados de libertad entre tres bloques. Las demás componentes se equilibran: si $\beta$ no es múltiplo de $\alpha$, el par $(L_\alpha,L_\beta)$ recorre los nueve valores de $\mathrm{GF}(3)^2$ el mismo número de veces, por el mismo argumento de rango que en el caso binario (sobre GF(3) los múltiplos de $\alpha$ son $\alpha$ y $2\alpha$, y por eso se normaliza el primer exponente a 1).

**Ejemplo 9.10** (un 3² en tres bloques). Con dos factores de tres niveles, por ejemplo la levadura en 15, 20 y 25 g/kg y la temperatura en 180, 200 y 220 °C, nueve recetas van a tres hornos de tres bandejas. Con AB², $L=x_1+2x_2$: el bloque 0 tiene $00$, $11$ y $22$; el bloque 1, $10$, $21$ y $02$; el bloque 2, $20$, $01$ y $12$. Cada bloque tiene un tratamiento de cada nivel de A y uno de cada nivel de B, así que los efectos principales no se tocan; la interacción conserva sus otros dos grados de libertad, la componente AB.

*Diagrama: **El 3² en tres bloques.** Dos cuadrículas de tres por tres con los nueve tratamientos ($x_1$ en las columnas, $x_2$ en las filas), cada casilla pintada según su bloque. A la izquierda, $L=x_1+2x_2$ (mod 3): se confunde AB². A la derecha, $L=x_1+x_2$: se confunde AB. En las dos, cada color aparece una vez en cada fila y una vez en cada columna, como las letras de un cuadrado latino del [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html).* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-8))

Con dos generadores $P$ y $Q$ se forman nueve bloques y se confunden $P$, $Q$, $PQ$ y $PQ^2$ (ocho grados de libertad). En un 3³, ABC y AB² confunden también $AC^2$ y $BC^2$; dos componentes de la triple serían peor: su producto da un efecto principal. Para $p^n$ con $p$ primo, la regla es idéntica en GF($p$), y para potencias de primo usa los cuerpos finitos de [Álgebra](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html).

## Análisis estadístico de resultados

El modelo de la panadería pone el horno como factor de bloque y los siete efectos del 2³ ($W$ recorre A, B, C, AB, AC, BC y ABC):

$$
y=\mu+\eta_{\text{horno}}+\tfrac12\sum_{W}E_Wx_W+\varepsilon ,\tag{9.4}
$$

Los cuatro hornos llevan tres grados de libertad, que se reparten en tres piezas: la diferencia entre réplicas, ABC dentro de la réplica 1 y AB dentro de la réplica 2. Con dieciséis panes quedan $15-3-7=5$ grados de libertad para el error.

**Ejemplo 9.11** (la tabla de la panadería). Con `altura ~ C(horno) + a*b*c`, el horno primero:

| fuente | gl | SC | CM | F | p |
|---|---|---|---|---|---|
| hornos | 3 | 15,6806 | 5,2269 | 48,09 | 0,0004 |
| A (harina) | 1 | 7,3306 | 7,3306 | 67,45 | 0,0004 |
| B (levadura) | 1 | 2,9327 | 2,9327 | 26,98 | 0,0035 |
| AB (solo réplica 1) | 1 | 1,5488 | 1,5488 | 14,25 | 0,013 |
| C (temperatura) | 1 | 1,4340 | 1,4340 | 13,19 | 0,015 |
| AC | 1 | 0,2836 | 0,2836 | 2,61 | 0,17 |
| BC | 1 | 0,3053 | 0,3053 | 2,81 | 0,15 |
| ABC (solo réplica 2) | 1 | 0,0055 | 0,0055 | 0,05 | 0,83 |
| error | 5 | 0,5434 | 0,1087 |  |  |

La SC de los hornos es la suma de sus tres piezas: réplicas $14{,}07^2/16=12{,}3728$ (los totales son 86,92 y 72,85), ABC en la réplica 1 $5{,}08^2/8=3{,}2258$ y AB en la réplica 2 $0{,}81^2/8=0{,}0820$. La SC de AB sale de la réplica 1 sola: su contraste es $4\cdot0{,}88=3{,}52$ y $3{,}52^2/8=1{,}5488$, como dice [Proposición 9.7](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-prop-parcial). Los errores estándar son $\sqrt{0{,}1087/4}=0{,}165$ para los efectos completos y $\sqrt{0{,}1087/2}=0{,}233$ para AB y ABC.

Las conclusiones son las sembradas en los datos: la harina de fuerza y la levadura suben el pan, la temperatura alta lo baja y la de fuerza aprovecha más la levadura (AB); AC, BC y ABC no se distinguen de cero.

¿Y si se olvidan los hornos? Con `altura ~ a*b*c`, la variación entre hornos pasa al error: el CME sube de $0{,}1087$ a $1{,}9463$ (8 gl) y la harina da $F=3{,}77$, $p=0{,}088$. Nada es significativo, y AB y ABC cambian (SC 0,4590 y 1,7490) porque ahora usan también la réplica donde cargan con el horno. Bloquear y analizar sin el bloque es tirar el trabajo.

*Diagrama: **La misma suma de cuadrados, dos análisis.** Dos barras del mismo largo, la SC total 30,06. Arriba, con hornos: hornos 15,68, efectos 13,84 y error 0,54 con 5 gl; CME 0,109 y la harina con $F=67{,}4$. Abajo, sin hornos: efectos 14,49 y un error de 15,57 con 8 gl que se tragó a los hornos; CME 1,946 y la harina con $F=3{,}77$, que no rechaza.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-9))

Como horno y AB no son ortogonales, la SC secuencial del horno (15,6806, entrando primero) difiere de la parcial (15,0269); la de los efectos no cambia, porque se ajustan después de los hornos. El horno va primero en la fórmula: la pregunta es qué dicen las recetas *dentro* de cada horno.

### Práctica (en la terminal): Un 2³ en dos hornos con FrF2 y con pyDOE3

Vas a generar en R el 2³ en dos bloques con `FrF2`, a ver con la tabla de signos qué efecto quedó confundido y a analizar los panes del experimento confundido con y sin hornos, primero en Python y luego en R. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `bloques_confundidos.py` dentro de `diseno-de-experimentos`.

```
"""Un 2³ en dos hornos: qué efecto se confunde y cómo se analiza.

Uso: python bloques_confundidos.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import statsmodels.formula.api as smf
from statsmodels.stats.anova import anova_lm
from pyDOE3 import ff2n
from panaderia import cargar

EFECTOS = ["A", "B", "C", "AB", "AC", "BC", "ABC"]

# 1. El 2³ con pyDOE3 (la primera columna cambia más lento que en el orden de Yates)
x = ff2n(3).astype(int)
plan = pd.DataFrame(x, columns=["A", "B", "C"])
for ef in EFECTOS[3:]:
    plan[ef] = np.prod([plan[l] for l in ef], axis=0)
plan["receta"] = ["".join(l for l, s in zip("abc", fila) if s > 0) or "(1)" for fila in x]
plan["horno"] = np.where(plan["ABC"] < 0, 1, 2)          # ABC = -1 al horno 1
print(plan.sort_values("horno").to_string(index=False))

# 2. Suma de cada columna dentro de cada horno: cero salvo la confundida
print("\nsuma de signos por horno:")
for ef in EFECTOS:
    print(f"{ef:>4}", [int(plan.loc[plan.horno == h, ef].sum()) for h in (1, 2)])

# 3. Los panes de la panadería: con hornos y sin hornos
d = cargar("confundido")
con = smf.ols("altura ~ C(horno) + a*b*c", data=d).fit()
sin = smf.ols("altura ~ a*b*c", data=d).fit()
print("\ncon hornos\n", anova_lm(con).round(4))
print("\nsin hornos\n", anova_lm(sin).round(4))

# 4. Cada efecto, réplica por réplica
tabla = {}
for r in (1, 2):
    s = d[d.replica == r]
    tabla[f"réplica {r}"] = {ef: (np.prod([s[l.lower()] for l in ef], axis=0) * s.altura).sum() / 4
                             for ef in EFECTOS}
tabla = pd.DataFrame(tabla)
print("\n", tabla.round(4))

tabla.plot.bar(rot=0)
plt.axhline(0, color="k", lw=0.8)
plt.ylabel("efecto estimado (cm)")
plt.title("ABC en la réplica 1 y AB en la 2 cargan con el horno")
plt.savefig("bloques_confundidos.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python bloques_confundidos.py
```

3. Ahora en R. Si no tienes R instalado, abre webR en el navegador (https://webr.r-wasm.org/latest/), sube `confundido.csv` con el panel de archivos y pega el guion en la consola; la primera vez, `library(FrF2)` tarda unos segundos en instalar el paquete. Con R instalado, guárdalo como `bloques_confundidos.R` en la misma carpeta y córrelo con `Rscript bloques_confundidos.R`. Al cargarse, `FrF2` avisa que enmascara `aov` y `lm` con las de `DoE.base`: con data frames comunes funcionan igual.

```
library(FrF2)
plan <- FrF2(8, 3, blocks = 2, randomize = FALSE)
print(plan)
x <- sapply(plan[, c("A", "B", "C")], function(v) as.numeric(as.character(v)))
signos <- data.frame(bloque = plan$Blocks, x, AB = x[, 1] * x[, 2], AC = x[, 1] * x[, 3],
                     BC = x[, 2] * x[, 3], ABC = x[, 1] * x[, 2] * x[, 3])
print(signos)
d <- read.csv("confundido.csv")
d$horno <- factor(d$horno)
summary(aov(altura ~ horno + a * b * c, data = d))
summary(aov(altura ~ a * b * c, data = d))
```

**Qué observar:** en Python, el horno 1 recibe $(1)$, $ab$, $ac$ y $bc$, y la suma de signos por horno es $(0,0)$ en todas las columnas salvo ABC, que da $(-4,4)$. `FrF2` arma solo el mismo reparto: su bloque 1 tiene $(1)$, $bc$, $ac$ y $ab$, y la columna ABC de `signos` es $-1$ ahí y $+1$ en el bloque 2. Las dos tablas ANOVA son las del capítulo: con hornos, CME $0{,}1087$, la harina $F=67{,}45$ y AB $F=14{,}25$; sin hornos, CME $1{,}9463$ y la harina $F=3{,}77$, $p=0{,}088$. La tabla réplica por réplica da A $1{,}60$ y $1{,}1075$, ABC $-1{,}27$ en la réplica 1 (el horno) y AB $-0{,}2025$ en la réplica 2 (contaminado). R escribe `c` antes que `a:b`; las SC son las mismas.

## La confusión como forma de replicación fraccional; ventajas y desventajas

Mira solo el horno 1 de la réplica 1: $(1)$, $ab$, $ac$ y $bc$, medio 2³. Ahí $x_{ABC}=-1$, y por el punto 1 de [Teorema 9.6](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-teo-grupo), $x_{BC}=x_Ax_{ABC}=-x_A$: con esos cuatro panes, la harina y la interacción levadura × temperatura son indistinguibles, y lo mismo B con $-AC$ y C con $-AB$. El horno 2 es la otra mitad, con los signos al revés. Cada bloque de un factorial confundido es una **fracción** del factorial, y el factorial confundido completo es la unión de todas las fracciones: por eso se puede ver la confusión como **replicación fraccional** (*fractional replication*) en la que se corren todas las fracciones, cada una en su bloque.

**Proposición 9.12** (cada bloque es una fracción). En un 2ⁿ repartido en $2^p$ bloques con el subgrupo confundido $\mathcal W=\{I,W_1,\dots\}$, dentro de cada bloque cada columna $x_W$ con $W\in\mathcal W$ es una constante $s_W=\pm1$, y para todo efecto $V$ las columnas de $V$ y de $VW$ cumplen $x_{VW}=s_Wx_V$ en ese bloque. Con los datos de un solo bloque, $V$ y $VW$ no se pueden separar.

**Demostración · [Proposición 9.12](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-prop-fraccion).** Que $x_W$ es constante en cada bloque es la parte «confundido» de [Teorema 9.6](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-teo-grupo). Por el punto 1 del mismo teorema, $x_{VW}=x_Vx_W=s_Wx_V$ casilla por casilla dentro del bloque. Dos columnas proporcionales dan el mismo contraste salvo el signo, así que ninguna función de esos datos distingue $E_V$ de $\pm E_{VW}$. $\blacksquare$

∎

*Diagrama: **Cada horno es media fracción.** El horno 1 de la réplica 1, solo, es la fracción $I=-ABC$: en ella $A=-BC$, $B=-AC$ y $C=-AB$. El horno 2 es la fracción $I=+ABC$, con $A=BC$, $B=AC$ y $C=AB$. Las dos juntas forman el 2³ completo, donde los seis efectos se separan y solo ABC queda con la diferencia entre hornos. Correr una sola fracción, y aceptar esos pares, es el diseño fraccional del [cap. 10](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html).* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#09-diagrama-10))

Si la panadería hubiera horneado solo el horno 2 ($a$, $b$, $c$, $abc$), habría ahorrado la mitad de los panes a cambio de no poder separar la harina de la interacción BC. Ese trato, bien hecho, es el tema del [cap. 10](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html): con siete factores y ocho panes, la fracción sale mucho más barata que el factorial.

**Ventajas.**

- Bloques pequeños y homogéneos: la variación entre hornos sale del error (en la panadería, el CME baja de 1,95 a 0,11).
- Los efectos no confundidos conservan la precisión completa y las cuentas del cap. 8.
- La construcción es mecánica, con aritmética módulo 2 o 3, y el software la hace sola.
- Con la confusión parcial, ningún efecto se pierde del todo.

**Desventajas.**

- El efecto confundido se pierde (completa) o pierde información (parcial); si no era nulo, no se sabrá.
- Con más de dos bloques se pierden también las interacciones generalizadas, que pueden caer sobre dobles o principales.
- Supone que el bloque suma una constante: si el horno caliente favorece a la harina de fuerza, esa interacción contamina las estimaciones.
- Con confusión parcial, precisiones distintas por efecto y un análisis no ortogonal.

> **En la práctica.** **Bloquear un factorial en el software y en la industria.** En R, `FrF2(16, 5, blocks = 4)` elige los generadores de bloque de un catálogo que evita confundir efectos principales e interacciones dobles, y `design.info(plan)$aliased.with.blocks` avisa si algún efecto principal o interacción doble quedó con el bloque (en el 2³ en dos bloques responde `"none"`); el paquete `conf.design` construye bloques de factoriales $p^n$ con la aritmética módulo $p$ de este capítulo. En Python, `pyDOE3` da las matrices (`ff2n`, `fracfact`) y el reparto por bloques se hace con una columna de producto, como en la práctica. La confusión nació en Rothamsted: Ronald Fisher y Frank Yates la desarrollaron en los años 1920 y 1930 para ensayos de abonos con muchos factores en parcelas que no cabían en un bloque. Hoy aparece donde un recurso limita el tamaño del bloque: lotes de materia prima, turnos de una línea, obleas por lote en semiconductores o días en una planta piloto.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Reparte el 2³ en dos bloques confundiendo AC. ¿Qué recetas van con $(1)$? Verifica con la tabla de signos que la columna de AB tiene dos $+$ y dos $-$ en cada bloque.

**Pista.** $L=x_1+x_3\pmod 2$: cuenta cuántas de las letras $a$ y $c$ tiene cada receta.

**Solución.** $L=0$ en $(1)$, $b$, $ac$ y $abc$ (ninguna o las dos letras $a$ y $c$): ese es el bloque principal; el otro es $a$, $c$, $ab$ y $bc$. En el principal, AB vale $+$ en $(1)$ y $abc$ y $-$ en $b$ y $ac$; en el otro, $+$ en $c$ y $ab$, y $-$ en $a$ y $bc$. Dos y dos en cada bloque.

**Ejercicio 9.2** ★☆☆. Para partir un 2⁵ en cuatro bloques se eligen ABC y CDE. ¿Qué tercer efecto se confunde? ¿Cuántos tratamientos tiene cada bloque?

**Pista.** Multiplica y borra las letras repetidas.

**Solución.** $ABC\cdot CDE=ABC^2DE=ABDE$. Cada bloque tiene $2^5/4=8$ tratamientos. Ningún efecto principal ni interacción doble queda confundido.

**Ejercicio 9.3** ★★☆. Con los datos de la réplica 2 de la panadería (horno 3: $a$ 9,76, $b$ 9,34, $ac$ 8,82, $bc$ 8,91; horno 4: $(1)$ 8,44, $ab$ 10,36, $c$ 7,52, $abc$ 9,70), calcula $l_{AB}$ y la diferencia entre las medias de los hornos 4 y 3. ¿Por qué coinciden?

**Pista.** La columna de AB vale $+1$ en las recetas del horno 4.

**Solución.** El horno 4 suma 36,02 (media 9,005) y el 3 suma 36,83 (media 9,2075). $l_{AB}=$ media donde AB $=+1$ menos media donde AB $=-1=9{,}005-9{,}2075=-0{,}2025$. Coinciden porque AB está confundido: su columna es constante en cada horno, y su contraste es la diferencia entre hornos. El AB verdadero de los datos ficticios es $0{,}5$ y el horno 4 calienta $0{,}6$ menos que el 3: $0{,}5-0{,}6=-0{,}1$, más el ruido.

**Ejercicio 9.4** ★★☆. En la panadería, ¿cuál es el error estándar de la estimación de AB y cuál el de A? Calcula la $t$ de AB y compárala con la F de la tabla.

**Pista.** Usa [Proposición 9.7](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-prop-parcial) con $n=3$, $r_{AB}=1$, $r_A=2$ y CME $=0{,}1087$.

**Solución.** $\operatorname{Var}\hat E_{AB}=\sigma^2/(1\cdot2)$, con error estándar $\sqrt{0{,}1087/2}=0{,}2331$; para A, $\sqrt{0{,}1087/4}=0{,}1648$. $t_{AB}=0{,}88/0{,}2331=3{,}775$ y $t^2=14{,}25$, la F de AB en la tabla.

**Ejercicio 9.5** ★★☆. Demuestra que en un 2⁴ en cuatro bloques siempre queda confundido un efecto principal o una interacción doble.

**Pista.** Si $W_1$ y $W_2$ tienen al menos tres letras cada uno dentro de $\{A,B,C,D\}$, ¿cuántas comparten como mínimo?

**Solución.** Los confundidos son $W_1$, $W_2$ y $W_1W_2$, con $|W_1W_2|=|W_1|+|W_2|-2m$ y $m=|W_1\cap W_2|$. Si $|W_1|$ o $|W_2|$ es menor que 3, ya está. Si no, $|W_1|+|W_2|\ge6$ con solo cuatro letras disponibles, así que $m\ge|W_1|+|W_2|-4$ y $|W_1W_2|\le|W_1|+|W_2|-2(|W_1|+|W_2|-4)=8-(|W_1|+|W_2|)\le2$. Como $W_1\ne W_2$, $W_1W_2\ne I$: tiene una o dos letras.

**Ejercicio 9.6** ★★★. Demuestra que en un 3ⁿ partido en tres bloques por $L_\alpha=\sum\alpha_ix_i\pmod 3$, toda componente $\beta$ que no sea múltiplo de $\alpha$ tiene, en cada bloque, $3^{n-2}$ tratamientos con $L_\beta=0$, otros tantos con $L_\beta=1$ y otros tantos con $L_\beta=2$.

**Pista.** Imita el punto 2 de [Proposición 9.4](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html#dde09-prop-dos): ¿cuándo son linealmente independientes dos vectores sobre GF(3)?

**Solución.** Sobre GF(3), $\alpha$ y $\beta$ no nulos son dependientes si y solo si $\beta=c\alpha$ con $c\in\{1,2\}$. Si $\beta$ no es múltiplo de $\alpha$, son independientes y $\varphi(x)=(L_\alpha(x),L_\beta(x))$ es lineal de rango 2 sobre GF(3), sobreyectiva sobre $\mathrm{GF}(3)^2$, con fibras que son cosets del núcleo, de tamaño $3^{n-2}$. Fijar el bloque es fijar la primera coordenada; la segunda toma los tres valores $3^{n-2}$ veces cada uno.

## Con la IA

### Prompt para la IA: Revisa mi reparto en bloques

```
Te daré un 2ⁿ, mis contrastes definidores, el subgrupo confundido y el bloque principal que calculé. Corrígeme si olvidé una interacción generalizada, si el bloque principal no cumple L = 0 o si confundí un efecto principal o una doble. No me des la respuesta antes.
```

### Prompt para la IA: Ejercicios de confusión parcial

```
Propónme un experimento ficticio con r réplicas de un 2³ o un 2⁴ que confunden interacciones distintas. Pídeme la información relativa, la varianza de cada estimación y los grados de libertad del error, y revisa mis cuentas.
```

## La idea clave

Cuando un factorial no cabe en un bloque, se reparte de modo que la diferencia entre bloques caiga sobre una sola interacción: el contraste definidor $L=\sum\alpha_ix_i$ (mod 2) agrupa las recetas, el efecto que lo define queda confundido con los bloques y todos los demás se equilibran dentro de cada bloque y se estiman con precisión completa. Los efectos forman un grupo sobre GF(2): con varios contrastes definidores se pierde todo el subgrupo que generan, incluidas sus interacciones generalizadas, y la elección busca que ninguna sea un efecto principal ni una doble. La confusión parcial reparte la pérdida entre réplicas, y cada bloque, mirado solo, es una fracción del factorial. **Para bloquear un factorial se sacrifica la interacción que menos importa: queda igual a la diferencia entre bloques.**

## Pruébate

### Pruébate

- **¿Qué significa que un efecto esté confundido con los bloques?**
  Respuesta: Que su columna de signos es constante dentro de cada bloque, así que su contraste es una diferencia entre bloques y no se puede separar de ella.
- **¿Por qué el horno no afecta la estimación de la harina si se confunde ABC?**
  Respuesta: Porque la columna de A tiene dos signos más y dos menos en cada horno: lo que el horno suma se cancela en el contraste.
- **Si se confunden AB y AC para partir un 2³ en cuatro bloques, ¿qué otro efecto se pierde?**
  Respuesta: BC, su interacción generalizada: $AB\cdot AC=A^2BC=BC$.
- **¿Cuál es la diferencia entre confusión completa y parcial?**
  Respuesta: En la completa se confunde el mismo efecto en todas las réplicas y no se estima dentro de los bloques; en la parcial se confunde uno distinto en cada réplica y cada efecto se estima en las réplicas donde no está confundido.
- **En la panadería, ¿por qué AB tiene un error estándar mayor que A?**
  Respuesta: Porque se estima solo en la réplica 1: su varianza es $\sigma^2/2$, contra $\sigma^2/4$ de A.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se recupera la información interbloque de un efecto parcialmente confundido cuando los bloques se tratan como aleatorios, y cuánto se gana?
   Pista: busca «recovery of interblock information Yates 1940».
2. ¿Qué criterio usan los catálogos de diseños bloqueados, como el de Sun, Wu y Chen, para elegir los mejores generadores de bloque?
   Pista: busca «minimum aberration blocked factorial designs».
3. ¿Qué relación hay entre los factoriales confundidos y los códigos lineales binarios, como el código de Hamming?
   Pista: busca «factorial designs linear codes Bose».
4. ¿Qué hacer si se sospecha que el bloque interactúa con los tratamientos, por ejemplo un horno que favorece a una harina?
   Pista: busca «block treatment interaction factorial experiment».

## Para saber más

### Para saber más

- [Confounding and Blocking in 2^k Factorial Designs](https://online.stat.psu.edu/stat503/lesson/7) · la lección 7 del curso STAT 503 de Penn State, con confusión completa y parcial, en inglés
- [Blocking (statistics)](https://en.wikipedia.org/wiki/Blocking_%28statistics%29) · los bloques y su relación con los factoriales, en inglés
- [FrF2 en CRAN](https://cran.r-project.org/package=FrF2) · el paquete de R para factoriales 2ⁿ fraccionales y en bloques, en inglés
- [conf.design en CRAN](https://cran.r-project.org/package=conf.design) · construcción de factoriales confundidos con aritmética módulo p, en inglés
- [Frank Yates](https://en.wikipedia.org/wiki/Frank_Yates) · el estadístico de Rothamsted que desarrolló la confusión, en inglés
