---
titulo: "Diseño de tratamientos con dos y tres factores"
curso: "Diseño de experimentos"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diseño de tratamientos con dos y tres factores

*¿Qué harina y cuánta levadura dan el pan más alto? Probar primero las harinas con la levadura de siempre y después la levadura con la harina ganadora parece prudente, pero gasta más panes y puede pasar de largo la mejor receta. Este capítulo cruza todos los niveles de los factores en un experimento factorial, define los efectos principales y la interacción, la dibuja en el gráfico de interacción, reparte la suma de cuadrados en piezas ortogonales con su F y su esperanza, y sube a tres factores con las interacciones de segundo y tercer orden. Con los 27 panes de harina por levadura de la panadería, la interacción sale significativa: la harina de fuerza aprovecha la levadura y la integral no.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html.

El material de Matemática está en proceso de curado: puede tener errores.

Los capítulos 3 a 6 tenían un solo factor de tratamiento, la harina, y se ocupaban de controlar el ruido: aleatorizar en el [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html), bloquear por horno en el [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html), por horno y día en el [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html). Aquí cambia la pregunta. La panadería quiere decidir varias cosas a la vez (harina, levadura, temperatura) y le interesa saber si una decisión depende de otra. Es lo que el [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) llamó **diseño de tratamientos** (*treatment design*): qué combinaciones se prueban, aparte de cómo se reparten entre las unidades. El modelo de rango incompleto del [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html) sigue siendo la herramienta, y las codificaciones e interacciones de [Modelos lineales cap. 10](https://aaramirez.github.io/mate-modelos-lineales/10-variables-cualitativas.html) se usan sin repetirlas.

## Un factor a la vez frente al factorial: por qué cruzar ahorra pruebas

> **Imagínalo así.** Una ducha con dos llaves, la fría y la caliente. Si abres solo la caliente hasta que el agua está tibia y después mueves solo la fría, nunca encuentras el punto bueno: cada llave cambia lo que hace la otra. Las dos llaves **interactúan**, y la única manera de verlo es moverlas juntas.

El método de **un factor a la vez** (*one factor at a time*, OFAT) parece el más cuidadoso: se fija todo en la receta de siempre, se cambia un factor, se elige su mejor nivel, se deja fijo y se pasa al siguiente. Tiene dos defectos. Gasta más pruebas para la misma precisión y, si los factores interactúan, puede quedarse lejos de la mejor receta sin enterarse.

El **experimento factorial** (*factorial experiment*) prueba todas las combinaciones de los niveles. Con dos factores de dos niveles son cuatro recetas; cada pan participa en la estimación de los dos efectos a la vez, porque cada pan tiene un nivel de cada factor.

**Proposición 7.1** (cuánto ahorra el factorial). Sean $k$ factores de dos niveles sin interacción, con observaciones independientes de varianza $\sigma^2$. Un factorial $2^k$ con $N$ corridas, $N/2^k$ en cada combinación, estima cada efecto principal con varianza $4\sigma^2/N$. Un plan de un factor a la vez con $k+1$ recetas (la base y una por cada factor cambiado) y $m$ panes en cada una necesita $m=N/2$, es decir, $(k+1)N/2$ panes en total, para estimar cada efecto con esa misma varianza. El cociente de panes es $(k+1)/2$.

**Demostración · [Proposición 7.1](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#dde07-ofat).** **Factorial.** Sin interacción, el efecto del factor $j$ se estima con la media de los $N/2$ panes que lo tienen en el nivel alto menos la de los $N/2$ que lo tienen en el bajo; en cada mitad los demás factores están balanceados, así que su efecto se cancela. Son dos medias independientes de $N/2$ observaciones: la varianza es $\sigma^2/(N/2)+\sigma^2/(N/2)=4\sigma^2/N$.

**Un factor a la vez.** El efecto del factor $j$ es la media de la receta con $j$ cambiado menos la de la receta base, dos medias independientes de $m$ panes: varianza $2\sigma^2/m$. Igualar $2\sigma^2/m=4\sigma^2/N$ da $m=N/2$, y con $k+1$ recetas el total es $(k+1)N/2$. Dividido entre $N$ queda $(k+1)/2$. $\blacksquare$

∎

Con dos factores el plan de un factor a la vez gasta 50 % más panes; con tres, el doble; con siete, cuatro veces más. Y eso sin interacción: con ella, el plan ni siquiera estima lo que importa, porque nunca prueba juntas las dos llaves cambiadas. Además, los $k$ efectos de ese plan comparten la receta base y salen correlacionados, con covarianza $\sigma^2/m$.

*Diagrama: **Un factor a la vez contra el factorial.** Dos cuadrículas de 3 × 3 con la harina en las filas (panadera, fuerza, integral) y la levadura en las columnas (15, 20 y 25 g/kg), coloreadas según la altura verdadera del pan. A la izquierda, el camino de un factor a la vez: parte de panadera con 15 g, prueba las tres harinas en esa columna, se queda con la mejor y recorre su fila: visita 5 de las 9 recetas. A la derecha, el factorial: las 9 recetas con dos panes cada una. Si la interacción es fuerte, la estrella de la mejor receta queda fuera del camino de la izquierda.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-1))

> **Laboratorio interactivo: Un factor a la vez contra factorial: con el mismo número de pruebas, mira cuál encuentra la mejor receta**
>
> Las dos estrategias gastan 18 panes en la cuadrícula de harina por levadura. El factorial hornea las 9 recetas dos veces; el plan de un factor a la vez hornea 4 panes de cada harina con 15 g de levadura, elige la más alta y hornea 3 panes de esa harina con 20 g y 3 con 25 g. Las alturas verdaderas son las medias de la panadería con la interacción multiplicada por el factor que eliges. Mueve la interacción y la dispersión de los panes: el laboratorio repite el experimento 2000 veces con semilla fija y cuenta cuántas veces cada estrategia elige la receta que de verdad es la mejor. La cuadrícula muestra un experimento: el camino del plan de un factor a la vez y la receta que eligió cada uno.
>
> Las dos estrategias gastan 18 panes. Factorial: 9 recetas × 2 panes. Un factor a la vez: 3 harinas × 4 panes con 15 g, y luego 3 + 3 panes de la harina ganadora con 20 y 25 g.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-lab-2

## El factorial completamente aleatorizado con dos factores

Un factorial de dos factores tiene un factor A con $a$ niveles y un factor B con $b$ niveles; sus $ab$ combinaciones son los **tratamientos**. Con $n$ réplicas hacen falta $abn$ unidades. Si las unidades son homogéneas, se aleatoriza como en el [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html): las $abn$ etiquetas de tratamiento, $n$ de cada una, se permutan al azar y se asignan a las unidades (aquí, al orden de horneado). El factorial es un diseño de tratamientos, y el **factorial completamente aleatorizado** es ese diseño de tratamientos montado sobre el diseño completamente aleatorizado; el mismo cruce se puede montar sobre bloques, como se ve al final del capítulo.

**Observación 7.2** (La panadería). El experimento `factorial`: las tres harinas (panadera, de fuerza e integral) cruzadas con tres dosis de levadura (15, 20 y 25 g por kg de harina), 3 réplicas, 27 panes horneados en un orden al azar. La respuesta es la altura del pan en centímetros. Los datos son ficticios y salen de `panaderia.py` con la semilla 2026.

| harina | 15 g/kg | 20 g/kg | 25 g/kg | media |
|---|---|---|---|---|
| panadera | 8,8733 | 10,2333 | 10,1633 | 9,7567 |
| fuerza | 9,8367 | 11,2000 | 12,0367 | 11,0244 |
| integral | 8,6367 | 9,2367 | 9,1333 | 9,0022 |
| media | 9,1156 | 10,2233 | 10,4444 | 9,9278 |

Cada celda es la media de tres panes; la última fila y la última columna son las **medias marginales**.

*Diagrama: **Los 27 panes en el orden en que se hornearon.** Una mesa de 27 casillas numeradas del 1 al 27, el orden de horneado sorteado. Cada casilla lleva el color de su harina (panadera azul, fuerza verde, integral naranja) y la dosis de levadura escrita (15, 20 o 25). Ninguna harina ni dosis se amontona al principio o al final: si el horno se calienta a lo largo del día, ese calentamiento se reparte entre las nueve recetas en lugar de cargarse a una.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-2))

El modelo es el de la notación del curso:

$$
y_{ijk}=\mu+\tau_i+\beta_j+(\tau\beta)_{ij}+\varepsilon_{ijk},\qquad i=1,\dots,a,\ j=1,\dots,b,\ k=1,\dots,n,\tag{7.1}
$$

con $\varepsilon_{ijk}$ independientes $N(0,\sigma^2)$. Su matriz de diseño tiene $1+a+b+ab$ columnas, pero las indicadoras de las $ab$ celdas ya generan todo: el rango es $ab$, y por el [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html) solo son estimables las funciones de las medias de celda $\mu_{ij}=\mu+\tau_i+\beta_j+(\tau\beta)_{ij}$. Con las **restricciones de suma cero** $\sum_i\tau_i=\sum_j\beta_j=0$ y $\sum_i(\tau\beta)_{ij}=\sum_j(\tau\beta)_{ij}=0$, cada parámetro queda identificado y es una combinación de las $\mu_{ij}$.

*Diagrama: **El factorial completamente aleatorizado, de principio a fin.** Seis cajas de arriba abajo: planear (factores, niveles, número de réplicas con la potencia del cap. 3); aleatorizar (permutar las $abn$ etiquetas y asignarlas al orden de horneado); correr (hornear y medir sin cambiar el orden); analizar (tabla ANOVA con A, B y AB); verificar supuestos (residuos contra ajustados, gráfico cuantil-cuantil, residuos contra el orden de corrida); decidir (si AB es significativa, comparar celdas; si no, efectos principales). Una flecha de regreso de «verificar» a «analizar» por si hay que transformar la respuesta.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-3))

## Efectos principales e interacción, y el gráfico de interacción

**Definición 7.3** (efectos simples, principales e interacción). En el modelo [(7.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#eq:dde07-modelo) con medias de celda $\mu_{ij}$, sean $\bar\mu_{i\cdot}$, $\bar\mu_{\cdot j}$ y $\bar\mu_{\cdot\cdot}$ los promedios por fila, por columna y general.

1. El **efecto simple** (*simple effect*) de A en el nivel $j$ de B es una comparación entre las $\mu_{ij}$ de la columna $j$, por ejemplo $\mu_{2j}-\mu_{1j}$.
2. El **efecto principal** (*main effect*) del nivel $i$ de A es $\tau_i=\bar\mu_{i\cdot}-\bar\mu_{\cdot\cdot}$: el efecto promediado sobre los niveles de B.
3. La **interacción** (*interaction*) de los niveles $i$ y $j$ es

$$
(\tau\beta)_{ij}=\mu_{ij}-\bar\mu_{i\cdot}-\bar\mu_{\cdot j}+\bar\mu_{\cdot\cdot}.\tag{7.2}
$$

La interacción es lo que queda de la media de celda después de sumar la media general y los dos efectos principales. Si es cero para todas las celdas, el modelo es **aditivo** (*additive*): $\mu_{ij}=\mu+\tau_i+\beta_j$, y el efecto de cambiar la levadura es el mismo con cualquier harina.

**Ejemplo 7.4** (los efectos de la panadería). Con las medias de la tabla, los efectos principales estimados de la harina son $\hat\tau_{\text{fuerza}}=11{,}0244-9{,}9278=1{,}0967$, $\hat\tau_{\text{panadera}}=-0{,}1711$ y $\hat\tau_{\text{integral}}=-0{,}9256$; los de la levadura, $-0{,}8122$, $0{,}2956$ y $0{,}5167$ para 15, 20 y 25 g. La interacción de fuerza con 25 g es

$$
12{,}0367-11{,}0244-10{,}4444+9{,}9278=0{,}4956,
$$

y la de integral con 25 g, $-0{,}3856$: con mucha levadura, la de fuerza crece medio centímetro más de lo que predice el modelo aditivo, y la integral casi cuatro décimas menos. Las nueve interacciones suman cero por filas y por columnas.

**Proposición 7.5** (líneas paralelas). Dibuja, para cada nivel $i$ de A, la poligonal que une los puntos $(j,\mu_{ij})$, $j=1,\dots,b$. Todas las poligonales son paralelas (cada una es la otra desplazada verticalmente) si y solo si $(\tau\beta)_{ij}=0$ para todo $i$ y $j$.

**Demostración · [Proposición 7.5](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#dde07-paralelas).** Si $(\tau\beta)_{ij}=0$, $\mu_{ij}=\mu+\tau_i+\beta_j$ y la poligonal $i$ es la poligonal $j\mapsto\mu+\beta_j$ subida $\tau_i$: todas son traslados verticales de la misma. Recíprocamente, si $\mu_{ij}=c_i+g_j$ para ciertos $c_i$ y $g_j$, promediar en $j$ da $\bar\mu_{i\cdot}=c_i+\bar g$, en $i$ da $\bar\mu_{\cdot j}=\bar c+g_j$, y en los dos, $\bar\mu_{\cdot\cdot}=\bar c+\bar g$. Sustituyendo en [(7.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#eq:dde07-inter), $(\tau\beta)_{ij}=c_i+g_j-c_i-\bar g-\bar c-g_j+\bar c+\bar g=0$. $\blacksquare$

∎

El **gráfico de interacción** (*interaction plot*) dibuja esas poligonales con las medias observadas. Líneas casi paralelas sugieren aditividad; líneas que se abren, interacción **ordinal** (*ordinal*, el orden de los niveles no cambia); líneas que se cruzan, interacción **cruzada** o desordinal (*disordinal*), la más peligrosa, porque la mejor harina depende de la levadura. El gráfico no decide: las medias tienen ruido, y la tabla ANOVA dice si la falta de paralelismo es más grande que lo que el ruido explica.

*Diagrama: **Tres formas de interacción.** Tres paneles con la levadura en el eje horizontal y la altura en el vertical, dos líneas por panel (dos harinas). A la izquierda, líneas paralelas: sin interacción, el efecto de la levadura es igual para las dos harinas. Al centro, líneas que se abren sin cruzarse: interacción ordinal, una harina aprovecha más la levadura pero sigue siempre arriba. A la derecha, líneas que se cruzan: interacción cruzada, la mejor harina cambia según la dosis y el efecto principal de la harina, promediado, puede salir casi cero.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-4))

*Diagrama: **El gráfico de interacción de la panadería.** Las nueve medias de celda: la levadura (15, 20 y 25 g/kg) en el eje horizontal, la altura de 8,5 a 12,5 cm en el vertical, una poligonal por harina con su color. La de fuerza sube de 9,84 a 12,04 sin aplanarse; la panadera sube de 8,87 a 10,23 y se queda; la integral apenas se mueve (8,64; 9,24; 9,13). Las líneas se abren hacia la derecha: interacción ordinal. Barras verticales de ±1 error estándar de una media de celda ($\sqrt{0{,}0877/3}=0{,}17$ cm).* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-5))

> **Laboratorio interactivo: Harina × levadura: mueve la interacción y mira cómo las líneas del gráfico dejan de ser paralelas**
>
> El laboratorio parte de los 27 panes de la panadería y descompone cada altura en media general, efecto de la harina, efecto de la levadura, interacción y residuo. El deslizador multiplica la interacción por un factor entre 0 y 3 y deja todo lo demás igual: con 0 el gráfico es aditivo y las líneas son paralelas; con 1 están los datos reales; con más de 2 las líneas se cruzan. La lectura da la tabla ANOVA, la F y el valor p de la interacción y dice si la interacción es ordinal o cruzada. Activa «Mostrar el modelo aditivo» para ver, punteadas, las líneas paralelas que el modelo sin interacción ajustaría.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-lab-1

## Análisis confirmatorio sin interacción y con interacción

Con datos balanceados, la variación total se parte en cuatro piezas ortogonales, como en el [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) se partía en dos.

**Teorema 7.6** (el análisis de la varianza de dos factores). En el modelo [(7.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#eq:dde07-modelo) con restricciones de suma cero y $n$ réplicas por celda, sean

$$
\begin{aligned}
\text{SCA}&=bn\textstyle\sum_i(\bar y_{i\cdot\cdot}-\bar y_{\cdot\cdot\cdot})^2, \qquad \text{SCB}=an\textstyle\sum_j(\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot\cdot})^2,\\
\text{SCAB}&=n\textstyle\sum_{i,j}(\bar y_{ij\cdot}-\bar y_{i\cdot\cdot}-\bar y_{\cdot j\cdot}+\bar y_{\cdot\cdot\cdot})^2, \qquad \text{SCE}=\textstyle\sum_{i,j,k}(y_{ijk}-\bar y_{ij\cdot})^2 .
\end{aligned}
$$

Entonces:

1. $\text{SCT}=\sum_{i,j,k}(y_{ijk}-\bar y_{\cdot\cdot\cdot})^2=\text{SCA}+\text{SCB}+\text{SCAB}+\text{SCE}$, con $a-1$, $b-1$, $(a-1)(b-1)$ y $ab(n-1)$ grados de libertad.
2. Los cuadrados medios tienen esperanzas

$$
E\,\text{CMA}=\sigma^2+\frac{bn\sum_i\tau_i^2}{a-1},\quad E\,\text{CMB}=\sigma^2+\frac{an\sum_j\beta_j^2}{b-1},\quad E\,\text{CMAB}=\sigma^2+\frac{n\sum_{i,j}(\tau\beta)_{ij}^2}{(a-1)(b-1)},\quad E\,\text{CME}=\sigma^2 .\tag{7.3}
$$

3. Las cuatro sumas divididas por $\sigma^2$ son χ² independientes (no centrales, con parámetro igual al segundo sumando de su esperanza por sus grados de libertad, dividido entre $\sigma^2$), y cada $F=\text{CM}/\text{CME}$ tiene ley $F$ central si su efecto es nulo.

La idea: cada pieza es la proyección del vector de datos sobre un subespacio, los cuatro subespacios son perpendiculares, y la esperanza de una proyección al cuadrado es ruido por dimensión más señal.

**Demostración · [Teorema 7.6](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#dde07-anova).** **Los subespacios.** En $\mathbb R^{abn}$ sean $V_A$ los vectores que solo dependen de $i$ y suman cero, $v_{ijk}=c_i$ con $\sum_ic_i=0$ (dimensión $a-1$); $V_B$, lo mismo con $j$ (dimensión $b-1$); $V_{AB}$, los $v_{ijk}=d_{ij}$ con $\sum_id_{ij}=\sum_jd_{ij}=0$ (dimensión $(a-1)(b-1)$, porque fijando libremente las $d_{ij}$ con $i<a$ y $j<b$ las demás quedan determinadas), y $V_E$, los vectores que suman cero dentro de cada celda (dimensión $ab(n-1)$). Con $\mathbf 1$ suman $1+(a-1)+(b-1)+(a-1)(b-1)+ab(n-1)=abn$.

**Son perpendiculares.** Un vector de $V_E$ suma cero en cada celda y los de los otros tres son constantes en cada celda: su producto escalar es cero. Para $c\in V_A$ y $d\in V_{AB}$, $\sum_{ijk}c_id_{ij}=n\sum_ic_i\sum_jd_{ij}=0$; para $c\in V_A$ y $e\in V_B$, $\sum_{ijk}c_ie_j=n(\sum c_i)(\sum e_j)=0$; los demás pares son iguales.

**Las piezas son las proyecciones.** El vector $u_A$ de entradas $\bar y_{i\cdot\cdot}-\bar y_{\cdot\cdot\cdot}$ está en $V_A$, y $y-u_A$ es perpendicular a $V_A$: para $c\in V_A$, $\sum_{ijk}(y_{ijk}-\bar y_{i\cdot\cdot}+\bar y_{\cdot\cdot\cdot})c_i=\sum_ic_i\,bn(\bar y_{i\cdot\cdot}-\bar y_{i\cdot\cdot}+\bar y_{\cdot\cdot\cdot})=bn\bar y_{\cdot\cdot\cdot}\sum_ic_i=0$. Luego $u_A=P_{V_A}y$ y $\text{SCA}=\|P_{V_A}y\|^2$. La misma cuenta, con las sumas en $j$ o en $k$, da $\text{SCB}$, $\text{SCAB}$ y $\text{SCE}$ como normas de las proyecciones sobre $V_B$, $V_{AB}$ y $V_E$. Como $y-\bar y_{\cdot\cdot\cdot}\mathbf 1$ es la suma de las cuatro proyecciones perpendiculares, Pitágoras da el punto 1.

**Las esperanzas.** Si $P$ es la proyección sobre un subespacio $W$ de dimensión $w$ y $y=m+\varepsilon$ con $E\varepsilon=0$ y $\operatorname{Var}\varepsilon=\sigma^2I$, entonces $E\|Py\|^2=\|Pm\|^2+E\|P\varepsilon\|^2=\|Pm\|^2+\sigma^2\operatorname{tr}P=\|Pm\|^2+\sigma^2w$ (el término cruzado tiene media cero). Aquí $m_{ijk}=\mu_{ij}$, y con las restricciones de suma cero $P_{V_A}m$ tiene entradas $\bar\mu_{i\cdot}-\bar\mu_{\cdot\cdot}=\tau_i$, así que $\|P_{V_A}m\|^2=bn\sum_i\tau_i^2$; del mismo modo $\|P_{V_B}m\|^2=an\sum_j\beta_j^2$, $\|P_{V_{AB}}m\|^2=n\sum_{ij}(\tau\beta)_{ij}^2$ y $P_{V_E}m=0$. Dividir entre la dimensión da [(7.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#eq:dde07-ecm).

**Las leyes.** Con $\varepsilon$ normal, el teorema de Cochran ([Modelos lineales cap. 3](https://aaramirez.github.io/mate-modelos-lineales/03-normal-en-rn-y-cochran.html)) aplicado a la suma directa ortogonal da cuatro χ² independientes con esas dimensiones como grados de libertad, centrales cuando $P m=0$. El cociente de dos de ellas divididas por sus grados de libertad es $F$. $\blacksquare$

∎

**Ejemplo 7.7** (la tabla ANOVA de harina por levadura)

| fuente | gl | SC | CM | F | p |
|---|---|---|---|---|---|
| harina (A) | 2 | 18,7975 | 9,3988 | 107,2 | 1·10⁻¹⁰ |
| levadura (B) | 2 | 9,1260 | 4,5630 | 52,0 | 3·10⁻⁸ |
| interacción (AB) | 4 | 2,4086 | 0,6022 | 6,87 | 0,0015 |
| error | 18 | 1,5787 | 0,0877 |  |  |
| total | 26 | 31,9108 |  |  |  |

El valor crítico de $F_{4,18}$ al 5 % es 2,93: la interacción es significativa. Los tres efectos lo son.

*Diagrama: **La tabla ANOVA como diagrama.** Una barra horizontal de largo SCT = 31,91 partida en cuatro tramos: harina 18,80 (59 %), levadura 9,13 (29 %), interacción 2,41 (8 %) y error 1,58 (5 %), con sus grados de libertad debajo (2, 2, 4, 18). Debajo, los cuadrados medios en escala logarítmica, cada uno con una flecha hacia su F dividiendo entre CME = 0,0877: 107,2; 52,0 y 6,87. La lección: la interacción es una pieza chica de la suma de cuadrados, pero muy grande frente al error por grado de libertad.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-6))

**Con interacción significativa**, el efecto principal de la harina es un promedio sobre las tres dosis de levadura que no describe a ninguna: la ventaja de la de fuerza sobre la integral es de 1,20 cm con 15 g y de 2,90 cm con 25 g. Lo que se informa son los **efectos simples**: las comparaciones de harinas dentro de cada dosis, o de dosis dentro de cada harina. Con Tukey sobre las tres harinas dentro de una dosis ([Modelos lineales cap. 6](https://aaramirez.github.io/mate-modelos-lineales/06-comparaciones-multiples.html)), la diferencia mínima significativa es $q_{3,18;0{,}05}\sqrt{\text{CME}/3}=3{,}61\cdot0{,}171=0{,}62$ cm: con 15 g la de fuerza supera a las otras dos, y la panadera y la integral no se distinguen (8,87 contra 8,64); con 25 g las tres difieren.

Como la levadura es cuantitativa, los polinomios ortogonales del [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) parten también la interacción. Con los coeficientes $(-1,0,1)$ y $(1,-2,1)$ sobre las tres dosis, la interacción harina × levadura lineal tiene SC 2,1794 (2 gl, $F=12{,}43$, $p=0{,}0004$) y la harina × levadura cuadrática, 0,2292 (2 gl, $F=1{,}31$, $p=0{,}30$). Lo que cambia de una harina a otra es la **pendiente**: la de fuerza gana 1,10 cm por cada 5 g, la panadera 0,65 y la integral 0,25. La curvatura es común.

**Sin interacción**, el modelo aditivo $y_{ijk}=\mu+\tau_i+\beta_j+\varepsilon_{ijk}$ junta la SCAB con el error. Aquí sería un error: el error crecería a $1{,}5787+2{,}4086=3{,}9873$ con 22 gl, el CME pasaría de 0,0877 a 0,1812 y todas las F se achicarían a la mitad, con un error que ya no estima $\sigma^2$ sino $\sigma^2$ más la interacción. Juntar la interacción con el error solo se defiende si la F de la interacción es claramente chica y hay pocos grados de libertad de error. Con una sola réplica, $n=1$, no hay SCE y el modelo aditivo es obligatorio; la prueba de no aditividad de Tukey del [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) sirve para revisarlo.

*Diagrama: **Cómo analizar un factorial de dos factores.** Un flujo de arriba abajo. Ajustar el modelo con interacción y mirar la F de AB. Si AB es significativa: no interpretar los efectos principales solos; dibujar el gráfico de interacción, comparar los efectos simples (harinas dentro de cada dosis) con Tukey y, si un factor es cuantitativo, partir la interacción en componentes polinomiales. Si AB no es significativa: interpretar los efectos principales con las medias marginales, comparar niveles con Tukey y, solo si la F de AB es muy chica y hay pocos gl de error, juntar AB con el error. Al final de las dos ramas, verificar los supuestos con los residuos.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-7))

> **Laboratorio interactivo: Predice la tabla ANOVA: mira el gráfico de interacción, apuesta qué efectos saldrán significativos y compruébalo**
>
> Cada situación es un experimento de dos harinas por tres dosis de levadura con tres panes por celda, simulado con semilla: los efectos de la harina, de la levadura y de la interacción y la dispersión cambian de una situación a otra. Solo ves el gráfico de interacción con las medias de celda. Marca qué efectos crees que serán significativos al 5 % (harina, levadura, interacción) y pulsa «Comprobar»: aparecen la tabla ANOVA, los puntos de cada pan y tu marcador. Fíjate en lo que engaña al ojo: líneas que parecen no paralelas pero con mucha dispersión, y efectos principales que se esconden cuando la interacción es cruzada.
>
> Marca los efectos que crees que serán significativos al 5 % (los que no marques, apuestas a que no lo son) y luego pulsa «Comprobar».
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-lab-4

### Práctica (en la terminal): El factorial de harina por levadura en `statsmodels`

Vas a ajustar el modelo con interacción, compararlo con el aditivo y dibujar el gráfico de interacción. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `interaccion_harina.py` en esa carpeta.

```
"""Harina x levadura: el factorial de dos factores de la panadería.

Uso: python interaccion_harina.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
import matplotlib.pyplot as plt
import statsmodels.formula.api as smf
from statsmodels.graphics.factorplots import interaction_plot
from statsmodels.stats.anova import anova_lm
from panaderia import cargar

d = cargar("factorial")
print(d.pivot_table(index="harina", columns="levadura", values="altura").round(4))

con = smf.ols("altura ~ C(harina) * C(levadura)", data=d).fit()
print("\nCon interacción:")
print(anova_lm(con, typ=2).round(4))

aditivo = smf.ols("altura ~ C(harina) + C(levadura)", data=d).fit()
print("\nModelo aditivo (la interacción se va al error):")
print(anova_lm(aditivo, typ=2).round(4))
print(f"\nCME con interacción = {con.mse_resid:.4f}, sin interacción = {aditivo.mse_resid:.4f}")

# Efectos simples: la diferencia fuerza - integral en cada dosis
m = d.groupby(["harina", "levadura"])["altura"].mean().unstack()
print("\nfuerza - integral en cada dosis:", (m.loc["fuerza"] - m.loc["integral"]).round(4).to_dict())

fig, ax = plt.subplots(figsize=(6, 4))
interaction_plot(d["levadura"], d["harina"], d["altura"], ax=ax,
                 colors=["tab:green", "tab:orange", "tab:blue"], markers=["o", "s", "^"])
ax.set_xlabel("levadura (g/kg)")
ax.set_ylabel("altura media (cm)")
ax.set_title("Harina x levadura")
plt.tight_layout()
plt.savefig("interaccion_harina.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python interaccion_harina.py
```

**Qué observar:** la tabla con interacción da SC de harina 18,7975, de levadura 9,1260, de la interacción 2,4086 con 4 gl ($F=6{,}87$, $p=0{,}0015$) y de error 1,5787 con 18 gl. En el aditivo, las SC de harina y de levadura son las mismas (el diseño es balanceado y las piezas son ortogonales), pero el error sube a 3,9874 con 22 gl y el CME de 0,0877 a 0,1812. La diferencia de la de fuerza con la integral es 1,20 cm con 15 g, 1,96 con 20 g y 2,90 con 25 g: cuando la interacción es significativa, el efecto principal de la harina deja de tener una sola interpretación. En el gráfico, la línea de la de fuerza se aleja de las otras hacia la derecha.

## Tres factores: interacciones de segundo y tercer orden

Con tres factores A, B y C de $a$, $b$ y $c$ niveles y $n$ réplicas, el modelo agrega tres interacciones de dos factores y una de tres:

$$
y_{ijlk}=\mu+\tau_i+\beta_j+\gamma_l+(\tau\beta)_{ij}+(\tau\gamma)_{il}+(\beta\gamma)_{jl}+(\tau\beta\gamma)_{ijl}+\varepsilon_{ijlk}.\tag{7.4}
$$

Las de dos factores se llaman **interacciones de segundo orden** (*two-factor interactions*) y la de tres, **de tercer orden** (*three-factor interaction*); hay textos que las numeran desde cero y las llaman de primero y segundo orden. Con la misma construcción del [Teorema 7.6](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#dde07-anova), la SCT se parte en siete piezas ortogonales más el error, con $abc(n-1)$ grados de libertad.

**Definición 7.8** (interacción de tercer orden). En un factorial de tres factores, la **interacción de tercer orden** ABC mide cuánto cambia la interacción AB de un nivel de C a otro. Es nula si y solo si la interacción AB es la misma en todos los niveles de C; la definición es simétrica, así que equivale a que AC sea la misma en todos los niveles de B, o BC en todos los de A.

**Observación 7.9** (La panadería en tres factores). El experimento `f2a3` cruza A, la harina (panadera o de fuerza), B, la levadura (15 o 25 g/kg) y C, la temperatura del horno (180 o 220 °C), con 2 réplicas: 16 panes. Es un factorial $2^3$; su notación y su álgebra son del [cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html). Las medias de celda:

| temperatura | panadera, 15 | panadera, 25 | fuerza, 15 | fuerza, 25 |
|---|---|---|---|---|
| 180 °C | 9,535 | 9,415 | 10,455 | 11,735 |
| 220 °C | 8,865 | 9,420 | 9,375 | 11,085 |

Con dos niveles, la interacción AB en un nivel de C se mide con la mitad de la diferencia de diferencias. A 180 °C: la levadura le suma a la de fuerza $11{,}735-10{,}455=1{,}28$ cm y a la panadera $-0{,}12$, y la interacción es $(1{,}28+0{,}12)/2=0{,}70$. A 220 °C: $1{,}71$ y $0{,}555$, interacción $0{,}5775$. La interacción ABC es la mitad de la diferencia entre las dos, $(0{,}5775-0{,}70)/2=-0{,}0612$: la interacción harina × levadura casi no cambia con la temperatura.

*Diagrama: **La interacción harina × levadura a cada temperatura.** Dos paneles lado a lado, 180 °C y 220 °C, con la levadura (15 y 25 g/kg) en el eje horizontal y una línea por harina (panadera azul, fuerza verde). A 180 °C, la panadera baja un poco (9,54 a 9,42) y la de fuerza sube (10,46 a 11,74). A 220 °C, todo está más abajo, pero el dibujo se repite: la panadera sube poco (8,87 a 9,42) y la de fuerza mucho (9,38 a 11,09). Las dos figuras tienen casi la misma forma: ABC es casi cero.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-8))

**Ejemplo 7.10** (la tabla ANOVA del 2³). Con CME $=0{,}0979$ y 8 grados de libertad de error, cada efecto tiene 1 gl. Las F son: harina 74,9; levadura 29,9; harina × levadura 16,7; temperatura 14,6; harina × temperatura 2,90 ($p=0{,}13$); levadura × temperatura 3,12 ($p=0{,}12$); y la triple, 0,15 ($p=0{,}71$). El valor crítico de $F_{1,8}$ al 5 % es 5,32. La harina, la levadura, su interacción y la temperatura importan; la temperatura actúa igual sobre todas las recetas (baja el pan unos 0,6 cm) y no cambia la interacción harina × levadura.

*Diagrama: **Las fuentes de variación de un factorial de tres factores.** Un diagrama en tres pisos. Abajo, tres cajas con los efectos principales A, B y C y sus grados de libertad $a-1$, $b-1$, $c-1$. En el medio, tres cajas con las interacciones de segundo orden AB, AC y BC, cada una unida por líneas a los dos efectos de los que nace, con $(a-1)(b-1)$, $(a-1)(c-1)$ y $(b-1)(c-1)$ gl. Arriba, la de tercer orden ABC, unida a las tres de abajo, con $(a-1)(b-1)(c-1)$ gl. Al costado, el error, $abc(n-1)$. Para el $2^3$ de la panadería, cada caja tiene 1 gl y el error, 8.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-9))

> **Laboratorio interactivo: La interacción de tres factores: mueve la interacción triple y mira cómo cambia el gráfico harina × levadura de una temperatura del horno a la otra**
>
> El laboratorio toma las ocho medias del $2^3$ de la panadería y las escribe como media general más siete efectos. Mueve el efecto ABC (el real es $-0{,}06$) entre $-1{,}5$ y $1{,}5$ cm, y mira los dos gráficos de interacción, a 180 y a 220 °C: con ABC = 0 tienen la misma forma; con ABC grande, a una temperatura las líneas se abren y a la otra se cierran o se cruzan. La lectura da la interacción AB en cada temperatura, ABC como la mitad de su diferencia y la F de ABC con el CME real. Con «Mover también AB» puedes ver que AB es el promedio de las dos interacciones.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-lab-3

En la práctica, las interacciones de tercer orden suelen ser chicas y difíciles de interpretar, y las de orden mayor todavía más. Es el **principio de jerarquía** (*hierarchical ordering principle*): los efectos principales tienden a ser más grandes que las interacciones de dos factores, y estas más que las de tres. El [cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html) lo usa para analizar un factorial sin réplicas, y el [cap. 10](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html), para decidir qué se puede sacrificar.

## Otros experimentos factoriales y factores con varios niveles

El cruce de factores es un diseño de tratamientos, y se puede montar sobre cualquier diseño de experimentos:

- **Factorial en bloques.** Si los 27 panes no caben en un horno, cada horno es un bloque con una réplica completa de las nueve recetas, aleatorizadas dentro de él ([cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html)). El modelo suma $\rho_k$ por el bloque, y su SC sale del error. Si ni una réplica cabe en un bloque, se sacrifica una interacción alta: la **confusión** del [cap. 9](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html).
- **Factores difíciles de cambiar.** La temperatura del horno no se cambia pan por pan sino una vez por hornada. Un factorial así no está completamente aleatorizado: es una parcela dividida, con dos errores, del [cap. 11](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html).
- **Muchos factores de dos niveles.** El $2^k$ y su álgebra de signos son del [cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html); cuando $2^k$ corridas son demasiadas, se corre una fracción ([cap. 10](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html)).
- **Factores cuantitativos con tres o más niveles.** Los efectos y las interacciones se parten en componentes polinomiales, como se hizo con la levadura; con muchos niveles, la superficie de respuesta del [cap. 12](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html) los trata como variables continuas.
- **Datos desbalanceados.** Si se pierde un pan, las piezas dejan de ser ortogonales y las sumas de cuadrados dependen del orden: hay que elegir entre las de tipo I, II y III ([Modelos lineales cap. 5](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html) y [cap. 10](https://aaramirez.github.io/mate-modelos-lineales/10-variables-cualitativas.html)).

Con $k$ factores, el modelo completo tiene $\binom{k}{1}$ efectos principales, $\binom k2$ interacciones de segundo orden, $\binom k3$ de tercero y así hasta una de orden $k$; con dos niveles por factor son $2^k-1$ efectos, uno por grado de libertad.

*Diagrama: **Cuántas recetas pide un factorial completo.** Barras del número de tratamientos de un factorial completo con $k=2$ a 7 factores, en escala logarítmica: con dos niveles, 4, 8, 16, 32, 64 y 128; con tres niveles, 9, 27, 81, 243, 729 y 2187. Una línea horizontal marca 27 panes, lo que la panadería hornea en una semana. Rótulo: «más allá de cuatro o cinco factores, el factorial completo no cabe; se fracciona (cap. 10)».* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#07-diagrama-10))

## Ventajas y desventajas

**Ventajas.**

- Cada unidad sirve para estimar todos los efectos: para la misma precisión, el factorial pide $2/(k+1)$ de las corridas del plan de un factor a la vez ([Proposición 7.1](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#dde07-ofat)).
- Estima las interacciones, que el plan de un factor a la vez no ve y que pueden cambiar la decisión.
- Las conclusiones valen en un rango más amplio de condiciones: el efecto de la harina se mide con tres dosis de levadura, no con una.
- Con datos balanceados las piezas son ortogonales: la tabla ANOVA no depende del orden de los términos.

**Desventajas.**

- El número de tratamientos crece como el producto de los niveles: con muchos factores, el factorial completo es impracticable sin fraccionarlo.
- Muchas unidades homogéneas a la vez son difíciles de conseguir: hacen falta bloques, y entonces confusión.
- Las interacciones de orden alto se estiman, pero rara vez se interpretan, y con una sola réplica no queda error para probarlas.
- Si un factor es difícil de cambiar, aleatorizar por completo es caro; el diseño honesto es una parcela dividida.

> **En la práctica.** **Factoriales en el software y en la industria.** En Python, `statsmodels` ajusta `altura ~ C(harina) * C(levadura)` (el `*` expande a efectos principales e interacción) y `anova_lm` da la tabla; `interaction_plot` dibuja el gráfico; `pyDOE3.fullfact([3, 3])` genera las nueve combinaciones. En R, `aov(altura ~ harina * levadura)`, `interaction.plot` y el paquete `agricolae` para los diseños con su aleatorización. En la industria, el factorial es la base del diseño de experimentos de Six Sigma y de la planta piloto; en agronomía, los ensayos de fertilización cruzan nitrógeno, fósforo y potasio desde los experimentos de Rothamsted. En las plataformas de experimentación en línea, las **pruebas multivariantes** (*multivariate tests*, MVT) cruzan dos o más cambios de una página (el titular y el botón, por ejemplo) en un factorial; los artículos públicos de Kohavi y colegas discuten cuándo las interacciones entre experimentos simultáneos son lo bastante grandes para importar, y concluyen que en la práctica suelen ser raras.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Con las medias de la tabla de la panadería, calcula la interacción estimada de la harina panadera con 20 g/kg de levadura.

**Pista.** Usa [(7.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#eq:dde07-inter) con las medias observadas: celda menos media de fila menos media de columna más media general.

**Solución.** $10{,}2333-9{,}7567-10{,}2233+9{,}9278=0{,}1811$.

**Ejercicio 7.2** ★☆☆. Un factorial tiene A con 4 niveles, B con 3 y 2 réplicas. ¿Cuántas unidades necesita y cuántos grados de libertad tienen A, B, AB y el error?

**Pista.** Son $abn$ unidades; el error tiene $ab(n-1)$ grados de libertad.

**Solución.** $4\cdot3\cdot2=24$ unidades. A: 3; B: 2; AB: 6; error: $12\cdot1=12$. Suman $23=24-1$.

**Ejercicio 7.3** ★★☆. Con la tabla ANOVA de harina por levadura, calcula la F de la harina en el modelo aditivo y explica por qué la SC de la harina no cambia al quitar la interacción.

**Pista.** En el aditivo, el error es $\text{SCE}+\text{SCAB}$ con $18+4$ gl.

**Solución.** $\text{CME}=(1{,}5787+2{,}4086)/22=0{,}1812$ y $F=9{,}3988/0{,}1812=51{,}9$. La SC de la harina es $\|P_{V_A}y\|^2$, y $V_A$ es perpendicular a $V_{AB}$ en un diseño balanceado ([Teorema 7.6](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#dde07-anova)): quitar $V_{AB}$ del modelo no cambia la proyección sobre $V_A$, solo pasa $\|P_{V_{AB}}y\|^2$ al error.

**Ejercicio 7.4** ★★☆. Demuestra que las restricciones de suma cero hacen que $(\tau\beta)_{ij}$ de [(7.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#eq:dde07-inter) cumpla $\sum_i(\tau\beta)_{ij}=0$ para cada $j$, y que si una celda tiene interacción positiva, otra de su misma fila la tiene negativa.

**Pista.** Suma [(7.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#eq:dde07-inter) en $i$ y usa la definición de $\bar\mu_{\cdot j}$.

**Solución.** $\sum_i(\tau\beta)_{ij}=\sum_i\mu_{ij}-\sum_i\bar\mu_{i\cdot}-a\bar\mu_{\cdot j}+a\bar\mu_{\cdot\cdot}=a\bar\mu_{\cdot j}-a\bar\mu_{\cdot\cdot}-a\bar\mu_{\cdot j}+a\bar\mu_{\cdot\cdot}=0$. Lo mismo vale sumando en $j$. Si en la fila $i$ hay un término positivo, para que la suma de la fila sea cero tiene que haber otro negativo.

**Ejercicio 7.5** ★★☆. Con $k=3$ factores de dos niveles y la misma varianza por efecto, ¿cuántos panes pide el plan de un factor a la vez si el factorial usa 16? ¿Y con $k=5$ y 32?

**Pista.** El cociente es $(k+1)/2$ ([Proposición 7.1](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#dde07-ofat)).

**Solución.** Con $k=3$: $16\cdot4/2=32$ panes (4 recetas de 8 panes). Con $k=5$: $32\cdot6/2=96$ (6 recetas de 16).

**Ejercicio 7.6** ★★☆. En el $2^3$ de la panadería, calcula la interacción harina × temperatura a cada dosis de levadura con las medias de celda de la observación «La panadería en tres factores» y comprueba que la mitad de su diferencia es otra vez $-0{,}0612$.

**Pista.** Con 15 g, la temperatura le cambia a la de fuerza $9{,}375-10{,}455$ y a la panadera $8{,}865-9{,}535$.

**Solución.** Con 15 g: $\big((9{,}375-10{,}455)-(8{,}865-9{,}535)\big)/2=(-1{,}08+0{,}67)/2=-0{,}205$. Con 25 g: $\big((11{,}085-11{,}735)-(9{,}42-9{,}415)\big)/2=(-0{,}65-0{,}005)/2=-0{,}3275$. La mitad de la diferencia: $(-0{,}3275+0{,}205)/2=-0{,}0612$. Es la simetría de la [Definición 7.8](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#dde07-abc).

**Ejercicio 7.7** ★★★. Demuestra que en el modelo [(7.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html#eq:dde07-modelo) sin restricciones la diferencia $\tau_1-\tau_2$ no es estimable, y que $\bar\mu_{1\cdot}-\bar\mu_{2\cdot}=\tau_1-\tau_2+\overline{(\tau\beta)}_{1\cdot}-\overline{(\tau\beta)}_{2\cdot}$ sí lo es.

**Pista.** Una función es estimable si es combinación lineal de las medias de celda $\mu_{ij}$ ([cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html)). Busca dos vectores de parámetros con las mismas $\mu_{ij}$ y distinta $\tau_1-\tau_2$.

**Solución.** Toma un vector de parámetros y súmale $c$ a $\tau_1$ y $-c$ a cada $(\tau\beta)_{1j}$: las $\mu_{ij}$ no cambian, pero $\tau_1-\tau_2$ cambia en $c$. Como dos parámetros con la misma media de las observaciones dan la misma ley a los datos, ninguna función lineal de $y$ puede tener esperanza $\tau_1-\tau_2$ para los dos: no es estimable. En cambio, $\bar\mu_{1\cdot}-\bar\mu_{2\cdot}=\frac1b\sum_j(\mu_{1j}-\mu_{2j})$ es combinación de las $\mu_{ij}$, y desarrollando $\mu_{ij}=\mu+\tau_i+\beta_j+(\tau\beta)_{ij}$ se obtiene la expresión del enunciado. Con las restricciones de suma cero, los promedios de la interacción por fila son cero y queda $\tau_1-\tau_2$.

**Ejercicio 7.8** ★★★. Demuestra que $E\,\text{CMAB}=\sigma^2+n\sum_{ij}(\tau\beta)_{ij}^2/((a-1)(b-1))$ calculando directamente $E\sum_{ij}(\bar y_{ij\cdot}-\bar y_{i\cdot\cdot}-\bar y_{\cdot j\cdot}+\bar y_{\cdot\cdot\cdot})^2$, sin proyecciones.

**Pista.** Escribe el término como $(\tau\beta)_{ij}+(\bar\varepsilon_{ij\cdot}-\bar\varepsilon_{i\cdot\cdot}-\bar\varepsilon_{\cdot j\cdot}+\bar\varepsilon_{\cdot\cdot\cdot})$ y calcula la varianza de la parte aleatoria con las covarianzas entre medias anidadas.

**Solución.** La parte de los errores, $D_{ij}$, tiene media cero. Con $\operatorname{Var}\bar\varepsilon_{ij\cdot}=\sigma^2/n$, $\operatorname{Var}\bar\varepsilon_{i\cdot\cdot}=\sigma^2/(bn)$, $\operatorname{Var}\bar\varepsilon_{\cdot j\cdot}=\sigma^2/(an)$, $\operatorname{Var}\bar\varepsilon_{\cdot\cdot\cdot}=\sigma^2/(abn)$, la covarianza de una media con otra que la contiene es la varianza de la más grande, y la de $\bar\varepsilon_{i\cdot\cdot}$ con $\bar\varepsilon_{\cdot j\cdot}$ es $\sigma^2/(abn)$ porque comparten solo la celda $ij$. Juntando los diez términos, $\operatorname{Var}D_{ij}=\frac{\sigma^2}{n}\big(1-\frac1b-\frac1a+\frac1{ab}\big)=\frac{\sigma^2(a-1)(b-1)}{nab}$. Sumando sobre las $ab$ celdas y multiplicando por $n$: $E\,\text{SCAB}=n\sum(\tau\beta)_{ij}^2+(a-1)(b-1)\sigma^2$ (el término cruzado tiene media cero). Dividir entre $(a-1)(b-1)$ da el resultado.

## Con la IA

### Prompt para la IA: Interpreta conmigo un gráfico de interacción

```
Te voy a describir las medias de celda de un experimento de dos factores (por ejemplo, tres harinas y tres dosis de levadura). Antes de que yo calcule nada, dime si ves interacción, si es ordinal o cruzada y qué efecto simple informarías. Después yo calculo la tabla ANOVA y tú me ayudas a ver si el gráfico engañaba. No me des la tabla tú.
```

### Prompt para la IA: Revisa mi demostración de la partición de dos factores

```
Te voy a pasar mi demostración de que SCT = SCA + SCB + SCAB + SCE en un factorial balanceado. Revisa dónde uso el balance, las restricciones de suma cero y la perpendicularidad de los subespacios. Señala el primer paso flojo sin darme la demostración correcta.
```

## La idea clave

Un factorial cruza todos los niveles de los factores, y por eso cada unidad informa sobre todos los efectos a la vez: con dos niveles por factor, el plan de un factor a la vez pide $(k+1)/2$ veces más pruebas para la misma precisión. Con datos balanceados la suma de cuadrados se parte en piezas ortogonales (efectos principales, interacciones de segundo y tercer orden y error), cada una con su F y su esperanza de ruido más señal. La interacción es lo que no explican los efectos principales; en el gráfico se ve como líneas que dejan de ser paralelas, y cuando es significativa los efectos principales dejan de tener una sola lectura y se informan los efectos simples. **Una interacción significa que el efecto de un factor depende del nivel del otro: solo se ve si se cruzan.**

## Pruébate

### Pruébate

- **¿Qué es la interacción $(\tau\beta)_{ij}$ en términos de las medias de celda?**
  Respuesta: Lo que queda de $\mu_{ij}$ al quitarle la media general y los dos efectos principales: $\mu_{ij}-\bar\mu_{i\cdot}-\bar\mu_{\cdot j}+\bar\mu_{\cdot\cdot}$.
- **¿Qué se ve en el gráfico de interacción cuando no hay interacción?**
  Respuesta: Líneas paralelas: cada una es otra desplazada verticalmente.
- **¿Por qué el plan de un factor a la vez gasta más pruebas?**
  Respuesta: Porque cada pan informa sobre un solo efecto; en el factorial cada pan entra en todos los efectos a la vez.
- **¿Qué se informa si la interacción es significativa?**
  Respuesta: Los efectos simples, por ejemplo las harinas comparadas dentro de cada dosis de levadura, no el efecto principal promediado.
- **¿Cuántos grados de libertad tiene la interacción de tres factores de 3, 2 y 2 niveles?**
  Respuesta: $(3-1)(2-1)(2-1)=2$.
- **¿Por qué la SC de la harina no cambia al quitar la interacción en un diseño balanceado?**
  Respuesta: Porque sus subespacios son perpendiculares: la proyección sobre el de la harina no depende de los demás términos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los diseños de Taguchi con factores de ruido y por qué buscan interacciones entre un factor de control y uno de ruido?
   Pista: busca «robust parameter design control by noise interaction».
2. ¿Qué dice la llamada «heredity principle» sobre qué interacciones conviene buscar cuando un efecto principal es nulo?
   Pista: busca «effect heredity principle Hamada Wu».
3. ¿Cómo se transforma la respuesta para que una interacción desaparezca, y cuándo una interacción es solo un artefacto de la escala?
   Pista: busca «removable interaction transformation».
4. ¿Cómo se calcula la potencia de la prueba de la interacción en un factorial de dos factores?
   Pista: busca «power analysis two-way ANOVA interaction noncentrality».
5. ¿Qué problemas trae ajustar un factorial cuando faltan celdas enteras, no solo panes sueltos?
   Pista: busca «empty cells two-way ANOVA estimability».

## Para saber más

### Para saber más

- [Factorial experiment](https://en.wikipedia.org/wiki/Factorial_experiment) · el experimento factorial, su historia y su notación, en inglés
- [Interaction (statistics)](https://en.wikipedia.org/wiki/Interaction_%28statistics%29) · la interacción, con ejemplos y gráficos, en inglés
- [One-factor-at-a-time method](https://en.wikipedia.org/wiki/One-factor-at-a-time_method) · el plan de un factor a la vez y sus límites, en inglés
- [Full factorial designs (NIST)](https://www.itl.nist.gov/div898/handbook/pri/section3/pri3331.htm) · el manual de ingeniería estadística del NIST sobre factoriales completos, en inglés
- [interaction_plot en statsmodels](https://www.statsmodels.org/stable/generated/statsmodels.graphics.factorplots.interaction_plot.html) · el gráfico de interacción en Python, en inglés
- [STAT 503: factorial designs](https://online.stat.psu.edu/stat503/lesson/5) · la lección de factoriales del curso de diseño de experimentos de Penn State, en inglés
