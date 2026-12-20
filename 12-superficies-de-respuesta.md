---
titulo: "Superficies de respuesta y la búsqueda del óptimo"
curso: "Diseño de experimentos"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Superficies de respuesta y la búsqueda del óptimo

*La panadería ya sabe qué harina usar; ahora quiere la cantidad de levadura y la temperatura que dan el pan más alto. Son dos números continuos, y la altura es una superficie sobre ellos que nadie conoce. Este capítulo la recorre como se sube una colina con niebla: un factorial con puntos centrales para ver hacia dónde sube el terreno, el camino de máximo ascenso para avanzar, un diseño central compuesto o uno de Box-Behnken cuando aparece la curvatura, la rotabilidad para que la precisión no dependa de la dirección, y el análisis canónico para decidir si el punto estacionario es la cima.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html.

El material de Matemática está en proceso de curado: puede tener errores.

En los factoriales del [cap. 8](https://aaramirez.github.io/mate-diseno-de-experimentos/08-factoriales-2n-3n.html), la levadura y la temperatura tenían dos niveles, y la pregunta era cuál de los dos daba más altura. Aquí la pregunta cambia: entre todos los valores posibles, ¿cuál es el mejor? La respuesta es un punto de un plano, y el diseño ya no compara tratamientos sino que **explora una función**. La metodología de superficies de respuesta nació en 1951 con el artículo de George Box y K. B. Wilson sobre cómo alcanzar experimentalmente las condiciones óptimas de un proceso químico. Usa la regresión con términos cuadráticos y el análisis canónico como regresión de [Modelos lineales, cap. 13](https://aaramirez.github.io/mate-modelos-lineales/13-superficies-de-regresion.html), el gradiente de [Cálculo de varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) y los valores propios de [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html); lo nuevo es dónde poner las corridas.

## Del factorial a la superficie: factores cuantitativos y respuesta continua

> **Imagínalo así.** Alguien sube una colina con niebla espesa y solo ve un par de metros alrededor. No puede ver la cima; lo que hace es tantear el suelo a su alrededor, notar hacia dónde sube y caminar en esa dirección. Cuando el suelo deja de subir y empieza a curvarse hacia todos lados, se detiene, tantea con más cuidado en un círculo y busca el punto más alto de ese círculo. Eso mismo hace la panadería, cambiando pasos por hornadas.

**Observación 12.1** (La panadería). La panadería ficticia del curso quiere el pan más alto; la respuesta es la altura en centímetros. Con la harina de siempre, mueve la levadura (gramos por kilogramo de harina) y la temperatura del horno (°C). La altura depende de las dos a través de una superficie que la panadería no conoce: en los datos ficticios, generados por `panaderia.py` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) con semilla 2026 (`cargar("superficie")`), tiene su máximo en 22 g/kg y 205 °C, con 11,5 cm, y cada pan suma un error de desviación 0,15 cm. Empieza lejos de ahí: en 12 g/kg y 180 °C.

Una **superficie de respuesta** (*response surface*) es la función $\eta=f(\xi_1,\dots,\xi_k)$ que da la respuesta media en función de factores **cuantitativos** $\xi_i$ medidos en sus unidades naturales. La **metodología de superficies de respuesta** (*response surface methodology*, RSM) aproxima $f$ por polinomios de grado bajo, cada uno válido en una región chica, y elige los diseños que mejor estiman esos polinomios. Siempre se trabaja con las **variables codificadas**

$$
x_i=\frac{\xi_i-c_i}{d_i},\tag{12.1}
$$

donde $c_i$ es el centro de la región que se está explorando y $d_i$ el semipaso: en el primer experimento de la panadería, $x_1=(\text{levadura}-12)/2$ y $x_2=(\text{temperatura}-180)/10$, y los niveles 10 y 14 g/kg, 170 y 190 °C se vuelven $\pm1$.

Lejos del óptimo, en una región chica, la superficie se parece a un plano: el **modelo de primer orden**

$$
y=\beta_0+\sum_i\beta_ix_i+\varepsilon.\tag{12.2}
$$

Cerca del óptimo, la superficie se curva, y hace falta el **modelo de segundo orden**

$$
y=\beta_0+\sum_i\beta_ix_i+\sum_i\beta_{ii}x_i^2+\sum_{i<j}\beta_{ij}x_ix_j+\varepsilon,\tag{12.3}
$$

que con dos factores tiene seis coeficientes. Los dos son la serie de Taylor de $f$ cortada en el primer o el segundo término, y por eso solo valen cerca del punto donde se desarrollan. La estrategia es usar el primero para moverse y el segundo para llegar.

*Diagrama: **La colina vista de lejos y de cerca.** A la izquierda, la superficie verdadera de la panadería en perspectiva, en malla de alambre, con la levadura de 8 a 32 g/kg, la temperatura de 160 a 240 °C y la cima marcada en 22 g/kg y 205 °C. Abajo a la izquierda, en el suelo, un cuadrado chico: la región del primer experimento (10 a 14 g/kg, 170 a 190 °C). A la derecha, dos vistas de cerca con curvas de nivel: alrededor de la región inicial, curvas casi paralelas que un plano aproxima bien; cerca de la cima, elipses, donde el plano ya no sirve.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-1))

## El modelo de primer orden y el camino de máximo ascenso

El primer diseño es un 2² en la región de partida, con cuatro corridas en el **centro** (de los centros se habla en la sección siguiente). Las alturas fueron 10,09 (10 g/kg, 170 °C), 10,41 (14; 170), 10,14 (10; 190) y 10,99 (14; 190), y en el centro 10,54; 10,40; 10,40 y 10,49. Por mínimos cuadrados, en las variables codificadas,

$$
\hat y=10{,}4325+0{,}2925\,x_1+0{,}1575\,x_2.\tag{12.4}
$$

Las dos pendientes son positivas: la altura sube con más levadura y con más temperatura, y la levadura empuja casi el doble.

**Proposición 12.2** (el camino de máximo ascenso es el gradiente). Sea $\hat y=b_0+b^\top x$ con $b\ne0$. Entre todos los puntos a distancia $\rho$ del centro, $\|x\|=\rho$, el que maximiza $\hat y$ es $x=\rho\,b/\|b\|$. El **camino de máximo ascenso** (*path of steepest ascent*) es la semirrecta $\{t\,b:t\ge0\}$.

La idea: sobre una esfera, $b^\top x$ es el producto de las dos longitudes por el coseno del ángulo, y el coseno es máximo cuando $x$ apunta como $b$.

**Demostración · [Proposición 12.2](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#dde12-ascenso).** Por la desigualdad de Cauchy-Schwarz, $b^\top x\le\|b\|\,\|x\|=\rho\|b\|$, con igualdad si y solo si $x$ es un múltiplo positivo de $b$. Con $\|x\|=\rho$, ese múltiplo es $x=\rho\,b/\|b\|$. Como $b_0$ no depende de $x$, ese punto maximiza $\hat y$ en la esfera, y al variar $\rho\ge0$ los maximizadores recorren la semirrecta $t\,b$, que es la dirección del gradiente $\nabla\hat y=b$. $\blacksquare$

∎

En la práctica, el camino se recorre con un paso cómodo en el factor de mayor pendiente: un paso codificado de la levadura (2 g/kg) arrastra $\Delta x_2=b_2/b_1=0{,}1575/0{,}2925=0{,}5385$ de la temperatura, es decir, $5{,}38$ °C. La panadería horneó ocho panes sobre el camino, en $\bigl(12+2k;\ 180+5{,}38k\bigr)$ para $k=1,\dots,8$, con alturas 10,66; 10,95; 11,36; **11,52**; 11,49; 11,39; 11,20 y 10,81. La altura subió hasta el cuarto paso (20 g/kg y 201,5 °C) y luego bajó: el camino cruzó la cima de su recta. El plano predecía 11,94 en el cuarto paso y 13,45 en el octavo; la caída dice que la aproximación lineal se terminó.

**Observación 12.3** (el camino depende de la codificación). El gradiente se calcula en las variables codificadas, y estas dependen de los semipasos $d_i$ que eligió quien diseñó. Con la temperatura codificada en pasos de 20 °C en lugar de 10, el mismo plano tendría $b_2$ doble y el camino giraría hacia la temperatura. El máximo ascenso no es una propiedad de la superficie sino de la superficie **y** de la escala: un $d_i$ razonable es un cambio que el experto considera «del mismo tamaño» en cada factor.

*Diagrama: **El plano y su gradiente.** El cuadrado del primer experimento en variables codificadas ($x_1$ de −1,5 a 2,5 y $x_2$ de −1,5 a 2): las cuatro esquinas con sus alturas (10,09; 10,41; 10,14; 10,99) y los cuatro centros apilados (10,54; 10,40; 10,40; 10,49). Encima, las curvas de nivel del plano ajustado, rectas paralelas de 10,1 a 10,9 cm, y una flecha gruesa perpendicular a ellas, el gradiente $b=(0{,}2925;\ 0{,}1575)$. Junto a la flecha, los dos primeros pasos del camino: $(1;\ 0{,}54)$ y $(2;\ 1{,}08)$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-2))

*Diagrama: **El camino de máximo ascenso sobre la superficie que nadie ve.** Ejes en unidades naturales: levadura de 8 a 30 g/kg y temperatura de 165 a 230 °C. En gris punteado, las curvas de nivel de la superficie verdadera (10 a 11,4 cm) y su cima en 22 g/kg y 205 °C, con el rótulo «la panadería no la conoce». Abajo a la izquierda, el cuadrado del primer 2² con sus centros. Desde su centro, ocho puntos sobre una recta, rotulados con su altura (10,66 a 10,81), el más alto, 11,52, resaltado en 20 g/kg y 201,5 °C. Alrededor de 20 g/kg y 200 °C, el cuadrado y los puntos axiales del central compuesto.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-3))

> **Laboratorio interactivo: Sube la colina a ciegas: corre un 2² con centros, sigue el máximo ascenso y cambia a un diseño central compuesto cuando aparezca la curvatura**
>
> La superficie de la panadería está escondida debajo de la niebla. Toca el mapa para elegir dónde empezar (o deja el punto de la panadería: 12 g/kg y 180 °C) y avanza con los botones: correr el 2² con cuatro centros, dar pasos por el camino, mover el centro al mejor punto y correr un central compuesto. Con la semilla 2026 y el punto de partida de la panadería se usan las alturas reales del experimento; «Otra semilla» simula otro ruido. La lectura da el plano, la prueba de curvatura y, al final, el punto estacionario; el botón «Quitar la niebla» muestra la superficie verdadera.
>
> Toca el mapa antes de la primera corrida para elegir dónde empezar. Cada corrida es un pan: la altura verdadera más un ruido de desviación 0,15 cm. Los pasos del 2² y del central compuesto son de 2 g/kg y 10 °C.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-lab-1

## Detectar la curvatura con puntos centrales

El plano solo sirve mientras la superficie sea casi plana en la región. Las cuatro esquinas de un 2² no pueden decirlo: con cuatro puntos se estiman el intercepto, las dos pendientes y la interacción, y no queda nada para la curvatura. Los **puntos centrales** (*center points*) resuelven las dos cosas a la vez: dan una estimación del error que no depende del modelo y una prueba de curvatura.

**Proposición 12.4** (lo que miden los centros). En un $2^k$ con $n_F$ corridas en los vértices ($x_i=\pm1$) y $n_C$ en el centro, si la respuesta sigue el modelo de segundo orden [(12.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#eq:dde12-segundo), la diferencia entre la media de los vértices y la de los centros cumple

$$
E(\bar y_F-\bar y_C)=\sum_i\beta_{ii},\qquad\operatorname{Var}(\bar y_F-\bar y_C)=\sigma^2\Bigl(\frac1{n_F}+\frac1{n_C}\Bigr),\tag{12.5}
$$

y la suma de cuadrados de la curvatura, $\text{SC}_{\text{curv}}=n_Fn_C(\bar y_F-\bar y_C)^2/(n_F+n_C)$, tiene un grado de libertad.

**Demostración · [Proposición 12.4](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#dde12-curvatura).** En el centro, todas las $x_i$ valen cero y $E\,y=\beta_0$. En los vértices, $x_i^2=1$, así que $E\,y=\beta_0+\sum\beta_{ii}+\sum\beta_ix_i+\sum_{i<j}\beta_{ij}x_ix_j$. En el factorial completo cada columna $x_i$ y cada producto $x_ix_j$ tienen tantos $+1$ como $-1$, y al promediar sobre los vértices esos términos se anulan: $E\,\bar y_F=\beta_0+\sum\beta_{ii}$. Restando, sale la primera fórmula. Las dos medias son de corridas distintas e independientes, y sus varianzas son $\sigma^2/n_F$ y $\sigma^2/n_C$. El contraste $\bar y_F-\bar y_C$, normalizado, da la suma de cuadrados: $(\bar y_F-\bar y_C)^2/(1/n_F+1/n_C)$, que es la fórmula del enunciado. $\blacksquare$

∎

La prueba divide $\text{SC}_{\text{curv}}$ por el **error puro** (*pure error*), la varianza de los $n_C$ centros con $n_C-1$ grados de libertad. En la panadería, $\bar y_F=10{,}4075$, $\bar y_C=10{,}4575$ y la diferencia es $-0{,}05$; con $n_F=n_C=4$, $\text{SC}_{\text{curv}}=0{,}005$, y el error puro es $0{,}004825$ con 3 grados de libertad: $F=1{,}04$, $p=0{,}38$. No hay curvatura visible, y el plano es una guía razonable para moverse.

La prueba tiene un punto ciego: mide la **suma** $\sum\beta_{ii}$. Si $\beta_{11}=-\beta_{22}$, una silla, la superficie se curva y los centros no lo ven. Tampoco ven la **torsión**, la interacción $\beta_{12}$, que se estima de los vértices: en la panadería $b_{12}=0{,}1325$, con $F=14{,}6$ contra el error puro y $p=0{,}03$. Es una señal de que el plano no es perfecto ni siquiera en ese cuadrado; la panadería sigue el gradiente de todos modos, porque es una apuesta barata de verificar: cada paso del camino es una corrida.

*Diagrama: **Lo que ven y lo que no ven los centros.** Tres superficies vistas de lado: el perfil sobre el eje $x_1$ (azul) y sobre el eje $x_2$ (naranja), con los vértices marcados, el centro en negro y la media de los vértices en una línea punteada. Plano: la media de los vértices pasa por el centro; $\bar y_F-\bar y_C=0$. Cúpula ($\beta_{11}+\beta_{22}<0$): el centro queda arriba de la media de los vértices, y la diferencia mide la curvatura. Silla ($\beta_{11}=-\beta_{22}$): un perfil sube y el otro baja, y la media de los vértices coincide con el centro: la prueba no la ve. Debajo, la panadería: $\bar y_F=10{,}41$, $\bar y_C=10{,}46$, $F=1{,}04$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-4))

> **Laboratorio interactivo: Puntos centrales: agrega centros a un 2² sobre una superficie curva y mira cómo la prueba de curvatura compara la media de los centros con la de los vértices**
>
> Mueve la curvatura de la superficie ($\beta_{11}$ y $\beta_{22}$), el ruido $\sigma$ y el número de centros $n_C$. El cuadrado muestra los cuatro vértices y los centros de una corrida simulada con semilla 2026; al lado, las dos medias y su diferencia. Abajo, con 2000 repeticiones, el histograma de la F de curvatura junto a la F central, y la potencia simulada. Pon $\beta_{11}=-\beta_{22}$ y mira que la prueba se queda ciega aunque la superficie se curve.
>
> La superficie: y = 11 + 0,3 x₁ + 0,15 x₂ + β₁₁x₁² + β₂₂x₂² + ruido. Los vértices miden β₁₁ + β₂₂ por encima del centro; la prueba compara ȳF − ȳC con el error puro de los centros (n_C − 1 gl).
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-lab-3

## Diseños de segundo orden: central compuesto y Box-Behnken

Cerca del óptimo hacen falta los seis coeficientes de [(12.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#eq:dde12-segundo), y un 2² con centros no alcanza: los cuadrados $x_1^2$ y $x_2^2$ valen 1 en todos los vértices y 0 en todos los centros, así que sus dos columnas son idénticas y solo se estima su suma. Hace falta un tercer nivel en cada factor, colocado de modo que las columnas cuadráticas se separen.

**Definición 12.5** (diseño central compuesto). Un **diseño central compuesto** (*central composite design*, CCD) con $k$ factores tiene tres partes: los $F$ vértices de un $2^k$ o de una fracción de resolución V ($x_i=\pm1$); los $2k$ **puntos axiales** (*axial* o *star points*), sobre cada eje a distancia $\alpha$ del centro, $(\pm\alpha,0,\dots,0)$, …, $(0,\dots,0,\pm\alpha)$; y $n_C$ centros. En total $F+2k+n_C$ corridas.

El diseño fue propuesto por Box y Wilson en 1951, y su gracia es que **se construye en secuencia**: si un 2² con centros muestra curvatura, se agregan los puntos axiales y unos centros más, y las corridas ya hechas se aprovechan. Con $\alpha=1$ los axiales caen en el centro de las caras del cubo (**centrado en las caras**, *face-centered*) y cada factor tiene tres niveles; con $\alpha>1$, salen del cubo y cada factor tiene cinco.

**Definición 12.6** (diseño de Box-Behnken). Un **diseño de Box-Behnken** (*Box-Behnken design*, BBD) para $k=3$ factores toma, para cada par de factores, los cuatro puntos $(\pm1,\pm1)$ de ese par con el tercer factor en 0, y agrega centros: $12+n_C$ corridas, todas en el **punto medio de una arista** del cubo. Para más factores se combinan $2^2$ (o $2^m$) con un diseño en bloques incompletos balanceado del [cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html) que dice qué factores se mueven juntos.

George Box y Donald Behnken lo publicaron en 1960. Sus puntos están todos a distancia $\sqrt2$ del centro y ninguno en un vértice: el diseño nunca prueba todos los factores en sus extremos a la vez, que en un proceso real suele ser la combinación peligrosa o imposible (un horno al máximo con la masa más cargada de levadura). Cada factor tiene solo tres niveles. El precio es que no se arma en secuencia a partir de un factorial y que predice peor en los vértices, donde no tiene datos.

*Diagrama: **Central compuesto y Box-Behnken en el cubo.** Dos cubos en perspectiva, lado a lado, con $x_1$, $x_2$ y $x_3$ de −1 a 1. En el de la izquierda, el central compuesto: los 8 vértices en azul, los 6 axiales en naranja sobre los ejes a $\alpha=1{,}682$, saliendo de las caras, y el centro; 14 + $n_C$ corridas. En el de la derecha, el Box-Behnken: 12 puntos verdes en el medio de las aristas, ninguno en los vértices, todos sobre una esfera de radio $\sqrt2$; 12 + $n_C$ corridas. Debajo, una fila de números: niveles por factor (5 contra 3), corridas con 3 centros (17 contra 15) y si se arma en secuencia (sí contra no).* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-5))

> **Laboratorio interactivo: Central compuesto contra Box-Behnken en 3D: mira dónde cae cada punto de los dos diseños respecto del cubo y cuántas corridas pide cada uno**
>
> El cubo de los tres factores codificados, que se gira con el dedo o el ratón y con el deslizador «Girar la vista». Activa el central compuesto, el Box-Behnken o los dos, mueve $\alpha$ del central compuesto y el número de centros. Los puntos se dibujan de atrás hacia adelante, con su sombra en el piso. La lectura cuenta las corridas, los niveles de cada factor y la distancia de cada tipo de punto al centro, y avisa cuándo el central compuesto sale del cubo y es rotable.
>
> Arrastra en el dibujo para girarlo. Los puntos se dibujan de atrás hacia adelante: los más cercanos, más grandes y más oscuros.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-lab-4

La panadería, con el mejor punto del camino en 20 g/kg y 201,5 °C, centró el tercer experimento en 20 g/kg y 200 °C con los mismos semipasos (2 g/kg y 10 °C), $\alpha=\sqrt2$ y 5 centros: 13 corridas. Los axiales quedaron en 17,17 y 22,83 g/kg y en 185,9 y 214,1 °C. Las alturas fueron 11,06; 11,34; 11,27 y 11,26 en los vértices, 11,16; 11,56; 11,06 y 11,33 en los axiales y 11,53; 11,70; 11,32; 11,63 y 11,24 en el centro. El ajuste del modelo de segundo orden es

$$
\hat y=11{,}484+0{,}1044\,x_1+0{,}064\,x_2-0{,}073\,x_1^2-0{,}1565\,x_2^2-0{,}0725\,x_1x_2,\tag{12.6}
$$

con $R^2=0{,}648$. El $R^2$ es bajo porque cerca de la cima la superficie es plana y el ruido pesa: los cinco centros solos varían con un error puro de $0{,}0391$. La falta de ajuste (3 grados de libertad) contra ese error puro (4) da $F=0{,}19$, $p=0{,}90$: la cuadrática basta.

*Diagrama: **El central compuesto de la panadería.** Ejes en unidades naturales: levadura de 16 a 24 g/kg y temperatura de 182 a 218 °C. Un cuadrado con los cuatro vértices (18 y 22 g/kg, 190 y 210 °C), cuatro puntos axiales en los ejes (17,17 y 22,83 g/kg; 185,9 y 214,1 °C) sobre una circunferencia punteada de radio $\sqrt2$ en variables codificadas, y el centro con sus cinco alturas apiladas. Cada punto lleva su altura. Un rótulo: 13 corridas, $\alpha=\sqrt2$, rotable.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-6))

## Rotabilidad y ortogonalidad

¿Dónde poner los axiales? La varianza de la predicción, $\operatorname{Var}\hat y(x)=\sigma^2f(x)^\top(X^\top X)^{-1}f(x)$, con $f(x)=(1,x_1,x_2,x_1^2,x_2^2,x_1x_2)^\top$, cambia de un punto a otro. Box y J. Stuart Hunter propusieron en 1957 pedir que dependa solo de la distancia al centro: quien busca un óptimo no sabe hacia dónde está, y no conviene que el diseño prediga mejor en una dirección que en otra.

**Definición 12.7** (diseño rotable). Un diseño es **rotable** (*rotatable*) si $\operatorname{Var}\hat y(x)$ depende de $x$ solo a través de $\|x\|$.

**Lema 12.8** (la inversa de aI + bJ). Si $a\ne0$ y $a+kb\ne0$, la matriz $k\times k$ $\,aI+bJ$, con $J$ la matriz de unos, tiene inversa $\frac1aI-\frac{b}{a(a+kb)}J$.

**Demostración · [Lema 12.8](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#dde12-inversa).** Con $J^2=kJ$: $(aI+bJ)\bigl(\frac1aI-\frac{b}{a(a+kb)}J\bigr)=I+\frac baJ-\frac{b}{a+kb}J-\frac{b^2k}{a(a+kb)}J$. El coeficiente de $J$ es $\frac{b(a+kb)-ab-b^2k}{a(a+kb)}=0$. $\blacksquare$

∎

**Teorema 12.9** (la condición de rotabilidad del central compuesto). Un central compuesto con un factorial $2^k$ completo (o de resolución V) de $F$ puntos, $2k$ axiales a distancia $\alpha$ y $n_C\ge1$ centros es rotable para el modelo de segundo orden si y solo si

$$
\alpha=F^{1/4}.\tag{12.7}
$$

La idea: la varianza es un polinomio en las $x_i$; los términos lineales y de interacción ya dependen solo de $\|x\|$, y el único término que puede romper la simetría es $\sum x_i^4$, cuyo coeficiente se iguala al de $\sum_{i<j}x_i^2x_j^2$ justo cuando $\alpha^4=F$.

**Demostración · [Teorema 12.9](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#dde12-alfa).** **Los momentos.** Sumando sobre las $N=F+2k+n_C$ corridas: $\sum_ux_{iu}^2=F+2\alpha^2=:c$; $\sum_ux_{iu}^4=F+2\alpha^4=:d$; $\sum_ux_{iu}^2x_{ju}^2=F=:e$ para $i\ne j$ (los axiales tienen un solo $x$ distinto de cero), y todos los momentos con algún exponente impar son cero, porque el factorial completo o de resolución V tiene columnas $x_i$, $x_ix_j$ y sus productos de orden bajo balanceados y los axiales vienen en pares $\pm\alpha$. Así $X^\top X$ se parte en bloques que no se tocan: el lineal, $cI_k$; el de interacciones, $eI$; y el de intercepto y cuadrados, $M=\begin{pmatrix}N&c\mathbf 1^\top\\c\mathbf 1&(d-e)I+eJ\end{pmatrix}$.

**La varianza.** $\operatorname{Var}\hat y(x)/\sigma^2$ es la suma de tres partes. La lineal, $\|x\|^2/c$, y la de interacciones, $\sum_{i<j}x_i^2x_j^2/e$. La tercera es $q^\top M^{-1}q$ con $q=(1,x_1^2,\dots,x_k^2)$. Por el complemento de Schur, el bloque de los cuadrados en $M^{-1}$ es $\bigl((d-e)I+(e-c^2/N)J\bigr)^{-1}$, que por el [Lema 12.8](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#dde12-inversa) es $sI+tJ$ con $s=1/(d-e)$; las otras entradas de $M^{-1}$ son constantes $p$ y $r\mathbf 1$. La tercera parte vale $p+2r\|x\|^2+s\sum x_i^4+t\|x\|^4$.

**La condición.** Como $\sum x_i^4=\|x\|^4-2\sum_{i<j}x_i^2x_j^2$, todo lo que no es función de $\|x\|$ es $\bigl(\frac1e-2s\bigr)\sum_{i<j}x_i^2x_j^2$, y la suma $\sum_{i<j}x_i^2x_j^2$ no es función de $\|x\|$ (vale 0 en un eje y $\|x\|^4/4$ en la diagonal con $k=2$). El diseño es rotable si y solo si $\frac1e=2s$, es decir, $\frac1F=\frac2{d-e}=\frac2{2\alpha^4}$: $\alpha^4=F$. $\blacksquare$

∎

Con dos factores, $F=4$ y $\alpha=\sqrt2=1{,}414$: los axiales caen en la circunferencia que pasa por los vértices. Con tres, $F=8$ y $\alpha=1{,}682$; con cuatro, $\alpha=2$. Box-Behnken con $k=3$ no es exactamente rotable, aunque se acerca; con cuatro factores sí lo es.

La otra propiedad que se pide a veces es la **ortogonalidad**: que las columnas de los cuadrados, centradas, sean ortogonales entre sí, para que los $b_{ii}$ se estimen sin correlación. La condición es $\sum_ux_{iu}^2x_{ju}^2=\frac1N\sum_ux_{iu}^2\sum_ux_{ju}^2$, es decir, $F=(F+2\alpha^2)^2/N$, que da $\alpha^2=(\sqrt{FN}-F)/2$. Con $k=2$ y cinco centros, $\alpha=1{,}267$; la panadería prefirió la rotabilidad. Las dos se pueden tener a la vez eligiendo el número de centros: con $\alpha=\sqrt2$, la ortogonalidad pide $N=16$, es decir, 8 centros. La ortogonalidad entre **bloques** es otra cosa: si las corridas del factorial y las axiales se hacen en días distintos, se puede elegir $\alpha$ y los centros de cada bloque para que el efecto del día no se mezcle con los coeficientes.

*Diagrama: **La varianza de la predicción con dos valores de α.** Dos cuadros con $x_1$ y $x_2$ de −2 a 2 y las curvas de nivel de $\operatorname{Var}\hat y(x)/\sigma^2$ para un central compuesto de dos factores con 5 centros. Con $\alpha=1$ (centrado en las caras), las curvas son cuadrados redondeados: en $\|x\|=1$ la varianza vale 0,49 sobre un eje y 0,31 en la diagonal. Con $\alpha=\sqrt2$ (rotable), las curvas son circunferencias: 0,269 en las dos direcciones. En los dos, los puntos del diseño encima.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-9))

> **Laboratorio interactivo: Mueve α del diseño central compuesto y mira cuándo es rotable**
>
> Elige dos o tres factores, mueve $\alpha$ entre 0,5 y 2,2 y el número de centros. El mapa de calor es $\operatorname{Var}\hat y(x)/\sigma^2$ en el plano $x_1x_2$ (con $x_3=0$ si hay tres factores), con sus curvas de nivel y los puntos del diseño. Abajo, la varianza a lo largo de un eje y a lo largo de la diagonal: cuando las dos curvas coinciden, el diseño es rotable. La lectura compara $\alpha$ con $F^{1/4}$ y da el $\alpha$ ortogonal.
>
> Var ŷ(x)/σ² = f(x)ᵀ(XᵀX)⁻¹f(x), con f(x) el vector del modelo de segundo orden. No depende de las alturas: solo de dónde están los puntos del diseño. Con tres factores, el mapa es el corte x₃ = 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-lab-2

## Análisis canónico del punto estacionario (la superficie cuadrática está en Modelos lineales)

Con el modelo de segundo orden ajustado, en forma matricial

$$
\hat y=b_0+x^\top b+x^\top Bx,\qquad B=\begin{pmatrix}b_{11}&b_{12}/2\\b_{12}/2&b_{22}\end{pmatrix},\tag{12.8}
$$

la pregunta es dónde está el punto más alto y si de verdad es un máximo. [Modelos lineales, cap. 13](https://aaramirez.github.io/mate-modelos-lineales/13-superficies-de-regresion.html) trata la superficie cuadrática como una regresión; aquí interesa leerla para decidir qué hacer después.

**Teorema 12.10** (punto estacionario y forma canónica). Si $B$ es invertible, el único punto donde $\nabla\hat y=0$ es $x_s=-\tfrac12B^{-1}b$, y con $B=P\Lambda P^\top$ ($P$ ortogonal, $\Lambda=\operatorname{diag}(\lambda_1,\dots,\lambda_k)$) y $w=P^\top(x-x_s)$,

$$
\hat y=\hat y_s+\sum_i\lambda_iw_i^2,\qquad\hat y_s=b_0+\tfrac12x_s^\top b.\tag{12.9}
$$

Si todos los $\lambda_i<0$, $x_s$ es un máximo; si todos son positivos, un mínimo; si tienen signos distintos, un **punto de silla**.

La idea: trasladar el origen al punto estacionario borra los términos lineales, y rotar los ejes a los vectores propios de $B$ borra los productos cruzados.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#dde12-canonico).** $\nabla\hat y=b+2Bx$, porque $B$ es simétrica; se anula si y solo si $x=-\frac12B^{-1}b$. Con $x=x_s+z$: $\hat y=b_0+x_s^\top b+x_s^\top Bx_s+z^\top(b+2Bx_s)+z^\top Bz$. El paréntesis es cero, y $x_s^\top Bx_s=-\frac12x_s^\top b$, así que el término constante es $b_0+\frac12x_s^\top b=\hat y_s$. Por el teorema espectral, $z^\top Bz=z^\top P\Lambda P^\top z=w^\top\Lambda w=\sum\lambda_iw_i^2$ con $w=P^\top z$. Si todos los $\lambda_i<0$, $\hat y<\hat y_s$ para todo $w\ne0$: máximo estricto. Con todos positivos, mínimo. Con $\lambda_1>0>\lambda_2$, $\hat y$ crece al moverse sobre $w_1$ y decrece sobre $w_2$: silla. $\blacksquare$

∎

Los valores propios dicen además **cuán agudo** es el óptimo en cada dirección: un $\lambda_i$ cercano a cero es una **cresta** (*ridge*), una dirección en que la respuesta casi no cambia. Una cresta es una buena noticia práctica: hay muchas recetas casi óptimas y se puede elegir la más barata.

**Ejemplo 12.11** (la cima de la panadería). Con [(12.6)](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#eq:dde12-ajuste), $b=(0{,}1044;\ 0{,}064)$ y $B=\begin{pmatrix}-0{,}073&-0{,}03625\\-0{,}03625&-0{,}1565\end{pmatrix}$. Resolviendo $2Bx_s=-b$ sale $x_s=(0{,}694;\ 0{,}044)$, a $0{,}695$ unidades codificadas del centro, dentro de la región del diseño (radio $\sqrt2$). En unidades naturales, $20+2\cdot0{,}694=21{,}39$ g/kg y $200+10\cdot0{,}044=200{,}4$ °C, con altura predicha $\hat y_s=11{,}484+\frac12(0{,}1044\cdot0{,}694+0{,}064\cdot0{,}044)=11{,}52$ cm. Los valores propios son $-0{,}0594$ y $-0{,}1701$, los dos negativos: es un máximo. El primero, con vector propio $(-0{,}937;\ 0{,}350)$, casi sobre la levadura, es tres veces más chico que el segundo: alrededor del óptimo, la altura es mucho menos sensible a la levadura que a la temperatura, y la panadería puede ahorrar levadura perdiendo poco. La superficie verdadera tiene la cima en 22 g/kg y 205 °C; en el punto estimado vale 11,47 cm, a 0,03 del máximo de 11,5.

*Diagrama: **La cima estimada y sus ejes canónicos.** Las curvas de nivel elípticas del modelo ajustado [(12.6)](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#eq:dde12-ajuste) en variables codificadas ($x_1$ y $x_2$ de −2 a 2), de 10,6 a 11,5 cm, con los 13 puntos del central compuesto y la circunferencia de radio $\sqrt2$. Una estrella en el punto estacionario $(0{,}694;\ 0{,}044)$. Desde ella, dos ejes perpendiculares: $w_1$, largo y casi horizontal, rotulado $\lambda_1=-0{,}0594$ (la cresta suave, sobre la levadura); $w_2$, corto y casi vertical, $\lambda_2=-0{,}1701$ (la caída rápida, sobre la temperatura). Al margen, la conversión: 21,39 g/kg y 200,4 °C, 11,52 cm.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-7))

*Diagrama: **Cuatro formas del punto estacionario.** Cuatro cuadros de curvas de nivel en dos variables. Máximo: elipses concéntricas, $\lambda_1,\lambda_2<0$. Mínimo: las mismas elipses con los valores al revés, $\lambda_1,\lambda_2>0$. Silla: hipérbolas, $\lambda_1>0>\lambda_2$; el punto estacionario no es óptimo y hay que seguir buscando sobre $w_1$. Cresta: elipses muy alargadas, $\lambda_1\approx0$; una línea de óptimos casi iguales. Debajo de cada cuadro, los signos de los valores propios.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-8))

### Práctica (en la terminal): El central compuesto de la panadería con rsm y con statsmodels

Vas a ajustar el plano del primer experimento, mirar el camino de máximo ascenso, ajustar el modelo de segundo orden al central compuesto y hacer su análisis canónico. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `superficie_respuesta.py` en esa carpeta.

```
"""Superficie de respuesta: el plano, el camino de máximo ascenso y el central compuesto.

Uso: python superficie_respuesta.py
"""
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.formula.api as smf
from pyDOE3 import bbdesign, ccdesign
from panaderia import cargar

d = cargar("superficie")

# Etapa 1: 2^2 con cuatro centros en 12 g/kg y 180 °C
e1 = d[d.etapa == "factorial"].copy()
e1["x1"], e1["x2"] = (e1.levadura - 12) / 2, (e1.temperatura - 180) / 10
plano = smf.ols("altura ~ x1 + x2", e1).fit()
print("plano:", plano.params.round(4).to_dict())
vert, cent = e1.altura[:4], e1.altura[4:]
sc_curv = 4 * 4 * (vert.mean() - cent.mean()) ** 2 / 8
print(f"curvatura: yF - yC = {vert.mean() - cent.mean():.3f}, F = {sc_curv / cent.var():.2f}")

# Etapa 2: el camino de máximo ascenso (8 corridas)
asc = d[d.etapa == "ascenso"]
print(asc[["corrida", "levadura", "temperatura", "altura"]].to_string(index=False))

# Etapa 3: central compuesto rotable en 20 g/kg y 200 °C
e3 = d[d.etapa == "central compuesto"].copy()
e3["x1"], e3["x2"] = (e3.levadura - 20) / 2, (e3.temperatura - 200) / 10
so = smf.ols("altura ~ x1 + x2 + I(x1**2) + I(x2**2) + x1:x2", e3).fit()
p = so.params
print("segundo orden:", p.round(4).to_dict(), "R2 =", round(so.rsquared, 3))
b = np.array([p["x1"], p["x2"]])
B = np.array([[p["I(x1 ** 2)"], p["x1:x2"] / 2], [p["x1:x2"] / 2, p["I(x2 ** 2)"]]])
xs = -0.5 * np.linalg.solve(B, b)
print("punto estacionario codificado:", xs.round(3))
print("en unidades naturales:", (np.array([20, 200]) + xs * [2, 10]).round(2))
print("altura predicha:", round(p["Intercept"] + 0.5 * b @ xs, 3))
print("valores propios:", np.linalg.eigvalsh(B).round(4))

# Los dos diseños de segundo orden con pyDOE3
ccd = ccdesign(2, center=(0, 5), alpha="rotatable", face="ccc")
bbd = bbdesign(3, center=3)
print("central compuesto, 2 factores:", len(ccd), "corridas; alfa =", round(ccd[:, 0].max(), 3))
print("Box-Behnken, 3 factores:", len(bbd), "corridas")

# Curvas de nivel del modelo ajustado, con todas las corridas
L, T = np.meshgrid(np.linspace(8, 30, 200), np.linspace(165, 230, 200))
u, v = (L - 20) / 2, (T - 200) / 10
Y = p["Intercept"] + b[0] * u + b[1] * v + B[0, 0] * u**2 + B[1, 1] * v**2 + 2 * B[0, 1] * u * v
cs = plt.contour(L, T, Y, levels=np.arange(9.0, 11.6, 0.25), cmap="viridis")
plt.clabel(cs, fontsize=7)
for etapa, m in [("factorial", "s"), ("ascenso", "o"), ("central compuesto", "^")]:
    g = d[d.etapa == etapa]
    plt.scatter(g.levadura, g.temperatura, marker=m, label=etapa)
plt.scatter(*(np.array([20, 200]) + xs * [2, 10]), marker="*", s=200, c="k", label="punto estacionario")
plt.xlabel("levadura (g/kg)")
plt.ylabel("temperatura (°C)")
plt.legend(fontsize=8)
plt.tight_layout()
plt.savefig("superficie_respuesta.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python superficie_respuesta.py
```

3. Ahora en R con el paquete `rsm`. Guarda este guion como `superficie.R` y córrelo con R instalado (`Rscript superficie.R`, después de `install.packages("rsm")`) o, sin instalar nada, en webR (https://webr.r-wasm.org/latest/): sube `superficie.csv` (lo escribió `python panaderia.py`) con el panel de archivos, corre `webr::install("rsm")` en la consola y luego el guion.

```
library(rsm)
d <- read.csv("superficie.csv")
# Etapa 1: el 2^2 con cuatro centros y el camino de máximo ascenso
e1 <- coded.data(subset(d, etapa == "factorial"), x1 ~ (levadura - 12) / 2, x2 ~ (temperatura - 180) / 10)
m1 <- rsm(altura ~ FO(x1, x2), data = e1)
print(coef(m1))
print(steepest(m1, dist = 0:4))
# Etapa 3: el central compuesto en 20 g/kg y 200 °C
e3 <- coded.data(subset(d, etapa == "central compuesto"), x1 ~ (levadura - 20) / 2, x2 ~ (temperatura - 200) / 10)
m3 <- rsm(altura ~ SO(x1, x2), data = e3)
summary(m3)
canonical(m3)
# Un central compuesto rotable nuevo, sin aleatorizar, para ver sus puntos
print(ccd(2, n0 = c(0, 5), alpha = "rotatable", oneblock = TRUE, randomize = FALSE))
```

**Qué observar:** el plano es $10{,}4325+0{,}2925x_1+0{,}1575x_2$ en los dos programas y la curvatura da $F=1{,}04$. `steepest` recorre el mismo camino pero midiendo la distancia en la esfera: a distancia 1 propone $(0{,}880;\ 0{,}474)$, que es la dirección $(1;\ 0{,}54)$ normalizada. En el central compuesto, `summary(m3)` da los coeficientes de [(12.6)](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#eq:dde12-ajuste), $R^2=0{,}6478$ y la falta de ajuste con $F=0{,}194$ y $p=0{,}895$; `canonical` da el punto estacionario $(0{,}694;\ 0{,}044)$, en unidades naturales 21,39 g/kg y 200,44 °C, dentro de la región experimentada, y los valores propios $-0{,}0594$ y $-0{,}1701$: los dos negativos, es un máximo. Python da lo mismo, la altura predicha 11,522 y, con `pyDOE3`, 13 corridas con $\alpha=1{,}414$ para el central compuesto y 15 para el Box-Behnken de tres factores. En el gráfico, el camino de ascenso cruza las elipses y la estrella queda en su centro.

## Del laboratorio a la industria: experimentación secuencial

La panadería usó 29 corridas en tres etapas: 8 para orientarse, 8 para caminar y 13 para encontrar la cima. Un factorial 5 × 5 sobre toda la región de 10 a 30 g/kg y de 170 a 230 °C, con una réplica, habría usado 25 corridas con puntos separados 5 g/kg y 15 °C, y casi todas lejos del óptimo. La experimentación **secuencial** pone las corridas donde hacen falta, y cada etapa decide la siguiente con lo que aprendió.

*Diagrama: **La experimentación secuencial de superficies.** Un diagrama de flujo. Empezar: un $2^k$ (o una fracción) con centros en las condiciones actuales. ¿Hay curvatura o falta de ajuste? No: seguir el camino de máximo ascenso, una corrida por paso, hasta que la respuesta deje de subir, y volver a empezar con un factorial centrado en el mejor punto. Sí: agregar los puntos axiales (central compuesto) o correr un Box-Behnken, ajustar el modelo de segundo orden y hacer el análisis canónico. ¿El punto estacionario es un máximo dentro de la región? Sí: correr pruebas de confirmación en él. Es una silla o está fuera: seguir por la cresta o mover la región. A un costado, la panadería: 8 + 8 + 13 corridas.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#12-diagrama-10))

Las pruebas de **confirmación** son parte del método: la panadería debería hornear varios panes en 21,4 g/kg y 200 °C y comparar su media con el intervalo de predicción de $\hat y_s$, antes de cambiar la receta de todos los días. Si la confirmación falla, el modelo era local de más, o el proceso cambió.

En la industria, la versión continua es la **operación evolutiva** (*evolutionary operation*, EVOP), que Box propuso en 1957: la planta trabaja en producción con pequeñas variaciones de un 2² alrededor del punto actual, tan chicas que el producto sigue dentro de especificación, y acumula ciclos hasta que la diferencia es significativa; entonces mueve el punto de operación. Seis Sigma pone el diseño de experimentos y las superficies de respuesta en la fase de mejora de su ciclo DMAIC (definir, medir, analizar, mejorar, controlar), y el control estadístico de procesos que mantiene después el óptimo está en [Muestreo y control de calidad](https://aaramirez.github.io/mate-muestreo/temario.html).

Cuando la respuesta no sale de un horno sino de una simulación por computadora (un modelo de elementos finitos, un simulador de tráfico), no hay ruido, y los diseños cambian: se usan **hipercubos latinos** (*Latin hypercube sampling*, LHS), que reparten $n$ puntos de modo que cada factor tenga exactamente un punto en cada uno de $n$ intervalos iguales, y modelos más flexibles que la cuadrática. La **optimización bayesiana** que ajusta hiperparámetros de modelos de aprendizaje automático es la heredera directa de esta sección: un modelo de la superficie, un criterio para elegir la siguiente corrida y una secuencia; su base bayesiana está en [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html).

> **En la práctica.** **Dónde viven las superficies de respuesta.** En la industria química y farmacéutica, la guía Q8 del Consejo Internacional de Armonización (ICH) sobre desarrollo farmacéutico pide definir un **espacio de diseño** (*design space*): la región de los factores del proceso donde la calidad está asegurada, que se encuentra con diseños como estos. En software, `rsm` en R (con `ccd`, `bbd`, `steepest` y `canonical`), `pyDOE3` en Python (`ccdesign`, `bbdesign`, `lhs`), y en los programas comerciales JMP, Minitab y Design-Expert. Cuando la región es irregular (combinaciones prohibidas) o el número de corridas no encaja en ningún diseño clásico, se usan diseños **D-óptimos**, que eligen las corridas de una lista de candidatas para maximizar $\det X^\top X$; los ofrecen `AlgDesign` en R y los generadores «a medida» de los programas comerciales. Los métodos de Genichi Taguchi buscan, en cambio, la receta que menos varía ante el ruido (diseño robusto), con arreglos ortogonales y razones señal-ruido; su idea de diseñar contra la variación sigue viva, y su análisis se discute.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Con el plano [(12.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#eq:dde12-plano), escribe en unidades naturales los tres primeros puntos del camino de máximo ascenso, dando pasos de 2 g/kg de levadura.

**Pista.** Un paso de $x_1$ arrastra $0{,}1575/0{,}2925$ de $x_2$, y una unidad de $x_2$ son 10 °C.

**Solución.** $\Delta x_2=0{,}5385$ por paso, es decir, $5{,}38$ °C. Los puntos son (14 g/kg; 185,4 °C), (16; 190,8) y (18; 196,2), las corridas 9 a 11 de la panadería.

**Ejercicio 12.2** ★☆☆. Calcula el $\alpha$ rotable de un central compuesto con 3 factores sobre un $2^3$ completo y con 5 factores sobre una fracción $2^{5-1}$ de resolución V. ¿Cuántas corridas tiene cada uno con 6 centros?

**Pista.** $\alpha=F^{1/4}$, con $F$ el número de vértices.

**Solución.** Con $k=3$, $F=8$ y $\alpha=8^{1/4}=1{,}682$; corridas $8+6+6=20$. Con $k=5$ y la fracción, $F=16$ y $\alpha=2$; corridas $16+10+6=32$, frente a las 48 del factorial completo $2^5$ con los mismos axiales y centros.

**Ejercicio 12.3** ★★☆. Con los datos del primer experimento, verifica la suma de cuadrados de la curvatura y su F. ¿Qué potencia tendría la prueba si $\beta_{11}+\beta_{22}=-0{,}1$, con $\sigma=0{,}07$?

**Pista.** $\text{SC}_{\text{curv}}=n_Fn_C(\bar y_F-\bar y_C)^2/(n_F+n_C)$; bajo la alternativa, el parámetro de no centralidad es $(\sum\beta_{ii})^2/(\sigma^2(1/n_F+1/n_C))$.

**Solución.** $16\cdot0{,}05^2/8=0{,}005$ y $F=0{,}005/0{,}004825=1{,}04$. La no centralidad sería $0{,}01/(0{,}0049\cdot0{,}5)=4{,}08$, y con $F_{1,3;0,05}=10{,}13$ la potencia es de apenas 0,29: tres grados de libertad de error puro son pocos para ver una curvatura chica.

**Ejercicio 12.4** ★★☆. Verifica, con [(12.6)](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#eq:dde12-ajuste), que $x_s=(0{,}694;\ 0{,}044)$ anula el gradiente, y calcula $\hat y_s$.

**Pista.** $\nabla\hat y=b+2Bx$, con $2B=\begin{pmatrix}-0{,}146&-0{,}0725\\-0{,}0725&-0{,}313\end{pmatrix}$.

**Solución.** $0{,}1044-0{,}146\cdot0{,}694-0{,}0725\cdot0{,}044=0{,}1044-0{,}1013-0{,}0032\approx0$ y $0{,}064-0{,}0725\cdot0{,}694-0{,}313\cdot0{,}044=0{,}064-0{,}0503-0{,}0138\approx0$. $\hat y_s=11{,}484+\frac12(0{,}1044\cdot0{,}694+0{,}064\cdot0{,}044)=11{,}484+0{,}0376=11{,}52$.

**Ejercicio 12.5** ★★☆. Demuestra que en un $2^2$ con centros las columnas $x_1^2$ y $x_2^2$ son iguales, y que agregar los cuatro axiales a distancia $\alpha$ las separa.

**Pista.** Escribe las dos columnas en los vértices, los centros y los axiales.

**Solución.** En los vértices, las dos valen 1; en los centros, 0: son la misma columna, y el modelo solo estima $\beta_{11}+\beta_{22}$. En los axiales $(\pm\alpha,0)$, $x_1^2=\alpha^2$ y $x_2^2=0$; en $(0,\pm\alpha)$, al revés. La diferencia de las dos columnas es $(0,\dots,0,\alpha^2,\alpha^2,-\alpha^2,-\alpha^2)$, que no es cero: las columnas dejan de ser iguales y, con el resto, la matriz $X$ tiene rango 6.

**Ejercicio 12.6** ★★☆. Demuestra que, con $\alpha=\sqrt2$, un central compuesto de dos factores es ortogonal en los cuadrados si y solo si tiene 8 centros.

**Pista.** La condición es $F=(F+2\alpha^2)^2/N$ con $N=F+2k+n_C$.

**Solución.** Con $F=4$ y $\alpha^2=2$: $4=(4+4)^2/N$, así que $N=16$ y $n_C=16-4-4=8$.

**Ejercicio 12.7** ★★★. Demuestra que si $B$ tiene un valor propio nulo con vector propio $v$ y $b$ no es ortogonal a $v$, el modelo de segundo orden no tiene punto estacionario y crece sin cota sobre una recta.

**Pista.** Mira $\hat y(tv)$ como función de $t$.

**Solución.** $\hat y(tv)=b_0+t\,b^\top v+t^2v^\top Bv=b_0+t\,b^\top v$, porque $Bv=0$. Si $b^\top v\ne0$, es una recta en $t$, no acotada. No hay punto estacionario porque $b+2Bx=0$ implicaría $v^\top b=-2v^\top Bx=-2(Bv)^\top x=0$. Es una **cresta ascendente**: el óptimo está fuera de la región, en la dirección $v$, y hay que seguir explorando por ahí.

**Ejercicio 12.8** ★★★. Demuestra que el Box-Behnken de tres factores no es rotable: calcula $\sum_ux_{1u}^4$ y $\sum_ux_{1u}^2x_{2u}^2$ y compáralos con la condición de momentos $\sum x_i^4=3\sum x_i^2x_j^2$ que exige la rotabilidad.

**Pista.** Cada factor vale $\pm1$ en 8 de los 12 puntos de las aristas; un par de factores vale $\pm1$ a la vez en 4.

**Solución.** $\sum x_1^4=8$ y $\sum x_1^2x_2^2=4$. La rotabilidad de un diseño de segundo orden con momentos impares nulos pide $\sum x_i^4=3\sum x_i^2x_j^2$ (en el central compuesto es la condición $F+2\alpha^4=3F$ del [Teorema 12.9](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html#dde12-alfa)); aquí $8\ne12$. El diseño es casi rotable, pero no del todo. En el de cuatro factores, cada factor vale $\pm1$ en 12 puntos y cada par en 4, y $12=3\cdot4$: rotable.

## Con la IA

### Prompt para la IA: Diseña conmigo una superficie

```
Quiero optimizar dos factores de un proceso (por ejemplo, el tiempo y la temperatura de un horneado, o el tamaño del lote y la tasa de aprendizaje de un modelo). Pregúntame el punto de partida, los rangos y cuántas corridas puedo hacer, y propón un plan secuencial: el primer factorial con centros, el criterio para pasar al camino de máximo ascenso y cuándo y con qué α correr un central compuesto. No escribas el código: quiero razonar cada decisión.
```

### Prompt para la IA: Revisa mi análisis canónico

```
Te paso los coeficientes de un modelo de segundo orden en variables codificadas y mi cuenta del punto estacionario y de los valores propios. Revisa si armé bien la matriz $B$ (con $b_{12}/2$ fuera de la diagonal), si el punto está dentro de la región del diseño y si mi conclusión (máximo, mínimo, silla o cresta) es correcta. Señala el primer error sin darme la cuenta completa.
```

## La idea clave

Lejos del óptimo, un plano estimado con un factorial y centros dice hacia dónde subir, y el camino de máximo ascenso es su gradiente en variables codificadas; los centros miden la curvatura (la suma de los $\beta_{ii}$) y el error puro. Cerca del óptimo, un central compuesto (rotable con $\alpha=F^{1/4}$) o un Box-Behnken estiman la cuadrática, y el análisis canónico ubica el punto estacionario y dice, con los signos de los valores propios, si es un máximo. La panadería llegó en 29 corridas a 21,4 g/kg y 200 °C. **El óptimo se busca en secuencia: modelos simples para moverse y uno de segundo orden para llegar.**

## Pruébate

### Pruébate

- **¿Por qué se codifican las variables en una superficie de respuesta?**
  Respuesta: Para que los niveles sean $\pm1$, las columnas del diseño sean comparables y ortogonales, y los coeficientes se lean como efectos por semipaso.
- **¿Cuál es la dirección del camino de máximo ascenso?**
  Respuesta: La del vector de coeficientes $b$ del plano ajustado, en variables codificadas.
- **¿Qué estima la diferencia entre la media de los vértices y la de los centros?**
  Respuesta: La suma de los coeficientes cuadráticos, $\sum\beta_{ii}$.
- **¿Qué curvatura no detectan los puntos centrales?**
  Respuesta: Una silla con $\beta_{11}=-\beta_{22}$ y la torsión (la interacción), que se estima de los vértices.
- **¿Qué valor de α hace rotable un central compuesto con dos factores?**
  Respuesta: $\alpha=4^{1/4}=\sqrt2$.
- **¿Qué ventaja tiene un Box-Behnken sobre un central compuesto?**
  Respuesta: No prueba los vértices (todos los factores en sus extremos a la vez) y usa tres niveles por factor.
- **¿Qué dicen los valores propios de $B$ en el punto estacionario?**
  Respuesta: Todos negativos, máximo; todos positivos, mínimo; signos distintos, silla; uno casi cero, una cresta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el análisis de cresta (*ridge analysis*) y cuándo se usa en lugar del análisis canónico?
   Pista: busca «ridge analysis response surface Hoerl».
2. ¿Cómo se optimizan varias respuestas a la vez con las funciones de deseabilidad de Derringer y Suich?
   Pista: busca «desirability function Derringer Suich».
3. ¿Qué es un diseño de mezclas y por qué sus factores no se pueden mover por separado?
   Pista: busca «mixture design simplex lattice Scheffé».
4. ¿Qué son los diseños definitivos por selección (*definitive screening designs*)?
   Pista: busca «definitive screening designs Jones Nachtsheim».
5. ¿Qué es un proceso gaussiano (*kriging*) y por qué se usa como modelo de la superficie en los experimentos por computadora?
   Pista: busca «kriging computer experiments Sacks Welch».

## Para saber más

### Para saber más

- [Response surface methodology](https://en.wikipedia.org/wiki/Response_surface_methodology) · la historia, el modelo de segundo orden y los diseños clásicos, en inglés
- [Central composite design](https://en.wikipedia.org/wiki/Central_composite_design) · las partes del diseño y los valores de α, en inglés
- [Box–Behnken design](https://en.wikipedia.org/wiki/Box%E2%80%93Behnken_design) · la construcción y su comparación con el central compuesto, en inglés
- [Central Composite Designs (NIST)](https://www.itl.nist.gov/div898/handbook/pri/section3/pri3361.htm) · el manual de estadística de ingeniería del NIST sobre las tres variantes del central compuesto (circunscrito, inscrito y centrado en las caras) y cómo elegir entre ellas, en inglés
- [Response-Surface Methods in R, Using rsm](https://cran.r-project.org/web/packages/rsm/vignettes/article-JSS.html) · la viñeta de Russell Lenth sobre rsm: codificación, steepest y canonical, en inglés
- [Latin hypercube sampling](https://en.wikipedia.org/wiki/Latin_hypercube_sampling) · el diseño de los experimentos por computadora, en inglés
