---
titulo: "Diseños en bloques incompletos"
curso: "Diseño de experimentos"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diseños en bloques incompletos

*La panadería quiere comparar siete recetas, pero su horno tiene tres bandejas y cada hornada sale distinta. No caben las siete en una hornada: el bloque es incompleto. Si cada par de recetas comparte hornada el mismo número de veces, todas las comparaciones tienen la misma precisión. Este capítulo define los diseños balanceados con sus cinco parámetros (v, b, r, k, λ), demuestra las dos relaciones que los atan y la desigualdad de Fisher, construye el de la panadería con el plano de Fano y con un conjunto de diferencias, lo analiza dentro de las hornadas con los totales ajustados y termina en los parcialmente balanceados, que piden menos bloques a cambio de dos precisiones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) comparaba tres harinas dentro de cada horno porque las tres cabían en él. El [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html) bloqueaba horno y día porque había tantos de cada uno como recetas. Este capítulo trata el caso en que el bloque es más chico que el número de tratamientos. Usa las funciones estimables del [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html), el rango y los valores propios de [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html) y la aritmética módulo $v$ de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html).

## El problema: siete recetas y un horno de tres bandejas

> **Imagínalo así.** Un concurso de cocina con siete platos y jueces que solo pueden probar tres cada uno antes de que se les canse el paladar. Si a un juez le tocan los tres platos más sabrosos y a otro los tres más sosos, comparar los promedios crudos es injusto: depende de con quién te tocó. La solución es repartir los platos para que cada par se encuentre ante el mismo número de jueces, y comparar cada plato con los que compartió juez.

**Observación 6.1** (La panadería). La panadería del curso quiere el pan más alto. Ahora prueba **siete recetas**, numeradas del 1 al 7, en un horno de **tres bandejas**: cada **hornada** cuece tres panes, y de una hornada a otra cambian la temperatura real, la humedad y la carga del horno. Hace siete hornadas, 21 panes. La hornada $b+1$ ($b=0,\dots,6$) lleva las recetas del conjunto $\{0,1,3\}+b$ módulo 7, numeradas desde 1, en bandejas sorteadas. Los datos son ficticios; los genera `panaderia.py` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) con semilla 2026 (`cargar("incompleto")`). La altura, en centímetros, con la receta entre paréntesis:

| horn. | bandeja 1 | bandeja 2 | bandeja 3 | total |
|---|---|---|---|---|
| 1 | (1) 9,30 | (2) 10,08 | (4) 10,32 | 29,70 |
| 2 | (3) 9,87 | (2) 10,74 | (5) 10,21 | 30,82 |
| 3 | (4) 9,45 | (6) 7,84 | (3) 7,77 | 25,06 |
| 4 | (5) 11,51 | (4) 11,85 | (7) 11,47 | 34,83 |
| 5 | (5) 11,26 | (1) 10,30 | (6) 10,32 | 31,88 |
| 6 | (6) 9,22 | (2) 9,92 | (7) 10,57 | 29,71 |
| 7 | (1) 10,09 | (3) 9,18 | (7) 10,36 | 29,63 |

La hornada 3 salió fría y la 4 caliente: casi 10 cm de diferencia en el total. La receta 3 cayó en la hornada fría y la 5 en dos de las calientes. Comparar sus medias crudas sería comparar hornadas.

*Diagrama: **Las siete hornadas.** Siete columnas, una por hornada, cada una con tres bandejas coloreadas por receta, con su número y la altura del pan en el orden sorteado. Debajo de cada columna, el total de la hornada: de 25,06 (la 3, fría) a 34,83 (la 4, caliente). Al pie: lo que la hornada suma o resta pesa más que la diferencia entre recetas, así que hay que compararlas dentro de cada hornada.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-1))

**Definición 6.2** (diseño en bloques incompletos). Un **diseño en bloques incompletos** (*incomplete block design*) asigna $v$ tratamientos a $b$ bloques de $k<v$ unidades cada uno, cada tratamiento a lo sumo una vez por bloque. Su **matriz de incidencia** (*incidence matrix*) $N$, de $v\times b$, tiene $n_{ij}=1$ si el tratamiento $i$ está en el bloque $j$ y 0 si no.

Un ejemplo es el de la panadería, con $v=7$, $b=7$ y $k=3$. Un contraejemplo de lo que se busca: siete hornadas con los bloques $\{0,1,2\}+b$ módulo 7. También es incompleto, cada receta va en tres hornadas, pero las recetas 1 y 2 comparten dos y las 1 y 4 ninguna: su diferencia solo se puede estimar de manera indirecta, y con menos precisión.

## Diseños en bloques incompletos balanceados: parámetros (v, b, r, k, λ) y sus relaciones

**Definición 6.3** (diseño en bloques incompletos balanceado). Un diseño en bloques incompletos es **balanceado** (*balanced incomplete block design*, BIB o BIBD) si cada tratamiento aparece en exactamente $r$ bloques y cada par de tratamientos distintos aparece junto en exactamente $\lambda$ bloques. Sus **parámetros** son $(v,b,r,k,\lambda)$.

El de la panadería es un $(7,7,3,3,1)$: siete recetas, siete hornadas, cada receta en tres hornadas, tres bandejas por hornada y cada par de recetas junto una vez. Los cinco números no son libres.

**Proposición 6.4** (las dos relaciones). En todo diseño balanceado,

$$
\begin{aligned}bk&=vr,\\ \lambda(v-1)&=r(k-1).\end{aligned}\tag{6.1}
$$

La idea es contar lo mismo de dos maneras: primero, las parejas (tratamiento, bloque que lo contiene); después, con un tratamiento fijo, las parejas (otro tratamiento, bloque que comparten).

**Demostración · [Proposición 6.4](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-relaciones).** **Primera.** Sea $P=\{(i,j):n_{ij}=1\}$. Contando por bloques, cada uno de los $b$ bloques tiene $k$ tratamientos: $|P|=bk$. Contando por tratamientos, cada uno de los $v$ está en $r$ bloques: $|P|=vr$.

**Segunda.** Fija el tratamiento $i_0$ y sea $P_0=\{(i,j):i\ne i_0,\ n_{ij}=n_{i_0j}=1\}$. Contando por $i$: cada uno de los otros $v-1$ tratamientos comparte $\lambda$ bloques con $i_0$, así que $|P_0|=\lambda(v-1)$. Contando por bloques: $i_0$ está en $r$ bloques, y en cada uno tiene $k-1$ compañeros, así que $|P_0|=r(k-1)$. $\blacksquare$

∎

*Diagrama: **El conteo doble.** A la izquierda, un grafo con las siete recetas a un lado y las siete hornadas al otro, unidas por 21 líneas, una por pan: contadas desde las recetas son $vr=7\cdot3$ y desde las hornadas, $bk=7\cdot3$. A la derecha, la receta 1 en el centro, sus tres hornadas alrededor y en cada una sus dos compañeras: $r(k-1)=3\cdot2=6$ compañeras, que son las otras seis recetas una vez cada una, $\lambda(v-1)=1\cdot6$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-4))

Las relaciones dan condiciones **necesarias**: $r=\lambda(v-1)/(k-1)$ y $b=vr/k$ deben ser enteros. Con $v=7$ y $k=3$, $\lambda=1$ da $r=3$ y $b=7$; con $v=8$ y $k=3$, $r=7\lambda/2$ pide $\lambda$ par, y el diseño más chico tiene $\lambda=2$, $r=7$ y $b=56/3$, que no es entero: hay que subir a $\lambda=6$, $r=21$ y $b=56$, todos los tríos posibles. Las condiciones no bastan: $(15,21,7,5,2)$ las cumple todas, también la de la sección siguiente, y se sabe que no existe.

Siempre hay un diseño balanceado con $v$ y $k$ dados: el **diseño completo** (*unreduced design*), que usa los $\binom vk$ subconjuntos de tamaño $k$ como bloques. Tiene $r=\binom{v-1}{k-1}$ y $\lambda=\binom{v-2}{k-2}$, y con siete recetas en bloques de tres pide 35 hornadas. El trabajo está en encontrar diseños con muchos menos bloques.

> **Laboratorio interactivo: Mueve v, k y r y mira si existe un diseño balanceado con esos parámetros**
>
> Elige el número de tratamientos $v$, el tamaño del bloque $k$ y las réplicas $r$. El laboratorio calcula $b=vr/k$ y $\lambda=r(k-1)/(v-1)$, marca qué condición falla (enteros, $b\ge v$, Bruck-Ryser-Chowla si $b=v$) y, si pasan todas, dice si se conoce una construcción (plano proyectivo o afín, conjunto de diferencias, el diseño completo) o si el caso es de los que se sabe que no existen. La gráfica compara $b$ con $v$ y con el número de bloques del diseño completo.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-lab-2

## La desigualdad de Fisher, demostrada

¿Podría la panadería usar menos hornadas que recetas? Fisher demostró en 1940 que no, si quiere balance.

**Lema 6.5** (la matriz de concurrencias). En un diseño balanceado,

$$
NN^\top=(r-\lambda)I+\lambda J,\tag{6.2}
$$

donde $J$ es la matriz de unos de $v\times v$. Sus valores propios son $rk$, con vector propio $\mathbf 1$, y $r-\lambda$, con multiplicidad $v-1$.

**Demostración · [Lema 6.5](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-nnt).** La entrada $(i,i')$ de $NN^\top$ es $\sum_jn_{ij}n_{i'j}$, el número de bloques que contienen a $i$ y a $i'$. Si $i=i'$ es el número de bloques de $i$, $r$; si no, $\lambda$. Eso es $(r-\lambda)I+\lambda J$. Como $J\mathbf 1=v\mathbf 1$, $NN^\top\mathbf 1=(r-\lambda+\lambda v)\mathbf 1$, y por la segunda relación de [(6.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#eq:dde06-relaciones), $r-\lambda+\lambda v=r+r(k-1)=rk$. Si $x\perp\mathbf 1$, $Jx=0$ y $NN^\top x=(r-\lambda)x$: el complemento de $\mathbf 1$, de dimensión $v-1$, es un espacio propio de valor $r-\lambda$. $\blacksquare$

∎

**Teorema 6.6** (desigualdad de Fisher). En todo diseño balanceado con $k<v$, $b\ge v$.

La idea: $NN^\top$ es invertible, así que tiene rango $v$; pero su rango no puede pasar del de $N$, que tiene solo $b$ columnas.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-fisher).** Por la segunda relación, $r(k-1)=\lambda(v-1)$, y como $k<v$, $k-1<v-1$, así que $r>\lambda$ (si $\lambda=0$, $r>0$ igual, porque cada tratamiento aparece). Los valores propios del [Lema 6.5](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-nnt), $rk>0$ y $r-\lambda>0$, son todos positivos, así que $\det NN^\top=rk(r-\lambda)^{v-1}\ne0$ y $NN^\top$ tiene rango $v$. El rango de un producto no pasa del rango de cada factor, y $N$ es de $v\times b$, de rango a lo sumo $b$. Entonces $v=\operatorname{rango}NN^\top\le\operatorname{rango}N\le b$. $\blacksquare$

∎

*Diagrama: **La matriz de incidencia y sus concurrencias.** A la izquierda, $N$ de la panadería, 7 recetas por 7 hornadas, con los unos coloreados por receta: cada fila suma $r=3$ y cada columna $k=3$. A la derecha, $NN^\top$: un 3 en cada lugar de la diagonal y un 1 en todos los demás, que es $2I+J$. Al pie, sus valores propios: 9 una vez y 2 seis veces, ninguno cero, así que su rango es 7 y $b\ge7$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-3))

Un diseño con $b=v$ se llama **simétrico** (*symmetric*), como el de la panadería: está justo en el borde de la desigualdad. Para ellos hay una condición más fina, que aquí solo se enuncia.

**Teorema 6.7** (Bruck-Ryser-Chowla). Si existe un diseño balanceado simétrico con parámetros $(v,v,k,k,\lambda)$, entonces: si $v$ es par, $k-\lambda$ es un cuadrado perfecto; si $v$ es impar, la ecuación $x^2=(k-\lambda)y^2+(-1)^{(v-1)/2}\lambda z^2$ tiene una solución entera con $x,y,z$ no todos cero.

Bruck y Ryser lo probaron en 1949 para los planos proyectivos y Chowla y Ryser en 1950 para todo diseño simétrico; la demostración usa la teoría de formas cuadráticas racionales. Descarta, por ejemplo, el $(22,22,7,7,2)$, porque $v$ es par y $7-2=5$ no es un cuadrado, y el plano proyectivo de orden 6, $(43,43,7,7,1)$, que es otra forma de ver que no hay seis cuadrados latinos ortogonales de orden 6 ([cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html)).

> **Laboratorio interactivo: La desigualdad de Fisher paso a paso: arma la matriz de incidencia N, calcula NNᵀ = (r − λ)I + λJ y mira por qué su rango obliga a que b ≥ v**
>
> Elige un diseño (el de la panadería, el de bloques $\{0,1,2\}+b$, el plano afín de 9 recetas en 12 bloques, el diseño completo de 5 en bloques de 3) o quita bloques del de la panadería con el deslizador. Recorre los pasos: la matriz $N$, el producto $NN^\top$ como mapa de calor, sus valores propios calculados en el momento y el rango. La lectura dice si $NN^\top$ tiene la forma $(r-\lambda)I+\lambda J$ y compara su rango con $b$: con menos hornadas que recetas, algún valor propio se vuelve cero.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-lab-3

## Construcciones: el plano de Fano y los conjuntos de diferencias

El diseño de la panadería tiene un dibujo famoso. Se ponen las siete recetas como siete puntos y las siete hornadas como siete «rectas», cada una por tres puntos: los tres lados de un triángulo, sus tres medianas y un círculo por los puntos medios de los lados. Cada par de puntos está en exactamente una recta y cada par de rectas se corta en exactamente un punto. Es el **plano de Fano** (*Fano plane*), el plano proyectivo más chico, que Gino Fano describió en 1892.

*Diagrama: **El plano de Fano.** Un triángulo con sus tres lados, sus tres medianas y el círculo inscrito que pasa por los puntos medios: siete puntos (las recetas, coloreadas y numeradas) y siete «rectas» (las hornadas), cada una con tres puntos. Las rectas son $\{1,2,4\}$, $\{2,3,5\}$, $\{3,4,6\}$, $\{4,5,7\}$, $\{5,6,1\}$, $\{6,7,2\}$ y $\{7,1,3\}$: los bloques de la panadería.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-2))

Un **plano proyectivo** de orden $n$ tiene $n^2+n+1$ puntos y otras tantas rectas, $n+1$ puntos por recta y $n+1$ rectas por punto, y cada par de puntos en una sola recta: es un diseño balanceado $(n^2+n+1,\,n^2+n+1,\,n+1,\,n+1,\,1)$. El de Fano es $n=2$. Existe para cada potencia de primo y es equivalente a un juego completo de $n-1$ cuadrados latinos ortogonales del [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html). Si se le quita una recta con sus puntos queda un **plano afín** (*affine plane*), $(n^2,\,n^2+n,\,n+1,\,n,\,1)$: con $n=3$, nueve tratamientos en doce bloques de tres.

> **Laboratorio interactivo: Siete recetas en siete hornadas de tres: arma el diseño sobre el plano de Fano y mira que cada par de recetas comparte exactamente una hornada**
>
> Toca las rectas del plano (o los botones de las hornadas) para encenderlas: cada hornada encendida cuece sus tres recetas. La tabla de $7\times7$ cuenta cuántas hornadas comparte cada par. También puedes armar hornadas propias tocando tres recetas y «Agregar hornada». Antes de encender las siete, apuesta cuántas veces comparte hornada cada par al final y pulsa «Comprobar». La lectura cuenta pares cubiertos, repetidos y sin cubrir.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-lab-1

Hay otra manera de ver el mismo diseño, con aritmética: el conjunto $\{0,1,3\}$ y sus traslados módulo 7.

**Definición 6.8** (conjunto de diferencias). Un subconjunto $D=\{d_1,\dots,d_k\}$ de $\mathbb Z_v$ es un **conjunto de diferencias** (*difference set*) $(v,k,\lambda)$ si cada resto no nulo $x\in\mathbb Z_v$ se escribe exactamente de $\lambda$ maneras como $d_a-d_c$ con $d_a,d_c\in D$.

Con $D=\{0,1,3\}$ módulo 7, las seis diferencias son $1-0=1$, $3-0=3$, $3-1=2$ y sus opuestas $0-1=6$, $0-3=4$, $1-3=5$: cada resto del 1 al 6 sale una vez, así que es un $(7,3,1)$. El contraejemplo de la sección 1: en $\{0,1,2\}$ el 1 sale dos veces ($1-0$ y $2-1$) y el 3 ninguna.

**Teorema 6.9** (un conjunto de diferencias da un diseño balanceado). Si $D$ es un conjunto de diferencias $(v,k,\lambda)$ en $\mathbb Z_v$, los $v$ traslados $D+b=\{d+b:d\in D\}$, $b\in\mathbb Z_v$, son los bloques de un diseño balanceado simétrico $(v,v,k,k,\lambda)$.

La idea: un par $\{x,y\}$ está en el bloque $D+b$ cuando $x-b$ y $y-b$ están en $D$; su diferencia es $x-y$, y cada manera de escribir $x-y$ como diferencia de $D$ da exactamente un $b$.

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-dif).** Cada traslado tiene $k$ elementos distintos, porque sumar $b$ es una biyección de $\mathbb Z_v$. Un elemento $x$ está en $D+b$ si y solo si $x-b\in D$, es decir, $b=x-d$ para algún $d\in D$: hay $k$ valores de $b$, así que cada tratamiento está en $r=k$ bloques.

Sean $x\ne y$. El par está en $D+b$ si y solo si existen $d_a,d_c\in D$ con $x=d_a+b$ y $y=d_c+b$. Entonces $d_a-d_c=x-y$, y $b=x-d_a$ queda determinado por el par $(d_a,d_c)$. Recíprocamente, cada par ordenado $(d_a,d_c)$ con $d_a-d_c=x-y$ da el bloque $b=x-d_a$, que contiene a $x=d_a+b$ y a $y=x-(x-y)=d_c+b$. Dos pares distintos con la misma diferencia dan bloques distintos, porque $d_a$ cambia y $b=x-d_a$ también. Por la definición hay exactamente $\lambda$ pares $(d_a,d_c)$ con diferencia $x-y\neq0$, así que $\{x,y\}$ está en exactamente $\lambda$ bloques. Son $v$ bloques de tamaño $k$, cada tratamiento en $k$, cada par en $\lambda$. $\blacksquare$

∎

El método es de Bose (1939), que lo generalizó a diferencias en grupos y cuerpos finitos y construyó así buena parte de los diseños de las tablas. Otros ejemplos: $\{1,3,4,5,9\}$, los cuadrados módulo 11, es un $(11,5,2)$; $\{0,1,3,9\}$ módulo 13 es un $(13,4,1)$, el plano proyectivo de orden 3.

*Diagrama: **El conjunto de diferencias $\{0,1,3\}$ módulo 7.** A la izquierda, los siete restos sobre un círculo, con el conjunto resaltado y las tres cuerdas entre sus elementos, coloreadas por su distancia: 1, 2 y 3, cada una una vez (sus opuestas 6, 5 y 4, recorridas al revés). A la derecha, la tabla de diferencias $a-b$ módulo 7, con los seis restos no nulos una vez cada uno, y los siete bloques $D+b$, de $\{0,1,3\}$ a $\{6,0,2\}$. Las recetas son estos restos más 1.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-5))

> **Laboratorio interactivo: Conjuntos de diferencias: toma {0, 1, 3} módulo 7, súmale cada número y mira aparecer los siete bloques; prueba otro conjunto y mira si sigue balanceado**
>
> Elige el módulo $v$ (7, 11 o 13) y toca los puntos del círculo para armar el conjunto, o usa los botones con conjuntos conocidos. El círculo dibuja las cuerdas de todas las diferencias, la barra cuenta cuántas veces sale cada resto y «Trasladar» va sumando 1, 2, … hasta mostrar los $v$ bloques. La lectura dice si el conjunto es de diferencias y, en ese caso, los parámetros $(v,b,r,k,\lambda)$ del diseño.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-lab-4

### Práctica (en la terminal): Un diseño balanceado en R y su matriz de incidencia en NumPy

Vas a pedirle a R un diseño de 7 tratamientos en 7 bloques de 3, revisar con NumPy que su matriz de incidencia cumple $NN^\top=(r-\lambda)I+\lambda J$, comparar con un diseño que no es balanceado y analizar las siete recetas de la panadería. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Primero en R. Si no lo tienes instalado, abre [webR](https://webr.r-wasm.org/latest/) en el navegador, sube `incompleto.csv` (lo escribió `python panaderia.py` en el cap. 1) con el panel de archivos y pega el guion en la consola; `crossdes` se instala con `install.packages("crossdes")` (en webR, `webr::install("crossdes")`). Con R instalado, guárdalo como `bib.R` en la carpeta y córrelo con `Rscript bib.R`. Al final escribe `bib.csv`: en webR, descárgalo desde el panel de archivos a la carpeta.

```
library(crossdes)
set.seed(2026)
dis <- find.BIB(7, 7, 3)          # 7 tratamientos, 7 bloques de 3
print(dis)
isGYD(dis)                        # ¿es balanceado?
N <- matrix(0, 7, 7)
for (j in 1:7) N[dis[j, ], j] <- 1
print(N %*% t(N))                 # 3 en la diagonal, 1 fuera
write.csv(dis, "bib.csv", row.names = FALSE)

d <- read.csv("incompleto.csv")
d$hornada <- factor(d$hornada)
d$receta <- factor(d$receta)
summary(aov(altura ~ hornada + receta, data = d))   # intrabloque: hornada primero
summary(aov(altura ~ receta, data = d))             # sin hornadas
```

2. Ahora en Python. Guarda este programa como `bib_incidencia.py` en la misma carpeta.

```
"""Matriz de incidencia de un diseño en bloques incompletos: ¿N Nᵀ = (r − λ) I + λ J?
Y el análisis intrabloque de las siete recetas de la panadería.

Uso: python bib_incidencia.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py;
si guardaste bib.csv desde R, también lo revisa)
"""
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import statsmodels.formula.api as smf
from statsmodels.stats.anova import anova_lm

from panaderia import cargar

def incidencia(bloques, v):
    """N de v x b: N[i, j] = 1 si el tratamiento i (desde 1) está en el bloque j."""
    N = np.zeros((v, len(bloques)), dtype=int)
    for j, bloque in enumerate(bloques):
        for t in bloque:
            N[t - 1, j] = 1
    return N

def revisar(nombre, bloques, v):
    N = incidencia(bloques, v)
    r, k = N.sum(axis=1), N.sum(axis=0)
    NNt = N @ N.T
    fuera = NNt[~np.eye(v, dtype=bool)]
    print(f"\n{nombre}: v = {v}, b = {N.shape[1]}, r = {sorted(set(r.tolist()))}, k = {sorted(set(k.tolist()))}")
    print("N Nᵀ =\n", NNt)
    if len(set(r)) == 1 and len(set(fuera)) == 1:
        lam = fuera[0]
        igual = np.array_equal(NNt, (r[0] - lam) * np.eye(v, dtype=int) + lam * np.ones((v, v), dtype=int))
        print(f"balanceado: λ = {lam}; N Nᵀ = (r − λ)I + λJ: {igual}; rango de N = {np.linalg.matrix_rank(N)}")
    else:
        print(f"no balanceado: los pares comparten entre {fuera.min()} y {fuera.max()} bloques")

# 1. El diseño de la panadería: {0, 1, 3} + b módulo 7, recetas numeradas desde 1
fano = [[(t + b) % 7 + 1 for t in (0, 1, 3)] for b in range(7)]
revisar("Conjunto de diferencias {0, 1, 3} mod 7", fano, 7)

# 2. Otro conjunto de partida que no es de diferencias: {0, 1, 2}
revisar("Conjunto {0, 1, 2} mod 7", [[(t + b) % 7 + 1 for t in (0, 1, 2)] for b in range(7)], 7)

# 3. El diseño que dio R (crossdes::find.BIB), si guardaste bib.csv
if Path("bib.csv").exists():
    revisar("El diseño de R (bib.csv)", pd.read_csv("bib.csv").values.tolist(), 7)

# 4. Análisis intrabloque de las siete recetas
d = cargar("incompleto")
m = smf.ols("altura ~ C(hornada) + C(receta)", data=d).fit()      # hornada primero
print("\n", anova_lm(m).round(4))
print("Sin hornadas:\n", anova_lm(smf.ols("altura ~ C(receta)", data=d).fit()).round(4))

v, k, lam = 7, 3, 1
N = incidencia(d.groupby("hornada")["receta"].apply(list).tolist(), v)
T = d.groupby("receta")["altura"].sum().values
B = d.groupby("hornada")["altura"].sum().values
Q = T - N @ B / k                                      # totales ajustados
tau = k * Q / (lam * v)                                # efectos intrabloque
ee = np.sqrt(2 * k * m.mse_resid / (lam * v))          # error estándar de una diferencia
tabla = pd.DataFrame({"media cruda": d.groupby("receta")["altura"].mean().values,
                      "Q": Q, "tau": tau, "ajustada": d["altura"].mean() + tau},
                     index=range(1, 8)).round(4)
print(tabla)
print(f"Efectos respecto de la receta 1: {np.round(tau - tau[0], 4)}")
print(f"Error estándar de una diferencia ajustada: {ee:.4f}; factor de eficiencia E = {lam * v / (3 * k):.4f}")

ax = tabla[["media cruda", "ajustada"]].plot(kind="bar", figsize=(6, 3.5), rot=0)
ax.set_xlabel("receta"); ax.set_ylabel("altura (cm)"); ax.set_ylim(8.5, 11.5)
ax.set_title("Medias crudas contra ajustadas por hornada")
plt.tight_layout()
plt.savefig("bib_incidencia.png", dpi=120)
plt.show()
```

3. Ejecútalo:

```
python bib_incidencia.py
```

**Qué observar:** R devuelve siete bloques de tres (con la semilla 2026: $\{2,4,5\}$, $\{5,6,7\}$, $\{3,4,7\}$, $\{2,3,6\}$, $\{1,4,6\}$, $\{1,3,5\}$, $\{1,2,7\}$), dice que es balanceado y su $NN^\top$ tiene 3 en la diagonal y 1 fuera; es otro plano de Fano, con las recetas renombradas. En Python, la igualdad $NN^\top=(r-\lambda)I+\lambda J$ sale `True` para el de diferencias y para el de R, y el de $\{0,1,2\}$ deja pares con 0 y con 2 hornadas compartidas: no es balanceado. La tabla intrabloque da recetas $F=8{,}70$ ($p=0{,}0037$) y, sin hornadas, $F=2{,}46$ ($p=0{,}078$), igual que `aov` en R. En la gráfica, la receta 5 baja y la 3 sube al ajustar. Si en tu R no está `crossdes`, `AlgDesign::optBlock(~., withinData = factor(1:7), blocksizes = rep(3, 7))` da un diseño equivalente; las dos corren en webR.

## Análisis intrabloque: estimación y pruebas

El modelo es el de bloques del [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html), con una diferencia: solo están las celdas que el diseño llenó.

**Definición 6.10** (modelo intrabloque)

$$
y_{ij}=\mu+\tau_i+\beta_j+\varepsilon_{ij},\qquad \varepsilon_{ij}\sim N(0,\sigma^2)\ \text{independientes},\tag{6.3}
$$

para los pares $(i,j)$ con $n_{ij}=1$: el tratamiento $i$ en el bloque $j$. Con $T_i$ el total del tratamiento $i$ y $B_j$ el del bloque $j$, el **total ajustado** (*adjusted treatment total*) del tratamiento $i$ es

$$
Q_i=T_i-\frac1k\sum_jn_{ij}B_j,\tag{6.4}
$$

su total menos el promedio de los totales de los bloques donde estuvo.

$Q_i$ compara cada pan de la receta $i$ con la media de su hornada: es la suma de los $r$ desvíos de la receta respecto de las hornadas que le tocaron. Con eso el efecto de la hornada desaparece de la comparación.

**Teorema 6.11** (estimación intrabloque en un diseño balanceado). En un diseño balanceado con el modelo [(6.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#eq:dde06-modelo), con la restricción $\sum_i\tau_i=0$, los estimadores de mínimos cuadrados de los efectos de tratamiento son

$$
\hat\tau_i=\frac{k\,Q_i}{\lambda v},\tag{6.5}
$$

cada diferencia $\tau_i-\tau_{i'}$ es estimable y

$$
\operatorname{Var}(\hat\tau_i-\hat\tau_{i'})=\frac{2k\sigma^2}{\lambda v}.\tag{6.6}
$$

La suma de cuadrados de tratamientos ajustada por bloques es $\text{SC}_{\text{trat(aj)}}=\sum_i\hat\tau_iQ_i=k\sum_iQ_i^2/(\lambda v)$, con $v-1$ grados de libertad.

La idea: de las ecuaciones normales de cada bloque se despeja $\mu+\beta_j$ y se sustituye en las de cada tratamiento; queda un sistema $C\tau=Q$ que solo tiene tratamientos, y en un diseño balanceado $C$ es un múltiplo de la identidad sobre los contrastes.

**Demostración · [Teorema 6.11](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-intra).** **Ecuaciones reducidas.** Las ecuaciones normales de [(6.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#eq:dde06-modelo) para el tratamiento $i$ y el bloque $j$ son

$$
T_i=r\hat\mu+r\hat\tau_i+\sum_jn_{ij}\hat\beta_j,\qquad B_j=k\hat\mu+\sum_in_{ij}\hat\tau_i+k\hat\beta_j.
$$

De la segunda, $\hat\mu+\hat\beta_j=\bigl(B_j-\sum_ln_{lj}\hat\tau_l\bigr)/k$. Sustituyendo en la primera, porque $r\hat\mu=\sum_jn_{ij}\hat\mu$,

$$
T_i=r\hat\tau_i+\frac1k\sum_jn_{ij}B_j-\frac1k\sum_l\Bigl(\sum_jn_{ij}n_{lj}\Bigr)\hat\tau_l,
$$

es decir, $Q=C\hat\tau$ con $C=rI-\frac1kNN^\top$, la **matriz C** (*C-matrix*, o de información).

**El diseño balanceado.** Por [(6.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#eq:dde06-nnt) y la relación $r(k-1)=\lambda(v-1)$,

$$
C=rI-\frac{(r-\lambda)I+\lambda J}{k}=\frac{r(k-1)+\lambda}{k}I-\frac\lambda kJ=\frac{\lambda v}{k}I-\frac\lambda kJ.
$$

Con $\sum\hat\tau_l=0$, $J\hat\tau=0$ y el sistema queda $\frac{\lambda v}k\hat\tau=Q$, que es [(6.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#eq:dde06-tau). (Los $Q_i$ suman cero, porque $\sum_iT_i=\sum_jB_j=G$ y $\sum_i\sum_jn_{ij}B_j/k=\sum_jB_j$; la solución cumple la restricción.) Por el [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html), un contraste $\sum c_i\tau_i$ con $\sum c_i=0$ se estima igual con cualquier solución de las ecuaciones normales, así que $\hat\tau_i-\hat\tau_{i'}$ no depende de la restricción.

**La varianza.** Sean $X_T$ ($n\times v$) y $X_B$ ($n\times b$) las indicadoras de tratamientos y bloques; $X_T^\top X_T=rI$, $X_B^\top X_B=kI$ y $X_T^\top X_B=N$. Entonces $Q=X_T^\top y-\frac1kNX_B^\top y=Ay$ con $A=X_T^\top-\frac1kNX_B^\top$, y

$$
\operatorname{Cov}Q=\sigma^2AA^\top=\sigma^2\Bigl(rI-\frac2kNN^\top+\frac1{k^2}N(kI)N^\top\Bigr)=\sigma^2C.
$$

Para $c=e_i-e_{i'}$, $c^\top Cc=\frac{\lambda v}k\cdot2-\frac\lambda k\,c^\top Jc=\frac{2\lambda v}k$, porque $c^\top J c=0$. Así,

$$
\operatorname{Var}(\hat\tau_i-\hat\tau_{i'})=\Bigl(\frac k{\lambda v}\Bigr)^2\sigma^2\frac{2\lambda v}k=\frac{2k\sigma^2}{\lambda v}.
$$

**La suma de cuadrados.** La reducción de la suma de cuadrados por los tratamientos, después de los bloques, es $\hat\tau^\top Q$ (el producto de la solución por el lado derecho de las ecuaciones reducidas, como en toda regresión por pasos), que con [(6.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#eq:dde06-tau) vale $k\sum Q_i^2/(\lambda v)$. El rango de $C$ es $v-1$ (valores propios $\lambda v/k$ con multiplicidad $v-1$ y 0 en la dirección de $\mathbf 1$), así que tiene $v-1$ grados de libertad. $\blacksquare$

∎

Si las siete recetas hubieran cabido en cada hornada, con las mismas $r=3$ réplicas, la varianza de una diferencia sería $2\sigma^2/r$. El cociente

$$
E=\frac{2\sigma^2/r}{2k\sigma^2/(\lambda v)}=\frac{\lambda v}{rk}
$$

es el **factor de eficiencia** (*efficiency factor*) del diseño: lo que se pierde por no ver todas las comparaciones directas. Para el de la panadería, $E=7/9=0{,}78$. Pero el $\sigma^2$ no es el mismo: una hornada de tres panes es más pareja que una de siete, y eso suele compensar con creces. Y el $E$ es el mismo para todos los pares: esa es la ganancia del balance.

**Ejemplo 6.12** (las siete recetas, ajustadas por hornada). Los totales por receta, de la 1 a la 7, son 29,69; 30,74; 26,82; 31,62; 32,98; 27,38 y 32,40. La receta 1 estuvo en las hornadas 1, 5 y 7, de totales 29,70, 31,88 y 29,63, así que

$$
Q_1=29{,}69-\frac{91{,}21}3=-0{,}7133,\qquad \hat\tau_1=\frac{3(-0{,}7133)}7=-0{,}3057.
$$

Para las siete:

| receta | media cruda | $Q_i$ | $\hat\tau_i$ | ajustada |
|---|---|---|---|---|
| 1 | 9,8967 | −0,7133 | −0,3057 | 9,7719 |
| 2 | 10,2467 | 0,6633 | 0,2843 | 10,3619 |
| 3 | 8,94 | −1,6833 | −0,7214 | 9,3562 |
| 4 | 10,54 | 1,7567 | 0,7529 | 10,8305 |
| 5 | 10,9933 | 0,47 | 0,2014 | 10,279 |
| 6 | 9,1267 | −1,5033 | −0,6443 | 9,4333 |
| 7 | 10,80 | 1,01 | 0,4329 | 10,5105 |

La media ajustada es $\bar y_{\cdot\cdot}+\hat\tau_i$, con $\bar y_{\cdot\cdot}=10{,}0776$. Respecto de la receta 1, los efectos son $0{,}59$; $-0{,}4157$; $1{,}0586$; $0{,}5071$; $-0{,}3386$ y $0{,}7386$, los mismos que da `statsmodels` con la receta 1 de referencia.

| Fuente | gl | SC | CM | F | p |
|---|---|---|---|---|---|
| Hornadas (sin ajustar) | 6 | 17,2902 | 2,8817 |  |  |
| Recetas (ajustadas) | 6 | 4,4440 | 0,7407 | 8,70 | 0,0037 |
| Error | 8 | 0,6809 | 0,0851 |  |  |
| Total | 20 | 22,4152 |  |  |  |

El error estándar de una diferencia ajustada es $\sqrt{2\cdot3\cdot0{,}0851/7}=0{,}270$ cm. Sin hornadas, la misma comparación da $F=2{,}46$ ($p=0{,}078$): no se ve nada.

El orden de la tabla importa: en un diseño incompleto, recetas y hornadas **no** son ortogonales, y la suma de cuadrados de recetas cambia según entre antes o después de las hornadas. La prueba correcta usa las recetas ajustadas por hornada, después de ellas. La fila de hornadas «sin ajustar» no sirve para probar nada sobre las hornadas; si interesa, se calcula al revés.

*Diagrama: **Medias crudas contra ajustadas.** Una fila por receta con dos marcas unidas por una línea punteada: la media cruda (círculo vacío) y la ajustada (punto lleno con su color), con una barra de más o menos 0,135 cm, la mitad del error estándar de una diferencia. La receta 5 cae de 10,99 a 10,28 y la 3 sube de 8,94 a 9,36; la mejor ajustada es la 4, con 10,83.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-7))

*Diagrama: **Sin hornadas y con hornadas.** Dos barras apiladas del mismo largo, la suma de cuadrados total 22,42. Arriba, sin hornadas: recetas 11,50 y error 10,91, con $F=2{,}46$ y $p=0{,}078$. Abajo, intrabloque: hornadas 17,29, recetas ajustadas 4,44 y error 0,68, con $F=8{,}70$ y $p=0{,}0037$. La hornada solo se mueve del error a su propia fila.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-8))

El análisis intrabloque desperdicia algo: los totales de las hornadas también dicen algo de las recetas, porque cada hornada tiene una mezcla distinta. Si las hornadas se ven como una muestra al azar, con su propia varianza, esa **información interbloque** (*inter-block information*) se puede combinar con la intrabloque. Yates la propuso en 1940; hoy lo hace un modelo mixto con las hornadas aleatorias, como el del [cap. 11](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html). Con siete hornadas, la ganancia es pequeña.

*Diagrama: **Las siete recetas en bloques incompletos, de principio a fin.** Seis pasos en columna con su detalle. Planear: $v=7$, $k=3$, así que $r=3$, $b=7$ y $\lambda=1$, con los bloques $\{0,1,3\}+b$ módulo 7. Aleatorizar: qué bloque va en qué hornada y qué receta en qué bandeja. Correr: siete hornadas, anotando hornada y bandeja de cada pan. Analizar: intrabloque, con la hornada primero y $Q_i$, $\hat\tau_i=kQ_i/(\lambda v)$. Verificar supuestos: aditividad, varianza constante, residuos normales, y la posición de la bandeja. Decidir: $F=8{,}70$, la receta 4 es la mejor ajustada aunque la 5 tenía la media cruda más alta.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-6))

## Diseños parcialmente balanceados

¿Y si la panadería quiere nueve recetas en hornadas de tres? El balanceado más chico es el plano afín de orden 3, con 12 hornadas. Si solo puede hacer seis, ningún diseño balanceado sirve: $r=bk/v=2$ y $\lambda=r(k-1)/(v-1)=1/2$ no es entero. Lo que queda es renunciar a que todos los pares se encuentren el mismo número de veces.

**Definición 6.13** (diseño parcialmente balanceado). Un diseño en bloques incompletos es **parcialmente balanceado con dos clases asociadas** (*partially balanced incomplete block design*, PBIB) si cada tratamiento está en $r$ bloques de tamaño $k$ y los pares de tratamientos se reparten en dos clases, **primeras** y **segundas asociadas**, de modo que: cada tratamiento tiene $n_1$ primeras y $n_2$ segundas asociadas; un par de primeras asociadas comparte $\lambda_1$ bloques y uno de segundas $\lambda_2$; y el número de tratamientos que son asociados de clase dada de los dos miembros de un par depende solo de la clase del par.

El ejemplo clásico es el **retículo** (*lattice*), de Yates (1936). Se ordenan las nueve recetas en una cuadrícula de $3\times3$; las tres filas son tres hornadas y las tres columnas otras tres. Dos recetas de la misma fila o columna son primeras asociadas y comparten una hornada ($n_1=4$, $\lambda_1=1$); las demás son segundas asociadas y no comparten ninguna ($n_2=4$, $\lambda_2=0$). La diferencia entre segundas asociadas se estima de manera indirecta, a través de las recetas que cada una comparte con la otra. Un contraejemplo: si se toman las filas de la cuadrícula y tres hornadas más al azar, cada receta tiene asociadas de muchas clases y no hay una estructura que el análisis pueda aprovechar.

La teoría de los parcialmente balanceados la armaron Bose y Nair en 1939. El análisis sigue el mismo camino que el del [Teorema 6.11](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-intra), $Q=C\hat\tau$, pero $C$ ya no es un múltiplo de la identidad sobre los contrastes: tiene dos valores propios no nulos, y las varianzas de las diferencias son dos, una para cada clase de asociadas. En el retículo simple, las segundas asociadas se comparan con más varianza que las primeras.

*Diagrama: **El retículo simple.** Nueve recetas en una cuadrícula de $3\times3$; las filas son las hornadas 1 a 3 y las columnas las 4 a 6. La receta 1 resaltada; en verde, sus primeras asociadas (las de su fila y su columna, 2, 3, 4 y 7), que comparten una hornada con ella; en blanco, las segundas, que no comparten ninguna. A la derecha, las fichas: el retículo con $v=9$, $k=3$, $r=2$, $b=6$, $\lambda_1=1$, $\lambda_2=0$, y el balanceado con $v=9$, $k=3$, $r=4$, $b=12$, $\lambda=1$: el doble de hornadas a cambio de una sola precisión.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-9))

Un pariente cercano es el **rectángulo de Youden**, que Youden usó en los años treinta: un diseño balanceado cuyos bloques se pueden ordenar como columnas para que cada tratamiento aparezca una vez en cada fila. Es un cuadrado latino al que le faltan filas: bloquea por hornada (incompleto) y por bandeja (completo). Los bloques $\{0,1,3\}+b$ escritos en ese orden ya lo son: cada receta ocupa una vez la primera posición, una la segunda y una la tercera. Si la bandeja importara, la panadería podría hornear así en lugar de sortear las bandejas.

*Diagrama: **Qué diseño usar cuando el bloque no cabe.** Un flujo de arriba abajo con $v$ tratamientos y bloques de $k<v$. Buscar el menor $r$ que haga enteros a $b=vr/k$ y $\lambda=r(k-1)/(v-1)$. Comprobar $b\ge v$ y, si $b=v$, Bruck-Ryser-Chowla; si falla, subir $r$. ¿Hay construcción conocida (plano, conjunto de diferencias, todos los subconjuntos)? Si sí, balanceado con análisis intrabloque; si no, o si pide demasiados bloques, un parcialmente balanceado como el retículo o un diseño óptimo por computadora. Al pie, los dos ejemplos: $v=7$, $k=3$ da el plano de Fano; $v=9$, $k=3$, 12 bloques balanceado o 6 en retículo.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#06-diagrama-10))

## Ventajas y desventajas

**Ventajas.**

- Permite **bloques chicos**, más homogéneos que uno grande: tres panes de una hornada se parecen más que siete de un día.
- En un diseño **balanceado**, todas las diferencias entre tratamientos se estiman con la **misma varianza**, $2k\sigma^2/(\lambda v)$, y el análisis tiene fórmula cerrada.
- Las construcciones (planos, diferencias, tablas) dan diseños con pocos bloques, y el software los genera solo.

**Desventajas.**

- Los parámetros no son libres: con $v$ y $k$ dados, $r$ y $b$ pueden salir grandes o el diseño puede no existir.
- Tratamientos y bloques **no son ortogonales**: el análisis necesita los totales ajustados, el orden de las sumas de cuadrados importa y una observación perdida rompe el balance.
- La eficiencia $E=\lambda v/(rk)$ es menor que 1: se paga en precisión por cada comparación indirecta.
- Los parcialmente balanceados ahorran bloques a cambio de varianzas desiguales y un análisis más largo.

> **En la práctica.** **Bloques incompletos fuera de la panadería.** En los paneles de **evaluación sensorial** un catador no puede probar más de unas pocas muestras sin cansarse: los diseños balanceados reparten los productos para que cada par se compare ante el mismo número de catadores. En los **ensayos de variedades**, cuando hay cientos de líneas y el bloque de campo tiene unas decenas de parcelas, se usan retículos y diseños **alfa** (*alpha designs*), parcialmente balanceados y resolubles en réplicas completas. En las encuestas de preferencias **MaxDiff** (*best-worst scaling*), cada pantalla muestra un subconjunto de opciones y el reparto sigue un diseño en bloques incompletos. En las evaluaciones de modelos de lenguaje y de sistemas de recomendación con jueces humanos, cada evaluador ve solo unas pocas respuestas, y repartirlas en bloques incompletos balanceados evita que un juez severo sesgue a los sistemas que le tocaron. El software: en R, `crossdes::find.BIB`, `AlgDesign::optBlock` (diseños óptimos), `agricolae::design.bib` y `BIB.test` (análisis intrabloque), y `design.lattice` para retículos; en Python, `statsmodels` con la fórmula de la práctica.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Comprueba las relaciones [(6.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#eq:dde06-relaciones) para el plano afín de orden 3, $(9,12,4,3,1)$, y para el diseño completo de 5 tratamientos en bloques de 3.

**Pista.** El completo tiene $\binom53$ bloques; cada tratamiento está en los que lo contienen, $\binom42$, y cada par en $\binom31$.

**Solución.** Plano afín: $bk=12\cdot3=36=vr=9\cdot4$ y $\lambda(v-1)=8=r(k-1)=4\cdot2$. Completo: $b=10$, $r=6$, $\lambda=3$; $bk=30=vr=5\cdot6$ y $\lambda(v-1)=12=r(k-1)=6\cdot2$.

**Ejercicio 6.2** ★☆☆. ¿Existe un diseño balanceado con $v=6$ y $k=3$ y $b=6$? ¿Y con $b=10$?

**Pista.** Calcula $r=bk/v$ y $\lambda=r(k-1)/(v-1)$.

**Solución.** Con $b=6$: $r=3$ y $\lambda=6/5$, no entero: no existe. Con $b=10$: $r=5$ y $\lambda=2$, enteros y $b\ge v$; existe, y está en las tablas de diseños: por ejemplo, los 10 tríos de $\{1,\dots,6\}$ que forman los triángulos de una triangulación del plano proyectivo real con 6 vértices.

**Ejercicio 6.3** ★★☆. Calcula $Q_4$ y $\hat\tau_4$ con los datos de la panadería y compáralos con la tabla. ¿Por qué la receta 4 queda primera aunque su media cruda (10,54) es menor que la de la 5 (10,99)?

**Pista.** La receta 4 estuvo en las hornadas 1, 3 y 4.

**Solución.** $T_4=31{,}62$ y sus hornadas suman $29{,}70+25{,}06+34{,}83=89{,}59$, así que $Q_4=31{,}62-89{,}59/3=1{,}7567$ y $\hat\tau_4=3\cdot1{,}7567/7=0{,}7529$. La 4 pasó por la hornada fría (la 3), que le bajó la media cruda; la 5 pasó por las hornadas 2, 4 y 5, de totales $30{,}82$, $34{,}83$ y $31{,}88$, dos de las más calientes. Ajustar por hornada quita esa suerte.

**Ejercicio 6.4** ★★☆. Con el CME de la panadería, ¿difieren significativamente las recetas 4 y 3 según el método de Tukey al 5 %? Usa $q_{7,8;0{,}05}=5{,}40$.

**Pista.** En un diseño balanceado, la diferencia honestamente significativa es $q\sqrt{k\,\text{CME}/(\lambda v)}$: la mitad de la varianza de una diferencia, como $\text{CME}/r$ en un diseño completo.

**Solución.** $\sqrt{3\cdot0{,}0851/7}=0{,}191$ y la diferencia honestamente significativa es $5{,}40\cdot0{,}191=1{,}031$ cm. La diferencia ajustada es $0{,}7529-(-0{,}7214)=1{,}474>1{,}031$: sí difieren.

**Ejercicio 6.5** ★★☆. Demuestra que $\{1,3,4,5,9\}$ es un conjunto de diferencias $(11,5,2)$ y escribe los parámetros del diseño que genera.

**Pista.** Son los cuadrados no nulos módulo 11. Hay 20 diferencias ordenadas y 10 restos no nulos.

**Solución.** Las diferencias $a-c$ módulo 11 con $a\ne c$ son: desde 1: $-2,-3,-4,-8$, es decir $9,8,7,3$; desde 3: $2,10,9,5$; desde 4: $3,1,10,6$; desde 5: $4,2,1,7$; desde 9: $8,6,5,4$. Cada resto de 1 a 10 sale exactamente dos veces. Por el [Teorema 6.9](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-dif), los 11 traslados forman un $(11,11,5,5,2)$.

**Ejercicio 6.6** ★★☆. Demuestra que en un diseño balanceado los totales ajustados suman cero y que $\operatorname{Cov}(Q_i,Q_{i'})=-\lambda\sigma^2/k$ para $i\ne i'$.

**Pista.** Usa $\operatorname{Cov}Q=\sigma^2C$ de la demostración del [Teorema 6.11](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-intra).

**Solución.** $\sum_iQ_i=\sum_iT_i-\frac1k\sum_jB_j\sum_in_{ij}=G-\frac1k\,kG=0$, porque cada bloque tiene $k$ tratamientos. La covarianza es $\sigma^2C_{ii'}$ y $C=\frac{\lambda v}kI-\frac\lambda kJ$, cuya entrada fuera de la diagonal es $-\lambda/k$.

**Ejercicio 6.7** ★★★. Demuestra que en un diseño balanceado simétrico ($b=v$) dos bloques cualesquiera comparten exactamente $\lambda$ tratamientos.

**Pista.** Con $b=v$, $N$ es cuadrada e invertible. Calcula $N^\top N$ usando $NJ=kJ$ y $JN=rJ$, y $N^\top N=N^{-1}(NN^\top)N$.

**Solución.** $N$ es de $v\times v$ con $\det N\ne0$ (por el [Teorema 6.6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html#dde06-fisher), $\det NN^\top\ne0$). Además $r=k$, porque $bk=vr$ con $b=v$. Las filas y columnas de $N$ suman $k$: $NJ=JN=kJ$. Entonces $N^\top N=N^{-1}(NN^\top)N=N^{-1}\bigl((r-\lambda)I+\lambda J\bigr)N=(r-\lambda)I+\lambda N^{-1}JN$, y $JN=kJ=NJ$ da $N^{-1}JN=J$. Así $N^\top N=(k-\lambda)I+\lambda J$: la entrada $(j,j')$, que cuenta los tratamientos comunes a los bloques $j$ y $j'$, vale $\lambda$.

**Ejercicio 6.8** ★★★. En el retículo simple de 9 tratamientos, escribe la matriz $C=rI-\frac1kNN^\top$ en términos de las matrices de asociación $A_1$ (1 si son primeras asociadas) y muestra que $C$ tiene los valores propios $0$, $1$ y $2$.

**Pista.** $NN^\top=2I+A_1$ con $r=2$, $\lambda_1=1$, $\lambda_2=0$. $A_1$ es la matriz de adyacencia de la «cuadrícula de torres» $3\times3$: sus valores propios son $4$ (una vez), $1$ (cuatro veces) y $-2$ (cuatro veces).

**Solución.** $C=2I-\frac13(2I+A_1)=\frac43I-\frac13A_1$. Con los valores propios de $A_1$: $\frac43-\frac43=0$ (vector $\mathbf 1$), $\frac43-\frac13=1$ (cuatro veces) y $\frac43+\frac23=2$ (cuatro veces). Dos valores propios distintos sobre los contrastes: dos precisiones, una para primeras y otra para segundas asociadas.

## Con la IA

### Prompt para la IA: ¿Existe mi diseño?

```
Quiero comparar v tratamientos en bloques de k unidades y puedo correr como mucho b bloques. Te daré los números. Calcula r y λ, dime qué condición necesaria falla (enteros, Fisher, Bruck-Ryser-Chowla), si se conoce una construcción y, si no existe un balanceado, propón un parcialmente balanceado o un diseño óptimo con el que pueda vivir. Muéstrame las cuentas.
```

### Prompt para la IA: Revisa mi análisis intrabloque

```
Te paso los datos de un diseño en bloques incompletos y mi cálculo de los totales ajustados Q_i y de los efectos τ_i = kQ_i/(λv). Revisa si usé los bloques correctos para cada tratamiento, si mi tabla ANOVA ajusta las recetas por los bloques y no al revés, y si el error estándar de las diferencias es el del diseño balanceado. Señala el primer error sin rehacer todo.
```

## La idea clave

Cuando el bloque no tiene lugar para todos los tratamientos, cada uno se compara con los que compartieron su bloque. Si cada par comparte bloque el mismo número de veces, $\lambda$, la matriz de concurrencias es $(r-\lambda)I+\lambda J$: de ahí salen la desigualdad de Fisher, $b\ge v$, los estimadores intrabloque $\hat\tau_i=kQ_i/(\lambda v)$ y una misma varianza $2k\sigma^2/(\lambda v)$ para todas las diferencias. El plano de Fano y los conjuntos de diferencias construyen esos diseños con pocos bloques; los parcialmente balanceados ahorran más a cambio de dos precisiones. **Si cada par de tratamientos comparte bloque el mismo número de veces, todas las comparaciones tienen la misma precisión.**

## Pruébate

### Pruébate

- **¿Qué parámetros tiene el diseño de la panadería y qué significa cada uno?**
  Respuesta: $(7,7,3,3,1)$: 7 recetas, 7 hornadas, cada receta en 3 hornadas, 3 bandejas por hornada y cada par de recetas junto en 1 hornada.
- **¿Por qué no basta con comparar las medias crudas de las recetas?**
  Respuesta: Porque cada receta pasó por hornadas distintas, y lo que la hornada suma o resta queda en su media.
- **¿Qué dice la desigualdad de Fisher y en qué se apoya su demostración?**
  Respuesta: Que $b\ge v$; en que $NN^\top=(r-\lambda)I+\lambda J$ es invertible y su rango no puede pasar de $b$.
- **¿Por qué $\{0,1,3\}$ módulo 7 da un diseño balanceado y $\{0,1,2\}$ no?**
  Respuesta: Porque en el primero cada diferencia no nula sale una vez; en el segundo el 1 sale dos veces y el 3 ninguna.
- **¿Por qué en la tabla del diseño incompleto importa el orden de hornadas y recetas?**
  Respuesta: Porque tratamientos y bloques no son ortogonales: las recetas se prueban ajustadas por las hornadas, entrando después.
- **¿Qué se gana y qué se pierde con un retículo frente a un diseño balanceado?**
  Respuesta: Se ganan bloques (6 en vez de 12 con 9 tratamientos) y se pierde la precisión pareja: hay dos varianzas, una por clase de asociadas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los diseños alfa y por qué se usan tanto en los ensayos de mejoramiento genético?
   Pista: busca «alpha designs Patterson Williams 1976».
2. ¿Cómo se recupera la información interbloque y cuándo vale la pena hacerlo?
   Pista: busca «recovery of inter-block information Yates 1940 mixed model».
3. ¿Qué es un diseño resoluble y qué tiene que ver con el problema de las colegialas de Kirkman?
   Pista: busca «Kirkman schoolgirl problem resolvable design».
4. ¿Qué relación hay entre el plano de Fano, el código de Hamming de longitud 7 y los octoniones?
   Pista: busca «Fano plane Hamming code octonions».
5. ¿Qué criterios de optimalidad (A, D, E) se usan para elegir diseños por computadora, y por qué los balanceados suelen ser óptimos en todos?
   Pista: busca «Kiefer optimality balanced incomplete block designs».

## Para saber más

### Para saber más

- [Block design](https://en.wikipedia.org/wiki/Block_design) · los diseños en bloques, sus parámetros, la desigualdad de Fisher y Bruck-Ryser-Chowla, en inglés
- [Fano plane](https://en.wikipedia.org/wiki/Fano_plane) · el plano proyectivo de siete puntos y sus muchas caras, en inglés
- [Difference set](https://en.wikipedia.org/wiki/Difference_set) · conjuntos de diferencias y los diseños que generan, en inglés
- [Fisher's inequality](https://en.wikipedia.org/wiki/Fisher%27s_inequality) · la desigualdad b\ge v con la demostración por el rango de NN^\top, en inglés
- [Bruck-Ryser-Chowla theorem](https://en.wikipedia.org/wiki/Bruck%E2%80%93Ryser%E2%80%93Chowla_theorem) · la condición para los diseños simétricos y los planos proyectivos, en inglés
- [find.BIB en crossdes](https://rdrr.io/cran/crossdes/man/find.BIB.html) · cómo genera R un diseño en bloques incompletos, en inglés
- [BIB.test en agricolae](https://rdrr.io/cran/agricolae/man/BIB.test.html) · el análisis intrabloque en R, en inglés
