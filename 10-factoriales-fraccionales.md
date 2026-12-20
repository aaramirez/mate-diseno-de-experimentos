---
titulo: "Diseños factoriales fraccionales"
curso: "Diseño de experimentos"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diseños factoriales fraccionales

*Siete factores de dos niveles son 128 recetas. La panadería tiene presupuesto para ocho panes. Si de los 127 efectos solo importan unos pocos, ocho panes bien elegidos bastan para encontrarlos: es el principio de esparcidad. El precio es que cada contraste estima una suma de efectos, sus alias, que se leen de la relación definidora; la resolución dice cuáles se mezclan con cuáles. Este capítulo arma la fracción de la panadería con cuatro generadores, descubre que una levadura que parecía importar era una interacción disfrazada, la desenmascara con el plegado y termina en los diseños de Plackett-Burman.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 9](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html) partió un factorial en bloques y mostró que cada bloque, mirado solo, es una fracción en la que unos efectos no se distinguen de otros. Este capítulo corre una sola fracción a propósito. Usa las columnas de signos y los contrastes del [cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html), el grupo de efectos sobre GF(2) del cap. 9 y el gráfico normal de Daniel del cap. 8 para analizar sin réplicas.

## El principio de esparcidad de efectos: pocas cosas importan

> **Imagínalo así.** Un mecánico tiene un auto que no arranca y veinte piezas sospechosas. No desarma las veinte una por una ni prueba todas las combinaciones: sabe que casi siempre la culpa es de una o dos piezas, rara vez de una combinación rara de cinco. Con unas pocas pruebas bien pensadas, que cambian varias piezas a la vez, descarta la mayoría. Si una prueba deja dos sospechosas empatadas, hace una prueba más para separarlas.

La panadería quiere estudiar siete factores a la vez: harina (A), levadura (B), temperatura (C), fermentación (D), sal (E), azúcar (F) e hidratación (G). El factorial completo es 2⁷ = 128 recetas, y con ellas se estiman 127 efectos: 7 principales, 21 interacciones dobles, 35 triples y así hasta la de siete factores. Casi ninguno de esos efectos importa. Tres principios empíricos, con los nombres que les dieron Box y Meyer (1986) y Hamada y Wu (1992), ordenan la intuición:

- **Esparcidad de efectos** (*effect sparsity*): en un proceso con muchos factores, solo unos pocos efectos son grandes.
- **Jerarquía** (*hierarchy*): los efectos principales suelen ser mayores que las interacciones dobles, y estas que las triples.
- **Herencia** (*heredity*): una interacción importante suele tener activos al menos uno de sus factores, y casi siempre los dos.

Si se cumplen, las interacciones de tres o más factores se pueden suponer nulas, y no hace falta pagar por estimarlas. Un **factorial fraccional** (*fractional factorial design*) corre solo una parte del 2ᵏ, elegida para que los efectos que importan se puedan leer.

*Diagrama: **Muchos efectos, pocos activos.** Barras con el número de efectos de cada orden en un 2⁷: 7 principales, 21 dobles, 35 triples, 35 de cuatro factores, 21 de cinco, 7 de seis y 1 de siete. Debajo, en verde, los activos en la panadería ficticia: tres principales (A, D y G) y una doble (AD). Al costado, los tres principios: esparcidad, jerarquía y herencia.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-1))

**Observación 10.1** (La panadería). El experimento **fraccion** tiene ocho panes, las corridas 1 a 8, con los siete factores en dos niveles: harina panadera o de fuerza, levadura 15 o 25 g/kg, temperatura 180 o 220 °C, fermentación 60 o 90 minutos, sal 1,5 o 2,5 %, azúcar 2 o 6 % e hidratación 60 o 70 %. Después se corrieron otros ocho, las corridas 9 a 16, con todos los niveles al revés: el plegado de la última sección. Los datos son ficticios; los efectos verdaderos son A, D, G y la interacción AD, y el lector, como la panadería, no lo sabe hasta el final.

## Construcción de fracciones 2ⁿ⁻ᵖ con generadores

Una fracción $2^{k-p}$ tiene $2^{k-p}$ corridas para $k$ factores. Se construye en dos pasos. Primero se escribe el factorial completo en $k-p$ factores **base**: con ocho corridas, el 2³ en A, B y C. Después, cada uno de los $p$ factores restantes recibe como columna el producto de algunas columnas base; esas igualdades son los **generadores** (*generators*). La panadería usó

$$
x_D=x_Ax_B,\qquad x_E=x_Ax_C,\qquad x_F=x_Bx_C,\qquad x_G=x_Ax_Bx_C,\tag{10.1}
$$

casilla por casilla. Con siete factores en ocho corridas se usan todas las columnas de interacción del 2³ base: la fracción es **saturada** (*saturated*), sin grados de libertad sobrantes. Es la $2^{7-4}$: un dieciseisavo del factorial.

*Diagrama: **La tabla de signos de la fracción 2⁷⁻⁴.** Ocho corridas. A, B y C forman un 2³ completo (la base, en gris); D, E, F y G, en azul, son los productos AB, AC, BC y ABC. A la derecha, las alturas de la panadería: 9,00; 10,26; 9,13; 11,35; 10,16; 9,33; 8,72 y 11,88.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-2))

Cada generador es una igualdad entre columnas, y se puede escribir como una palabra: si $x_D=x_Ax_B$, multiplicando por $x_D$ y usando $x_D^2=1$ queda $x_Ax_Bx_D=1$ en todas las corridas, es decir, la columna de la interacción ABD es constante igual a $+1$. Se escribe $I=ABD$, porque esa columna no distingue nada: en la fracción, ABD se comporta como la media. Así, los cuatro generadores son las palabras $ABD$, $ACE$, $BCF$ y $ABCG$.

La elección no es única: se podría haber usado $x_D=-x_Ax_B$ (la otra mitad de las corridas, $I=-ABD$) o $x_G=x_Ax_B$. Cada elección da una fracción con otros alias, y la próxima sección dice cómo leerlos.

## La relación definidora y la estructura de alias

**Definición 10.2** (relación definidora y alias). En una fracción de un 2ᵏ, una **palabra** (*word*) es un efecto cuya columna de signos es constante, $x_W\equiv s_W\in\{-1,+1\}$, en todas las corridas. El conjunto de las palabras, con el neutro $I$, es la **relación definidora** (*defining relation*), y se escribe $I=s_1W_1=s_2W_2=\cdots$. Dos efectos $V$ y $U$ son **alias** (*aliases*) si sus columnas son iguales o opuestas en la fracción.

**Teorema 10.3** (la estructura de alias). Sea $\mathcal F$ una fracción $2^{k-p}$ con generadores independientes $s_1W_1,\dots,s_pW_p$ (las corridas son las $x$ con $x_{W_j}=s_j$ para todo $j$). Entonces:

1. La relación definidora es el subgrupo $\mathcal D$ generado por $W_1,\dots,W_p$, con $2^p$ elementos, y los signos se multiplican: $s_{UW}=s_Us_W$.
2. Para todo efecto $V$ y toda palabra $W\in\mathcal D$, $x_{VW}=s_Wx_V$ en $\mathcal F$: los alias de $V$ son los $VW$, y los $2^k$ efectos se reparten en $2^{k-p}$ clases de $2^p$ alias cada una (los cosets de $\mathcal D$).
3. Con el modelo $y=\mu+\tfrac12\sum_UE_Ux_U+\varepsilon$ y $V\notin\mathcal D$, el contraste $l_V=\frac{1}{2^{k-p-1}}\sum_{\mathcal F}x_Vy$ cumple

$$
E\,l_V=\sum_{W\in\mathcal D}s_W\,E_{VW}.\tag{10.2}
$$

La idea: las palabras son los efectos cuya forma lineal $L_W$ es constante en la fracción, y eso, como en el cap. 9, ocurre exactamente en el subgrupo generado; multiplicar una columna por una constante solo le cambia el signo.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#dde10-teo-alias).** **1.** Si $U,W\in\mathcal D$, en la fracción $x_{UW}=x_Ux_W=s_Us_W$ es constante: los productos de palabras son palabras, con el signo producto. Recíprocamente, sea $U$ un efecto fuera del subgrupo generado por $W_1,\dots,W_p$. Con la notación del [cap. 9](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html), los vectores de exponentes de $W_1,\dots,W_p,U$ son independientes sobre GF(2), y la aplicación $x\mapsto(L_{W_1},\dots,L_{W_p},L_U)$ es sobreyectiva con fibras de $2^{k-p-1}$ elementos. La fracción fija las $p$ primeras coordenadas; dentro de ella, $L_U$ vale 0 en $2^{k-p-1}$ corridas y 1 en otras tantas, y $x_U$ no es constante. Entonces las palabras son exactamente el subgrupo generado, que tiene $2^p$ elementos porque los generadores son independientes.

**2.** Por el cap. 9, $x_{VW}=x_Vx_W$ casilla por casilla, y en la fracción $x_W=s_W$. Los alias de $V$ forman el coset $V\mathcal D$; los cosets de un subgrupo de $2^p$ elementos en un grupo de $2^k$ son $2^{k-p}$ y lo parten.

**3.** Sea $N=2^{k-p}$. Para un efecto $T$, $\sum_{\mathcal F}x_T=Ns_T$ si $T\in\mathcal D$ y $0$ si no, por el argumento del punto 1 (fuera de $\mathcal D$, la columna es mitad $+$ y mitad $-$). Entonces

$$
E\,l_V=\frac2N\Bigl(\mu\sum_{\mathcal F}x_V+\tfrac12\sum_UE_U\sum_{\mathcal F}x_Vx_U\Bigr)=\frac2N\cdot\tfrac12\sum_{U:\,VU\in\mathcal D}E_U\,Ns_{VU}=\sum_{W\in\mathcal D}s_WE_{VW},
$$

donde el primer término se anula porque $V\notin\mathcal D$, y en el último paso se escribió $U=VW$ con $W=VU$ (cada efecto es su propio inverso). $\blacksquare$

∎

Para la panadería, $\mathcal D$ tiene $2^4=16$ elementos: $I$, los cuatro generadores y todos sus productos. Siete palabras tienen tres letras ($ABD$, $ACE$, $AFG$, $BCF$, $BEG$, $CDG$ y $DEF$), siete tienen cuatro y una tiene siete, $ABCDEFG$. Todos los signos son $+$, porque los generadores lo son. Las siete palabras de tres letras tienen una forma conocida: cada par de factores aparece en exactamente una de ellas, y cada factor en tres. Son las rectas del **plano de Fano** del [cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html), el diseño balanceado con $v=b=7$, $k=3$ y $\lambda=1$.

*Diagrama: **La relación definidora es el plano de Fano.** Los siete factores son los puntos del plano de Fano: A, B y C en los vértices de un triángulo, D, E y F en los puntos medios de los lados y G en el centro. Sus siete rectas (los tres lados, las tres medianas y el círculo inscrito) son las siete palabras de tres letras. A la derecha, la relación definidora completa: las siete rectas, las siete palabras de cuatro letras, que son sus complementos, y $ABCDEFG$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-3))

Por el punto 2 del teorema, los alias de A son $A\cdot ABD=BD$, $A\cdot ACE=CE$, $A\cdot AFG=FG$ y doce efectos más de tres o más letras. Ignorando las interacciones de tres o más factores, como sugiere la jerarquía, cada contraste estima un efecto principal más tres interacciones dobles. Por [(10.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#eq:dde10-alias), con los datos:

**Ejemplo 10.4** (lo que estima cada contraste de la panadería)

| contraste | estima | valor |
|---|---|---|
| $l_A$ | A + BD + CE + FG | 1,4525 |
| $l_B$ | B + AD + CF + EG | 0,5825 |
| $l_C$ | C + AE + BF + DG | 0,0875 |
| $l_D$ | D + AB + CG + EF | 1,2375 |
| $l_E$ | E + AC + BG + DF | −0,2875 |
| $l_F$ | F + AG + BC + DE | −0,0275 |
| $l_G$ | G + AF + BE + CD | 0,7575 |

Cuatro contrastes se destacan: A, D, G y B. Una lectura ingenua diría que importan la harina, la fermentación, la hidratación y la levadura. Pero el contraste de B estima $B+AD+CF+EG$, y A y D están activos: por herencia, AD es una sospechosa seria. Con ocho panes no hay forma de saberlo.

*Diagrama: **La tabla de alias de la panadería.** Siete filas, una por contraste, con la suma que estima (el efecto principal y sus tres alias dobles) y su valor con los datos. La fila de B, resaltada: su 0,5825 no es de la levadura sino de la interacción harina × fermentación, AD.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-4))

## Resolución III, IV y V: qué se puede separar

**Definición 10.5** (resolución). La **resolución** (*resolution*) de una fracción es el largo de la palabra más corta de su relación definidora (sin contar $I$). Se escribe en números romanos como subíndice: la panadería corrió una $2^{7-4}_{\text{III}}$.

**Proposición 10.6** (qué separa cada resolución). En una fracción de resolución $R$, un efecto de $p$ factores no tiene como alias ningún efecto de $q$ factores con $p+q<R$. En particular:

- **III**: los efectos principales no son alias entre sí, pero sí de interacciones dobles.
- **IV**: los efectos principales no son alias de efectos principales ni de dobles; las dobles sí son alias entre sí.
- **V**: ni los principales ni las dobles son alias de principales o dobles; las dobles son alias de triples.

**Demostración · [Proposición 10.6](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#dde10-prop-resolucion).** Si $V$ ($p$ letras) y $U$ ($q$ letras) son alias, por el punto 2 de [Teorema 10.3](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#dde10-teo-alias) $U=VW$ para una palabra $W\neq I$, así que $W=VU$ y $|W|\le|V|+|U|=p+q$ (las letras comunes se borran). Como $|W|\ge R$, queda $p+q\ge R$. Los tres casos salen de $p=q=1$ (dos principales, $p+q=2$), $p=1,q=2$ ($3$) y $p=q=2$ ($4$): en resolución III se excluye solo el primero; en IV, los dos primeros; en V, los tres. $\blacksquare$

∎

*Diagrama: **La escalera de resoluciones.** Tres peldaños de altura creciente. Resolución III: principales confundidos con dobles, como la 2⁷⁻⁴ en 8 corridas. Resolución IV: principales limpios, dobles confundidas entre sí, como la 2⁷⁻³ en 16 que sale de plegar la de la panadería. Resolución V: principales y dobles limpios, como la 2⁵⁻¹ en 16. Cada peldaño pide más corridas.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-5))

La resolución no lo dice todo. Dos fracciones de la misma resolución pueden tener distinto número de palabras cortas, y la que tiene menos confunde menos pares de dobles. El criterio de **aberración mínima** (*minimum aberration*), de Fries y Hunter (1980), elige entre fracciones de igual resolución la que tiene menos palabras de largo mínimo; los catálogos de `FrF2` y de los libros de texto están ordenados así.

> **Laboratorio interactivo: Siete factores en ocho pruebas: elige los generadores y mira la tabla de alias que resulta y su resolución**
>
> Elige el generador de cada factor extra, D, E, F y G, entre las interacciones del 2³ base (AB, AC, BC, ABC), o déjalo fuera para estudiar menos factores. El lienzo dibuja la tabla de signos de la fracción; la lectura escribe la relación definidora con sus palabras por largo, la resolución y la cadena de alias de cada efecto principal hasta las dobles. Prueba a dar a dos factores el mismo generador y mira aparecer una palabra de dos letras: dos efectos principales indistinguibles, resolución II. Quita G y mira qué pasa con la resolución de la 2⁶⁻³.
>
> A, B y C forman el 2³ base. Cada factor extra recibe el producto de columnas base que elijas; «no usar» lo deja fuera del experimento.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-lab-1

*Diagrama: **Cuándo fraccionar y con qué resolución.** Un flujo de arriba abajo. Contar los factores $k$ y las corridas que se pueden pagar. ¿Cabe el 2ᵏ completo? Si sí, correrlo ([cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html)). Si no: ¿el objetivo es cribar muchos factores para quedarse con los pocos activos? Si sí, resolución III o Plackett-Burman, y plegar si quedan alias ambiguos. Si no: ¿hacen falta las interacciones dobles? Si sí, resolución V; si no, resolución IV. Todo termina en el análisis con el gráfico normal y en corridas de confirmación.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-6))

### Práctica (en la terminal): Dos fracciones de un 2⁵ con FrF2 y con pyDOE3

Vas a construir una $2^{5-1}$ de resolución V y una $2^{5-2}$, a comparar sus alias en R con `FrF2` y en Python con `pyDOE3`, y a rehacer la fracción de la panadería. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `fracciones.py` dentro de `diseno-de-experimentos`.

```
"""Dos fracciones de un 2⁵ y la fracción de la panadería: relación definidora, alias y resolución.

Uso: python fracciones.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
from itertools import combinations
import numpy as np
import matplotlib.pyplot as plt
from pyDOE3 import fracfact, fracfact_aliasing
from panaderia import cargar

def relacion_definidora(X, letras):
    """Las palabras cuya columna es constante en la fracción (con su signo)."""
    palabras = []
    for m in range(1, X.shape[1] + 1):
        for cols in combinations(range(X.shape[1]), m):
            col = np.prod(X[:, cols], axis=1)
            if np.all(col == col[0]):
                palabras.append(("+" if col[0] > 0 else "-") + "".join(letras[c] for c in cols))
    return palabras

romanos = {2: "II", 3: "III", 4: "IV", 5: "V", 6: "VI", 7: "VII"}
for nombre, gen in [("2^(5-1)", "a b c d abcd"), ("2^(5-2)", "a b c ab ac")]:
    X = fracfact(gen).astype(int)
    pal = relacion_definidora(X, "ABCDE")
    R = min(len(p) - 1 for p in pal)
    print(f"\n{nombre}: {X.shape[0]} corridas, I = {' = '.join(pal)}, resolución {romanos[R]}")
    alias, _ = fracfact_aliasing(X)
    for a in alias:
        if "=" in a and len(a.split(" = ")[0]) <= 2:
            print("   ", a)

# La fracción de la panadería: D = AB, E = AC, F = BC, G = ABC
X = fracfact("a b c ab ac bc abc").astype(int)
d = cargar("fraccion")
orig = d[d.parte == "original"]
misma = sorted(map(tuple, X)) == sorted(map(tuple, orig[list("abcdefg")].to_numpy()))
print("\n¿pyDOE3 da las mismas 8 corridas que la panadería?", misma)
pal = relacion_definidora(X, "ABCDEFG")
print(len(pal) + 1, "palabras con I; las de 3 letras:", [p for p in pal if len(p) == 4])

# Los efectos de la original y del plegado, y su combinación
pleg = d[d.parte == "plegado"]
l = {k: (orig[k] * orig.altura).sum() / 4 for k in "abcdefg"}
lp = {k: (pleg[k] * pleg.altura).sum() / 4 for k in "abcdefg"}
print("\nfactor   original  plegado  semisuma  semidiferencia")
for k in "abcdefg":
    print(f"  {k.upper()}     {l[k]:8.4f} {lp[k]:8.4f} {(l[k] + lp[k]) / 2:9.4f} {(l[k] - lp[k]) / 2:12.4f}")

x = np.arange(7)
plt.bar(x - 0.2, list(l.values()), 0.4, label="original (1-8)")
plt.bar(x + 0.2, list(lp.values()), 0.4, label="plegado (9-16)")
plt.xticks(x, list("ABCDEFG"))
plt.axhline(0, color="k", lw=0.8)
plt.ylabel("efecto estimado (cm)")
plt.title("B cambia de signo al plegar: era la interacción AD")
plt.legend()
plt.savefig("fracciones.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python fracciones.py
```

3. Ahora en R. Si no tienes R instalado, abre webR en el navegador (https://webr.r-wasm.org/latest/), sube `fraccion.csv` con el panel de archivos y pega el guion en la consola. Con R instalado, guárdalo como `fracciones.R` en la misma carpeta y córrelo con `Rscript fracciones.R`. `FrF2` enmascara `aov` y `lm` con las de `DoE.base`, que funcionan igual con data frames comunes.

```
library(FrF2)
v <- FrF2(16, 5, randomize = FALSE)
iii <- FrF2(8, 5, randomize = FALSE)
design.info(v)$catlg.entry
design.info(iii)$catlg.entry
aliasprint(v)
aliasprint(iii)
siete <- FrF2(8, 7, randomize = FALSE)
aliasprint(siete)
d <- read.csv("fraccion.csv")
anova(lm(altura ~ a + d + g + a:d, data = d))
```

**Qué observar:** la $2^{5-1}$ tiene una sola palabra, $I=ABCDE$, y es de resolución V: cada principal es alias de una cuádruple y cada doble de una triple (`FrF2` lo resume con *no aliasing among main effects and 2fis*). La $2^{5-2}$ tiene $I=ABD=ACE=BCDE$, resolución III, y confunde efectos principales con dobles: `A=BD=CE`, `B=AD`, `C=AE`, `D=AB`, `E=AC`. `pyDOE3` rehace las ocho corridas de la panadería (`True`), con las siete palabras de tres letras del plano de Fano, y `FrF2(8, 7)` da las mismas cadenas de alias que la tabla del capítulo (`B=AD=CF=EG`). La última tabla de R es la del modelo final de la última sección.

## Fracciones de diseños 3ⁿ

La misma construcción vale con tres niveles y aritmética módulo 3, como en el cap. 9. Una fracción $3^{k-p}$ fija $p$ componentes de interacción: la $3^{3-1}$ con $I=ABC$ corre los nueve tratamientos con

$$
x_1+x_2+x_3\equiv 0\pmod 3,
$$

un tercio del 3³. Cada palabra $W$ trae dos alias por efecto, $VW$ y $VW^2$, normalizados para que el primer exponente sea 1. Para A: $A\cdot ABC=A^2BC$, que normalizado (elevado al cuadrado) es $AB^2C^2$, y $A\cdot(ABC)^2=A^3B^2C^2=B^2C^2$, que es $BC$. Así, $A=BC=AB^2C^2$: cada principal es alias de componentes de interacciones dobles, resolución III.

*Diagrama: **La 3³⁻¹ es un cuadrado latino.** Una cuadrícula de 3 por 3 con los niveles de A en las columnas y los de B en las filas; en cada casilla, el nivel de C que impone $x_3\equiv-x_1-x_2$ (mod 3). Cada nivel de C aparece una vez por fila y una vez por columna. A la derecha, la relación $I=ABC$ y los alias de cada efecto principal.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-7))

La figura muestra algo que el [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html) ya sabía: una $3^{3-1}$ es un cuadrado latino de orden 3, con los niveles de C como letras. Con una segunda palabra se llega a la $3^{4-2}$: cuatro factores de tres niveles en nueve corridas, que es un cuadrado grecolatino. Es el arreglo ortogonal $L_9$ que difundió el método de Taguchi en la industria. Las fracciones 3ⁿ se usan menos que las 2ⁿ, porque sus alias son más enredados; cuando hay factores cuantitativos con curvatura, el [cap. 12](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html) prefiere los diseños de superficie de respuesta.

## Análisis estadístico, plegado de la fracción y Plackett-Burman

Una fracción saturada no deja grados de libertad para el error: los ocho panes dan la media y siete contrastes. Se analiza como el 2⁴ de una réplica del [cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html): con el **gráfico normal** de los efectos, donde los nulos forman una recta y los activos se apartan, o con un método numérico como el de **Lenth** (1989), que estima la escala de los efectos nulos con la mediana de los $|l_j|$ recortada, el **pseudoerror estándar** (*pseudo standard error*, PSE), y declara activo un efecto que supera un margen de unos cuatro PSE (con siete contrastes, $t_{0{,}975;\,7/3}\cdot\text{PSE}=3{,}76\cdot\text{PSE}$).

Los dos métodos suponen esparcidad, y la panadería es un caso límite: cuatro de siete contrastes son grandes. La mediana de los $|l_j|$ es 0,5825, el PSE vale 0,874 y el margen de Lenth, 3,29: no declara activo a nadie. La esparcidad es un supuesto sobre el proceso, no un teorema; con la mitad de los contrastes activos, ningún método que la use puede separar señal de ruido, y hacen falta más corridas.

> **Laboratorio interactivo: Esparcidad de efectos: simula con semilla fija un proceso con muchos factores y pocos efectos activos, corre una fracción de resolución III y mira cuántas veces se detectan los verdaderos**
>
> El laboratorio simula, con semilla 2026, miles de experimentos con la fracción 2⁷⁻⁴ de resolución III de la panadería: elige cuántos efectos principales son activos (de 1 a 4), su tamaño en unidades de $\sigma$ y si además actúa la interacción AD. En cada experimento aplica el método de Lenth a los siete contrastes. Las barras dan el porcentaje de veces que cada factor se declara activo: verdes los activos de verdad, grises los nulos y naranja B cuando AD lo contamina. Fíjate en qué pasa con la potencia al subir el número de activos, y en cuántas veces B se declara activo sin serlo.
>
> Cada experimento corre las ocho recetas de la fracción 2⁷⁻⁴ de la panadería (D = AB, E = AC, F = BC, G = ABC) con ruido N(0, 1), calcula los siete contrastes y aplica el método de Lenth: activo si |l| supera 3,76 · PSE. Los activos se eligen en el orden A, D, G, C.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-lab-3

Para separar B de AD hacen falta más corridas, y la forma más barata de agregarlas es plegar la fracción.

**Definición 10.7** (plegado). El **plegado completo** (*full foldover*) de una fracción es la fracción que se obtiene cambiando el signo de todas las columnas. El **plegado de un factor** (*single-factor foldover*) cambia solo el signo de la columna de ese factor.

**Teorema 10.8** (plegar sube la resolución III a IV). Sea $\mathcal F$ una fracción de resolución III con relación definidora $\mathcal D$ y signos $s_W$, y $\mathcal F'$ su plegado completo. Entonces:

1. En $\mathcal F'$, cada palabra $W$ tiene signo $(-1)^{|W|}s_W$.
2. La unión $\mathcal F\cup\mathcal F'$ es una fracción cuya relación definidora son las palabras de $\mathcal D$ de largo par, y su resolución es al menos IV.
3. Si $l_V$ y $l'_V$ son los contrastes de un efecto principal en $\mathcal F$ y en $\mathcal F'$, entonces $\tfrac12(l_V+l'_V)$ estima el efecto principal más sus alias de largo par (sin dobles) y $\tfrac12(l_V-l'_V)$ estima la suma de sus alias de dos letras (más los de largo impar).

La idea: cambiar todos los signos multiplica una columna de $|W|$ letras por $(-1)^{|W|}$, así que las palabras impares cambian de signo entre las dos mitades y dejan de ser constantes en la unión; las pares sobreviven.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#dde10-teo-plegado).** **1.** Si en $\mathcal F$ es $x_W=\prod_{i\in W}x_{A_i}=s_W$, en $\mathcal F'$ cada factor cambia de signo y $x'_W=\prod_{i\in W}(-x_{A_i})=(-1)^{|W|}s_W$.

**2.** Una palabra de la unión tiene columna constante en las dos mitades, así que está en $\mathcal D$ (es palabra de $\mathcal F$) y su signo es el mismo en ambas: $(-1)^{|W|}s_W=s_W$, es decir, $|W|$ par. Recíprocamente, toda $W\in\mathcal D$ de largo par tiene el mismo signo $s_W$ en las dos mitades y es palabra de la unión. $\mathcal F$ no tiene palabras de una o dos letras (es de resolución III), así que la palabra par más corta tiene al menos cuatro letras: resolución IV o más. Además $\mathcal F'\neq\mathcal F$, porque $\mathcal D$ tiene una palabra de tres letras que cambia de signo; las dos mitades son disjuntas y la unión tiene el doble de corridas.

**3.** $\mathcal F'$ es una fracción con la misma relación definidora y signos $s'_W=(-1)^{|W|}s_W$, y un principal $V$ no está en $\mathcal D$. Aplicando [(10.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#eq:dde10-alias) a cada mitad, $E\,l_V=\sum_{W\in\mathcal D}s_WE_{VW}$ y $E\,l'_V=\sum_{W\in\mathcal D}(-1)^{|W|}s_WE_{VW}$. La semisuma conserva los términos con $|W|$ par (entre ellos $W=I$, que da $E_V$) y la semidiferencia los de $|W|$ impar. Como $V$ tiene una letra, $|VW|=2$ exige $|W|=3$ con $V\in W$: los alias de dos letras quedan todos en la semidiferencia, y con $|W|\ge4$ par, $|VW|\ge3$. $\blacksquare$

∎

*Diagrama: **El plegado, columna por columna.** A la izquierda, las ocho corridas originales y las ocho del plegado, como cuadritos verdes (más) y claros (menos): el plegado es la original con todos los colores invertidos. A la derecha, las cuentas para B: $l_B=B+AD+CF+EG=0{,}5825$ y $l'_B=B-AD-CF-EG=-0{,}6925$; la semisuma da $B=-0{,}055$ y la semidiferencia, $AD+CF+EG=0{,}6375$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-8))

**Ejemplo 10.9** (la levadura desenmascarada). Las corridas 9 a 16 de la panadería son el plegado. Sus contrastes y las combinaciones con la original son:

| factor | $l$ (original) | $l'$ (plegado) | $\tfrac12(l+l')$ | $\tfrac12(l-l')$ |
|---|---|---|---|---|
| A | 1,4525 | 1,2575 | 1,3550 | 0,0975 |
| B | 0,5825 | −0,6925 | −0,0550 | 0,6375 |
| C | 0,0875 | 0,0825 | 0,0850 | 0,0025 |
| D | 1,2375 | 1,0625 | 1,1500 | 0,0875 |
| E | −0,2875 | 0,0375 | −0,1250 | −0,1625 |
| F | −0,0275 | 0,1275 | 0,0500 | −0,0775 |
| G | 0,7575 | 0,8325 | 0,7950 | −0,0375 |

La levadura sola vale $-0{,}055$: nada. Su cadena de dobles, $AD+CF+EG$, vale $0{,}6375$, y por herencia es AD: la harina de fuerza aprovecha más la fermentación larga. A, D y G se confirman. Las otras cadenas son chicas.

*Diagrama: **Original contra plegado.** Barras agrupadas por factor: gris la estimación de la original, azul la del plegado y un rombo verde en la semisuma. A, D y G salen altos en las dos; B cambia de signo, de 0,5825 a −0,6925, y su semisuma queda en cero.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-9))

Con los dieciséis panes, la fracción combinada es una $2^{7-3}_{\text{IV}}$ (su relación definidora es $I$ y las siete palabras de cuatro letras de la figura del plano de Fano), y queda espacio para un modelo con error. El modelo con A, D, G y AD da los efectos $1{,}355$, $1{,}15$, $0{,}795$ y $0{,}6375$, con CME $0{,}0291$ (11 gl) y $R^2=0{,}981$; las cuatro F superan 55 (A $252{,}5$, D $181{,}9$, G $86{,}9$, AD $55{,}9$). Si el plegado se horneó otro día, el día es un bloque: su columna vale $+1$ en la original y $-1$ en el plegado, como la de $ABD$ y la de cualquier palabra impar, así que el día queda confundido con interacciones de tres factores, que se suponen nulas. Plegar en otro día es, a la vez, fraccionar y bloquear.

> **Laboratorio interactivo: Pliega la fracción y mira qué alias se rompen**
>
> Elige qué correr: solo la fracción original, el plegado completo o el plegado de un solo factor. El lienzo muestra, para cada efecto principal, cuántas interacciones dobles le quedan como alias, y la lectura escribe la relación definidora de las dieciséis corridas, su resolución y las cadenas de alias. Con la original y con el plegado completo, la lectura agrega las estimaciones de los panes de la panadería: $l$, $l'$, la semisuma y la semidiferencia. Pliega solo D y mira que D y todas sus dobles quedan libres, pero los demás siguen confundidos.
>
> La fracción original es la de la panadería: D = AB, E = AC, F = BC, G = ABC. Los datos del plegado completo son las corridas 9 a 16; la panadería no corrió plegados de un solo factor.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-lab-2

Plegar un solo factor, por ejemplo D, cambia el signo de las palabras que contienen D. La unión conserva solo las palabras sin D, y D queda libre de alias dobles, igual que todas las dobles con D (AD entre ellas). Es la opción cuando la sospecha apunta a un factor. Hay variantes más finas: agregar solo cuatro corridas elegidas, o usar diseños óptimos para el seguimiento.

### Diseños de Plackett-Burman

Las fracciones $2^{k-p}$ tienen un número de corridas que es potencia de 2: 8, 16, 32. Para cribar 11 factores, 16 corridas son muchas y 8 no alcanzan. Plackett y Burman publicaron en 1946 diseños de resolución III con $N$ múltiplo de 4 corridas para $N-1$ factores. El de 12 corridas se arma con una fila generadora,

$$
+\ +\ -\ +\ +\ +\ -\ -\ -\ +\ -,
$$

cada fila siguiente es la anterior corrida un lugar (el último signo pasa al principio), y la fila 12 es toda de signos menos. Las 11 columnas son ortogonales: $X^\top X=12I$.

*Diagrama: **El Plackett-Burman de 12 corridas.** La matriz de 12 filas por 11 columnas (factores A a K) como cuadritos verdes y claros. Resaltada, la fila generadora; una flecha muestra que cada fila es la anterior corrida un lugar. La fila 12 es toda menos. Al costado: columnas ortogonales, y la columna de AB con correlación $\pm1/3$ con cada uno de los otros nueve principales.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-diagrama-10))

Como 12 no es potencia de 2, el diseño no es **regular** (*nonregular*): no tiene relación definidora, y una interacción doble no es alias completo de un efecto principal. En cambio, la columna de AB tiene correlación $\pm\tfrac13$ con cada uno de los otros nueve efectos principales: si AB es activa, contamina un tercio de su tamaño en muchos contrastes, en vez de todo en uno. Eso tiene una ventaja: con pocas interacciones activas, sus contribuciones se diluyen y los principales se leen mejor; Hamada y Wu (1992) mostraron además que esa estructura parcial permite, a veces, estimar algunas dobles con el mismo diseño.

> **Laboratorio interactivo: Plackett-Burman de 12 corridas: mira la matriz construida desplazando su primera fila y cómo cada interacción se reparte en parte sobre varios efectos principales**
>
> Mueve el deslizador para construir la matriz fila por fila: cada una es la anterior corrida un lugar, y la última es toda de menos. Después elige dos factores: el laboratorio forma la columna de su interacción y dibuja su correlación con cada efecto principal. Compara con la fracción regular de 8 corridas (el botón la muestra): allí la correlación es 1 con un solo principal y 0 con el resto.
>
> Plackett-Burman: la fila 1 es + + − + + + − − − + −; cada fila es la anterior corrida un lugar a la derecha y la fila 12 es toda −. Fracción regular: la de la panadería, D = AB, E = AC, F = BC, G = ABC.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#10-lab-4

## Ventajas y desventajas

**Ventajas.**

- Muchos factores con pocas corridas: siete en ocho, once en doce, quince en dieciséis.
- La construcción es mecánica y la estructura de alias se calcula de antemano: se sabe qué se mezclará antes de hornear el primer pan.
- Se puede experimentar en secuencia: correr una fracción barata, plegar si hay ambigüedad, y agregar corridas solo donde hacen falta.
- Plegar la fracción en otro día bloquea gratis contra la diferencia entre días.

**Desventajas.**

- Todo descansa en la esparcidad y la jerarquía: si muchas interacciones son activas, las fracciones de baja resolución engañan, como la levadura de la panadería.
- Las fracciones saturadas no tienen error puro; el análisis depende de gráficos y de métodos como el de Lenth, que también suponen esparcidad.
- Los Plackett-Burman reparten las interacciones en muchos contrastes: no esconden ninguna del todo, pero tampoco la aíslan.
- Los alias se resuelven con supuestos (herencia) o con más corridas; la fracción sola nunca prueba cuál de los alias es el activo.

> **En la práctica.** **Fracciones en la industria y en el software.** En R, `FrF2(nruns, nfactors)` elige la fracción de aberración mínima de un catálogo y `aliasprint` escribe sus alias; `pb(12)` arma un Plackett-Burman. En Python, `pyDOE3` da `fracfact` (con generadores escritos como texto), `fracfact_by_res` (por resolución), `fracfact_aliasing`, `fold` y `pbdesign`. Las fracciones de resolución III y los Plackett-Burman son la herramienta de **cribado** (*screening*) de Six Sigma y de la ingeniería de procesos: en una planta piloto, en la formulación de un alimento o en la calibración de un proceso de semiconductores, se criban 10 o 15 factores para quedarse con 3 o 4. Los **arreglos ortogonales** de Taguchi, usados para diseño robusto, son en buena parte fracciones y Plackett-Burman con otro nombre: el $L_8$ es la $2^{7-4}$, el $L_9$ la $3^{4-2}$ y el $L_{12}$ el Plackett-Burman de 12; y los **diseños óptimos** (*optimal designs*), como los D-óptimos, eligen las corridas por computadora cuando ninguna fracción estándar encaja con las restricciones. En la simulación por computadora y en la búsqueda de hiperparámetros se usan diseños emparentados, como el hipercubo latino.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Escribe la relación definidora de la $2^{5-2}$ con generadores $D=AB$ y $E=AC$, su resolución y los alias de A hasta las dobles.

**Pista.** Las palabras son $ABD$, $ACE$ y su producto.

**Solución.** $I=ABD=ACE=BCDE$, resolución III. Los alias de A: $A\cdot ABD=BD$, $A\cdot ACE=CE$ y $A\cdot BCDE=ABCDE$; hasta las dobles, $A=BD=CE$.

**Ejercicio 10.2** ★☆☆. ¿Cuántas corridas tiene una $2^{8-4}$? ¿Cuántas palabras tiene su relación definidora, contando $I$? ¿Cuántos alias tiene cada efecto?

**Pista.** Usa el punto 1 de [Teorema 10.3](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#dde10-teo-alias).

**Solución.** $2^4=16$ corridas. $\mathcal D$ tiene $2^4=16$ elementos, contando $I$. Cada efecto tiene 15 alias, y los 256 efectos (con $I$) se reparten en 16 clases de 16.

**Ejercicio 10.3** ★★☆. Con los datos de la panadería, verifica que $l_B=0{,}5825$ usando la tabla de signos de las corridas 1 a 8, y explica por qué su valor esperado es aproximadamente $0{,}6$ si los efectos verdaderos son A 1,2, D 1,0, G 0,8 y AD 0,6.

**Pista.** La columna de B es $-,-,+,+,-,-,+,+$. Para el valor esperado, usa [(10.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#eq:dde10-alias) y la cadena de B.

**Solución.** $l_B=\frac14(-9{,}00-10{,}26+9{,}13+11{,}35-10{,}16-9{,}33+8{,}72+11{,}88)=\frac14\cdot2{,}33=0{,}5825$. Su valor esperado es $B+AD+CF+EG+$(alias de tres o más letras); con los efectos verdaderos, todos son cero salvo AD, que vale $0{,}6$.

**Ejercicio 10.4** ★★☆. Demuestra que en una fracción de resolución IV ningún efecto principal es alias de una interacción doble, y da un ejemplo de dos dobles que son alias en la fracción combinada de la panadería.

**Pista.** Usa [Proposición 10.6](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#dde10-prop-resolucion). Las palabras de la combinada son las de cuatro letras.

**Solución.** Un principal ($p=1$) y una doble ($q=2$) tienen $p+q=3<4$, así que no pueden ser alias. En la combinada, $I=ABCG$, así que $AB\cdot ABCG=CG$: AB y CG son alias. Las cadenas completas de dobles son siete de tres: por ejemplo, $AD=CF=EG$.

**Ejercicio 10.5** ★★☆. Calcula el PSE de Lenth y su margen para los siete contrastes de la fracción original de la panadería, y explica por qué no detecta nada.

**Pista.** $s_0=1{,}5\cdot\operatorname{mediana}|l_j|$; el PSE es $1{,}5$ por la mediana de los $|l_j|<2{,}5s_0$.

**Solución.** Los $|l_j|$ ordenados son 0,0275; 0,0875; 0,2875; 0,5825; 0,7575; 1,2375 y 1,4525, con mediana 0,5825; $s_0=0{,}874$ y $2{,}5s_0=2{,}18$ no recorta ninguno, así que PSE $=0{,}874$ y el margen es $3{,}76\cdot0{,}874=3{,}29$. Ningún contraste lo supera. Lenth supone que la mayoría de los contrastes son nulos y usa su mediana como escala; aquí la mediana es un contraste activo (B, contaminado por AD), y la escala sale inflada.

**Ejercicio 10.6** ★★★. Demuestra que plegar un solo factor $X$ de una fracción con relación definidora $\mathcal D$ da una unión cuya relación definidora son las palabras de $\mathcal D$ que no contienen $X$, y que en ella $X$ no es alias de ninguna doble si la original es de resolución III.

**Pista.** Imita el punto 1 de [Teorema 10.8](https://aaramirez.github.io/mate-diseno-de-experimentos/10-factoriales-fraccionales.html#dde10-teo-plegado): ¿qué palabras cambian de signo si solo cambia la columna de $X$?

**Solución.** En la mitad plegada, $x'_W=-x_W$ si $X\in W$ y $x'_W=x_W$ si no. Una palabra de la unión es constante en las dos mitades con el mismo signo, así que es una $W\in\mathcal D$ sin $X$; y toda $W\in\mathcal D$ sin $X$ lo es. Si $X$ fuera alias de una doble $UV$, la palabra $XUV$ estaría en la relación de la unión, pero contiene $X$: imposible. Tampoco es alias de otro principal, porque la unión hereda las palabras de la original, de al menos tres letras.

**Ejercicio 10.7** ★★★. En la $3^{3-1}$ con $I=ABC$, encuentra los alias de B y comprueba que la fracción, escrita como cuadrado con A en las columnas y B en las filas, es latina en C.

**Pista.** $B\cdot ABC$ y $B\cdot(ABC)^2$, normalizados. Para lo latino, despeja $x_3$.

**Solución.** $B\cdot ABC=AB^2C$ (ya normalizado) y $B\cdot A^2B^2C^2=A^2B^3C^2=A^2C^2$, que al cuadrado es $A^4C^4=AC$. Así, $B=AC=AB^2C$. La fracción es $x_3\equiv-(x_1+x_2)\pmod 3$: en una fila ($x_2$ fijo), $x_3$ recorre los tres valores cuando $x_1$ lo hace, porque $x_1\mapsto-x_1-x_2$ es biyectiva; lo mismo en una columna. Cada nivel de C aparece una vez por fila y por columna.

## Con la IA

### Prompt para la IA: Revisa mis alias

```
Te voy a dar los generadores de una fracción 2^(k−p). Yo escribiré la relación definidora completa, la resolución y la cadena de alias de cada efecto principal hasta las dobles. Corrígeme si olvidé alguna palabra del subgrupo, si me equivoqué con un signo o si leí mal la resolución. No me des las respuestas antes de que yo las escriba.
```

### Prompt para la IA: Diseña conmigo una criba

```
Ayúdame a planear un experimento de cribado ficticio con 9 factores y un presupuesto de 12 a 16 corridas. Pregúntame qué interacciones me preocupan, compara una fracción 2^(9−5) con un Plackett-Burman de 12 y explícame qué haría si después aparece un alias ambiguo.
```

## La idea clave

Si pocos efectos importan y casi todos son de orden bajo, no hace falta correr el factorial completo: una fracción $2^{k-p}$, construida con generadores, estima los efectos principales a cambio de mezclarlos con otros. Las palabras de la relación definidora forman un subgrupo, y cada contraste estima la suma de un efecto con sus alias, que se obtienen multiplicando por esas palabras. La resolución, el largo de la palabra más corta, dice qué se separa: en III los principales se confunden con dobles, en IV no, en V tampoco las dobles entre sí. Plegar una fracción de resolución III cancela las palabras impares y la sube a IV; los Plackett-Burman reparten las interacciones en vez de esconderlas. **Una fracción bien elegida confunde los efectos importantes solo con interacciones que se suponen nulas.**

## Pruébate

### Pruébate

- **¿Qué dice el principio de esparcidad de efectos?**
  Respuesta: Que en un proceso con muchos factores solo unos pocos efectos son grandes, y casi siempre de orden bajo.
- **¿Por qué el generador $D=AB$ se escribe $I=ABD$?**
  Respuesta: Porque $x_Ax_Bx_D=x_D^2=1$ en todas las corridas: la columna de ABD es constante, como la de la media.
- **¿Qué es la resolución de una fracción?**
  Respuesta: El largo de la palabra más corta de su relación definidora.
- **En una fracción de resolución III, ¿con qué se confunden los efectos principales?**
  Respuesta: Con interacciones dobles; nunca con otros efectos principales.
- **¿Qué hace el plegado completo con las palabras de tres letras?**
  Respuesta: Les cambia el signo entre las dos mitades, así que dejan de ser palabras de la unión, que queda de resolución IV.
- **¿Por qué el Plackett-Burman de 12 corridas no tiene relación definidora?**
  Respuesta: Porque 12 no es potencia de 2: la columna de una doble no es igual a la de ningún principal, sino que tiene correlación ±1/3 con varios.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método de Box y Meyer para analizar fracciones sin réplicas con probabilidades bayesianas de que cada efecto esté activo?
   Pista: busca «Box Meyer 1986 analysis of unreplicated factorials».
2. ¿Cómo se construyen los diseños de pantalla definitiva (*definitive screening designs*) y qué ventaja tienen sobre los Plackett-Burman?
   Pista: busca «definitive screening designs Jones Nachtsheim».
3. ¿Qué son los diseños supersaturados, con más factores que corridas, y cuándo se usan?
   Pista: busca «supersaturated designs screening».
4. ¿Por qué los Plackett-Burman de 12, 20 y 24 corridas se construyen con matrices de Hadamard, y para qué órdenes se sabe que existen?
   Pista: busca «Hadamard matrix conjecture Plackett Burman».
5. ¿Cómo se eligen las corridas de seguimiento cuando el plegado completo es demasiado caro?
   Pista: busca «follow-up designs fractional factorial semifold».

## Para saber más

### Para saber más

- [Fractional factorial design](https://en.wikipedia.org/wiki/Fractional_factorial_design) · generadores, relación definidora, alias y resolución, en inglés
- [2-level Fractional Factorial Designs](https://online.stat.psu.edu/stat503/lesson/8) · la lección 8 del curso STAT 503 de Penn State, con plegado y Plackett-Burman, en inglés
- [Fractional factorial designs (NIST)](https://www.itl.nist.gov/div898/handbook/pri/section3/pri334.htm) · el manual de ingeniería estadística del NIST, con tablas de fracciones útiles, en inglés
- [Plackett-Burman designs (NIST)](https://www.itl.nist.gov/div898/handbook/pri/section3/pri335.htm) · la construcción por desplazamiento y la tabla de 12 corridas, en inglés
- [Fano plane](https://en.wikipedia.org/wiki/Fano_plane) · el plano proyectivo de siete puntos que aparece en la relación definidora, en inglés
- [pyDOE3](https://pydoe3.readthedocs.io/) · la documentación de fracfact, fold y pbdesign, en inglés
