---
titulo: "El diseño en bloques completos al azar"
curso: "Diseño de experimentos"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El diseño en bloques completos al azar

*La panadería tiene cuatro hornos y el 1 calienta más que el 4. Si hornea las tres harinas al azar entre los cuatro, la diferencia entre hornos se mete en el error y tapa la de las harinas: la F da 1,60 y p = 0,25. Si en cambio pone las tres harinas en cada horno y sortea solo las bandejas, la misma comparación da F = 23,06 y p = 0,0015. Este capítulo arma el diseño en bloques completos al azar: cómo se aleatoriza dentro de cada bloque, el modelo aditivo y su análisis con las demostraciones, la eficiencia relativa que mide cuánto ganó el bloqueo, cómo se estima un pan perdido y la prueba de no aditividad de Tukey.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) supuso unidades homogéneas y dejó toda su variación en el error. Este capítulo usa el segundo principio de Fisher del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), **bloquear**: si se sabe de antemano qué separa a las unidades, se las agrupa por esa causa y se compara dentro de cada grupo. El modelo es de rango incompleto, como todos los del curso, y las funciones estimables del [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html) dicen qué se puede estimar.

## Descripción y condiciones para su uso

> **Imagínalo así.** Para comparar dos materiales de suela de zapato, una fábrica podría darle un material a cada niño y medir el desgaste después de un mes. Pero unos niños corren mucho y otros casi nada, y esa diferencia taparía la de los materiales. Mejor es ponerle a cada niño un zapato de cada material, sorteando cuál va en el pie izquierdo. Cada niño es un **bloque**: se compara el desgaste de los dos zapatos del mismo niño, y lo mucho o poco que corre se cancela.

**Observación 4.1** (La panadería). Los datos de este capítulo son ficticios y salen de `panaderia.py` con semilla 2026 (el [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) lo escribe). La panadería tiene **cuatro hornos**: el 1 calienta más y el 4, menos. En el experimento `bloques` hornea las tres harinas, **panadera**, **de fuerza** e **integral**, una vez en cada horno, en tres bandejas cuyo orden se sorteó dentro de cada horno; la respuesta es la altura del pan en centímetros.

**Definición 4.2** (diseño en bloques completos al azar). Un **bloque** (*block*) es un grupo de unidades experimentales parecidas entre sí. Un **diseño en bloques completos al azar** (*randomized complete block design*, RCBD en inglés) con $a$ tratamientos y $b$ bloques tiene $a$ unidades en cada bloque, aplica **cada tratamiento una vez en cada bloque** y asigna los tratamientos a las unidades de cada bloque con un sorteo independiente por bloque, todas las permutaciones igual de probables.

El bloque es **completo** porque tiene lugar para todos los tratamientos. Las condiciones para usarlo son tres. Hay una fuente de variación conocida que agrupa a las unidades (el horno, el día, el lote de harina, la parcela de tierra, el paciente). Cada grupo tiene al menos tantas unidades como tratamientos; si no, el bloque queda incompleto y se usa el [cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html). Y el efecto del bloque es **aditivo**: el horno caliente le suma lo mismo a todas las harinas, no las agranda en proporción; la última sección prueba ese supuesto. Si las fuentes de variación son dos y se cruzan, como el día y el horno, toca el cuadrado latino del [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html).

*Diagrama: **Los hornos como bloques.** Cuatro hornos, del 1 (el más caliente) al 4 (el más frío), cada uno con tres bandejas en el orden que se sorteó dentro de él, y la altura de cada pan. Debajo, la media de cada horno, que baja de 11,57 a 8,80 cm: más de 2,7 cm de diferencia, que no tiene nada que ver con la harina.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-1))

*Diagrama: **Qué diseño elegir según las fuentes de variación.** Un árbol de decisión: sin fuentes de variación conocidas, completamente aleatorizado (cap. 3); con una, bloques completos si el bloque tiene lugar para todos los tratamientos (este capítulo) o incompletos si no (cap. 6); con dos cruzadas, cuadrado latino (cap. 5). Aparte, los factores difíciles de cambiar llevan a parcelas divididas (cap. 11).* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-3))

## Aleatorización dentro de cada bloque

En el diseño completamente aleatorizado se sortea una sola permutación de todas las unidades. Aquí se sortean $b$ permutaciones, una por bloque: en cada horno, las tres harinas se reparten al azar entre las bandejas 1, 2 y 3. Es una **aleatorización restringida** (*restricted randomization*): solo se admiten las asignaciones que ponen cada harina una vez en cada horno. Hay $(a!)^b=6^4=1296$ de ellas, frente a las $12!/(4!)^3=34\,650$ que tendría un diseño completamente aleatorizado de 12 panes.

En Python basta un sorteo por bloque, `[rng.permutation(harinas) for horno in range(4)]` con `rng = np.random.default_rng(2026)`; en R, `agricolae::design.rcbd` arma el plan. Con la semilla del curso, a la panadería le tocó fuerza, panadera, integral en el horno 1; panadera, fuerza, integral en los hornos 2 y 3, y fuerza, panadera, integral en el 4.

¿Para qué sortear dentro del horno si el horno ya está bloqueado? Porque dentro de un horno también hay diferencias: la bandeja de arriba recibe más calor que la de abajo, la del fondo más que la de la puerta. Nadie las mide, y si la panadería pusiera siempre la de fuerza arriba, le regalaría ese calor. El sorteo hace con esas diferencias lo mismo que en el [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html): las vuelve parte del error, igual para todas las harinas. **Se bloquea lo que se conoce y se aleatoriza lo que no.**

*Diagrama: **El diseño en bloques completos al azar, paso a paso.** Planear (identificar el horno como fuente de variación y armar cuatro bloques de tres bandejas), aleatorizar dentro de cada bloque (un sorteo por horno), correr, analizar con el modelo aditivo, verificar los supuestos con los residuos y la prueba de Tukey, y decidir. Al costado, el camino si se pierde un pan: estimarlo con la fórmula y restar un grado de libertad al error.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-2))

## El modelo aditivo y su análisis: estimación y pruebas

**Definición 4.3** (modelo aditivo de bloques). El **modelo aditivo** (*additive model*) del diseño en bloques completos es

$$
y_{ij}=\mu+\tau_i+\beta_j+\varepsilon_{ij},\qquad i=1,\dots,a,\quad j=1,\dots,b,\tag{4.1}
$$

donde $\tau_i$ es el efecto del tratamiento $i$, $\beta_j$ el **efecto del bloque** (*block effect*) $j$ y los $\varepsilon_{ij}$ son independientes con media 0 y varianza $\sigma^2$ (normales, para las pruebas exactas). Se usan las restricciones $\sum_i\tau_i=0$ y $\sum_j\beta_j=0$.

La matriz de diseño tiene $1+a+b$ columnas y rango $a+b-1$: las indicadoras de los tratamientos suman $\mathbf 1$ y las de los bloques también. Son estimables las diferencias $\tau_i-\tau_k$, las $\beta_j-\beta_l$ y las medias de celda $\mu+\tau_i+\beta_j$ ([cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html)). Con las restricciones, el mismo argumento de la proposición de estimadores del [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) da $\hat\mu=\bar y_{\cdot\cdot}$, $\hat\tau_i=\bar y_{i\cdot}-\bar y_{\cdot\cdot}$ y $\hat\beta_j=\bar y_{\cdot j}-\bar y_{\cdot\cdot}$, y el residuo de la celda $(i,j)$ es $e_{ij}=y_{ij}-\bar y_{i\cdot}-\bar y_{\cdot j}+\bar y_{\cdot\cdot}$.

**Teorema 4.4** (partición de la suma de cuadrados en bloques). Sean la suma de cuadrados (SC) de los tratamientos $\text{SC}_{\text{trat}}=b\sum_i(\bar y_{i\cdot}-\bar y_{\cdot\cdot})^2$, $\text{SC}_{\text{bloq}}=a\sum_j(\bar y_{\cdot j}-\bar y_{\cdot\cdot})^2$, la del error $\text{SCE}=\sum_i\sum_je_{ij}^2$ y la total $\text{SCT}=\sum_i\sum_j(y_{ij}-\bar y_{\cdot\cdot})^2$. Entonces

$$
\text{SCT}=\text{SC}_{\text{trat}}+\text{SC}_{\text{bloq}}+\text{SCE},\tag{4.2}
$$

con $a-1$, $b-1$ y $(a-1)(b-1)$ grados de libertad, que suman $ab-1$.

**Demostración · [Teorema 4.4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#dde04-particion).** Escribe $y_{ij}-\bar y_{\cdot\cdot}=t_i+c_j+e_{ij}$ con $t_i=\bar y_{i\cdot}-\bar y_{\cdot\cdot}$, $c_j=\bar y_{\cdot j}-\bar y_{\cdot\cdot}$ y $e_{ij}$ el residuo, eleva al cuadrado y suma en $i$ y $j$. Los cuadrados dan $b\sum t_i^2$, $a\sum c_j^2$ y $\sum\sum e_{ij}^2$. Quedan tres términos cruzados. $\sum_i\sum_jt_ic_j=(\sum_it_i)(\sum_jc_j)=0$, porque cada factor suma cero. Para los otros dos hace falta que los residuos sumen cero por fila y por columna: $\sum_je_{ij}=b\bar y_{i\cdot}-b\bar y_{i\cdot}-b\bar y_{\cdot\cdot}+b\bar y_{\cdot\cdot}=0$, y del mismo modo $\sum_ie_{ij}=0$. Entonces $\sum_it_i\sum_je_{ij}=0$ y $\sum_jc_j\sum_ie_{ij}=0$. $\blacksquare$

∎

**Teorema 4.5** (esperanzas y prueba F en bloques). En el modelo [(4.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-modelo),

$$
E(\text{CM}_{\text{trat}})=\sigma^2+\frac{b\sum_i\tau_i^2}{a-1},\quad E(\text{CM}_{\text{bloq}})=\sigma^2+\frac{a\sum_j\beta_j^2}{b-1},\quad E(\text{CME})=\sigma^2,\tag{4.3}
$$

con los cuadrados medios (CM) iguales a cada SC dividida entre sus grados de libertad, y el del error $\text{CME}=\text{SCE}/((a-1)(b-1))$. Con errores normales, $F=\text{CM}_{\text{trat}}/\text{CME}$ tiene distribución $F_{a-1,(a-1)(b-1)}(\lambda)$ con $\lambda=b\sum_i\tau_i^2/\sigma^2$, central si $H_0:\tau_1=\dots=\tau_a=0$ es cierta.

**Demostración · [Teorema 4.5](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#dde04-f).** Sea $V$ el espacio de las matrices $a\times b$ de la forma $m+u_i+v_j$ (el espacio columna de $X$), de dimensión $a+b-1$. En $\mathbb R^{ab}$ hay cuatro subespacios perpendiculares: $\operatorname{span}(\mathbf 1)$; $W_T$, las matrices $u_i$ constantes en cada fila con $\sum u_i=0$ (dimensión $a-1$); $W_B$, las $v_j$ con $\sum v_j=0$ (dimensión $b-1$), y $V^\perp$, de dimensión $(a-1)(b-1)$. Son perpendiculares porque $\sum_{ij}u_iv_j=(\sum u_i)(\sum v_j)=0$, y suman $\mathbb R^{ab}$ porque las dimensiones dan $ab$. La proyección de $y$ sobre $W_T$ es la matriz de entradas $t_i$; sobre $W_B$, la de entradas $c_j$, y sobre $V^\perp$, la de residuos $e_{ij}$, que es perpendicular a las otras tres porque suma cero por filas y por columnas. Así $\text{SC}_{\text{trat}}=\|P_{W_T}y\|^2$, $\text{SC}_{\text{bloq}}=\|P_{W_B}y\|^2$ y $\text{SCE}=\|P_{V^\perp}y\|^2$.

La media $E(y)$, de entradas $\mu+\tau_i+\beta_j$, está en $V$; su proyección sobre $W_T$ tiene entradas $\tau_i$ y norma al cuadrado $b\sum\tau_i^2$, y sobre $W_B$, entradas $\beta_j$ y norma $a\sum\beta_j^2$. Para cualquier subespacio $W$ de dimensión $k$, $E\|P_Wy\|^2=\|P_WE(y)\|^2+E\|P_W\varepsilon\|^2=\|P_WE(y)\|^2+k\sigma^2$, porque $E\|P_W\varepsilon\|^2=\sigma^2\operatorname{tr}P_W=k\sigma^2$ y el término cruzado tiene media cero. Dividiendo por las dimensiones salen las tres esperanzas. Con normalidad, el teorema de Cochran ([Modelos lineales, cap. 3](https://aaramirez.github.io/mate-modelos-lineales/03-normal-en-rn-y-cochran.html)) da que $\|P_{W_T}y\|^2/\sigma^2\sim\chi^2_{a-1}(\lambda)$ y $\text{SCE}/\sigma^2\sim\chi^2_{(a-1)(b-1)}$ son independientes, como en el [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html), y su cociente es la F no central. $\blacksquare$

∎

**Ejemplo 4.6** (las harinas, sin bloques y con bloques). Las 12 alturas tienen totales por harina fuerza $43{,}81$, integral $38{,}04$ y panadera $39{,}28$; por horno, $34{,}71$, $31{,}10$, $28{,}91$ y $26{,}41$, y en total $G=121{,}13$. Si se ignora el horno y se analiza como un diseño completamente aleatorizado:

| Fuente | gl | SC | CM | F | p |
|---|---|---|---|---|---|
| Harina | 2 | 4,6126 | 2,3063 | 1,60 | 0,25 |
| Error | 9 | 12,9839 | 1,4427 |  |  |

Con el modelo de bloques:

| Fuente | gl | SC | CM | F | p |
|---|---|---|---|---|---|
| Harina | 2 | 4,6126 | 2,3063 | 23,06 | 0,0015 |
| Hornos | 3 | 12,3837 | 4,1279 | 41,27 | 0,0002 |
| Error | 6 | 0,6002 | 0,1000 |  |  |
| Total | 11 | 17,5965 |  |  |  |

La suma de cuadrados de la harina es la misma en las dos tablas: el diseño es balanceado y las columnas de harina son perpendiculares a las de horno. Lo que cambia es el error: los hornos se llevan $12{,}38$ de los $12{,}98$ que antes eran «ruido», y el CME baja de $1{,}4427$ a $0{,}1000$.

La F de los hornos, $41{,}27$, dice que bloquear valió la pena, pero no es una prueba del mismo tipo que la de las harinas: los hornos no se asignaron al azar, así que esa F describe cuánta variación quitó el bloqueo, no prueba una hipótesis sobre una causa. Para las harinas, las comparaciones de Tukey ([Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/06-comparaciones-multiples.html)) usan el CME de bloques con 6 grados de libertad: la diferencia mínima es $q_{3,6;0{,}05}\sqrt{\text{CME}/4}=4{,}339\cdot0{,}1581=0{,}686$. Fuerza supera a integral por $1{,}4425$ ($p=0{,}0016$) y a panadera por $1{,}1325$ ($p=0{,}0055$); panadera e integral difieren en $0{,}31$ ($p=0{,}40$). Sin bloques, la diferencia mínima habría sido $2{,}37$ cm y ningún par habría salido distinto.

*Diagrama: **Los perfiles por horno.** La altura de cada harina contra el horno, con una línea por harina. Las tres bajan del horno 1 al 4 casi en paralelo: el horno suma o resta lo mismo a las tres, como supone el modelo aditivo. La de fuerza va siempre arriba; integral y panadera se cruzan en el horno 1, una diferencia chica que el error explica.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-4))

*Diagrama: **La misma suma de cuadrados, repartida de dos maneras.** Dos barras de largo SCT = 17,60. Sin bloques, harina 4,61 y error 12,98 (9 gl). Con bloques, harina 4,61, hornos 12,38 (3 gl) y error 0,60 (6 gl). La harina no cambia; el error se encoge.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-5))

*Diagrama: **Dos F, dos decisiones.** Izquierda: la $F_{2,9}$ del análisis sin bloques, con el crítico 4,26 y la F observada 1,60, lejos de la región de rechazo. Derecha: la $F_{2,6}$ del análisis con bloques, con un crítico mayor, 5,14, porque se perdieron tres grados de libertad del error, y la F observada 23,06, muy a la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-6))

> **Laboratorio interactivo: Aumenta la diferencia entre hornos y mira cómo el diseño sin bloques pierde la diferencia de harinas y el de bloques la conserva**
>
> El laboratorio simula con semilla fija tres harinas en cuatro hornos. Mueve «Diferencia entre hornos» (multiplica los efectos de los hornos, que en la panadería van de +1,5 a −1,2 cm), «Diferencia entre harinas» y σ. La gráfica dibuja las alturas por harina con el color de su horno y, al lado, las dos F con sus críticos; la lectura da las dos tablas y sus valores p. «Los datos de la panadería» carga las 12 alturas del experimento. Lleva los hornos a cero y mira cuándo el diseño sin bloques le gana al de bloques, y por qué.
>
> Simulación: altura = 10 + harina + horno + ruido, con los efectos de la panadería (harina: fuerza +0,9, integral −0,6, panadera 0; horno: +1,5, +0,3, −0,6, −1,2) multiplicados por los deslizadores. Las líneas unen los panes del mismo horno: si son casi paralelas, el horno suma lo mismo a todas.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-lab-1

### Práctica (en la terminal): El mismo experimento, analizado sin bloques y con bloques, en R y en Python

Vas a analizar los datos de los hornos con `aov(altura ~ harina)` y con `aov(altura ~ harina + horno)`. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado; si no tienes `bloques.csv`, corre `python panaderia.py`, que escribe los doce archivos CSV (valores separados por comas):

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. En R. Si no lo tienes instalado, abre webR en el navegador (https://webr.r-wasm.org/latest/), sube `bloques.csv` con el panel de archivos y pega el guion en la consola. Con R instalado, guárdalo como `bloques_hornos.R` en la carpeta y córrelo con `Rscript bloques_hornos.R`.

```
d <- read.csv("bloques.csv")
d$harina <- factor(d$harina)
d$horno <- factor(d$horno)
sin <- aov(altura ~ harina, data = d)            # como si fuera completamente aleatorizado
con <- aov(altura ~ harina + horno, data = d)    # en bloques: los hornos salen del error
summary(sin)
summary(con)
TukeyHSD(con, "harina")
tab <- summary(con)[[1]]
rownames(tab) <- trimws(rownames(tab))
cmb <- tab["horno", "Mean Sq"]
cme <- tab["Residuals", "Mean Sq"]
s2 <- (3 * cmb + 4 * 2 * cme) / 11
cat("CM que habría tenido un completamente aleatorizado:", round(s2, 4), "\n")
cat("Eficiencia relativa:", round(s2 / cme, 2), "\n")
# Prueba de no aditividad de Tukey: un grado de libertad para el producto de los efectos
d$th <- ave(d$altura, d$harina) - mean(d$altura)
d$tb <- ave(d$altura, d$horno) - mean(d$altura)
summary(aov(altura ~ harina + horno + I(th * tb), data = d))
with(d, interaction.plot(horno, harina, altura, ylab = "altura (cm)"))
```

2. En Python, guarda este programa como `bloques_hornos.py` en la misma carpeta.

```
"""Tres harinas en cuatro hornos: el mismo análisis sin bloques y con bloques.

Uso: python bloques_hornos.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
import matplotlib.pyplot as plt
import statsmodels.formula.api as smf
from statsmodels.stats.anova import anova_lm
from panaderia import cargar

d = cargar("bloques")
print(d.pivot(index="horno", columns="harina", values="altura"))

sin = smf.ols("altura ~ C(harina)", data=d).fit()                 # como si fuera completamente aleatorizado
con = smf.ols("altura ~ C(harina) + C(horno)", data=d).fit()      # en bloques: los hornos salen del error
print(anova_lm(sin).round(4))
print(anova_lm(con).round(4))

tabla = anova_lm(con)
cmb, cme = tabla.loc["C(horno)", "mean_sq"], tabla.loc["Residual", "mean_sq"]
a, b = 3, 4
s2 = ((b - 1) * cmb + b * (a - 1) * cme) / (a * b - 1)
print(f"CM que habría tenido un completamente aleatorizado: {s2:.4f}")
print(f"Eficiencia relativa: {s2 / cme:.2f}")

# Prueba de no aditividad de Tukey: un grado de libertad para el producto de los efectos
d["th"] = d.groupby("harina")["altura"].transform("mean") - d["altura"].mean()
d["tb"] = d.groupby("horno")["altura"].transform("mean") - d["altura"].mean()
tukey = smf.ols("altura ~ C(harina) + C(horno) + I(th * tb)", data=d).fit()
print(anova_lm(tukey).round(4))

for h, g in d.groupby("harina"):
    g = g.sort_values("horno")
    plt.plot(g["horno"], g["altura"], "o-", label=h)
plt.xticks([1, 2, 3, 4])
plt.xlabel("horno")
plt.ylabel("altura (cm)")
plt.legend()
plt.title("Perfiles casi paralelos: los hornos suman, no multiplican")
plt.savefig("bloques_hornos.png", dpi=120)
plt.show()
```

3. Ejecútalo:

```
python bloques_hornos.py
```

**Qué observar:** sin bloques, la harina da $F=1{,}599$ con $p=0{,}255$ y el error tiene 9 grados de libertad y suma $12{,}98$. Con bloques, la misma suma de cuadrados de la harina, $4{,}613$, da $F=23{,}06$ con $p=0{,}0015$: los hornos se llevaron $12{,}38$ del error, que queda en $0{,}60$ con 6 grados de libertad. `TukeyHSD` separa la de fuerza de las otras dos ($p=0{,}0016$ y $0{,}0055$) y no separa integral de panadera ($p=0{,}40$). La eficiencia relativa sale $11{,}98$ y la prueba de Tukey da $F=0{,}267$ con $p=0{,}627$: no hay señales de interacción. Python y R escriben los mismos números; la gráfica muestra los perfiles casi paralelos.

## Eficiencia relativa frente al completamente aleatorizado

¿Cuánto ganó la panadería al bloquear? La respuesta natural compara las varianzas del error de los dos diseños con las mismas unidades.

**Definición 4.7** (eficiencia relativa). La **eficiencia relativa** (*relative efficiency*, ER) del diseño en bloques frente al completamente aleatorizado es el cociente $\text{ER}=\sigma^2_{\text{CA}}/\sigma^2_{\text{B}}$ de las varianzas del error de los dos diseños con las mismas unidades. Si $\text{ER}=k$, un diseño completamente aleatorizado necesitaría $k$ veces más réplicas para estimar las diferencias de tratamientos con la misma varianza.

El problema es que solo se corrió el diseño en bloques: $\sigma^2_{\text{B}}$ se estima con el CME, pero $\sigma^2_{\text{CA}}$ no se observó. Se estima con lo que habría medido el error si los hornos no salieran de él.

**Proposición 4.8** (el cuadrado medio que habría tenido el completamente aleatorizado). En el diseño completamente aleatorizado con las mismas $ab$ unidades, el error de cada unidad incluye el efecto de su bloque, y la varianza del error es la de $\beta_j+\varepsilon_{ij}$ entre las unidades, $\sigma^2_{\text{CA}}=\sigma^2+a\sum_j\beta_j^2/(ab-1)$. Un estimador insesgado de ella, calculado con la tabla del diseño en bloques, es

$$
s^2_{\text{CA}}=\frac{(b-1)\,\text{CM}_{\text{bloq}}+b(a-1)\,\text{CME}}{ab-1}.\tag{4.4}
$$

**Demostración · [Proposición 4.8](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#dde04-s2ca).** **La varianza de las unidades.** Sin tratamientos, la respuesta de la unidad $(i,j)$ es $\mu+\beta_j+\varepsilon_{ij}$. La varianza entre las $ab$ unidades, con divisor $ab-1$, es $\sum_{ij}(\beta_j+\varepsilon_{ij}-\bar\varepsilon_{\cdot\cdot})^2/(ab-1)$, porque $\sum_j\beta_j=0$. Su esperanza: el término $\sum_{ij}\beta_j^2=a\sum_j\beta_j^2$, el cruzado $2\sum_{ij}\beta_j(\varepsilon_{ij}-\bar\varepsilon_{\cdot\cdot})$ con media cero, y $E\sum_{ij}(\varepsilon_{ij}-\bar\varepsilon_{\cdot\cdot})^2=(ab-1)\sigma^2$. Dividiendo, $\sigma^2+a\sum\beta_j^2/(ab-1)$: eso es lo que el CME de un diseño completamente aleatorizado estimaría con estas unidades.

**El estimador.** Por [(4.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-ecm), $E[(b-1)\text{CM}_{\text{bloq}}]=(b-1)\sigma^2+a\sum\beta_j^2$ y $E[b(a-1)\text{CME}]=b(a-1)\sigma^2$. La suma tiene esperanza $(ab-1)\sigma^2+a\sum\beta_j^2$, porque $(b-1)+b(a-1)=ab-1$, y al dividir entre $ab-1$ queda $\sigma^2_{\text{CA}}$. $\blacksquare$

∎

La idea detrás de [(4.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-s2ca) es contar los grados de libertad: de los $ab-1$ que tiene la variación total sin tratamientos, $b-1$ son de bloques y los $b(a-1)$ restantes son de error, porque los $a-1$ de tratamientos se comportarían como error si los tratamientos no tuvieran efecto.

**Ejemplo 4.9** (la eficiencia de bloquear por horno). Con $\text{CM}_{\text{bloq}}=4{,}1279$ y $\text{CME}=0{,}1000$:

$$
s^2_{\text{CA}}=\frac{3\cdot4{,}1279+4\cdot2\cdot0{,}1000}{11}=\frac{13{,}184}{11}=1{,}1985,\qquad \text{ER}=\frac{1{,}1985}{0{,}1000}=11{,}98.
$$

Un diseño completamente aleatorizado en los cuatro hornos habría necesitado unas doce veces más panes, unos 48 por harina en lugar de 4, para comparar las harinas con la misma precisión. Fisher propuso corregir la cuenta por la información que se pierde con menos grados de libertad del error, multiplicando por $\frac{(f_B+1)(f_{CA}+3)}{(f_B+3)(f_{CA}+1)}$ con $f_B=6$ y $f_{CA}=9$: el factor es $0{,}933$ y la eficiencia corregida, $11{,}18$. Las dos dicen lo mismo: el horno era la mayor fuente de variación del experimento.

*Diagrama: **La eficiencia relativa.** Dos barras: el cuadrado medio que habría tenido un diseño completamente aleatorizado, 1,1985, y el CME del diseño en bloques, 0,1000. Su cociente, 11,98 (11,18 con la corrección de Fisher). Abajo, en puntos: 4 panes de una harina en bloques valen lo que unos 48 sin bloques.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-7))

> **Laboratorio interactivo: La eficiencia relativa paso a paso: con tus datos de hornos, mira la cuenta del cuadrado medio que habría tenido un diseño completamente aleatorizado**
>
> La tabla trae las 12 alturas de la panadería y se puede editar. Cambia valores (por ejemplo, haz que los cuatro hornos den lo mismo con «Hornos iguales») y mira la cuenta paso a paso: CM de bloques, CME, el numerador y el denominador de [(4.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-s2ca), la eficiencia relativa y su versión corregida. La gráfica compara los dos cuadrados medios y dibuja cuántos panes por harina necesitaría el diseño sin bloques. Busca datos donde la eficiencia salga menor que 1: ¿qué les pasa a los hornos?
>
> Escribe alturas con coma o con punto. «Hornos iguales» le quita a cada pan la media de su horno y le suma la media general: los hornos dejan de diferir y el error queda igual. «Hornos a la mitad» reduce a la mitad la diferencia entre hornos.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-lab-3

## Estimación de observaciones perdidas

A veces un pan se cae de la bandeja. Con un pan menos, el diseño deja de ser balanceado y la partición [(4.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-particion) ya no vale tal cual. Una salida clásica, de Yates (1933), es rellenar la celda vacía con el valor que menos estorba al análisis.

**Proposición 4.10** (la observación perdida). Si falta la observación del tratamiento $i$ en el bloque $j$, el valor $x$ que, puesto en esa celda, minimiza la SCE del modelo aditivo es

$$
x=\frac{aT+bB-G}{(a-1)(b-1)},\tag{4.5}
$$

donde $T$ es el total del tratamiento $i$, $B$ el del bloque $j$ y $G$ el total general, los tres **sin** la celda perdida.

**Demostración · [Proposición 4.10](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#dde04-perdida).** Con la celda rellena con $x$, por la partición, $\text{SCE}(x)=\sum\sum y^2-\sum_iy_{i\cdot}^2/b-\sum_jy_{\cdot j}^2/a+y_{\cdot\cdot}^2/(ab)$, donde el total del tratamiento $i$ es $T+x$, el del bloque $j$ es $B+x$, el general es $G+x$ y $\sum\sum y^2$ incluye $x^2$. Derivando,

$$
\frac{d\,\text{SCE}}{dx}=2x-\frac{2(T+x)}{b}-\frac{2(B+x)}{a}+\frac{2(G+x)}{ab}.
$$

Igualar a cero y multiplicar por $ab/2$ da $abx-a(T+x)-b(B+x)+G+x=0$, es decir, $x(ab-a-b+1)=aT+bB-G$, y $ab-a-b+1=(a-1)(b-1)$. La segunda derivada es $2(1-1/a)(1-1/b)>0$: es un mínimo. Además, el residuo de la celda rellena es cero, así que $x$ es también el valor que el modelo ajustado con las otras $ab-1$ observaciones predice para esa celda. $\blacksquare$

∎

**Ejemplo 4.11** (el pan de fuerza del horno 1). Supón que se perdió el pan de fuerza del horno 1 (en realidad midió 12,48). Sin él, $T=43{,}81-12{,}48=31{,}33$, $B=34{,}71-12{,}48=22{,}23$ y $G=121{,}13-12{,}48=108{,}65$. El numerador de [(4.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-perdida) es $3\cdot31{,}33+4\cdot22{,}23-108{,}65=74{,}26$, y

$$
x=\frac{74{,}26}{2\cdot3}=12{,}3767,
$$

a 0,10 cm del valor real. Con la celda rellena, la tabla da SCE $0{,}5948$, pero con $6-1=5$ grados de libertad: el valor inventado no aporta información. La SC de la harina sale $4{,}4370$, un poco inflada; el sesgo es $[B-(a-1)x]^2/(a(a-1))=(22{,}23-24{,}753)^2/6=1{,}0612$, y la SC corregida, $3{,}3758$, coincide con la que da el modelo lineal sin la celda, con los hornos primero. La F exacta es $(3{,}3758/2)/0{,}1190=14{,}19$ con 2 y 5 grados de libertad, $p=0{,}0087$.

Hoy el atajo de Yates se usa menos, porque cualquier programa ajusta el modelo lineal con la celda faltante y da las sumas de cuadrados ajustadas sin inventar nada. Pero la fórmula sigue diciendo algo útil: el valor que «falta» es el que el modelo aditivo predice, y por eso el método solo es válido si la observación se perdió por una causa ajena al tratamiento.

*Diagrama: **El pan perdido.** A la izquierda, la tabla de hornos por harina con la celda del horno 1 y la de fuerza vacía, los totales sin ella y la cuenta de [(4.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-perdida). A la derecha, la SCE como función del valor que se ponga en la celda: una parábola con mínimo en 12,3767, muy cerca del valor real, 12,48.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-8))

*Diagrama: **Qué hacer si falta una observación.** Primero, por qué falta: si la causa es el tratamiento (el pan integral se desarmó por la harina), no es una pérdida al azar y hay que estudiar la causa. Si es ajena (se cayó la bandeja), estimar el valor con la fórmula, iterando si faltan varios; hacer la tabla con un grado de libertad menos en el error; corregir el sesgo de la SC de tratamientos o ajustar el modelo lineal, y comparar medias sabiendo que las del tratamiento afectado son menos precisas.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-9))

> **Laboratorio interactivo: Borra un pan y mira cómo se estima su valor para que el análisis siga balanceado**
>
> Haz clic en cualquiera de las 12 celdas para «perder» ese pan. El laboratorio calcula $T$, $B$ y $G$ sin él, el valor estimado con [(4.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-perdida) y lo compara con el real. La gráfica dibuja la SCE como función del valor puesto en la celda, con el mínimo y el valor real, y la lectura da la tabla con el error de 5 grados de libertad, el sesgo de la SC de harina y la F corregida. Antes de hacer clic en «Revelar», apuesta con el deslizador qué valor estimará la fórmula.
>
> Mueve la apuesta hasta que la línea de la harina del pan perdido quede «paralela» a las otras: eso es lo que hace la fórmula. Luego pulsa «Revelar».
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-lab-2

## La prueba de no aditividad de Tukey

El modelo [(4.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-modelo) supone que el horno suma lo mismo a todas las harinas. Pero puede pasar que el horno caliente **agrande** las diferencias: que la de fuerza crezca más que la integral cuando hay más calor. Entonces el efecto es multiplicativo y aparece una interacción horno × harina. Con un pan por celda no hay grados de libertad para la interacción completa: los $(a-1)(b-1)$ del error son justamente los de la interacción. Tukey (1949) encontró la manera de probar una interacción de forma particular con **un solo grado de libertad**.

**Definición 4.12** (prueba de no aditividad de Tukey). Se considera el modelo $y_{ij}=\mu+\tau_i+\beta_j+\gamma\tau_i\beta_j+\varepsilon_{ij}$, en el que la interacción es proporcional al producto de los efectos. La **suma de cuadrados de no aditividad** (*sum of squares for nonadditivity*) es

$$
\text{SC}_N=\frac{\Bigl(\sum_i\sum_jy_{ij}\,t_i\,c_j\Bigr)^2}{\sum_it_i^2\,\sum_jc_j^2},\tag{4.6}
$$

con $t_i=\bar y_{i\cdot}-\bar y_{\cdot\cdot}$ y $c_j=\bar y_{\cdot j}-\bar y_{\cdot\cdot}$, y la prueba compara $F=\text{SC}_N/[(\text{SCE}-\text{SC}_N)/((a-1)(b-1)-1)]$ con $F_{1,(a-1)(b-1)-1}$.

La construcción es una regresión de los residuos sobre una sola variable nueva, el producto $w_{ij}=t_ic_j$. Esa variable es perpendicular a todo el modelo aditivo, porque suma cero por filas y por columnas; por eso $\sum y_{ij}w_{ij}=\sum e_{ij}w_{ij}$, el coeficiente de la regresión de los residuos sobre $w$ es $\hat\gamma=\sum e_{ij}w_{ij}/\sum w_{ij}^2$, y la suma de cuadrados que explica es $\hat\gamma^2\sum w_{ij}^2$, que es [(4.6)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-scn).

**Proposición 4.13** (la prueba de Tukey es exacta). Bajo el modelo aditivo con errores normales, $\text{SC}_N/\sigma^2\sim\chi^2_1$ y $(\text{SCE}-\text{SC}_N)/\sigma^2\sim\chi^2_{(a-1)(b-1)-1}$ son independientes, así que la F de la definición tiene distribución $F_{1,(a-1)(b-1)-1}$.

**Demostración · [Proposición 4.13](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#dde04-tukeyF).** La idea es que la variable $w$ depende de los datos, pero solo a través de las medias de fila y de columna, que son independientes de los residuos. En la notación de la demostración de [Teorema 4.5](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#dde04-f), $t$ es $P_{W_T}y$ y $c$ es $P_{W_B}y$, y el residuo es $e=P_{V^\perp}y=P_{V^\perp}\varepsilon$ bajo el modelo aditivo. Como $W_T$, $W_B$ y $V^\perp$ son perpendiculares y $y$ es normal, $e$ es independiente de $(t,c)$. Condiciona en $(t,c)$ con $w\neq0$: el vector $w$ queda fijo y está en $V^\perp$, porque suma cero por filas y por columnas. Toma una base ortonormal de $V^\perp$ cuyo primer vector sea $w/\|w\|$. En esa base, las coordenadas de $e/\sigma$ son normales estándar independientes (siguen siéndolo condicionadas, porque $e$ no depende de $(t,c)$); el cuadrado de la primera es $\text{SC}_N/\sigma^2\sim\chi^2_1$ y la suma de los cuadrados de las otras $(a-1)(b-1)-1$ es $(\text{SCE}-\text{SC}_N)/\sigma^2$. Esas leyes condicionales no dependen de $(t,c)$, así que también son las incondicionales, y la independencia se mantiene. $\blacksquare$

∎

**Ejemplo 4.14** (los hornos suman). Con los datos de la panadería, $\text{SC}_N=0{,}0305$, de la SCE de $0{,}6002$. Queda $0{,}5697$ con 5 grados de libertad y $F=0{,}0305/(0{,}5697/5)=0{,}267$ con 1 y 5 grados de libertad, $p=0{,}63$. No hay señales de interacción multiplicativa: el supuesto aditivo se sostiene, como sugerían los perfiles paralelos.

Si la prueba rechaza, Tukey mismo sugirió el remedio: el exponente $1-\hat\gamma\bar y_{\cdot\cdot}$ indica una potencia de la respuesta que vuelve aditivo el modelo; con efectos multiplicativos, suele bastar el logaritmo. Las transformaciones de Box-Cox ([Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/07-diagnostico.html)) generalizan la idea. Si la interacción es real e interesa, el experimento necesita más de un pan por celda y pasa a ser un factorial ([cap. 7](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html)).

*Diagrama: **Residuos contra ajustados, con y sin interacción.** Izquierda, los datos de los hornos: los residuos se reparten sin forma alrededor de cero y la prueba de Tukey da $p=0{,}63$. Derecha, datos simulados en que el horno caliente agranda las diferencias entre harinas: los residuos dibujan una U, altos en los extremos y bajos en el medio, y la prueba de Tukey lo detecta con un valor p minúsculo.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-diagrama-10))

> **Laboratorio interactivo: No aditividad de Tukey: introduce una interacción multiplicativa horno × harina y mira cómo los residuos contra los ajustados se curvan y la prueba lo detecta**
>
> El laboratorio parte de los efectos de harina y de horno de la panadería y simula con semilla fija $y_{ij}=10+\tau_i+\beta_j+\gamma\tau_i\beta_j+\varepsilon_{ij}$. Mueve γ (la fuerza de la interacción) y σ. La gráfica dibuja los residuos del modelo aditivo contra los valores ajustados, con la curva que predice la interacción; la lectura da $\text{SC}_N$, la F, su valor p y $\hat\gamma$. La curva punteada es la parábola que mejor sigue a los residuos. Busca el γ más chico que la prueba detecta con σ = 0,3 y compáralo con el que detecta con σ = 0,1: con un pan por celda, la prueba solo ve interacciones grandes frente al ruido.
>
> Simulación: altura = 10 + τᵢ + βⱼ + γ·τᵢ·βⱼ + ruido, con los efectos estimados de la panadería (harina: fuerza +0,86, integral −0,58, panadera −0,27; horno: +1,48, +0,27, −0,46, −1,29). Con γ > 0 el horno caliente agranda las diferencias entre harinas; con γ < 0 las achica.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#04-lab-4

## Ventajas y desventajas

**Ventajas.** Quita del error una fuente de variación conocida, y con ella la precisión puede multiplicarse, como el 11,98 de los hornos. Es **simple de analizar**, con una tabla de tres filas, y **flexible**: admite cualquier número de tratamientos y de bloques, siempre que el bloque tenga lugar para todos. Permite **ampliar el alcance** de las conclusiones: si la harina de fuerza gana en los cuatro hornos, la conclusión vale para hornos que calientan distinto, no solo para uno.

**Desventajas.** Cada bloque **cuesta $b-1$ grados de libertad** del error; si los bloques no difieren, se pierden sin ganar nada y la prueba queda con menos potencia que la del diseño completamente aleatorizado. Exige que **el bloque tenga lugar para todos los tratamientos**: con siete recetas y hornos de tres bandejas no alcanza, y se pasa a los bloques incompletos del [cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html). Supone **aditividad**: si el bloque interactúa con el tratamiento, el CME mezcla esa interacción con el error. Y una observación perdida rompe el balance, aunque se repara con [(4.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-perdida).

> **En la práctica.** **Bloques en el campo, en la clínica y en la nube.** Los ensayos de variedades agrícolas, desde Rothamsted hasta los programas de mejoramiento de hoy, se siembran en bloques: cada bloque es un pedazo de terreno parejo con una parcela de cada variedad, y `agricolae::design.rcbd` de R arma el plan. En los ensayos clínicos, la **aleatorización estratificada** (*stratified randomization*) por centro o por gravedad es un diseño en bloques, y el diseño de pares (cada paciente con su control, o el ojo izquierdo contra el derecho) es el caso $a=2$, cuyo análisis es la prueba $t$ pareada. En la computación, comparar algoritmos en el mismo conjunto de máquinas o de datos es bloquear por máquina o por conjunto, y las plataformas de pruebas A/B estratifican por país o por dispositivo por la misma razón. En `statsmodels`, el análisis es `ols("altura ~ C(harina) + C(horno)")` con `anova_lm`; en R, `aov(altura ~ harina + horno)`.

## Ejercicios

**Ejercicio 4.1** ★☆☆. ¿Cuántas aleatorizaciones posibles tiene un diseño en bloques completos con 4 tratamientos y 5 bloques? ¿Y uno completamente aleatorizado con las mismas 20 unidades y 5 réplicas por tratamiento?

**Pista.** En bloques, $(a!)^b$; completamente aleatorizado, $N!/(r!)^a$.

**Solución.** $(4!)^5=24^5=7\,962\,624$ en bloques y $20!/(5!)^4=11\,732\,745\,024$ completamente aleatorizado: la restricción deja unas 1500 veces menos asignaciones.

**Ejercicio 4.2** ★☆☆. Con los totales por horno ($34{,}71$; $31{,}10$; $28{,}91$; $26{,}41$) y $G=121{,}13$, calcula la SC de los hornos.

**Pista.** $\text{SC}_{\text{bloq}}=\sum_jy_{\cdot j}^2/a-G^2/(ab)$.

**Solución.** $(34{,}71^2+31{,}10^2+28{,}91^2+26{,}41^2)/3-121{,}13^2/12=1235{,}09-1222{,}71=12{,}384$, con 3 grados de libertad.

**Ejercicio 4.3** ★★☆. Supón que se perdió el pan integral del horno 4 (real: 8,06). Estima su valor con [(4.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-perdida).

**Pista.** $T$ es el total de la integral sin ese pan, $B$ el del horno 4 sin él y $G=121{,}13-8{,}06$.

**Solución.** $T=38{,}04-8{,}06=29{,}98$, $B=26{,}41-8{,}06=18{,}35$ y $G=113{,}07$. Entonces $x=(3\cdot29{,}98+4\cdot18{,}35-113{,}07)/6=(89{,}94+73{,}40-113{,}07)/6=50{,}27/6=8{,}378$, a 0,32 cm del real.

**Ejercicio 4.4** ★★☆. Calcula la eficiencia relativa si los hornos no difirieran nada: $\text{CM}_{\text{bloq}}=\text{CME}$. ¿Y si $\text{CM}_{\text{bloq}}$ fuera menor que el CME?

**Pista.** Sustituye en [(4.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html#eq:dde04-s2ca).

**Solución.** Con $\text{CM}_{\text{bloq}}=\text{CME}$, $s^2_{\text{CA}}=[(b-1)+b(a-1)]\text{CME}/(ab-1)=\text{CME}$ y $\text{ER}=1$; con la corrección de Fisher, menos de 1, porque el diseño en bloques gastó grados de libertad. Si $\text{CM}_{\text{bloq}}<\text{CME}$, $\text{ER}<1$: bloquear empeoró la precisión.

**Ejercicio 4.5** ★★☆. Demuestra que con $a=2$ tratamientos la F de tratamientos del diseño en bloques es el cuadrado de la $t$ pareada $t=\bar d/(s_d/\sqrt b)$, con $d_j=y_{1j}-y_{2j}$.

**Pista.** Con dos tratamientos, $t_1=-t_2=\bar d/2$ y el residuo de la celda $(1,j)$ es $(d_j-\bar d)/2$.

**Solución.** $\text{SC}_{\text{trat}}=b(\bar d^2/4+\bar d^2/4)=b\bar d^2/2$ con 1 gl. Los residuos son $\pm(d_j-\bar d)/2$, así que $\text{SCE}=2\sum_j(d_j-\bar d)^2/4=(b-1)s_d^2/2$ con $b-1$ gl y $\text{CME}=s_d^2/2$. Entonces $F=(b\bar d^2/2)/(s_d^2/2)=b\bar d^2/s_d^2=t^2$.

**Ejercicio 4.6** ★★★. Demuestra que la varianza de $\hat\tau_i-\hat\tau_k$ en el diseño en bloques es $2\sigma^2/b$ y que no depende de los efectos de bloque.

**Pista.** $\hat\tau_i-\hat\tau_k=\bar y_{i\cdot}-\bar y_{k\cdot}=\frac1b\sum_j(y_{ij}-y_{kj})$.

**Solución.** $y_{ij}-y_{kj}=\tau_i-\tau_k+\varepsilon_{ij}-\varepsilon_{kj}$: el $\beta_j$ se cancela dentro de cada bloque. Los $b$ términos son independientes con varianza $2\sigma^2$, así que el promedio tiene varianza $2\sigma^2/b$. Esa es la razón del bloqueo: la diferencia de tratamientos solo ve el error dentro del bloque.

**Ejercicio 4.7** ★★★. Demuestra que en la prueba de Tukey $\sum_i\sum_jy_{ij}t_ic_j=\sum_i\sum_je_{ij}t_ic_j$ y que la variable $w_{ij}=t_ic_j$ es perpendicular a las columnas del modelo aditivo.

**Pista.** Escribe $y_{ij}=\bar y_{\cdot\cdot}+t_i+c_j+e_{ij}$ y usa que $\sum_it_i=\sum_jc_j=0$.

**Solución.** $\sum_{ij}w_{ij}=(\sum t_i)(\sum c_j)=0$; $\sum_jw_{ij}=t_i\sum_jc_j=0$ para cada fila, y $\sum_iw_{ij}=0$ para cada columna: $w$ es perpendicular a $\mathbf 1$, a las indicadoras de fila y a las de columna. Entonces $\sum y_{ij}w_{ij}=\bar y_{\cdot\cdot}\sum w_{ij}+\sum t_iw_{ij}+\sum c_jw_{ij}+\sum e_{ij}w_{ij}$, y los tres primeros son cero porque $t_i$ es constante por fila y $c_j$ por columna.

**Ejercicio 4.8** ★★★. Con las medias por harina (fuerza $10{,}9525$, integral $9{,}51$, panadera $9{,}82$) y CME $0{,}1000$ con 6 gl, construye un intervalo del 95 % para $\tau_{\text{fuerza}}-\tau_{\text{panadera}}$ con la $t$ (sin ajuste por comparaciones múltiples). Compara su ancho con el que daría el análisis sin bloques.

**Pista.** $t_{6;0{,}025}=2{,}447$ y $t_{9;0{,}025}=2{,}262$; la varianza de la diferencia es $2\,\text{CME}/b$.

**Solución.** Con bloques: $1{,}1325\pm2{,}447\sqrt{2\cdot0{,}1000/4}=1{,}1325\pm0{,}547$, es decir, $(0{,}585;\ 1{,}680)$. Sin bloques: $1{,}1325\pm2{,}262\sqrt{2\cdot1{,}4427/4}=1{,}1325\pm1{,}921$, que incluye el cero. El intervalo con bloques es 3,5 veces más angosto.

## Con la IA

### Prompt para la IA: ¿Bloqueo o no bloqueo?

```
Te voy a describir un experimento que quiero hacer: qué comparo, con qué unidades y qué sé de ellas (de qué lote vienen, en qué día o en qué máquina se procesan). Ayúdame a decidir si conviene bloquear y por qué variable, cuántos grados de libertad del error me costaría y qué eficiencia relativa haría falta para que valga la pena. Si hay dos fuentes de variación o el bloque no tiene lugar para todos los tratamientos, dímelo.
```

### Prompt para la IA: Revisa mi demostración de la observación perdida

```
Te voy a pasar mi deducción de la fórmula x = (aT + bB − G)/((a − 1)(b − 1)) minimizando la suma de cuadrados del error. Revisa cómo escribí la SCE en función de x, la derivada y por qué es un mínimo. Señala el primer error sin darme la deducción completa.
```

## La idea clave

Cuando una fuente de variación conocida, como el horno, separa a las unidades, se las agrupa en bloques con una unidad por tratamiento y se sortea dentro de cada bloque. El modelo aditivo parte la variación en tratamientos, bloques y error, y la diferencia entre dos tratamientos solo ve el error de dentro del bloque, porque el efecto del bloque se cancela. Con los hornos, la misma suma de cuadrados de la harina pasó de una F de 1,60 a una de 23,06, y la eficiencia relativa dice que un diseño sin bloques habría necesitado unas doce veces más panes. El precio es perder grados de libertad y suponer que el bloque suma sin multiplicar, algo que la prueba de Tukey comprueba con un grado de libertad; un pan perdido se repara con el valor que el modelo predice. **Bloquear es comparar dentro de grupos parecidos: la variación entre bloques sale del error.**

## Pruébate

### Pruébate

- **¿Qué significa que el bloque sea completo?**
  Respuesta: Que tiene una unidad para cada tratamiento, así que todos los tratamientos aparecen en todos los bloques.
- **¿Por qué se aleatoriza dentro de cada bloque si el bloque ya está controlado?**
  Respuesta: Porque dentro del bloque quedan diferencias desconocidas (la bandeja de arriba y la de abajo), y el sorteo evita que favorezcan siempre al mismo tratamiento.
- **¿Por qué la SC de la harina es la misma con bloques y sin bloques?**
  Respuesta: Porque el diseño es balanceado y las columnas de tratamientos son perpendiculares a las de bloques: lo único que cambia es el error.
- **¿Qué mide una eficiencia relativa de 12?**
  Respuesta: Que un diseño completamente aleatorizado necesitaría unas doce veces más réplicas para la misma precisión en las comparaciones de tratamientos.
- **¿Cuántos grados de libertad pierde el error por cada observación perdida que se estima?**
  Respuesta: Uno.
- **¿Qué tipo de interacción prueba la prueba de Tukey?**
  Respuesta: Una proporcional al producto de los efectos de tratamiento y de bloque, $\gamma\tau_i\beta_j$, con un solo grado de libertad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un experimento de uniformidad y cómo lo usaban en Rothamsted para decidir la forma y el tamaño de los bloques?
   Pista: busca «uniformity trial field plot technique».
2. ¿Qué son los bloques aleatorios y cuándo conviene tratar el efecto del bloque como aleatorio?
   Pista: busca «random block effects mixed model RCBD».
3. ¿Qué es la prueba de Friedman y qué supone en lugar de la normalidad?
   Pista: busca «Friedman test randomized block».
4. ¿Cómo se manejan varias observaciones perdidas con el algoritmo EM (*expectation-maximization*) o con modelos mixtos?
   Pista: busca «missing values randomized block design EM algorithm».
5. ¿Qué es la aleatorización por minimización en los ensayos clínicos y en qué se diferencia de la estratificada?
   Pista: busca «minimization randomization clinical trials Pocock Simon».

## Para saber más

### Para saber más

- [Randomized block design](https://en.wikipedia.org/wiki/Randomized_block_design) · el diseño en bloques al azar, en inglés
- [Blocking (statistics)](https://en.wikipedia.org/wiki/Blocking_%28statistics%29) · el principio de bloquear y sus ejemplos, en inglés
- [Randomized block designs (NIST, el instituto de normas de Estados Unidos)](https://www.itl.nist.gov/div898/handbook/pri/section3/pri332.htm) · el manual de estadística de ingeniería del NIST, en inglés
- [Tukey's test of additivity](https://en.wikipedia.org/wiki/Tukey%27s_test_of_additivity) · la prueba de un grado de libertad, en inglés
- [aov en R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/aov.html) · el análisis de la varianza en R, en inglés
- [anova_lm en statsmodels](https://www.statsmodels.org/stable/generated/statsmodels.stats.anova.anova_lm.html) · tablas del análisis de la varianza en Python, en inglés
