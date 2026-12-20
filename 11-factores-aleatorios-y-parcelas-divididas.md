---
titulo: "Factores aleatorios, anidados y parcelas divididas"
curso: "Diseño de experimentos"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Factores aleatorios, anidados y parcelas divididas

*Subir y bajar la temperatura de un horno cuesta una hora; cambiar la harina de una bandeja, un minuto. Si la panadería fija la temperatura una vez por hornada y sortea las harinas en las bandejas, el experimento tiene dos tamaños de unidad y, con ellos, dos errores. Este capítulo separa los factores fijos de los aleatorios, deduce las esperanzas de los cuadrados medios que dicen qué va en el denominador de cada F, trata los factores anidados (lotes dentro de proveedores), analiza las parcelas divididas de la panadería y termina con las medidas repetidas, que son parcelas divididas en el tiempo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí los factores fueron **fijos**, cada tratamiento se asignó a un pan y toda F se dividía por un único cuadrado medio del error, aun con los bloques del [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) y del [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html). Este capítulo rompe eso. Un factor puede ser una muestra de una población (los días, los lotes de harina), y su varianza entra en la esperanza de otros cuadrados medios. Y un factor difícil de cambiar va a unidades grandes (hornadas) y uno fácil a unidades chicas dentro de ellas (bandejas), cada uno con el error de su unidad. Los componentes de la varianza, la máxima verosimilitud restringida (REML) y el mejor predictor lineal insesgado (BLUP) están en [Modelos lineales, cap. 12](https://aaramirez.github.io/mate-modelos-lineales/12-efectos-aleatorios.html); aquí se usan para armar cada prueba.

## Factores fijos y aleatorios en un diseño (los componentes de la varianza están en Modelos lineales)

> **Imagínalo así.** Una cadena de cafeterías prueba dos recetas de pastel en las cocinas de cinco sucursales. Si la pregunta es «¿qué receta va en estas cinco?», las sucursales son fijas. Si la pregunta es «¿qué receta va en las ochenta sucursales de la cadena?», las cinco son una muestra, y la receta solo gana si gana pese a cómo varían las cocinas. La segunda pregunta es más exigente: la diferencia entre recetas se compara con cuánto cambia esa diferencia de una cocina a otra, no solo con el ruido de cada pastel.

**Observación 11.1** (La panadería). La panadería ficticia del curso quiere el pan más alto; la respuesta es la altura en centímetros. En este capítulo prueba tres temperaturas del horno (180, 200 y 220 °C) y tres harinas (panadera, de fuerza e integral) durante cuatro días. Cada día hornea tres hornadas, una por temperatura en orden al azar, y en cada hornada pone las tres harinas en bandejas sorteadas: 36 panes. Los datos son ficticios; los genera `panaderia.py` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) con semilla 2026 (`cargar("parcelas")`).

Un factor es **fijo** (*fixed*) si sus niveles son los únicos que interesan y se eligieron a propósito: las tres harinas, las tres temperaturas. Es **aleatorio** (*random*) si sus niveles son una muestra de una población más grande y la conclusión debe valer para toda ella: los cuatro días del experimento entre todos los días en que la panadería hornea, los sacos de harina entre todos los que entrega un molino, los panaderos de un turno entre todos los que podría contratar. Con un factor aleatorio, su efecto en cada nivel es una variable aleatoria $N(0,\sigma^2_\cdot)$ y lo que se estima es esa varianza; [Modelos lineales, cap. 12](https://aaramirez.github.io/mate-modelos-lineales/12-efectos-aleatorios.html) da los estimadores, la correlación intraclase y REML.

En un diseño, la distinción cambia tres cosas: la **amplitud de la inferencia** (esos cuatro días o los días de la panadería), las **esperanzas de los cuadrados medios** (y con ellas el denominador de cada F) y la **estructura del error**, porque la unidad a la que se aplica un tratamiento, una hornada o un pan, es en sí un efecto aleatorio.

*Diagrama: **¿Fijo o aleatorio, cruzado o anidado?** Un árbol para clasificar cada factor de un diseño. Primera pregunta: ¿los niveles se eligieron porque interesan en sí mismos? Sí: fijo (harina, temperatura). No, son una muestra: aleatorio (día, lote, panadero). Segunda: ¿cada nivel de este factor aparece con todos los niveles del otro? Sí: cruzados (harina × temperatura). No, cada nivel vive dentro de un solo nivel del otro: anidado (lote dentro de proveedor, hornada dentro de día). Tercera: ¿el factor se aplicó a unidades más grandes que las del otro? Sí: parcela completa, con su propio error (temperatura por hornada). Abajo, la panadería clasificada: harina fija y cruzada, temperatura fija en la parcela completa, día aleatorio como bloque, hornada aleatoria anidada en el día.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-1))

## Esperanzas de los cuadrados medios y cómo arman la prueba F

Toda prueba F del análisis de la varianza sigue una regla: el numerador es un cuadrado medio cuya esperanza contiene el término que se prueba, y el denominador es otro cuyo valor esperado es **exactamente el del numerador cuando ese término vale cero**. Con todos los factores fijos, el denominador es siempre el CME. Con factores aleatorios, no.

**Definición 11.2** (el modelo de dos factores con efectos aleatorios). Con $a$ niveles de A, $b$ de B y $n$ réplicas por celda, el **modelo de dos factores aleatorios** es

$$
y_{ijk}=\mu+\tau_i+\beta_j+(\tau\beta)_{ij}+\varepsilon_{ijk},\tag{11.1}
$$

con $\tau_i\sim N(0,\sigma_A^2)$, $\beta_j\sim N(0,\sigma_B^2)$, $(\tau\beta)_{ij}\sim N(0,\sigma_{AB}^2)$ y $\varepsilon_{ijk}\sim N(0,\sigma^2)$, todos independientes. En el **modelo mixto** A es fijo ($\sum_i\tau_i=0$) y B y la interacción son aleatorios.

Las sumas de cuadrados son las del factorial del [cap. 7](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html): $\text{SCA}=bn\sum_i(\bar y_{i\cdot\cdot}-\bar y_{\cdot\cdot\cdot})^2$, $\text{SCB}=an\sum_j(\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot\cdot})^2$, $\text{SCAB}=n\sum_{i,j}(\bar y_{ij\cdot}-\bar y_{i\cdot\cdot}-\bar y_{\cdot j\cdot}+\bar y_{\cdot\cdot\cdot})^2$ y la SCE dentro de las celdas, con $a-1$, $b-1$, $(a-1)(b-1)$ y $ab(n-1)$ grados de libertad. Lo que cambia es lo que estiman sus cuadrados medios.

**Lema 11.3** (la esperanza de una proyección de ruido). Si $w\in\mathbb R^m$ tiene componentes independientes de media cero y varianza $v$, y $P$ es la proyección ortogonal sobre un subespacio de dimensión $d$, entonces $E\|Pw\|^2=v\,d$.

**Demostración · [Lema 11.3](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-traza).** $E\|Pw\|^2=E\,w^\top Pw=E\operatorname{tr}(Pww^\top)=\operatorname{tr}(P\,E\,ww^\top)=\operatorname{tr}(P\,vI)=v\operatorname{tr}P$, porque $P^\top P=P$. La traza de una proyección es su rango, $d$, porque sus valores propios son unos ($d$ veces) y ceros. $\blacksquare$

∎

**Teorema 11.4** (esperanzas de los cuadrados medios con dos factores). En el modelo [(11.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-modelo) con los dos factores aleatorios,

$$
E\,\text{CMA}=\sigma^2+n\sigma_{AB}^2+bn\sigma_A^2,\quad E\,\text{CMB}=\sigma^2+n\sigma_{AB}^2+an\sigma_B^2,\quad E\,\text{CMAB}=\sigma^2+n\sigma_{AB}^2,\quad E\,\text{CME}=\sigma^2.\tag{11.2}
$$

Con A fijo y B aleatorio (modelo mixto sin restricción), $E\,\text{CMA}=\sigma^2+n\sigma_{AB}^2+bn\sum_i\tau_i^2/(a-1)$ y las otras tres son las mismas. Con los dos fijos, $E\,\text{CMA}=\sigma^2+bn\sum\tau_i^2/(a-1)$, $E\,\text{CMB}=\sigma^2+an\sum\beta_j^2/(b-1)$ y $E\,\text{CMAB}=\sigma^2+n\sum(\tau\beta)_{ij}^2/((a-1)(b-1))$.

La idea: cada suma de cuadrados es la longitud de una proyección de los datos. Los términos que la proyección borra no aparecen; los que deja pasar aportan, si son aleatorios, su varianza por la dimensión del subespacio.

**Demostración · [Teorema 11.4](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-ecm).** **A.** Promediando [(11.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-modelo) sobre $j$ y $k$, $\bar y_{i\cdot\cdot}=\mu+\tau_i+\bar\beta_\cdot+\overline{(\tau\beta)}_{i\cdot}+\bar\varepsilon_{i\cdot\cdot}$. El término $\bar\beta_\cdot$ es el mismo para todo $i$ y se cancela en $\bar y_{i\cdot\cdot}-\bar y_{\cdot\cdot\cdot}$. Queda $u_i-\bar u$ con $u_i=\tau_i+\overline{(\tau\beta)}_{i\cdot}+\bar\varepsilon_{i\cdot\cdot}$, independientes entre $i$ y de varianza $\sigma_A^2+\sigma_{AB}^2/b+\sigma^2/(bn)$. Centrar $a$ valores es proyectar sobre un subespacio de dimensión $a-1$, y por el [Lema 11.3](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-traza), $E\,\text{SCA}=bn(a-1)\bigl(\sigma_A^2+\sigma_{AB}^2/b+\sigma^2/(bn)\bigr)$; dividiendo por $a-1$ sale $E\,\text{CMA}$. **B** es igual, cambiando los papeles.

**AB.** En $\bar y_{ij\cdot}-\bar y_{i\cdot\cdot}-\bar y_{\cdot j\cdot}+\bar y_{\cdot\cdot\cdot}$, el doble centrado borra todo lo que depende solo de $i$ o solo de $j$: quedan $w_{ij}=(\tau\beta)_{ij}+\bar\varepsilon_{ij\cdot}$ doblemente centrados. Las $w_{ij}$ son independientes con varianza $\sigma_{AB}^2+\sigma^2/n$, y el doble centrado es la proyección sobre un subespacio de dimensión $(a-1)(b-1)$. Por el lema, $E\,\text{SCAB}=n(a-1)(b-1)(\sigma_{AB}^2+\sigma^2/n)$. **Error:** dentro de una celda solo queda $\varepsilon$, y $E\,\text{SCE}=ab(n-1)\sigma^2$.

**A fijo.** Ahora $\tau_i$ es una constante con $\sum\tau_i=0$: $\bar y_{i\cdot\cdot}-\bar y_{\cdot\cdot\cdot}=\tau_i+(z_i-\bar z)$ con $z_i=\overline{(\tau\beta)}_{i\cdot}+\bar\varepsilon_{i\cdot\cdot}$. El producto cruzado tiene esperanza cero, así que $E\,\text{SCA}=bn\sum\tau_i^2+bn(a-1)(\sigma_{AB}^2/b+\sigma^2/(bn))$. Con todo fijo, las partes aleatorias son solo los $\varepsilon$ y el mismo cálculo da las tres esperanzas restantes. $\blacksquare$

∎

Ahora se lee qué va en cada denominador. Con A y B aleatorios, $H_0:\sigma_A^2=0$ hace $E\,\text{CMA}=\sigma^2+n\sigma_{AB}^2=E\,\text{CMAB}$: el factor A se prueba con $F=\text{CMA}/\text{CMAB}$, con $a-1$ y $(a-1)(b-1)$ grados de libertad, y lo mismo B. Solo la interacción usa el CME. En el modelo mixto, el factor **fijo** se prueba contra la interacción. Es la cafetería de la analogía: la receta (fija) se compara con cuánto cambia su efecto entre sucursales (la interacción receta × sucursal), porque se quiere hablar de sucursales que no están en el experimento.

*Diagrama: **Las esperanzas de los cuadrados medios en tres modelos.** Tres columnas: los dos fijos, A fijo y B aleatorio, los dos aleatorios. Cuatro filas: A, B, AB y error. En cada celda, la esperanza escrita como suma de términos en colores ($\sigma^2$ gris, $n\sigma_{AB}^2$ violeta, el término del factor en azul). Una flecha une cada fila con su denominador: con todo fijo, las tres flechas van al error; con los dos aleatorios, A y B van a AB y AB va al error; en el mixto, A va a AB y B va al error (modelo restringido) o a AB (sin restricción).* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-2))

Las esperanzas de cualquier diseño balanceado se pueden escribir sin hacer la cuenta con las **reglas de Bennett y Franklin** (1954), que en los textos de diseño aparecen como un algoritmo de tabla:

**Proposición 11.5** (reglas de Bennett y Franklin). En un diseño balanceado con factores cruzados y anidados, la esperanza del cuadrado medio de un término T es $\sigma^2$ más su propio sumando $c_T\phi_T$, más un sumando $c_U\sigma_U^2$ por cada término aleatorio U que **contiene todas las letras de T** y cuyas letras restantes son todas de factores aleatorios. Aquí $\phi_T$ es $\sigma_T^2$ si T es aleatorio (tiene al menos un factor aleatorio) y $\sum(\text{efectos})^2/\text{gl}$ si es fijo, y $c_U$ es el número de réplicas por el producto de los niveles de los factores que **no están** en U. Así resulta el modelo **restringido**, en el que los efectos de una interacción mixta suman cero sobre cada índice fijo; en el modelo **no restringido** se cuenta todo término aleatorio U que contenga las letras de T.

La justificación en el caso de dos factores es el [Teorema 11.4](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-ecm): en $E\,\text{CMA}$ aparece AB porque AB contiene la letra A y su otra letra, B, es aleatoria, y su coeficiente es $n$ porque a AB le faltan solo las réplicas; aparece $bn\sigma_A^2$ porque a A le falta B. La restricción explica la única diferencia entre los dos modelos mixtos: si $\sum_i(\tau\beta)_{ij}=0$ para cada $j$, el promedio $\overline{(\tau\beta)}_{\cdot j}$ es cero y la interacción desaparece de $E\,\text{CMB}$, que se prueba entonces con el CME. Con tres factores aleatorios, A, B y C, la esperanza de CMA es $\sigma^2+n\sigma_{ABC}^2+cn\sigma_{AB}^2+bn\sigma_{AC}^2+bcn\sigma_A^2$ y ningún cuadrado medio la iguala bajo $H_0$. Se arma una combinación $\text{CMAB}+\text{CMAC}-\text{CMABC}$ con la esperanza correcta, y la **aproximación de Satterthwaite** (1946) le asigna grados de libertad $\nu=\bigl(\sum c_k\text{CM}_k\bigr)^2/\sum(c_k\text{CM}_k)^2/\nu_k$: el cociente es una **F aproximada** (*quasi-F*).

> **Laboratorio interactivo: Mira qué cuadrado medio va en el denominador de cada F según los factores sean fijos o aleatorios**
>
> Elige si A y B son fijos o aleatorios y si el modelo mixto es restringido, y mueve $a$, $b$, $n$ y las varianzas $\sigma_A^2$, $\sigma_B^2$, $\sigma_{AB}^2$. Cada fila de la tabla es una barra apilada con los términos de su esperanza, y una flecha lleva cada factor a la fila cuya barra coincide con la suya sin el término que se prueba. La lectura da el denominador correcto y, si usaras el CME en su lugar con $H_0$ cierta, el nivel real de la prueba (exacto, con la F).
>
> σ² = 1 en todos los casos. Cada barra es la esperanza de un cuadrado medio; el denominador de una F es la barra que coincide con la del numerador cuando su término azul vale cero.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-lab-1

## Factores anidados: lotes dentro de proveedores

> **Imagínalo así.** Dos escuelas numeran sus cursos «1.° A», «1.° B». El 1.° A de una escuela y el 1.° A de la otra no comparten nada salvo la etiqueta. Promediar «todos los 1.° A» no mide nada: mezcla dos grupos sin relación. Los cursos están **dentro** de las escuelas.

La panadería compra harina panadera a tres molinos y recibe de cada uno sacos de distintos lotes. ¿Varían los molinos? ¿Varían los lotes de un mismo molino? El lote 1 del molino A no tiene relación con el lote 1 del molino B: el factor lote está **anidado** (*nested*) en el proveedor. Dos factores están **cruzados** (*crossed*) si cada nivel de uno aparece con cada nivel del otro, como harina y temperatura; están anidados si cada nivel de B aparece con un solo nivel de A.

**Definición 11.6** (diseño anidado de dos etapas). Con $a$ proveedores, $b$ lotes en cada uno y $n$ panes por lote,

$$
y_{ijk}=\mu+\tau_i+\beta_{j(i)}+\varepsilon_{(ij)k},\tag{11.3}
$$

donde $\beta_{j(i)}\sim N(0,\sigma_B^2)$ es el efecto del lote $j$ **del** proveedor $i$ y $\varepsilon\sim N(0,\sigma^2)$. Los proveedores pueden ser fijos o aleatorios. Se llama también **jerárquico** (*hierarchical*).

No hay interacción proveedor × lote: para que hubiera, el mismo lote tendría que aparecer con dos proveedores. La suma de cuadrados de los lotes dentro de los proveedores es $\text{SCB(A)}=n\sum_{i,j}(\bar y_{ij\cdot}-\bar y_{i\cdot\cdot})^2$, con $a(b-1)$ grados de libertad.

**Proposición 11.7** (la suma anidada es lote más interacción). Si se analizaran los datos como si lote y proveedor estuvieran cruzados (el lote $j$ de todos los proveedores tratado como un mismo nivel), se tendría $\text{SCB(A)}=\text{SCB}+\text{SCAB}$, con $a(b-1)=(b-1)+(a-1)(b-1)$ grados de libertad.

**Demostración · [Proposición 11.7](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-anidada-cruzada).** Escribe $\bar y_{ij\cdot}-\bar y_{i\cdot\cdot}=(\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot\cdot})+(\bar y_{ij\cdot}-\bar y_{i\cdot\cdot}-\bar y_{\cdot j\cdot}+\bar y_{\cdot\cdot\cdot})$. Al elevar al cuadrado y sumar en $i,j$, el producto cruzado es $\sum_j(\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot\cdot})\sum_i(\bar y_{ij\cdot}-\bar y_{i\cdot\cdot}-\bar y_{\cdot j\cdot}+\bar y_{\cdot\cdot\cdot})$, y la suma interior vale $a\bar y_{\cdot j\cdot}-a\bar y_{\cdot\cdot\cdot}-a\bar y_{\cdot j\cdot}+a\bar y_{\cdot\cdot\cdot}=0$. Multiplicando por $n$ quedan $\text{SCB}$ y $\text{SCAB}$. $\blacksquare$

∎

El «efecto principal del lote» del análisis cruzado depende de cómo se numeraron los lotes en cada molino, que es arbitrario; la suma anidada, no. Por las reglas de Bennett y Franklin, $E\,\text{CMA}=\sigma^2+n\sigma_B^2+bn\sum\tau_i^2/(a-1)$ y $E\,\text{CMB(A)}=\sigma^2+n\sigma_B^2$: **los proveedores se prueban contra los lotes**, no contra los panes. Con tres molinos, cuatro lotes por molino y dos panes por lote, los grados de libertad son 2 para molinos, 9 para lotes dentro de molinos y 12 para panes dentro de lotes. La F de los molinos tiene 2 y 9 grados de libertad aunque haya 24 panes: lo que informa sobre los molinos son los 12 lotes, no los panes. Es el mismo principio que la temperatura del resto del capítulo.

*Diagrama: **Anidado contra cruzado.** A la izquierda, un árbol: tres molinos arriba (A, B, C), cuatro lotes colgando de cada uno, numerados 1 a 4 dentro de cada molino, y dos panes por lote. A la derecha, una cuadrícula de harina × temperatura donde cada harina se cruza con cada temperatura. Debajo, la tabla de grados de libertad del anidado (molinos 2, lotes dentro de molinos 9, panes 12) y una flecha que muestra que, con un análisis cruzado por error, esos 9 se partirían en «lote» 3 e «interacción» 6, dos números que dependen de la numeración.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-3))

> **Laboratorio interactivo: Anidado contra cruzado: arrastra los lotes de un proveedor a otro y mira por qué el lote 1 del proveedor A no tiene nada que ver con el lote 1 del B**
>
> Tres molinos con cuatro lotes cada uno y dos panes por lote, simulados con semilla 2026. Arrastra una tarjeta de lote sobre otra (o toca una y luego la otra) para intercambiarlas. Si las dos son del mismo molino, solo cambia la numeración: la tabla anidada no se mueve y la cruzada sí, porque su «efecto del lote» mezcla sacos sin relación. Si son de molinos distintos, cambias qué sacos trajo cada molino, y las dos tablas cambian. La lectura compara las sumas de cuadrados.
>
> Cada tarjeta es un lote de harina: la letra dice de qué molino vino y el número, cuál era; debajo, la altura media de sus dos panes. Toca una tarjeta y luego otra (o arrastra una sobre otra) para intercambiar sus lugares.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-lab-3

## Parcelas divididas: la temperatura del horno se cambia una vez por hornada

Si la panadería quisiera un factorial completamente aleatorizado de temperatura × harina con cuatro réplicas, cada uno de los 36 panes tendría su propia hornada con su temperatura sorteada: 36 hornadas, cada una de una hora entre calentar y enfriar. Lo que hace cualquier panadero es otra cosa: calienta el horno a una temperatura y mete varias bandejas. Así nace un **diseño de parcelas divididas** (*split-plot design*).

**Definición 11.8** (diseño de parcelas divididas). Un **diseño de parcelas divididas** tiene dos tamaños de unidad experimental. Los niveles del factor de **parcela completa** (*whole plot*), A, se asignan al azar a unidades grandes; cada una se divide en **subparcelas** (*subplots*), y los niveles del factor de **subparcela**, B, se asignan al azar dentro de cada parcela completa. Las parcelas completas pueden, a su vez, estar en bloques.

El nombre viene de los ensayos agrícolas de Rothamsted: el riego se aplica a una parcela grande de terreno y las variedades se siembran en franjas dentro de ella. En la industria, el factor de parcela completa es el **difícil de cambiar** (*hard-to-change*): la temperatura de un horno de curado, la presión de una prensa. En la panadería, la temperatura es de parcela completa (la hornada) y la harina, de subparcela (la bandeja).

**Cuándo usarlo.** Cuando un factor es caro o lento de cambiar y otro es barato; cuando un factor solo se puede aplicar a unidades grandes; cuando a un experimento en marcha se le quiere agregar un factor nuevo dentro de las unidades existentes. **Cómo se aleatoriza**: en dos etapas. Primero, dentro de cada día (el bloque), las tres temperaturas se sortean entre las tres hornadas. Después, dentro de cada hornada, las tres harinas se sortean entre las tres bandejas. Las dos asignaciones son independientes, y no hay que confundirlas con un factorial aleatorizado: en un factorial, el orden de las 9 combinaciones del día se sortea completo, y dos panes de 220 °C no tienen por qué ir juntos.

*Diagrama: **Las parcelas grandes y chicas de la panadería.** Cuatro columnas, una por día; en cada una, tres rectángulos grandes apilados (las hornadas) coloreados por temperatura en el orden en que salió el sorteo (día 1: 180, 200, 220; día 2: 220, 180, 200; día 3: 200, 220, 180; día 4: 220, 180, 200). Dentro de cada hornada, tres bandejas con la harina sorteada (fuerza verde, integral naranja, panadera azul) y la altura del pan. Arriba, los dos sorteos: «temperatura → hornada dentro del día» y «harina → bandeja dentro de la hornada».* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-4))

*Diagrama: **El flujo de un experimento en parcelas divididas.** Seis pasos en fila. Planear: elegir el factor difícil de cambiar (temperatura) y el fácil (harina), los bloques (días) y las réplicas. Aleatorizar en dos etapas: temperaturas a hornadas dentro del día, harinas a bandejas dentro de la hornada. Correr: una hornada por temperatura, las tres bandejas juntas. Analizar: dos estratos, la temperatura contra el error de hornadas y la harina contra el de bandejas. Verificar supuestos: residuos de cada estrato, varianza constante, normalidad de los efectos de hornada. Decidir: con pocos grados de libertad en la parcela completa, una temperatura «no significativa» puede ser falta de potencia.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-5))

**Definición 11.9** (el modelo de parcelas divididas en bloques). Con $r$ bloques (días), $a$ niveles del factor de parcela completa y $b$ del de subparcela,

$$
y_{ijk}=\mu+\rho_k+\tau_i+\delta_{ik}+\beta_j+(\tau\beta)_{ij}+\varepsilon_{ijk},\tag{11.4}
$$

con $i$ la temperatura, $j$ la harina y $k$ el día; $\rho_k$ el efecto del día; $\delta_{ik}\sim N(0,\sigma_\delta^2)$ el **error de la parcela completa**, un efecto aleatorio de cada hornada; y $\varepsilon_{ijk}\sim N(0,\sigma^2)$ el **error de la subparcela**. Los efectos de tratamiento son fijos y suman cero.

El término nuevo es $\delta_{ik}$: dos panes de la misma hornada comparten todo lo que pasó en ella (el horno tardó más en calentar, la puerta se abrió una vez más).

## Los dos errores: de parcela completa y de subparcela

La tabla del análisis tiene dos **estratos** (*strata*). En el de las parcelas completas, cada hornada es un dato (la media de sus tres panes) y las 12 hornadas se reparten en días (3 grados de libertad), temperatura (2) y el error de hornada, que es la interacción día × temperatura (6). En el de las subparcelas, los 24 grados de libertad que quedan dentro de las hornadas se reparten en harina (2), temperatura × harina (4) y el error de bandeja (18).

**Teorema 11.10** (los dos errores). En el modelo [(11.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-pd) con días fijos o aleatorios,

$$
E\,\text{CM}_{\text{temp}}=\sigma^2+b\sigma_\delta^2+\frac{rb\sum_i\tau_i^2}{a-1},\qquad E\,\text{CM}_{\delta}=\sigma^2+b\sigma_\delta^2,\tag{11.5}
$$

$$
E\,\text{CM}_{\text{harina}}=\sigma^2+\frac{ra\sum_j\beta_j^2}{b-1},\qquad E\,\text{CM}_{\text{temp×harina}}=\sigma^2+\frac{r\sum_{i,j}(\tau\beta)_{ij}^2}{(a-1)(b-1)},\qquad E\,\text{CME}=\sigma^2.
$$

Por eso la temperatura se prueba con $F=\text{CM}_{\text{temp}}/\text{CM}_\delta$ y la harina y la interacción, con el CME de las subparcelas.

La idea: una comparación **entre** hornadas arrastra el $\delta_{ik}$ de cada hornada; una comparación **dentro** de una hornada lo cancela, porque los tres panes lo comparten.

**Demostración · [Teorema 11.10](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-ecm-pd).** **Temperatura.** Promediando sobre $j$ y $k$, $\bar y_{i\cdot\cdot}=\mu+\bar\rho+\tau_i+\bar\delta_{i\cdot}+\bar\varepsilon_{i\cdot\cdot}$, porque $\sum_j\beta_j=0$ y $\sum_j(\tau\beta)_{ij}=0$. Restando la media general, $\bar\rho$ se cancela y queda $\tau_i+(z_i-\bar z)$ con $z_i=\bar\delta_{i\cdot}+\bar\varepsilon_{i\cdot\cdot}$, independientes de varianza $\sigma_\delta^2/r+\sigma^2/(rb)$. Como en el [Teorema 11.4](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-ecm), $E\,\text{SC}_{\text{temp}}=rb\sum\tau_i^2+rb(a-1)(\sigma_\delta^2/r+\sigma^2/(rb))$, que dividido por $a-1$ da [(11.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-ecm-pd).

**Error de hornada.** Es el doble centrado de las medias de hornada $\bar y_{i\cdot k}$ en $i$ y $k$. Borra $\rho_k$ y $\tau_i$ y deja $w_{ik}=\delta_{ik}+\bar\varepsilon_{i\cdot k}$, de varianza $\sigma_\delta^2+\sigma^2/b$, proyectado sobre un subespacio de dimensión $(a-1)(r-1)$. Por el [Lema 11.3](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-traza) y el factor $b$ de la suma, $E\,\text{SC}_\delta=b(a-1)(r-1)(\sigma_\delta^2+\sigma^2/b)$.

**Harina.** $\bar y_{\cdot j\cdot}=\mu+\bar\rho+\bar\tau+\bar{\bar\delta}+\beta_j+\bar\varepsilon_{\cdot j\cdot}$, donde $\bar{\bar\delta}$ es el promedio de **todos** los $\delta_{ik}$: el mismo para cada harina, porque cada harina está en todas las hornadas. Se cancela al restar la media general, y $E\,\text{SC}_{\text{harina}}=ra\sum\beta_j^2+(b-1)\sigma^2$. El mismo argumento, con doble centrado en $i,j$, da la interacción: cada media de celda $\bar y_{ij\cdot}$ lleva $\bar\delta_{i\cdot}$, que depende solo de $i$ y lo borra el doble centrado. El CME es lo que queda dentro de las hornadas después de quitar la harina y la interacción: solo $\varepsilon$. $\blacksquare$

∎

**Ejemplo 11.11** (la tabla de la panadería). Con los 36 panes, las sumas de cuadrados son: días $6{,}9083$ (3 gl), temperatura $4{,}8179$ (2 gl), error de hornada $8{,}0751$ (6 gl, CM $1{,}3459$), harina $28{,}9398$ (2 gl, CM $14{,}4699$), temperatura × harina $0{,}1620$ (4 gl, CM $0{,}0405$) y error de bandeja $1{,}5999$ (18 gl, CME $0{,}0889$). La temperatura da $F=2{,}4090/1{,}3459=1{,}79$ con 2 y 6 grados de libertad, $p=0{,}25$: no se puede afirmar que la temperatura cambie la altura. La harina da $F=14{,}4699/0{,}0889=162{,}8$ con 2 y 18 grados de libertad, y la interacción, $F=0{,}46$ ($p=0{,}77$): las rectas de las tres harinas son paralelas. Las medias por temperatura son $9{,}8117$, $10{,}4875$ y $10{,}6592$; por harina, fuerza $11{,}5158$, panadera $10{,}085$ e integral $9{,}3575$.

*Diagrama: **La tabla en dos estratos.** Arriba, el estrato de las hornadas: día (3 gl), temperatura (2 gl, CM 2,4090) y error de hornada (6 gl, CM 1,3459), con una flecha de la temperatura a su error y la F = 1,79 (p = 0,25). Abajo, el estrato de las bandejas: harina (2 gl, CM 14,4699), temperatura × harina (4 gl, CM 0,0405) y error de bandeja (18 gl, CM 0,0889), con flechas a ese error y F = 162,8 y 0,46. Al costado, punteada, la flecha equivocada: la temperatura contra el error de bandeja da F = 27,1.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-6))

Si se escribe el modelo completo en `statsmodels` y se lee la tabla de `anova_lm` tal cual, cada F se divide por el residuo, el de las bandejas, y la temperatura sale con $F=2{,}4090/0{,}0889=27{,}1$ y $p=0{,}000004$: un efecto que los datos no respaldan. El error de bandeja mide cuánto varían tres panes **de la misma hornada**; la temperatura cambia **entre** hornadas, que varían quince veces más ($1{,}3459$). Si se ignora la hornada y se mezclan los dos errores ($0{,}4031$ con 24 gl), la temperatura da $F=5{,}98$ y la harina $35{,}9$: exagera una y castiga la otra. Igualando cuadrados medios y esperanzas, $\hat\sigma_\delta^2=(1{,}3459-0{,}0889)/3=0{,}4190$, casi cinco veces la varianza entre bandejas.

*Diagrama: **Qué error va en el denominador de cada F.** Un diagrama de flujo. ¿El factor se asignó a la parcela completa (la hornada)? Sí: denominador, el error de parcela completa (día × temperatura), con $(a-1)(r-1)$ gl. No, a la subparcela: ¿es una interacción con un factor de parcela completa? Las dos van al error de subparcela, porque se comparan dentro de las hornadas. ¿La comparación mezcla los dos estratos (dos temperaturas en la misma harina)? Combinar los dos errores con la aproximación de Satterthwaite. ¿Hay factores aleatorios además? Aplicar las reglas de Bennett y Franklin a cada estrato.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-7))

**Proposición 11.12** (la precisión de cada comparación). En el modelo [(11.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-pd), la diferencia de dos medias de temperatura tiene varianza $2(\sigma^2+b\sigma_\delta^2)/(rb)$; la de dos medias de harina, $2\sigma^2/(ra)$; la de dos temperaturas con la misma harina, $2(\sigma^2+\sigma_\delta^2)/r$.

**Demostración · [Proposición 11.12](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-varianzas).** En $\bar y_{i\cdot\cdot}-\bar y_{i'\cdot\cdot}$ quedan $\bar\delta_{i\cdot}-\bar\delta_{i'\cdot}$, de varianza $2\sigma_\delta^2/r$, y $\bar\varepsilon_{i\cdot\cdot}-\bar\varepsilon_{i'\cdot\cdot}$, de varianza $2\sigma^2/(rb)$; la suma es $2(b\sigma_\delta^2+\sigma^2)/(rb)$. En $\bar y_{\cdot j\cdot}-\bar y_{\cdot j'\cdot}$ los $\delta$ se cancelan (cada hornada aporta a las dos) y queda $2\sigma^2/(ra)$. En $\bar y_{ij\cdot}-\bar y_{i'j\cdot}$ queda $\bar\delta_{i\cdot}-\bar\delta_{i'\cdot}$ más los errores de $r$ bandejas de cada lado: $2\sigma_\delta^2/r+2\sigma^2/r$. $\blacksquare$

∎

Con las estimaciones, el error estándar de una diferencia de temperaturas es $\sqrt{2\cdot1{,}3459/12}=0{,}474$ cm y el de una diferencia de harinas, $\sqrt{2\cdot0{,}0889/12}=0{,}122$ cm: la harina se mide casi cuatro veces mejor. La tercera varianza no tiene un cuadrado medio propio: su estimador insesgado es $2\bigl((b-1)\text{CME}+\text{CM}_\delta\bigr)/(rb)$, con error estándar $0{,}504$, y Satterthwaite le da unos $7{,}6$ grados de libertad.

Comparado con un factorial completamente aleatorizado de 36 hornadas, el error de cada pan sería $\sigma_\delta^2+\sigma^2$, y las dos diferencias tendrían el mismo error estándar, $\sqrt{2\cdot0{,}5079/12}=0{,}291$ cm. La parcela dividida **compra precisión para la harina y la interacción con precisión de la temperatura**, y además ahorra 24 hornadas.

> **Laboratorio interactivo: Parcela dividida contra factorial aleatorizado: mira cómo cambia la precisión de cada factor**
>
> Mueve la varianza entre hornadas $\sigma_\delta^2$, la de las bandejas $\sigma^2$ y el número de días. Con semilla 2026 se simulan 2000 experimentos de cada diseño (sin efectos de tratamiento) y se dibujan los histogramas de la diferencia estimada entre dos temperaturas y entre dos harinas, con la normal exacta de la [Proposición 11.12](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-varianzas) encima. La lectura compara los errores estándar simulados y exactos y cuenta las hornadas que pide cada diseño.
>
> Tres temperaturas y tres harinas, sin efectos de tratamiento: las diferencias verdaderas son cero y lo que se ve es el error. En la parcela dividida, cada hornada lleva las tres harinas; en el factorial aleatorizado, cada pan tiene su propia hornada.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-lab-2

El mismo diseño se escribe como un **modelo mixto**, con la hornada como intercepto aleatorio: `altura ~ temperatura * harina + (1 | hornada)` en `lme4` o `mixedlm(..., groups=hornada)` en `statsmodels`. Por REML da $\hat\sigma_\delta^2=0{,}5253$ y $\hat\sigma^2=0{,}0889$. La varianza de hornada es mayor que la de los cuadrados medios porque ese modelo no tiene el día y la variación entre días queda dentro de la hornada; agregando el día como efecto fijo, REML da $0{,}4190$, igual que la tabla. En un diseño balanceado los dos caminos coinciden; si falta un pan, la tabla en estratos deja de ser exacta y el modelo mixto sigue funcionando.

### Práctica (en la terminal): Las parcelas divididas en Python y en R

Vas a analizar las 36 alturas con la temperatura contra el error de las hornadas, mirar qué pasa si se usa el error equivocado y ajustar el modelo mixto. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `parcelas_divididas.py` en esa carpeta.

```
"""Parcelas divididas: la temperatura por hornada y la harina por bandeja.

Uso: python parcelas_divididas.py
"""
import matplotlib.pyplot as plt
import statsmodels.formula.api as smf
from scipy import stats
from statsmodels.graphics.factorplots import interaction_plot
from statsmodels.stats.anova import anova_lm
from panaderia import cargar

d = cargar("parcelas")
print(d.head(9).to_string(index=False))

# Todas las fuentes en una sola tabla: anova_lm divide todo por el residuo de las bandejas
m = smf.ols("altura ~ C(dia) + C(temperatura) + C(dia):C(temperatura)"
            " + C(harina) + C(temperatura):C(harina)", d).fit()
t = anova_lm(m)
print(t.round(4))

# La temperatura se prueba con el error de las hornadas (día x temperatura)
cm_hornada = t.loc["C(dia):C(temperatura)", "mean_sq"]
cm_bandeja = t.loc["Residual", "mean_sq"]
F_temp = t.loc["C(temperatura)", "mean_sq"] / cm_hornada
print(f"temperatura: F = {F_temp:.2f} con 2 y 6 gl, p = {stats.f.sf(F_temp, 2, 6):.4f}")
print(f"si se usa el error de las bandejas: F = {t.loc['C(temperatura)', 'F']:.1f} con 2 y 18 gl")
print(f"varianza de hornada (cuadrados medios): {(cm_hornada - cm_bandeja) / 3:.4f}")

# El mismo diseño como modelo mixto: la hornada es un efecto aleatorio
mx = smf.mixedlm("altura ~ C(temperatura) * C(harina)", d, groups=d["hornada"]).fit(reml=True)
print(f"REML: varianza de hornada {float(mx.cov_re.iloc[0, 0]):.4f}, residual {mx.scale:.4f}")

interaction_plot(d.temperatura, d.harina, d.altura, colors=["C2", "C1", "C0"], markers=["o", "s", "^"])
plt.ylabel("altura media (cm)")
plt.tight_layout()
plt.savefig("parcelas_divididas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python parcelas_divididas.py
```

3. Ahora en R. Guarda este guion como `parcelas.R` y córrelo con R instalado (`Rscript parcelas.R`, después de `install.packages("lme4")`) o, sin instalar nada, en webR (https://webr.r-wasm.org/latest/): sube `parcelas.csv` (lo escribió `python panaderia.py`) con el panel de archivos, corre `webr::install("lme4")` en la consola y luego el guion.

```
d <- read.csv("parcelas.csv")
d$dia <- factor(d$dia)
d$temperatura <- factor(d$temperatura)
d$harina <- factor(d$harina)
d$hornada <- factor(d$hornada)
# Parcelas divididas: la temperatura se prueba con el error de las hornadas
pd <- aov(altura ~ dia + temperatura * harina + Error(hornada), data = d)
summary(pd)
# El error equivocado: todo contra el residuo de las bandejas
summary(aov(altura ~ dia * temperatura + harina + temperatura:harina, data = d))
# Modelo mixto con lme4: la hornada como efecto aleatorio
library(lme4)
m <- lmer(altura ~ temperatura * harina + (1 | hornada), data = d)
print(VarCorr(m), comp = "Variance")
m2 <- lmer(altura ~ dia + temperatura * harina + (1 | hornada), data = d)
print(VarCorr(m2), comp = "Variance")
anova(m2)
```

**Qué observar:** `summary(pd)` separa dos estratos: en `Error: hornada` la temperatura da $F=1{,}79$ ($p=0{,}246$) contra $1{,}346$ con 6 grados de libertad, y en `Error: Within` la harina da $F=162{,}8$ y la interacción $0{,}456$ contra $0{,}089$ con 18. La tabla de una sola capa, en los dos programas, da a la temperatura $F=27{,}1$. El modelo mixto da varianza de hornada $0{,}5253$ sin el día y $0{,}4190$ con él, residual $0{,}0889$, y `anova(m2)` repite las F de los estratos. En el gráfico, las tres harinas suben de 180 a 200 °C casi en paralelo.

*Diagrama: **Las medias de temperatura × harina.** Un gráfico de interacción con la temperatura en el eje horizontal (180, 200, 220 °C) y la altura media en el vertical, de 8,5 a 12,5 cm. Tres líneas: fuerza (10,96; 11,66; 11,92), panadera (9,51; 10,26; 10,48) e integral (8,96; 9,54; 9,58), casi paralelas. Junto al eje, dos barras de error: la de una diferencia de temperaturas, ± 0,47 cm, larga; la de una diferencia de harinas, ± 0,12 cm, corta. Las harinas se separan con claridad; la subida con la temperatura cabe en la barra larga.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-8))

**Ventajas y desventajas.** A favor: ahorra cambios del factor difícil (12 hornadas en lugar de 36), mide con más precisión el factor de subparcela y la interacción, que suelen ser lo que más interesa, y se adapta a unidades que existen en distintos tamaños. En contra: el factor de parcela completa se estima con pocos grados de libertad (aquí 6) y con un error grande, el análisis tiene dos estratos y es fácil usar el error equivocado, y las comparaciones que cruzan estratos piden aproximaciones.

> **En la práctica.** **Parcelas divididas sin saberlo.** En la industria, muchos experimentos «completamente aleatorizados» son parcelas divididas: se agrupan las corridas con la misma temperatura del horno para no esperar y se analizan como si cada una lo hubiera reiniciado, con el error equivocado. Los programas de diseño industriales (JMP, Minitab, el paquete `skpr` de R) generan diseños con factores difíciles de cambiar y los analizan con REML. En los ensayos clínicos **por conglomerados** (*cluster randomized trials*), el tratamiento se asigna a hospitales o escuelas enteras y la medición se hace en pacientes o alumnos: otra vez la unidad grande con su propio error, que el efecto de diseño de [Modelos lineales, cap. 12](https://aaramirez.github.io/mate-modelos-lineales/12-efectos-aleatorios.html) cuantifica. Las pruebas A/B que asignan por ciudad o por mercado, y no por usuario, tienen la misma estructura.

## Medidas repetidas como parcelas divididas en el tiempo

La panadería quiere saber cómo crece la masa en el horno según la harina, y mide la altura del **mismo** pan a los 10, 20 y 30 minutos. Cada pan es una unidad que recibe una harina (al azar) y se mide tres veces. El pan hace de parcela completa y el tiempo, de subparcela: un **diseño de medidas repetidas** (*repeated measures design*). La diferencia con la parcela dividida es que el tiempo **no se puede aleatorizar**: los 10 minutos siempre vienen antes que los 20.

**Definición 11.13** (medidas repetidas). Con $g$ grupos (harinas), $m$ sujetos (panes) por grupo y $t$ tiempos, $y_{ijk}$ es la medición del sujeto $k$ del grupo $i$ en el tiempo $j$, y el vector $y_{ik}=(y_{i1k},\dots,y_{itk})^\top$ de cada sujeto tiene media $\mu_i=(\mu_{i1},\dots,\mu_{it})^\top$ y covarianza $\Sigma$, igual para todos e independiente entre sujetos.

El análisis de parcelas divididas supone que $\Sigma$ es de **simetría compuesta** (*compound symmetry*): la misma varianza en cada tiempo y la misma covarianza entre dos tiempos cualesquiera, $\Sigma=\sigma^2I+\sigma_\delta^2J$, que es lo que produce el efecto común $\delta$ del pan. Con mediciones en el tiempo eso rara vez pasa: la altura a los 20 minutos se parece más a la de los 10 que a la de los 30. La condición que de verdad hace falta es más débil.

**Teorema 11.14** (condición de Huynh y Feldt). Sea $C$ una matriz de $(t-1)\times t$ cuyas filas son contrastes ortonormales entre los tiempos. Las F del tiempo y de la interacción tiempo × grupo del análisis de parcelas divididas tienen distribución F exacta si y solo si $C\Sigma C^\top=\lambda I_{t-1}$ para algún $\lambda>0$; esta condición se llama **esfericidad** (*sphericity*).

Se enuncia con su idea y su referencia (Huynh y Feldt, 1970). Las dos sumas de cuadrados de la F del tiempo son formas cuadráticas en los vectores $Cy_{ik}$; si su covarianza es proporcional a la identidad, cada una es $\lambda$ por una $\chi^2$ y el cociente es una F, por el teorema de Cochran de [Modelos lineales, cap. 3](https://aaramirez.github.io/mate-modelos-lineales/03-normal-en-rn-y-cochran.html). Si no, son combinaciones de $\chi^2$ con pesos distintos. La simetría compuesta es esférica (lo pide un ejercicio), pero hay matrices esféricas sin simetría compuesta.

Cuando la esfericidad falla, la F del tiempo es demasiado liberal: rechaza más que el 5 % con $H_0$ cierta. George Box (1954) mostró que la F se aproxima bien multiplicando sus dos grados de libertad por

$$
\varepsilon=\frac{\bigl(\operatorname{tr}C\Sigma C^\top\bigr)^2}{(t-1)\operatorname{tr}\bigl((C\Sigma C^\top)^2\bigr)},\qquad\frac1{t-1}\le\varepsilon\le1,\tag{11.6}
$$

que vale 1 con esfericidad. La **corrección de Greenhouse y Geisser** (1959) estima $\varepsilon$ con la $\Sigma$ muestral; la de Huynh y Feldt la corrige hacia arriba. La alternativa moderna es modelar $\Sigma$ directamente con un modelo mixto, por ejemplo con correlación **autorregresiva de orden 1** (*AR(1)*), $\operatorname{Corr}(y_{ij},y_{ij'})=\phi^{|j-j'|}$, y comparar estructuras con el criterio de información de Akaike (AIC); otra es el análisis multivariante de perfiles, de [Análisis multivariante](https://aaramirez.github.io/mate-multivariante/temario.html).

*Diagrama: **Tres matrices de covarianza para tres tiempos.** Tres matrices de $3\times3$ en mapas de calor. Simetría compuesta: la diagonal igual y todas las covarianzas iguales (0,6): esférica. AR(1) con $\phi=0{,}8$: 1 en la diagonal, 0,8 junto a ella y 0,64 en la esquina: no esférica, $\varepsilon=0{,}85$. Una esférica sin simetría compuesta, con varianzas que crecen en el tiempo. Debajo de cada una, la fila de contrastes $C\Sigma C^\top$: proporcional a la identidad en la primera y la tercera, no en la segunda.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-9))

> **Laboratorio interactivo: Medidas repetidas: mide la altura del mismo pan a los 10, 20 y 30 minutos, mueve la correlación entre tiempos y mira cuándo el análisis como parcela dividida deja de ser válido**
>
> Elige la estructura de la correlación entre tiempos (simetría compuesta o AR(1)), su valor y el número de panes por harina. Con semilla 2026 se simulan 2000 experimentos sin efecto del tiempo y, para cada uno, la F del tiempo del análisis de parcelas divididas. El histograma va junto a la densidad F que la prueba supone, y la lectura da el $\varepsilon$ exacto de [(11.6)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-epsilon), el nivel simulado de la prueba al 5 % y el nivel con la corrección de Greenhouse y Geisser.
>
> Tres harinas, el mismo pan medido a los 10, 20 y 30 minutos. Se simula sin ningún efecto del tiempo: cada rechazo de la prueba es una falsa alarma. Con simetría compuesta la F es exacta; con AR(1), las alturas a los 10 y 30 minutos se parecen menos que las de tiempos vecinos.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-lab-4

*Diagrama: **Los 35 grados de libertad repartidos.** Un árbol de arriba hacia abajo: los 36 panes menos la media general dan 35 grados de libertad. Se parten en «entre hornadas» (11) y «dentro de las hornadas» (24). Las 11 se reparten en días (3), temperatura (2) y error de hornada (6); las 24, en harina (2), temperatura × harina (4) y error de bandeja (18). Cada hoja lleva su suma de cuadrados, y los dos errores van marcados con el color de su estrato.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#11-diagrama-10))

## Ejercicios

**Ejercicio 11.1** ★☆☆. En un experimento con tres panaderos elegidos al azar entre los de la cadena (aleatorio) y dos recetas (fijas), con 4 panes por combinación, escribe los grados de libertad y di contra qué cuadrado medio se prueba la receta.

**Pista.** Es el modelo mixto del [Teorema 11.4](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-ecm) con $a=2$ recetas, $b=3$ panaderos y $n=4$.

**Solución.** Receta 1, panadero 2, receta × panadero 2, error $2\cdot3\cdot3=18$. La receta, fija, se prueba con $F=\text{CM}_{\text{receta}}/\text{CM}_{\text{receta×panadero}}$, con 1 y 2 grados de libertad: muy poca potencia. Para más, hacen falta más panaderos, no más panes.

**Ejercicio 11.2** ★☆☆. Con la tabla de la panadería, calcula la F de la temperatura con el error de hornada y con el de bandeja, y la F de los días con el error de hornada.

**Pista.** $\text{CM}_{\text{temp}}=2{,}4090$, $\text{CM}_\delta=1{,}3459$, $\text{CME}=0{,}0889$, $\text{CM}_{\text{día}}=2{,}3028$.

**Solución.** $2{,}4090/1{,}3459=1{,}79$ (2 y 6 gl, $p=0{,}25$); $2{,}4090/0{,}0889=27{,}1$ (2 y 18 gl), el error equivocado. Los días: $2{,}3028/1{,}3459=1{,}71$ (3 y 6 gl, $p=0{,}26$), la misma que da `aov` en el estrato de las hornadas.

**Ejercicio 11.3** ★★☆. Estima con los cuadrados medios la varianza entre hornadas y la varianza entre días, si el día es aleatorio. ¿Qué fracción de la varianza de un pan es de la hornada?

**Pista.** Por las reglas de Bennett y Franklin, $E\,\text{CM}_{\text{día}}=\sigma^2+b\sigma_\delta^2+ab\sigma_\rho^2$ con $a=b=3$.

**Solución.** $\hat\sigma_\delta^2=(1{,}3459-0{,}0889)/3=0{,}4190$ y $\hat\sigma_\rho^2=(2{,}3028-1{,}3459)/9=0{,}1063$. La varianza de un pan es $0{,}1063+0{,}4190+0{,}0889=0{,}6142$, y la hornada pone el 68 %.

**Ejercicio 11.4** ★★☆. Con las reglas de Bennett y Franklin, escribe las esperanzas del diseño anidado [(11.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-anidado) con proveedores aleatorios, y di con qué se prueba $H_0:\sigma_A^2=0$.

**Pista.** El término B(A) contiene la letra A; a B(A) le faltan solo las réplicas.

**Solución.** $E\,\text{CMA}=\sigma^2+n\sigma_B^2+bn\sigma_A^2$, $E\,\text{CMB(A)}=\sigma^2+n\sigma_B^2$, $E\,\text{CME}=\sigma^2$. Se prueba con $\text{CMA}/\text{CMB(A)}$, con $a-1$ y $a(b-1)$ grados de libertad, y $\hat\sigma_A^2=(\text{CMA}-\text{CMB(A)})/(bn)$.

**Ejercicio 11.5** ★★☆. Demuestra que $E\bigl[(b-1)\text{CME}+\text{CM}_\delta\bigr]/b=\sigma^2+\sigma_\delta^2$ y úsalo para el error estándar de la diferencia entre 180 y 220 °C con la harina de fuerza.

**Pista.** Usa [(11.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-ecm-pd) y la [Proposición 11.12](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#dde11-varianzas).

**Solución.** $\bigl((b-1)\sigma^2+\sigma^2+b\sigma_\delta^2\bigr)/b=\sigma^2+\sigma_\delta^2$. Con los datos, $(2\cdot0{,}0889+1{,}3459)/3=0{,}5079$ y el error estándar es $\sqrt{2\cdot0{,}5079/4}=0{,}504$. La diferencia observada es $11{,}92-10{,}9625=0{,}9575$, con $t=1{,}90$ y unos $7{,}6$ grados de libertad por Satterthwaite: no significativa al 5 %.

**Ejercicio 11.6** ★★★. Demuestra que la simetría compuesta $\Sigma=\sigma^2I+\sigma_\delta^2J$ cumple la esfericidad y que para ella $\varepsilon=1$ en [(11.6)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-epsilon).

**Pista.** Las filas de $C$ son ortonormales y ortogonales a $\mathbf 1$.

**Solución.** $C\mathbf 1=0$ da $CJC^\top=C\mathbf 1\mathbf 1^\top C^\top=0$, y $CC^\top=I_{t-1}$. Entonces $C\Sigma C^\top=\sigma^2I_{t-1}$, esférica con $\lambda=\sigma^2$. En [(11.6)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-epsilon), $(\operatorname{tr})^2=(t-1)^2\sigma^4$ y $(t-1)\operatorname{tr}((\sigma^2I)^2)=(t-1)^2\sigma^4$: $\varepsilon=1$.

**Ejercicio 11.7** ★★★. Demuestra que $\varepsilon\ge1/(t-1)$ en [(11.6)](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html#eq:dde11-epsilon), con igualdad si $C\Sigma C^\top$ tiene rango 1.

**Pista.** Si $\lambda_1,\dots,\lambda_{t-1}\ge0$ son los valores propios de $C\Sigma C^\top$, $\varepsilon=(\sum\lambda_i)^2/((t-1)\sum\lambda_i^2)$.

**Solución.** Con $\lambda_i\ge0$, $(\sum\lambda_i)^2=\sum\lambda_i^2+2\sum_{i<j}\lambda_i\lambda_j\ge\sum\lambda_i^2$, así que $\varepsilon\ge1/(t-1)$, con igualdad si todos los productos son cero, es decir, si un solo $\lambda_i$ es positivo. La cota superior $\varepsilon\le1$ es Cauchy-Schwarz: $(\sum\lambda_i)^2\le(t-1)\sum\lambda_i^2$, con igualdad si todos los $\lambda_i$ son iguales (esfericidad).

## Con la IA

### Prompt para la IA: ¿Qué es la unidad experimental de cada factor?

```
Dame seis experimentos (un invernadero con riego por mesa y variedades por maceta, una planta de pintura con hornos de curado, un estudio de dietas con medición semanal, una prueba de anuncios asignada por ciudad, una prensa con dos presiones y tres moldes, un laboratorio con analistas y muestras). Para cada uno yo diré qué factor es de parcela completa, cuál de subparcela y contra qué error se prueba cada uno. Corrígeme sin darme la respuesta de entrada.
```

### Prompt para la IA: Revisa mi tabla de esperanzas

```
Te paso un diseño con tres factores, algunos fijos y otros aleatorios, y mi tabla de esperanzas de los cuadrados medios hecha con las reglas de Bennett y Franklin. Revisa los coeficientes, si usé el modelo restringido o no, y si alguna F necesita la aproximación de Satterthwaite. Señala el primer error y explícame la regla que rompí.
```

## La idea clave

Un factor aleatorio aporta su varianza a la esperanza de otros cuadrados medios, y las reglas de Bennett y Franklin dicen cuál; el denominador de cada F es el cuadrado medio que iguala al numerador cuando el efecto vale cero. Un factor anidado no tiene efecto principal propio: el lote 1 de un molino no es el lote 1 del otro. Una parcela dividida asigna el factor difícil de cambiar a unidades grandes y el fácil a unidades chicas, y por eso tiene dos errores: en la panadería, la temperatura contra el de las hornadas ($F=1{,}79$) y la harina contra el de las bandejas ($F=162{,}8$). Las medidas repetidas son parcelas divididas en el tiempo, válidas solo con esfericidad. **Cada factor se prueba contra el error de la unidad a la que se le aplicó.**

## Pruébate

### Pruébate

- **¿Cuándo es aleatorio un factor?**
  Respuesta: Cuando sus niveles son una muestra de una población más grande y la conclusión debe valer para toda ella.
- **En un modelo mixto de dos factores, ¿contra qué se prueba el factor fijo?**
  Respuesta: Contra el cuadrado medio de la interacción con el factor aleatorio.
- **¿Por qué un factor anidado no tiene interacción con el factor que lo contiene?**
  Respuesta: Porque cada nivel anidado aparece con un solo nivel del otro; su suma de cuadrados es la del «lote» más la «interacción» de un análisis cruzado.
- **¿Qué factor va en la parcela completa?**
  Respuesta: El difícil o caro de cambiar, o el que solo se puede aplicar a unidades grandes.
- **¿Por qué la temperatura sale $F=27{,}1$ con el error de bandeja y $1{,}79$ con el de hornada?**
  Respuesta: Porque el error de bandeja mide la variación dentro de una hornada y la temperatura cambia entre hornadas, que varían quince veces más.
- **¿Qué gana y qué pierde una parcela dividida frente al factorial aleatorizado?**
  Respuesta: Gana precisión en el factor de subparcela y la interacción, y ahorra cambios; pierde precisión y grados de libertad en el factor de parcela completa.
- **¿Qué supuesto hace válida la F del tiempo en medidas repetidas?**
  Respuesta: La esfericidad: que los contrastes ortonormales del tiempo tengan covarianza proporcional a la identidad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un diseño en **franjas** (*strip-plot*) y cuántos errores tiene?
   Pista: busca «strip-plot design» o «split-block design».
2. ¿Cómo se diseña un experimento con varios factores difíciles de cambiar y pocas corridas (diseños divididos óptimos)?
   Pista: busca «optimal split-plot designs Goos».
3. ¿Qué es la prueba de Mauchly y por qué se critica su potencia?
   Pista: busca «Mauchly test of sphericity criticism».
4. ¿Qué es la aproximación de Kenward y Roger y en qué se diferencia de Satterthwaite en un modelo mixto?
   Pista: busca «Kenward-Roger versus Satterthwaite degrees of freedom».
5. ¿Por qué un estimador de componentes de la varianza de un diseño desbalanceado no es único con el método de los cuadrados medios?
   Pista: busca «Henderson methods I II III variance components».

## Para saber más

### Para saber más

- [Restricted randomization](https://en.wikipedia.org/wiki/Restricted_randomization) · la aleatorización restringida y las parcelas divididas, en inglés
- [Mixed-design analysis of variance](https://en.wikipedia.org/wiki/Mixed-design_analysis_of_variance) · factores entre y dentro de sujetos, esfericidad y correcciones, en inglés
- [Mauchly's sphericity test](https://en.wikipedia.org/wiki/Mauchly%27s_sphericity_test) · la esfericidad, su prueba y las correcciones de Greenhouse-Geisser y Huynh-Feldt, en inglés
- [Two-Way Nested ANOVA (NIST)](https://www.itl.nist.gov/div898/handbook/ppc/section2/ppc233.htm) · el manual de estadística de ingeniería del NIST: el análisis de la varianza de dos factores anidados, con un ejemplo resuelto, en inglés
- [Fitting Linear Mixed-Effects Models Using lme4](https://cran.r-project.org/web/packages/lme4/vignettes/lmer.pdf) · el artículo de Bates, Mächler, Bolker y Walker sobre lmer, en inglés
- [Linear Mixed Effects Models en statsmodels](https://www.statsmodels.org/stable/mixed_linear.html) · MixedLM, sus supuestos y ejemplos, en inglés
