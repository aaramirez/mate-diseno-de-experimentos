---
titulo: "El diseño completamente aleatorizado"
curso: "Diseño de experimentos"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El diseño completamente aleatorizado

*La panadería hornea 18 panes, seis de cada harina, en un orden sorteado, y la de fuerza sale 1,14 cm más alta que la panadera. ¿Es la harina o es el azar? Este capítulo arma el diseño más simple que existe, el completamente aleatorizado: cómo se sortea, el modelo de un factor, la partición de la suma de cuadrados y la prueba F con sus demostraciones, los polinomios ortogonales que dicen si la levadura sube en recta o en curva, la F no central que decide cuántos panes hornear y la prueba de aleatorización que respalda a la F sin suponer normalidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) dio los tres principios de Fisher (replicar, bloquear y aleatorizar) y el [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html), el modelo de rango incompleto con sus funciones estimables. Este capítulo usa solo dos de los principios, replicar y aleatorizar, en el diseño más simple: cada tratamiento se asigna al azar a unidades que se suponen iguales. Lo que se gana en simplicidad se paga si las unidades no son iguales; el [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) trata ese caso.

## Descripción y condiciones para su uso

> **Imagínalo así.** Una profesora quiere saber cuál de tres métodos de estudio funciona mejor. Tiene 18 estudiantes parecidos: misma edad, mismo curso, mismas notas previas. Escribe seis veces cada método en papelitos, los mete en una bolsa y cada estudiante saca uno. Si al final un método gana, no puede ser porque ella eligió a los mejores para su favorito: eligió la bolsa. Y si los estudiantes no fueran parecidos (unos de primer año y otros de último), la bolsa seguiría siendo justa, pero las diferencias entre ellos ensuciarían la comparación.

**Observación 3.1** (La panadería). Los datos de este capítulo son ficticios y salen de `panaderia.py` con semilla 2026 (el [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) lo escribe). El experimento `dca` compara tres harinas, **panadera** (la de siempre), **de fuerza** e **integral**, con seis panes de cada una, horneados en un mismo horno en un orden sorteado; la respuesta es la altura del pan en centímetros. El experimento `levadura` prueba 10, 15, 20 y 25 g de levadura por kilo de harina, con cinco panes en cada dosis.

**Definición 3.2** (diseño completamente aleatorizado). Un **diseño completamente aleatorizado** (*completely randomized design*, DCA) asigna $a$ tratamientos a $N$ unidades experimentales de modo que el tratamiento $i$ recibe $n_i$ unidades ($\sum_i n_i=N$) y **todas** las asignaciones posibles con esos tamaños son igual de probables. Es **balanceado** (*balanced*) si $n_i=r$ para todo $i$, con $N=ar$.

El número de asignaciones posibles es el coeficiente multinomial $N!/(n_1!\cdots n_a!)$. Con tres harinas y seis panes de cada una son $18!/(6!)^3=17\,153\,136$: el sorteo elige una de ellas.

¿Cuándo sirve? Cuando las unidades son **homogéneas** (*homogeneous*): ninguna fuente de variación conocida las separa en grupos. Los 18 turnos de un mismo horno en una misma mañana, con la masa preparada igual, son un buen ejemplo; 18 turnos repartidos en cuatro hornos que no calientan igual, no. También sirve cuando la heterogeneidad existe pero no se puede medir ni agrupar antes: entonces el azar la reparte, y aunque infla el error no sesga la comparación. Las **pruebas A/B** (*A/B tests*) de los productos digitales son diseños completamente aleatorizados con $a=2$ y $N$ de millones: cada usuario que llega es una unidad y un sorteo le asigna la versión ([Analítica de negocio](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html)).

*Diagrama: **La mesa de panes y el sorteo.** Arriba, los 18 panes de la lista, seis por harina con su color: panadera en azul, de fuerza en verde e integral en naranja. A la derecha, el sorteo: una permutación al azar de 1 a 18 da a cada pan su turno de horneado. Abajo, los 18 turnos en orden, con el pan, la harina y la altura que salió. Fíjate en que el azar puso tres panaderas seguidas al empezar: puede pasar, y lo que protege la comparación no es que el orden se vea mezclado, sino que nadie lo eligió.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-1))

*Diagrama: **El diseño completamente aleatorizado, paso a paso.** Un flujo de arriba abajo: planear (la pregunta, las unidades homogéneas, cuántas réplicas), aleatorizar (una permutación de los turnos), correr (hornear en ese orden y anotar todo), analizar (la tabla del análisis de la varianza y la F), verificar supuestos (residuos, varianzas por grupo y la prueba de aleatorización) y decidir (qué harinas difieren). La flecha punteada vuelve a planear si al verificar aparece que las unidades no eran homogéneas: entonces toca bloquear.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-2))

## Aleatorización y el modelo de un factor

Aleatorizar un diseño completamente aleatorizado es sortear una permutación. Se escribe la lista de los $N$ tratamientos (seis «panadera», seis «fuerza», seis «integral»), se baraja con un generador con semilla anotada y se le da el elemento $k$ de la lista barajada a la unidad $k$. En Python, `rng.permutation(lista)` con `rng = np.random.default_rng(2026)`; en R, `sample(lista)` después de `set.seed(2026)`. La semilla anotada no es un detalle: permite que otra persona reconstruya el sorteo y compruebe que no se repitió hasta que diera algo cómodo.

**Definición 3.3** (modelo de un factor). El **modelo de un factor** (*one-way model*) de efectos fijos es

$$
y_{ij}=\mu+\tau_i+\varepsilon_{ij},\qquad i=1,\dots,a,\quad j=1,\dots,n_i,\tag{3.1}
$$

donde $y_{ij}$ es la respuesta de la unidad $j$ del tratamiento $i$, $\mu$ es una media general, $\tau_i$ es el **efecto del tratamiento** (*treatment effect*) $i$ y los errores $\varepsilon_{ij}$ son independientes con media 0 y varianza $\sigma^2$. Para las pruebas exactas se agrega $\varepsilon_{ij}\sim N(0,\sigma^2)$.

En forma matricial, $y=X\beta+\varepsilon$ con $\beta=(\mu,\tau_1,\dots,\tau_a)^\top$ y $X=[\mathbf 1\ \ D]$, donde $D$ tiene una columna indicadora por tratamiento. Las columnas de $D$ suman $\mathbf 1$, así que $X$ tiene $a+1$ columnas y rango $a$: es el modelo de rango incompleto del [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html). Ni $\mu$ ni cada $\tau_i$ son estimables, pero sí lo son las **medias de tratamiento** $\mu_i=\mu+\tau_i$ y todo **contraste** $\sum c_i\tau_i$ con $\sum c_i=0$. Para tener números concretos se impone una restricción de identificación; aquí, $\sum_i n_i\tau_i=0$, que en el caso balanceado es $\sum_i\tau_i=0$.

¿Qué tiene que ver el sorteo con el modelo? El [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) demostró que aleatorizar hace insesgada la diferencia de medias, promediando sobre las asignaciones posibles. El modelo agrega una hipótesis más fuerte, la de errores independientes con la misma varianza, y la aleatorización es lo que la vuelve razonable: si los turnos difieren por causas que nadie controla, el sorteo convierte esas diferencias en algo que se comporta como ruido independiente del tratamiento. Sin sorteo, un turno caliente que siempre le toca a la misma harina se volvería parte de su $\tau_i$.

**Proposición 3.4** (estimadores de mínimos cuadrados). En el modelo [(3.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#eq:dde03-modelo), la media de tratamiento $\mu_i$ se estima con $\hat\mu_i=\bar y_{i\cdot}$, la media de su grupo. Con la restricción $\sum_i n_i\tau_i=0$, los estimadores son $\hat\mu=\bar y_{\cdot\cdot}$ y $\hat\tau_i=\bar y_{i\cdot}-\bar y_{\cdot\cdot}$.

**Demostración · [Proposición 3.4](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-estimadores).** La suma de cuadrados es $Q(\mu,\tau)=\sum_i\sum_j(y_{ij}-\mu-\tau_i)^2$ y depende de $\mu$ y $\tau_i$ solo a través de $m_i=\mu+\tau_i$. Se separa en $a$ sumas, una por grupo, y cada $\sum_j(y_{ij}-m_i)^2$ se minimiza en la media del grupo: al derivar, $-2\sum_j(y_{ij}-m_i)=0$, es decir, $m_i=\bar y_{i\cdot}$. Ese mínimo es único en las $m_i$ (por eso $\mu_i$ es estimable) y es el mismo para todas las soluciones de las ecuaciones normales. Si además $\sum_in_i\tau_i=0$, entonces $\sum_i n_i m_i=N\mu$, es decir, $\hat\mu=\sum_i n_i\bar y_{i\cdot}/N=\bar y_{\cdot\cdot}$, y $\hat\tau_i=\bar y_{i\cdot}-\bar y_{\cdot\cdot}$. $\blacksquare$

∎

**Ejemplo 3.5** (las tres harinas). Las medias de grupo son panadera $9{,}9433$ (desviación estándar $0{,}2796$), fuerza $11{,}0833$ ($0{,}5174$) e integral $9{,}4017$ ($0{,}8343$), y la media general, $\bar y_{\cdot\cdot}=10{,}1428$. Los efectos estimados son $\hat\tau_{\text{pan}}=-0{,}1994$, $\hat\tau_{\text{fue}}=0{,}9406$ y $\hat\tau_{\text{int}}=-0{,}7411$, que suman cero. Los contrastes no dependen de la restricción: $\hat\tau_{\text{fue}}-\hat\tau_{\text{pan}}=1{,}14$ cm con cualquiera.

*Diagrama: **Las 18 alturas por harina.** Tres columnas de puntos, una por harina, de 8 a 12 cm, con una raya en la media de cada grupo (9,94; 11,08; 9,40) y una línea punteada en la media general, 10,14. La de fuerza está arriba de las otras dos; la integral es la más dispersa, con un pan de 8,34 y otro de 10,48.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-3))

## Análisis confirmatorio: estimación de parámetros y prueba F

La pregunta del experimento es $H_0:\tau_1=\dots=\tau_a$, que con la restricción equivale a que todos los $\tau_i$ sean cero. La respuesta sale de partir la variación total en dos pedazos: la suma de cuadrados total (SCT), la suma de cuadrados (SC) de los tratamientos y la suma de cuadrados del error (SCE). Cada una dividida entre sus grados de libertad es un cuadrado medio (CM); el del error es el cuadrado medio del error (CME), y la tabla que los reúne es la del análisis de la varianza (ANOVA, *analysis of variance*).

**Teorema 3.6** (partición de la suma de cuadrados). Sean $\text{SCT}=\sum_i\sum_j(y_{ij}-\bar y_{\cdot\cdot})^2$, $\text{SC}_{\text{trat}}=\sum_i n_i(\bar y_{i\cdot}-\bar y_{\cdot\cdot})^2$ y $\text{SCE}=\sum_i\sum_j(y_{ij}-\bar y_{i\cdot})^2$. Entonces

$$
\text{SCT}=\text{SC}_{\text{trat}}+\text{SCE}.\tag{3.2}
$$

**Demostración · [Teorema 3.6](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-particion).** Escribe $y_{ij}-\bar y_{\cdot\cdot}=(\bar y_{i\cdot}-\bar y_{\cdot\cdot})+(y_{ij}-\bar y_{i\cdot})$, eleva al cuadrado y suma. El término cruzado es

$$
2\sum_i(\bar y_{i\cdot}-\bar y_{\cdot\cdot})\sum_j(y_{ij}-\bar y_{i\cdot})=0,
$$

porque dentro de cada grupo las desviaciones respecto de su media suman cero. Lo que queda son los dos cuadrados: $\sum_i\sum_j(\bar y_{i\cdot}-\bar y_{\cdot\cdot})^2=\text{SC}_{\text{trat}}$, porque el sumando no depende de $j$, y $\text{SCE}$. $\blacksquare$

∎

Geométricamente es Pitágoras: el vector de las desviaciones $y-\bar y_{\cdot\cdot}\mathbf 1$ se parte en el vector de las medias de grupo centradas, que vive en $\operatorname{col}(X)$, y el residuo, perpendicular a $\operatorname{col}(X)$. Es la tabla del análisis de la varianza de [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html) en el caso en que las únicas columnas son las indicadoras de los grupos.

*Diagrama: **Una altura en tres pedazos.** A la izquierda, el pan 7, de fuerza, que midió 11,58 cm, partido sobre un eje vertical en la media general (10,14), el efecto de su harina (+0,94) y su residuo (+0,50). A la derecha, las 18 descomposiciones juntas forman un triángulo rectángulo: la hipotenusa al cuadrado es SCT = 14,05 y los catetos al cuadrado son 8,84 (entre harinas) y 5,21 (dentro de cada harina).* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-4))

**Teorema 3.7** (esperanza de los cuadrados medios). En el modelo [(3.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#eq:dde03-modelo) con $\sum_in_i\tau_i=0$, sean $\text{CM}_{\text{trat}}=\text{SC}_{\text{trat}}/(a-1)$ y $\text{CME}=\text{SCE}/(N-a)$. Entonces

$$
E(\text{CME})=\sigma^2,\qquad E(\text{CM}_{\text{trat}})=\sigma^2+\frac{\sum_i n_i\tau_i^2}{a-1}.\tag{3.3}
$$

En el caso balanceado, $E(\text{CM}_{\text{trat}})=\sigma^2+r\sum_i\tau_i^2/(a-1)$.

**Demostración · [Teorema 3.7](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-ecm).** **El error.** Dentro del grupo $i$, $y_{ij}-\bar y_{i\cdot}=\varepsilon_{ij}-\bar\varepsilon_{i\cdot}$, porque $\mu+\tau_i$ se cancela. La suma $\sum_j(\varepsilon_{ij}-\bar\varepsilon_{i\cdot})^2$ es $n_i-1$ veces la varianza muestral de $n_i$ variables independientes de varianza $\sigma^2$, así que su esperanza es $(n_i-1)\sigma^2$. Sumando en $i$, $E(\text{SCE})=(N-a)\sigma^2$.

**Los tratamientos.** Como $\sum_i n_i\tau_i=0$, $\bar y_{\cdot\cdot}=\mu+\bar\varepsilon_{\cdot\cdot}$ y $\bar y_{i\cdot}-\bar y_{\cdot\cdot}=\tau_i+(\bar\varepsilon_{i\cdot}-\bar\varepsilon_{\cdot\cdot})$. Entonces

$$
\text{SC}_{\text{trat}}=\sum_i n_i\tau_i^2+2\sum_i n_i\tau_i(\bar\varepsilon_{i\cdot}-\bar\varepsilon_{\cdot\cdot})+\sum_i n_i(\bar\varepsilon_{i\cdot}-\bar\varepsilon_{\cdot\cdot})^2.
$$

El término del medio tiene esperanza cero. Para el último, $\sum_i n_i(\bar\varepsilon_{i\cdot}-\bar\varepsilon_{\cdot\cdot})^2=\sum_i n_i\bar\varepsilon_{i\cdot}^2-N\bar\varepsilon_{\cdot\cdot}^2$, porque $\sum_i n_i\bar\varepsilon_{i\cdot}=N\bar\varepsilon_{\cdot\cdot}$. Con $E(\bar\varepsilon_{i\cdot}^2)=\sigma^2/n_i$ y $E(\bar\varepsilon_{\cdot\cdot}^2)=\sigma^2/N$, su esperanza es $a\sigma^2-\sigma^2=(a-1)\sigma^2$. Dividiendo entre $a-1$ sale [(3.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#eq:dde03-ecm). $\blacksquare$

∎

El teorema dice por qué la F tiene sentido: el CME estima $\sigma^2$ pase lo que pase, y el $\text{CM}_{\text{trat}}$ estima lo mismo solo si los tratamientos no importan. Su cociente ronda 1 bajo $H_0$ y crece cuando los $\tau_i$ se alejan de cero. Para pasar de «ronda 1» a un valor p hace falta la normalidad.

**Teorema 3.8** (la prueba F de un factor). Si los errores son $N(0,\sigma^2)$ independientes y $H_0:\tau_1=\dots=\tau_a=0$ es cierta, entonces $\text{SC}_{\text{trat}}/\sigma^2\sim\chi^2_{a-1}$ y $\text{SCE}/\sigma^2\sim\chi^2_{N-a}$ son independientes, y

$$
F=\frac{\text{CM}_{\text{trat}}}{\text{CME}}\sim F_{a-1,\,N-a}.\tag{3.4}
$$

Se rechaza $H_0$ al nivel $\alpha$ si $F>F_{a-1,N-a;\alpha}$.

**Demostración · [Teorema 3.8](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-f).** Sea $V=\operatorname{col}(X)$, el espacio de los vectores constantes dentro de cada grupo, de dimensión $a$, que contiene a $\mathbf 1$. Descompón $\mathbb R^N=\operatorname{span}(\mathbf 1)\oplus W\oplus V^\perp$, con $W=V\ominus\operatorname{span}(\mathbf 1)$ de dimensión $a-1$ y $V^\perp$ de dimensión $N-a$. La proyección sobre $V$ reemplaza cada $y_{ij}$ por $\bar y_{i\cdot}$; la proyección sobre $\operatorname{span}(\mathbf 1)$, por $\bar y_{\cdot\cdot}$. Por tanto $P_Wy$ tiene entradas $\bar y_{i\cdot}-\bar y_{\cdot\cdot}$ y $\|P_Wy\|^2=\text{SC}_{\text{trat}}$, y $P_{V^\perp}y$ tiene entradas $y_{ij}-\bar y_{i\cdot}$ y $\|P_{V^\perp}y\|^2=\text{SCE}$. La media $E(y)=X\beta$ está en $V$, así que $P_{V^\perp}y=P_{V^\perp}\varepsilon$. Bajo $H_0$, $X\beta=\mu\mathbf 1$ y también $P_Wy=P_W\varepsilon$. Como $\varepsilon\sim N_N(0,\sigma^2I)$ y $W\perp V^\perp$, el teorema de Cochran ([Modelos lineales, cap. 3](https://aaramirez.github.io/mate-modelos-lineales/03-normal-en-rn-y-cochran.html)) da que $\|P_W\varepsilon\|^2/\sigma^2\sim\chi^2_{a-1}$ y $\|P_{V^\perp}\varepsilon\|^2/\sigma^2\sim\chi^2_{N-a}$ son independientes. El cociente de las dos, cada una entre sus grados de libertad, es $F_{a-1,N-a}$, y $\sigma^2$ se cancela. $\blacksquare$

∎

**Ejemplo 3.9** (la tabla de las tres harinas)

| Fuente | gl | SC | CM | F | p |
|---|---|---|---|---|---|
| Harina | 2 | 8,8420 | 4,4210 | 12,73 | 0,0006 |
| Error | 15 | 5,2096 | 0,3473 |  |  |
| Total | 17 | 14,0516 |  |  |  |

El valor crítico al 5 % es $F_{2,15;0{,}05}=3{,}68$, así que se rechaza: las harinas no dan la misma altura. El CME, $0{,}3473$, estima $\sigma^2$; su raíz, $0{,}589$ cm, es la dispersión típica de un pan alrededor de la media de su harina. Un intervalo del 95 % para una media de harina es $\bar y_{i\cdot}\pm t_{15;0{,}025}\sqrt{\text{CME}/6}=\bar y_{i\cdot}\pm0{,}513$: para la de fuerza, $(10{,}57;\ 11{,}60)$.

*Diagrama: **La tabla del análisis de la varianza como diagrama.** Arriba, la barra de SCT = 14,05 partida en SC harina = 8,84 (63 %, 2 grados de libertad) y SCE = 5,21 (37 %, 15 grados de libertad). Abajo, los cuadrados medios: 4,421 y 0,3473. A la derecha, su cociente: F = 12,73, con valor p 0,0006 y crítico 3,68. Las sumas se reparten; la F compara promedios por grado de libertad.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-5))

La F dice que alguna harina difiere, no cuál. Para eso se comparan los pares con el método de Tukey, que [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/06-comparaciones-multiples.html) demuestra y el [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html) lleva al diseño: dos medias difieren si su distancia supera $q_{3,15;0{,}05}\sqrt{\text{CME}/6}=3{,}673\cdot0{,}2406=0{,}884$. Fuerza contra integral, $1{,}6817$ ($p=0{,}0005$), y fuerza contra panadera, $1{,}14$ ($p=0{,}0115$), la superan; integral contra panadera, $0{,}5417$ ($p=0{,}28$), no. La de fuerza da el pan más alto y las otras dos no se distinguen con 18 panes.

Si el diseño no es balanceado, todo vale con las $n_i$: los estimadores, la partición y la F, con los mismos grados de libertad. Lo que se pierde es robustez: con grupos de tamaños muy distintos, una varianza mayor en el grupo chico infla la F, y el valor p deja de ser confiable.

> **Laboratorio interactivo: Tres harinas: mueve la diferencia entre medias y la varianza dentro de grupos y mira la tabla ANOVA, la F y su valor p**
>
> El laboratorio simula, con semilla fija, seis panes de cada harina: la de fuerza y la integral se separan de la panadera según el deslizador «Diferencia entre harinas» y cada pan se aleja de la media de su harina según «σ dentro de las harinas». La gráfica muestra los puntos por harina, sus medias y, abajo, la densidad $F_{2,15}$ con el valor crítico y la F observada. La lectura da la tabla completa y el valor p. El botón «Los datos de la panadería» carga las 18 alturas del experimento: la F debe dar 12,73. Busca una combinación de diferencia y σ que deje la F justo en el valor crítico.
>
> Simulación: la de fuerza está «diferencia» cm arriba de la panadera y la integral, la mitad de esa diferencia abajo. Con la misma semilla, los 18 ruidos son los mismos: al mover un deslizador cambia solo la escala, no el azar.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-lab-1

## Curvas de respuesta con polinomios ortogonales para factores cuantitativos

Las harinas son categorías: no tiene sentido preguntar por la «pendiente» de la altura en la harina. La levadura es distinta: 10, 15, 20 y 25 g/kg están en una escala, y la pregunta natural no es solo si las dosis difieren, sino **cómo** cambia la altura con la dosis. ¿Sube en recta? ¿Sube y se aplana? Los polinomios ortogonales responden partiendo la suma de cuadrados de la levadura en piezas con un grado de libertad cada una.

**Definición 3.10** (contrastes ortogonales y polinomios ortogonales). En un diseño balanceado, un contraste $L=\sum_i c_i\mu_i$ con $\sum_ic_i=0$ se estima con $\hat L=\sum_ic_i\bar y_{i\cdot}$ y tiene **suma de cuadrados** $\text{SC}_L=r\hat L^2/\sum_ic_i^2$, con un grado de libertad. Dos contrastes $c$ y $d$ son **ortogonales** si $\sum_ic_id_i=0$. Con $a$ niveles igualmente espaciados, los **polinomios ortogonales** (*orthogonal polynomials*) son los $a-1$ contrastes cuyos coeficientes son los valores en los niveles de polinomios de grado $1,2,\dots,a-1$ ortogonales entre sí. Para $a=4$: lineal $(-3,-1,1,3)$, cuadrático $(1,-1,-1,1)$ y cúbico $(-1,3,-3,1)$.

Los coeficientes salen de Gram-Schmidt aplicado a $1,x,x^2,x^3$ en los niveles codificados $x=-3,-1,1,3$, y escalados a enteros: el lineal es $x$; el cuadrático, $x^2-5$, dividido entre 4; el cúbico, $(x^3-\tfrac{41}{5}x)$ multiplicado por $\tfrac{5}{12}$. Las tablas clásicas los dan hasta $a=10$ o más; `numpy` los calcula con la factorización QR (ortogonal por triangular) de la matriz de Vandermonde. La suma de cuadrados de un contraste dividida por $\sigma^2$ es $\chi^2_1$ si el contraste vale cero, y su F, $\text{SC}_L/\text{CME}$, se compara con $F_{1,N-a}$.

**Proposición 3.11** (la partición de la suma de cuadrados en contrastes ortogonales). En un diseño balanceado con $a$ tratamientos, si $c_1,\dots,c_{a-1}$ son contrastes ortogonales dos a dos y ninguno es nulo, entonces

$$
\text{SC}_{\text{trat}}=\sum_{k=1}^{a-1}\text{SC}_{c_k},\tag{3.5}
$$

y bajo normalidad, si todos los contrastes valen cero, las $\text{SC}_{c_k}/\sigma^2$ son $\chi^2_1$ independientes entre sí y del SCE.

**Demostración · [Proposición 3.11](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-partcontr).** Sea $m=(\bar y_{1\cdot},\dots,\bar y_{a\cdot})^\top\in\mathbb R^a$. Los vectores $u_k=c_k/\|c_k\|$, $k=1,\dots,a-1$, son unitarios y perpendiculares entre sí; también lo son a $u_0=\mathbf 1/\sqrt a$, porque cada $c_k$ suma cero. Son $a$ vectores ortonormales en $\mathbb R^a$: una base. Por Parseval, $\|m\|^2=\sum_{k=0}^{a-1}(u_k^\top m)^2$. El primer término es $(u_0^\top m)^2=(\sum_i\bar y_{i\cdot})^2/a=a\bar y_{\cdot\cdot}^2$, así que

$$
\sum_{k=1}^{a-1}(u_k^\top m)^2=\sum_i\bar y_{i\cdot}^2-a\bar y_{\cdot\cdot}^2=\sum_i(\bar y_{i\cdot}-\bar y_{\cdot\cdot})^2.
$$

Multiplica por $r$: a la derecha queda $\text{SC}_{\text{trat}}$, y a la izquierda cada término es $r(c_k^\top m)^2/\|c_k\|^2=\text{SC}_{c_k}$. Para la distribución, cada $\text{SC}_{c_k}$ es el cuadrado de la proyección de $y$ sobre un vector de $W$ (el que vale $c_{ki}$ en las unidades del grupo $i$); esos $a-1$ vectores son perpendiculares entre sí, y Cochran da $\chi^2_1$ independientes, como en [Teorema 3.8](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-f). $\blacksquare$

∎

**Ejemplo 3.12** (la levadura sube y se aplana). Las medias por dosis son $6{,}958$; $8{,}170$; $9{,}126$ y $9{,}050$. El análisis de la varianza da SC levadura $15{,}2997$ (3 gl), SCE $2{,}3448$ (16 gl), $\text{CME}=0{,}1465$ y $F=34{,}80$. El contraste lineal vale $\hat L_1=-3(6{,}958)-8{,}170+9{,}126+3(9{,}050)=7{,}232$, con $\text{SC}=5\cdot7{,}232^2/20=13{,}0755$ y $F=89{,}2$. El cuadrático, $\hat L_2=-1{,}288$, da SC $2{,}0737$ y $F=14{,}15$ ($p=0{,}0017$). El cúbico, $\hat L_3=-0{,}776$, da SC $0{,}1505$ y $F=1{,}03$ ($p=0{,}33$). Las tres suman $15{,}2997$. La curva es una parábola: sube con la dosis, pero cada vez menos, y el cúbico no aporta. La parábola ajustada tiene su vértice cerca de 23 g/kg, entre las dos dosis más altas: el [cap. 12](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html) vuelve a buscar ese máximo con más cuidado.

*Diagrama: **Los polinomios ortogonales para cuatro niveles.** Tres paneles sobre las dosis 10, 15, 20 y 25 g/kg: el lineal $(-3,-1,1,3)$ es una recta, el cuadrático $(1,-1,-1,1)$ una U y el cúbico $(-1,3,-3,1)$ una S. Debajo de cada uno, sus coeficientes suman cero y la suma de sus cuadrados es 20, 4 y 20. Cualquier par tiene producto punto cero: por eso sus sumas de cuadrados no se pisan.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-6))

*Diagrama: **La levadura: la curva y su suma de cuadrados.** A la izquierda, las 20 alturas contra la dosis, las cuatro medias y dos ajustes: la recta (punteada) y la parábola (continua), que sigue a las medias mucho mejor. A la derecha, la barra de la SC de la levadura, 15,30, partida en lineal 13,08, cuadrático 2,07 y cúbico 0,15, con sus F.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-7))

> **Laboratorio interactivo: Cantidad de levadura en cuatro niveles: mira cómo los contrastes lineal, cuadrático y cúbico reparten la suma de cuadrados**
>
> Con «Los datos de la panadería», el laboratorio usa las 20 alturas del experimento de la levadura. Elige el grado del polinomio (recta, parábola o cúbica) y mira cómo la curva ajustada se acerca a las medias y cómo se llena la barra de la suma de cuadrados con cada contraste. Con «Simular», los deslizadores fijan la pendiente y la curvatura de la curva verdadera y la semilla genera cinco panes por dosis; la lectura da las tres sumas de cuadrados, sus F y valores p, y comprueba que suman la SC de la levadura. Pon la curvatura en cero y mira cuánto se lleva el contraste cuadrático solo por azar.
>
> Simulación: la curva verdadera es 8,6 + pendiente·u/2 + curvatura·(u² − 5/9), con u la dosis codificada de −1 a 1, y cinco panes por dosis con σ = 0,38 cm. Los deslizadores solo actúan en «Simular».
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-lab-2

## Potencia y tamaño de muestra: la F no central

Antes de hornear hay que decidir cuántos panes. Con pocos, una diferencia real puede pasar inadvertida; con muchos, se gasta harina de más. La cuenta exige saber cómo se distribuye la F cuando $H_0$ es falsa.

**Definición 3.13** (χ² y F no centrales). Si $Z\sim N_k(\delta,I)$, la ley de $\|Z\|^2$ depende de $\delta$ solo a través de $\lambda=\|\delta\|^2$ y se llama **χ² no central** (*noncentral chi-squared*) con $k$ grados de libertad y **parámetro de no centralidad** (*noncentrality parameter*) $\lambda$, $\chi^2_k(\lambda)$. Si $U\sim\chi^2_m(\lambda)$ y $V\sim\chi^2_n$ son independientes, $(U/m)/(V/n)$ tiene **distribución F no central** (*noncentral F distribution*) $F_{m,n}(\lambda)$. Con $\lambda=0$ son las centrales.

**Teorema 3.14** (la F bajo la alternativa). Con errores normales y $\sum_in_i\tau_i=0$, la F de [(3.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#eq:dde03-F) tiene distribución $F_{a-1,N-a}(\lambda)$ con

$$
\lambda=\frac{\sum_in_i\tau_i^2}{\sigma^2},\qquad\text{y en el caso balanceado}\quad\lambda=\frac{r\sum_i\tau_i^2}{\sigma^2}.\tag{3.6}
$$

La potencia de la prueba de nivel $\alpha$ es $P\bigl(F_{a-1,N-a}(\lambda)>F_{a-1,N-a;\alpha}\bigr)$.

**Demostración · [Teorema 3.14](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-potencia).** Con la descomposición de la demostración de [Teorema 3.8](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-f), $P_{V^\perp}y=P_{V^\perp}\varepsilon$ sigue igual: $\text{SCE}/\sigma^2\sim\chi^2_{N-a}$. Ahora $P_Wy=P_WX\beta+P_W\varepsilon$. El vector $X\beta$ vale $\mu+\tau_i$ en las unidades del grupo $i$, y su proyección sobre $W$ le resta su media ponderada, que es $\mu$ porque $\sum_in_i\tau_i=0$: $P_WX\beta$ vale $\tau_i$ en el grupo $i$ y $\|P_WX\beta\|^2=\sum_in_i\tau_i^2$. En una base ortonormal de $W$, $P_Wy/\sigma$ tiene coordenadas $N_{a-1}(\delta,I)$ con $\|\delta\|^2=\sum_in_i\tau_i^2/\sigma^2$, así que $\text{SC}_{\text{trat}}/\sigma^2\sim\chi^2_{a-1}(\lambda)$, independiente de SCE como antes. El cociente es $F_{a-1,N-a}(\lambda)$ por definición. $\blacksquare$

∎

El teorema conecta con [(3.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#eq:dde03-ecm): $E(\text{CM}_{\text{trat}})=\sigma^2(1+\lambda/(a-1))$. La potencia crece con $\lambda$ (la F no central es estocásticamente creciente en $\lambda$, un resultado que aquí solo se usa; ver [Inferencia, cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html)), y $\lambda$ crece con $r$ en línea recta: duplicar los panes duplica $\lambda$. Los programas usan el **tamaño del efecto $f$ de Cohen** (*Cohen's f*), $f=\sqrt{\sum_i\tau_i^2/a}\,/\sigma$, con el que $\lambda=Nf^2$ en el caso balanceado.

**Ejemplo 3.15** (cuántos panes por harina). La panadería quiere detectar, con potencia 0,8 al 5 %, una harina 1 cm más alta que las otras dos, con $\sigma=0{,}7$ cm. Los efectos son $\tau=(\tfrac23,-\tfrac13,-\tfrac13)$, $\sum\tau_i^2=\tfrac23$ y $f=\sqrt{2/9}/0{,}7=0{,}673$. Con $r=6$, $\lambda=6\cdot\tfrac23/0{,}49=8{,}16$, el crítico es $F_{2,15;0{,}05}=3{,}68$ y la potencia, $0{,}632$: el experimento de las harinas tenía una probabilidad de casi 4 en 10 de no ver esa diferencia. `FTestAnovaPower` pide $N=24{,}5$ panes en total; redondeando hacia arriba, 9 por harina, con $\lambda=12{,}24$ y potencia $0{,}845$ (con 8 por harina sería $0{,}790$).

¿Y si no se sabe cómo se reparten los efectos? Hay una cota útil, que aquí se enuncia con su idea: si lo único que se pide es detectar que **dos** tratamientos difieren en al menos $D$, el caso más difícil es el de los demás en el punto medio, y como $(\tau_1-\tau_2)^2\le2(\tau_1^2+\tau_2^2)$, se cumple $\sum_i\tau_i^2\ge D^2/2$, es decir, $\lambda\ge rD^2/(2\sigma^2)$. La potencia calculada con ese $\lambda$ es una cota inferior para toda configuración con esa diferencia máxima (Montgomery, *Design and Analysis of Experiments*, cap. 3). Con $D=1$ y $\sigma=0{,}7$ hacen falta 11 panes por harina.

*Diagrama: **La F central y la no central.** Dos densidades sobre el eje F: la central $F_{2,15}$, que baja desde el cero, y la no central con $\lambda=8{,}16$, más baja y corrida a la derecha. La vertical en el crítico 3,68 corta 0,05 de la central (el nivel) y 0,632 de la no central, sombreada (la potencia).* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-8))

*Diagrama: **La potencia contra el número de panes por harina.** La potencia de la F al 5 % cuando una harina es 1 cm más alta y $\sigma=0{,}7$, para $r$ de 2 a 15: sube de 0,14 a 0,98. Con $r=6$, el experimento hecho, vale 0,63; la primera $r$ que pasa la línea de 0,8 es 9.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-9))

> **Laboratorio interactivo: Potencia con la F no central: mueve el número de réplicas y las diferencias entre harinas y mira cómo la F no central se separa de la central y crece la potencia**
>
> Mueve las réplicas por harina, la diferencia de la harina más alta y σ. La gráfica dibuja la F central y la no central con el crítico y sombrea la potencia; encima, el histograma de las F de experimentos simulados con semilla, por tandas, para que veas que la fórmula y la simulación coinciden. La lectura da λ, el crítico, la potencia exacta y la simulada. Busca la $r$ mínima con potencia 0,8 y compárala con la del ejemplo.
>
> Cada experimento simulado hornea r panes de cada harina: la más alta con media 10 + 2d/3 y las otras dos con 10 − d/3, todos con ruido normal de desviación σ. La simulación corre por tandas: la lectura se actualiza mientras se llena el histograma.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-lab-3

### Práctica (en la terminal): Cuántos panes hornear, con la fórmula y con una simulación

Vas a pedirle a `statsmodels` el tamaño de muestra para la potencia 0,8 y a comprobarlo simulando experimentos. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `potencia_harinas.py` en esa carpeta.

```
"""¿Cuántos panes por harina hacen falta? Potencia de la F con la F no central y con simulación.

Uso: python potencia_harinas.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
from statsmodels.stats.power import FTestAnovaPower
from panaderia import cargar

d = cargar("dca")
print(d.groupby("harina")["altura"].agg(["mean", "std"]).round(4))

# El efecto que queremos detectar: una harina 1 cm más alta que las otras dos, sigma = 0,7 cm
sigma, a = 0.7, 3
tau = np.array([2, -1, -1]) / 3            # efectos que suman cero
f = np.sqrt(np.mean(tau**2)) / sigma       # tamaño del efecto f de Cohen
print(f"f = {f:.3f}")

potencia = FTestAnovaPower()
N = potencia.solve_power(effect_size=f, alpha=0.05, power=0.8, k_groups=a)
r = int(np.ceil(N / a))
print(f"FTestAnovaPower pide N = {N:.1f} panes: {r} por harina")

def potencia_exacta(r):
    gl1, gl2 = a - 1, a * r - a
    lam = r * np.sum(tau**2) / sigma**2    # parámetro de no centralidad
    critico = stats.f.ppf(0.95, gl1, gl2)
    return stats.ncf.sf(critico, gl1, gl2, lam), lam

rng = np.random.default_rng(2026)
def potencia_simulada(r, veces=5000):
    rechazos = 0
    for _ in range(veces):
        grupos = [10 + t + rng.normal(0, sigma, r) for t in tau]
        rechazos += stats.f_oneway(*grupos).pvalue < 0.05
    return rechazos / veces

for rr in (6, r):
    exacta, lam = potencia_exacta(rr)
    print(f"r = {rr}: lambda = {lam:.2f}, potencia exacta = {exacta:.3f}, simulada = {potencia_simulada(rr):.3f}")

rs = np.arange(2, 16)
plt.plot(rs, [potencia_exacta(x)[0] for x in rs], "o-", label="F no central")
plt.axhline(0.8, ls="--", color="k", label="potencia 0,8")
plt.xlabel("panes por harina (r)")
plt.ylabel("potencia")
plt.title("Una harina 1 cm más alta, sigma = 0,7 cm")
plt.legend()
plt.savefig("potencia_harinas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python potencia_harinas.py
```

**Qué observar:** primero salen las medias y desviaciones de las tres harinas (fuerza $11{,}0833$, integral $9{,}4017$, panadera $9{,}9433$). Después, $f=0{,}673$ y «`N = 24.5` panes: 9 por harina». Con $r=6$, $\lambda=8{,}16$, potencia exacta $0{,}632$ y simulada $0{,}622$; con $r=9$, $\lambda=12{,}24$, exacta $0{,}845$ y simulada $0{,}849$. La simulación coincide con la F no central hasta el azar de 5000 experimentos (un error estándar de unos $0{,}006$). La gráfica `potencia_harinas.png` es la curva de la figura de esta sección.

## La prueba de aleatorización como respaldo de la F

La F supone errores normales con la misma varianza. Con las harinas, la desviación estándar de la integral ($0{,}83$) triplica la de la panadera ($0{,}28$), y la prueba de Levene da $p=0{,}036$: hay motivo para dudar. Fisher tenía una respuesta que no necesita ningún supuesto sobre los errores, solo el sorteo que se hizo.

**Definición 3.16** (prueba de aleatorización). Bajo la **hipótesis nula aguda** (*sharp null hypothesis*) de que la harina no cambia la altura de **ningún** pan, cada pan habría medido lo mismo con cualquier harina, y las 18 alturas están fijas; lo único aleatorio es qué harina le tocó a cada pan. La **distribución de aleatorización** (*randomization distribution*) de un estadístico $T$ es la de sus valores sobre todas las asignaciones posibles del diseño, cada una con la misma probabilidad, y el valor p de la **prueba de aleatorización** (*randomization test*) es la proporción de asignaciones con $T$ mayor o igual que el observado.

**Proposición 3.17** (la prueba de aleatorización es exacta). Bajo la hipótesis nula aguda, si la asignación se sorteó con probabilidad uniforme entre las $M$ posibles, el valor p de la prueba de aleatorización cumple $P(p\le\alpha)\le\alpha$ para todo $\alpha\in(0,1)$.

**Demostración · [Proposición 3.17](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-valida).** Las alturas están fijas, así que $T$ es una función $T(g)$ de la asignación $g$ y el valor p es $p(g)=\#\{h:T(h)\ge T(g)\}/M$. Sea $A=\{g:p(g)\le\alpha\}$. Si $A$ es vacío, no hay nada que probar. Si no, sea $g^*\in A$ con el menor valor de $T$ dentro de $A$. Todo $g\in A$ cumple $T(g)\ge T(g^*)$, así que $A\subseteq\{h:T(h)\ge T(g^*)\}$, un conjunto con $p(g^*)M\le\alpha M$ elementos. Como la asignación observada es uniforme entre las $M$, $P(p\le\alpha)=|A|/M\le\alpha$. $\blacksquare$

∎

Con 17 millones de asignaciones no se recorren todas: se toma una muestra de permutaciones al azar. Con 10 000 permutaciones de las alturas (semilla 2026), solo 2 dan una F de 12,73 o más: $p=0{,}0002$, del mismo orden que el $0{,}0006$ de la F teórica. Si se quiere que la versión por muestreo también sea exacta, se usa $(1+k)/(B+1)$ con $k$ excesos en $B$ permutaciones: $3/10\,001=0{,}0003$. La prueba de Welch, que no supone varianzas iguales, da $F=12{,}81$ con 2 y 8,6 grados de libertad y $p=0{,}0027$. Las tres coinciden en lo que importa.

¿Por qué se parecen tanto la distribución de aleatorización y la F teórica? Pitman (1938) mostró que los primeros momentos de la F por permutaciones coinciden aproximadamente con los de la $F_{a-1,N-a}$ (Welch, en 1937, lo había hecho para bloques y cuadrados latinos), de modo que la F normal es una buena aproximación de la prueba exacta de aleatorización aunque los errores no sean normales; aquí solo se enuncia. Ese es el argumento de Fisher para usar la F en experimentos aleatorizados: el sorteo justifica la prueba, y la normalidad solo da una manera cómoda de calcularla. Las pruebas de permutación en general, con sus variantes por rangos, son tema de [Inferencia](https://aaramirez.github.io/mate-inferencia/11-rangos-y-rachas.html).

*Diagrama: **La F por permutaciones contra la F teórica.** El histograma de las 10 000 F que salen de reasignar al azar las 18 alturas a las tres harinas, con la densidad $F_{2,15}$ encima: casi coinciden. Una vertical en la F observada, 12,73, muy a la derecha: solo 2 de las 10 000 reasignaciones la alcanzan.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-diagrama-10))

> **Laboratorio interactivo: La prueba de aleatorización: reasigna los panes a las harinas mil veces con semilla fija y mira cómo la distribución de la F por permutaciones se parece a la F teórica**
>
> Las 18 alturas son las del experimento. Elige cuántas reasignaciones hacer (de 1000 a 10 000) y pulsa «Reasignar»: el laboratorio baraja las harinas con la semilla, por tandas, y llena el histograma de las F sobre la densidad $F_{2,15}$. La lectura da cuántas F igualan o superan la observada, el valor p por permutaciones, el de la F teórica y una reasignación de ejemplo. Con «Una reasignación» ves una sola barajada con su tabla y su F.
>
> Bajo la hipótesis nula aguda, cada pan habría medido lo mismo con cualquier harina: se barajan las 18 etiquetas (seis de cada harina) sobre las alturas fijas y se recalcula la F. El eje se corta en 14; las F más grandes cuentan igual en la lectura.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#03-lab-4

Antes de decidir, conviene mirar los residuos $y_{ij}-\bar y_{i\cdot}$: un gráfico normal, los residuos contra el orden de horneado (si suben con el turno, el horno se fue calentando y la aleatorización lo convirtió en error) y la dispersión por grupo. Esas herramientas son las de [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/07-diagnostico.html); con las harinas, la prueba de Shapiro-Wilk sobre los residuos da $p=0{,}996$.

## Ventajas y desventajas

**Ventajas.** Es el diseño más **simple** de planear, de aleatorizar y de analizar. Es **flexible**: admite cualquier número de tratamientos y de réplicas, y los grupos de distinto tamaño no complican el análisis. Deja **el máximo de grados de libertad para el error**, $N-a$, porque no gasta ninguno en bloques. Si una unidad se pierde (un pan que se cae), el análisis sigue igual con $n_i$ distintos. Y su análisis está respaldado por el propio sorteo, con la prueba de aleatorización.

**Desventajas.** Toda la heterogeneidad de las unidades va al error. Si los panes se hornean en cuatro hornos que no calientan igual, la diferencia entre hornos infla el CME, la F se achica y una diferencia real de harinas puede no verse: el [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) muestra que, con los datos de los hornos, la misma comparación pasa de $p=0{,}25$ a $p=0{,}0015$ al bloquear. Por eso el diseño completamente aleatorizado es la elección cuando las unidades son homogéneas o cuando no hay manera de agruparlas, y conviene cambiarlo cuando se conoce una fuente de variación que se puede controlar.

> **En la práctica.** **El diseño completamente aleatorizado en el software y en la industria.** En Python, `statsmodels.formula.api.ols("altura ~ C(harina)")` con `anova_lm` da la tabla, `pairwise_tukeyhsd` las comparaciones y `FTestAnovaPower` el tamaño de muestra; en R, `aov(altura ~ harina)`, `TukeyHSD` y `power.anova.test`. Las plataformas de experimentación en línea de los productos digitales grandes corren miles de pruebas A/B al año con este diseño, y los artículos públicos de Kohavi y colegas sobre experimentación en línea insisten en lo mismo que este capítulo: calcular la potencia antes y no detener la prueba cuando el valor p se ve bonito. Los ensayos clínicos aleatorizados declaran su tamaño de muestra y su análisis antes de empezar en registros públicos como ClinicalTrials.gov. En el ajuste de hiperparámetros de modelos de aprendizaje automático, comparar varias configuraciones con varias semillas cada una es un diseño de un factor, y la F o su versión por permutaciones dice si las diferencias superan el ruido de la semilla.

## Ejercicios

**Ejercicio 3.1** ★☆☆. ¿Cuántas asignaciones distintas tiene un diseño completamente aleatorizado de 4 dosis de levadura con 5 panes cada una? ¿Y uno de 2 tratamientos con 10 unidades cada uno?

**Pista.** Es el coeficiente multinomial $N!/(n_1!\cdots n_a!)$.

**Solución.** $20!/(5!)^4=11\,732\,745\,024$ para la levadura y $20!/(10!)^2=184\,756$ para el segundo.

**Ejercicio 3.2** ★☆☆. Con las sumas de cuadrados de la levadura (SC levadura $15{,}2997$ con 3 gl y SCE $2{,}3448$ con 16 gl), arma la tabla del análisis de la varianza y comprueba que $F=34{,}80$.

**Pista.** Divide cada SC entre sus grados de libertad.

**Solución.** $\text{CM}=15{,}2997/3=5{,}0999$ y $\text{CME}=2{,}3448/16=0{,}14655$; $F=5{,}0999/0{,}14655=34{,}80$, con 3 y 16 gl y $p=3\cdot10^{-7}$. SCT $=17{,}6445$ con 19 gl.

**Ejercicio 3.3** ★★☆. Con las medias de las harinas, calcula la suma de cuadrados del contraste «fuerza contra el promedio de las otras dos», $c=(-1,2,-1)$ en el orden panadera, fuerza, integral, y la del contraste ortogonal a él, $(1,0,-1)$. Comprueba que suman la SC de la harina.

**Pista.** $\text{SC}_L=r\hat L^2/\sum c_i^2$ con $r=6$.

**Solución.** $\hat L_1=2(11{,}0833)-9{,}9433-9{,}4017=2{,}8217$ y $\text{SC}=6\cdot2{,}8217^2/6=7{,}9617$. $\hat L_2=9{,}9433-9{,}4017=0{,}5417$ y $\text{SC}=6\cdot0{,}5417^2/2=0{,}8802$. La suma es $8{,}842$, la SC de la harina, como dice [Proposición 3.11](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#dde03-partcontr).

**Ejercicio 3.4** ★★☆. Demuestra que en el caso balanceado $\text{SC}_{\text{trat}}=\sum_i y_{i\cdot}^2/r-y_{\cdot\cdot}^2/N$, con $y_{i\cdot}$ y $y_{\cdot\cdot}$ los totales, y úsala con los totales de las harinas ($59{,}66$; $66{,}50$; $56{,}41$).

**Pista.** Desarrolla $r\sum_i(\bar y_{i\cdot}-\bar y_{\cdot\cdot})^2$ y usa $\bar y_{i\cdot}=y_{i\cdot}/r$.

**Solución.** $r\sum_i(\bar y_{i\cdot}-\bar y_{\cdot\cdot})^2=r\sum_i\bar y_{i\cdot}^2-ar\bar y_{\cdot\cdot}^2=\sum_iy_{i\cdot}^2/r-y_{\cdot\cdot}^2/N$. Con los datos: $(59{,}66^2+66{,}50^2+56{,}41^2)/6-182{,}57^2/18=1860{,}6089-1851{,}7669=8{,}842$.

**Ejercicio 3.5** ★★☆. La panadería quiere detectar una diferencia de 0,8 cm entre la de fuerza y las otras dos (las otras dos iguales) con $\sigma=0{,}6$. Calcula $\lambda$ en función de $r$ y la potencia con $r=6$ usando una tabla o un programa.

**Pista.** $\tau=(\tfrac23,-\tfrac13,-\tfrac13)\cdot0{,}8$ y $\lambda=r\sum\tau_i^2/\sigma^2$.

**Solución.** $\sum\tau_i^2=\tfrac23\cdot0{,}64=0{,}4267$ y $\lambda=r\cdot0{,}4267/0{,}36=1{,}185\,r$. Con $r=6$, $\lambda=7{,}11$ y, con `stats.ncf.sf(3.682, 2, 15, 7.11)`, la potencia es $0{,}57$.

**Ejercicio 3.6** ★★★. Demuestra que en el modelo de un factor con errores independientes de varianza $\sigma^2$, la diferencia de dos medias de grupo tiene varianza $\sigma^2(1/n_i+1/n_k)$, y que, con $N$ fijo y dos tratamientos, esa varianza es mínima cuando $n_1=n_2$.

**Pista.** Las medias de grupos distintos son independientes. Para el mínimo, minimiza $1/n+1/(N-n)$.

**Solución.** $\operatorname{Var}(\bar y_{i\cdot}-\bar y_{k\cdot})=\sigma^2/n_i+\sigma^2/n_k$ porque los grupos no comparten unidades. Con $g(n)=1/n+1/(N-n)$, $g'(n)=-1/n^2+1/(N-n)^2=0$ si $n=N/2$, y $g''>0$: el mínimo es $4/N$, en el diseño balanceado.

**Ejercicio 3.7** ★★★. Demuestra que en el caso balanceado con $a=2$ la F de [(3.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html#eq:dde03-F) es el cuadrado de la $t$ de dos muestras con varianza combinada.

**Pista.** Con dos grupos, $\bar y_{1\cdot}-\bar y_{\cdot\cdot}=(\bar y_{1\cdot}-\bar y_{2\cdot})/2$.

**Solución.** $\text{SC}_{\text{trat}}=r[(\bar y_1-\bar y_2)^2/4+(\bar y_1-\bar y_2)^2/4]=r(\bar y_1-\bar y_2)^2/2$ con 1 gl, y $\text{CME}=s_p^2$, la varianza combinada. Entonces $F=r(\bar y_1-\bar y_2)^2/(2s_p^2)=\bigl[(\bar y_1-\bar y_2)/(s_p\sqrt{2/r})\bigr]^2=t^2$.

**Ejercicio 3.8** ★★★. Comprueba que los vectores $(-3,-1,1,3)$, $(1,-1,-1,1)$ y $(-1,3,-3,1)$ son ortogonales dos a dos y que cada uno es ortogonal a $(1,1,1,1)$. Luego halla los coeficientes del contraste cuadrático para tres niveles igualmente espaciados.

**Pista.** Para tres niveles, busca $c=(c_1,c_2,c_3)$ simétrico, que sume cero y sea perpendicular a $(-1,0,1)$.

**Solución.** Los productos punto son $-3+1-1+3=0$, $3-3-3+3=0$ y $-1-3+3+1=0$, y cada vector suma cero. Para tres niveles, el lineal es $(-1,0,1)$ y el cuadrático debe ser simétrico, $(c,d,c)$, con $2c+d=0$: $(1,-2,1)$.

## Con la IA

### Prompt para la IA: Ayúdame a planear un experimento de un factor

```
Quiero comparar varios tratamientos con un diseño completamente aleatorizado. Te voy a contar qué comparo, qué mido y cuánta variación espero. Pregúntame lo que falte para calcular el tamaño de muestra con la F no central (la diferencia mínima que me importa, σ, el nivel y la potencia), haz la cuenta conmigo paso a paso y dime cómo sortear la asignación con una semilla. Si mis unidades no son homogéneas, adviérteme.
```

### Prompt para la IA: Revisa mi demostración de la esperanza del cuadrado medio

```
Te voy a pasar mi demostración de que E(CM de tratamientos) = σ² + Σ nᵢτᵢ²/(a − 1) en el modelo de un factor. Revisa dónde uso la restricción Σ nᵢτᵢ = 0, la independencia de los errores y la esperanza de ε̄ᵢ² y de ε̄..². Señala el primer paso flojo sin darme la demostración completa.
```

## La idea clave

En el diseño completamente aleatorizado, cada tratamiento se sortea entre unidades que se suponen iguales, y el sorteo es lo que permite atribuir las diferencias al tratamiento. El modelo de un factor parte la variación total en lo que hay entre los tratamientos y lo que hay dentro de ellos; el cuadrado medio del error estima $\sigma^2$ siempre y el de los tratamientos solo cuando estos no importan, así que su cociente, la F, ronda 1 bajo la hipótesis nula y crece con la señal. Con normalidad la F es exacta, y la F no central dice cuántas réplicas hacen falta; sin normalidad, la prueba de aleatorización da la respuesta con el sorteo solo. Si el factor es cuantitativo, los polinomios ortogonales dicen qué forma tiene la curva. **Si las unidades son homogéneas, basta aleatorizar y replicar: la F compara la variación entre tratamientos con la de dentro.**

## Pruébate

### Pruébate

- **¿Qué condición deben cumplir las unidades para que convenga un diseño completamente aleatorizado?**
  Respuesta: Ser homogéneas: que ninguna fuente de variación conocida las separe en grupos.
- **¿Por qué no se pueden estimar $\mu$ y cada $\tau_i$ por separado?**
  Respuesta: Porque las indicadoras suman la columna de unos y la matriz de diseño tiene rango $a$, no $a+1$; solo las medias $\mu+\tau_i$ y los contrastes son estimables.
- **¿Qué estima el CME y qué estima el cuadrado medio de tratamientos?**
  Respuesta: El CME estima $\sigma^2$; el de tratamientos estima $\sigma^2+\sum n_i\tau_i^2/(a-1)$.
- **¿Cuántos grados de libertad tiene cada contraste de los polinomios ortogonales y cuánto suman sus sumas de cuadrados?**
  Respuesta: Uno cada uno; las $a-1$ sumas suman la suma de cuadrados de tratamientos.
- **¿Qué pasa con $\lambda$ si se duplica el número de réplicas?**
  Respuesta: Se duplica, porque $\lambda=r\sum\tau_i^2/\sigma^2$.
- **¿Qué supone la prueba de aleatorización?**
  Respuesta: Solo que la asignación se sorteó y la hipótesis nula aguda: no supone normalidad ni varianzas iguales.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la prueba de Levene y en qué se diferencia de la de Bartlett para comparar varianzas entre grupos?
   Pista: busca «Levene test vs Bartlett test robustness».
2. ¿Cómo funciona el ANOVA de Welch y por qué tiene grados de libertad del error no enteros?
   Pista: busca «Welch one-way ANOVA degrees of freedom».
3. ¿Qué es la prueba de Kruskal-Wallis y cuándo se prefiere a la F?
   Pista: busca «Kruskal-Wallis test assumptions».
4. ¿Qué es CUPED (*controlled-experiment using pre-experiment data*) y cómo reduce la varianza de una prueba A/B usando datos de antes del experimento?
   Pista: busca «CUPED variance reduction Deng Kohavi».
5. ¿Qué problema tiene mirar el valor p de una prueba A/B todos los días y detenerla cuando sale significativo?
   Pista: busca «peeking problem sequential testing A/B».

## Para saber más

### Para saber más

- [Completely randomized design](https://en.wikipedia.org/wiki/Completely_randomized_design) · el diseño, su aleatorización y su análisis, en inglés
- [One-way analysis of variance](https://en.wikipedia.org/wiki/One-way_analysis_of_variance) · el modelo de un factor y la tabla, en inglés
- [Completely randomized designs (NIST, el instituto de normas de Estados Unidos)](https://www.itl.nist.gov/div898/handbook/pri/section3/pri331.htm) · el manual de estadística de ingeniería del NIST, en inglés
- [Noncentral F-distribution](https://en.wikipedia.org/wiki/Noncentral_F-distribution) · la distribución de la F bajo la alternativa, en inglés
- [FTestAnovaPower en statsmodels](https://www.statsmodels.org/stable/generated/statsmodels.stats.power.FTestAnovaPower.html) · potencia y tamaño de muestra del análisis de la varianza, en inglés
- [Permutation test](https://en.wikipedia.org/wiki/Permutation_test) · las pruebas de permutación y de aleatorización, en inglés
