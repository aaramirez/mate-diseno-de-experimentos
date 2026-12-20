---
titulo: "El método experimental: replicación, bloqueo y aleatorización"
curso: "Diseño de experimentos"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El método experimental: replicación, bloqueo y aleatorización

*La panadería sospecha que la harina de fuerza da panes más altos. Si mira los panes de la semana, el de fuerza siempre salió del horno 1, el que más calienta, y no hay manera de saber si la altura viene de la harina o del horno. Si en cambio decide antes de hornear qué harina va en qué molde, y lo decide con un sorteo, la comparación queda limpia. Este capítulo fija el vocabulario de todo diseño (unidad, tratamiento, factor, nivel, respuesta, error experimental), clasifica las variables que intervienen y demuestra por qué los tres principios de Fisher, replicar, bloquear y aleatorizar, bastan para que una diferencia observada sea una diferencia causada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html.

El material de Matemática está en proceso de curado: puede tener errores.

Este curso trata de cómo planear un experimento para que los datos respondan la pregunta. El análisis está en [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/): la proyección, la prueba F y las comparaciones múltiples se usan aquí sin repetirlas. Lo nuevo es lo que pasa *antes* de tener datos: qué probar, en cuántas unidades, en qué orden y con qué agrupación.

**Observación 1.1** (La panadería). El curso entero sigue a una panadería ficticia que quiere el pan más alto. Tiene **cuatro hornos** (el 1 calienta más y el 4 menos), tres harinas (**panadera**, la de siempre; **de fuerza**, con más proteína, e **integral**) y puede variar la levadura, la temperatura y el tiempo de fermentación. La respuesta es siempre la **altura del pan en centímetros**. Los datos son simulados con semilla fija (2026) por el programa `panaderia.py`, que la práctica de este capítulo instala; en este capítulo se simula además un caso pequeño: 3 harinas en 12 panes, con un horno que suma 2 cm a los primeros seis.

## Observar frente a experimentar: por qué solo el experimento prueba causas

> **Imagínalo así.** Un vecino te dice que los panes de fuerza le salen más altos. Le preguntas cómo lo sabe y te cuenta que los hornea los domingos, cuando tiene tiempo y usa el horno grande, y que los de harina panadera los hace entre semana en el horno chico. Su observación es cierta, pero no dice nada sobre la harina: el domingo, el horno grande y la harina de fuerza vienen siempre juntos. Para saber qué hace la harina tendrías que hornear las dos el mismo día, en el mismo horno, y elegir tú cuál va primero.

Un **estudio observacional** (*observational study*) registra lo que pasa sin intervenir: qué harina usó cada panadero y qué altura obtuvo. Un **experimento** (*experiment*) interviene: el investigador decide qué tratamiento recibe cada unidad y luego mide. En el estudio observacional, lo que decidió la harina (el día, el horno, la costumbre) también puede afectar la altura, y la comparación mezcla los dos efectos. En el experimento decide el investigador, y si decide con un sorteo, nada de lo que afecta a la altura pudo influir en la elección.

**Definición 1.2** (confusión). Dos factores están **confundidos** (*confounded*) en un conjunto de datos cuando sus niveles cambian juntos de tal manera que sus efectos sobre la respuesta no se pueden separar con esos datos. Una **variable de confusión** (*confounder*) es una variable que influye a la vez en qué tratamiento recibe una unidad y en su respuesta.

En el ejemplo del vecino, el horno es una variable de confusión: va con la harina de fuerza y además sube el pan. Si la diferencia es de 2 cm, los datos son compatibles con «la harina sube 2 cm y el horno nada», con lo contrario y con cualquier reparto intermedio. Ningún análisis lo resuelve, porque la información no está en los datos: **el mejor análisis no salva un experimento mal planeado**.

*Diagrama: **La cadena de la confusión.** A la izquierda, un estudio observacional: una caja «horno grande» con dos flechas, una hacia «harina de fuerza» (el panadero la usa ahí) y otra hacia «altura del pan» (el horno sube el pan); entre la harina y la altura, una flecha punteada con un signo de pregunta: la asociación que se ve mezcla los dos caminos. A la derecha, un experimento: un sorteo con semilla decide la harina, la flecha del horno hacia la harina está tachada y solo queda el camino directo harina → altura más la flecha horno → altura, que ahora es ruido parejo para las dos harinas.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-1))

¿Y si el investigador decide, pero sin sorteo? Un panadero que asigna las harinas «a mano» suele seguir un orden, y ese orden casi siempre coincide con algo: el horno que se llena primero, la masa que reposó más. Hace falta que la regla que asigna sea independiente de todo lo demás, y el único procedimiento que lo garantiza sin conocer las variables de confusión es el azar.

> **Laboratorio interactivo: Asigna tú las harinas a los panes y luego deja que el azar lo haga: mira cómo tu asignación se confunde con el horno y la aleatoria no**
>
> Hay 12 moldes en fila: los seis primeros entran al horno que suma 2 cm y los seis últimos al otro. Haz clic en cada molde para elegir su harina (cuatro de cada una) o usa «La del panadero» (fuerza en los cuatro primeros). Al hornear, el laboratorio simula las alturas con semilla (fuerza 1,2 cm sobre panadera, integral 0,8 cm por debajo, ruido de 0,5 cm) y la lectura da la diferencia estimada fuerza − panadera y la parte que es horno. «Sortear 1000 veces» repite el experimento con asignaciones al azar y dibuja el histograma de las diferencias junto al de tu asignación: el del azar se centra en la verdad, 1,2 cm; el tuyo, donde haya caído tu sesgo.
>
> Haz clic en un molde para cambiar su harina: panadera → fuerza → integral. Cada harina necesita exactamente cuatro moldes.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-lab-1

La medicina aprendió esto a la fuerza: cuando el médico elegía quién recibía el tratamiento nuevo, los enfermos más graves recibían el más agresivo, y el tratamiento parecía peor de lo que era. El ensayo de la estreptomicina contra la tuberculosis del Medical Research Council británico (1948) asignó el tratamiento con números aleatorios en sobres cerrados y se cita como el primer **ensayo clínico aleatorizado** (*randomized controlled trial*) moderno. Los estudios observacionales pueden acercarse a conclusiones causales, pero solo suponiendo que se midieron todas las variables de confusión; el experimento aleatorizado no necesita ese supuesto.

## Experimentos comparativos y absolutos

No todo experimento compara. Un **experimento absoluto** (*absolute experiment*) busca el valor de una cantidad: la altura media del pan con la receta de siempre, la velocidad de la luz, la resistencia de un material. Un **experimento comparativo** (*comparative experiment*) busca la diferencia entre tratamientos: cuánto más alto sale el pan de fuerza que el de harina panadera.

Una medición absoluta arrastra todo sesgo del procedimiento: si el horno calienta de más, la «altura media de la receta de siempre» medida ahí vale solo para ese horno, y ninguna repetición lo corrige. Un experimento comparativo cancela el sesgo que afecta por igual a todos los tratamientos: si los dos panes salen del mismo horno caliente, su diferencia no tiene horno. Por eso los diseños de este curso son comparativos.

La cancelación exige que el sesgo afecte *por igual* a los tratamientos: si la harina de fuerza fue al horno caliente y la panadera al frío, el sesgo se suma a la diferencia. El bloqueo y la aleatorización son las dos maneras de que los tratamientos compartan las condiciones.

## Unidad experimental, tratamiento, factor, nivel y respuesta

**Definición 1.3** (el vocabulario del experimento)

- Una **unidad experimental** (*experimental unit*) es la porción más pequeña de material a la que se le asigna un tratamiento de manera independiente.
- Un **tratamiento** (*treatment*) es la condición que se aplica a una unidad: una receta completa.
- Un **factor** (*factor*) es una variable que el investigador controla y cuyos valores definen los tratamientos; cada valor es un **nivel** (*level*).
- La **respuesta** (*response*) es la medición que se toma en cada unidad para comparar los tratamientos.
- Una **unidad observacional** (*observational unit*) es aquella en la que se mide la respuesta; puede coincidir con la unidad experimental o ser una parte de ella.

En la panadería, si cada pan se amasa por separado y la harina se elige pan por pan, la unidad experimental es el pan (su porción de masa), el factor es la harina, con tres niveles, el tratamiento es cada harina y la respuesta es la altura. Si la panadería prueba la harina y la levadura a la vez, hay dos factores; con 3 harinas y 3 dosis hay 9 tratamientos, uno por combinación. Un factor puede ser **cualitativo** (*qualitative*), como la harina, o **cuantitativo** (*quantitative*), como la levadura en gramos por kilo de harina, y esa distinción decidirá más adelante si se ajusta una curva ([cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html)) o una superficie ([cap. 12](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html)).

**Ejemplo 1.4** (¿qué es la unidad?). La panadería amasa una masa grande de harina de fuerza, la divide en cuatro panes y los hornea; luego hace lo mismo con la integral. Mide los ocho panes. Aunque haya ocho mediciones, el tratamiento se aplicó a **dos** masas: la unidad experimental es la masa, y los panes son unidades observacionales. Si la masa de fuerza quedó más húmeda por casualidad, sus cuatro panes lo heredan juntos, y la diferencia entre masas no se puede separar de la diferencia entre harinas. Hay una sola réplica por tratamiento, aunque haya cuatro panes.

Tratar las unidades observacionales como réplicas es la **pseudorreplicación** (*pseudoreplication*): subestima el error, porque los panes de una misma masa se parecen más que dos masas, y las pruebas rechazan de más. El [cap. 11](https://aaramirez.github.io/mate-diseno-de-experimentos/11-factores-aleatorios-y-parcelas-divididas.html) vuelve al tema con las parcelas divididas, que tienen dos tamaños de unidad: la hornada y la bandeja.

*Diagrama: **La anatomía de un experimento.** En el centro, una fila de seis panes (las unidades experimentales). Arriba, el factor «harina» con sus tres niveles en tres colores (panadera azul, fuerza verde, integral rojo); cada pan lleva el color del nivel que le tocó en el sorteo. Abajo, una regla mide la altura de cada pan: la respuesta. A la derecha, el recuadro de la unidad observacional: un pan cortado en rebanadas, con la advertencia de que las rebanadas no son réplicas.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-2))

## El error experimental y sus fuentes

Dos panes hechos con la misma harina, la misma receta y el mismo horno no miden lo mismo. La diferencia entre unidades tratadas igual es el **error experimental** (*experimental error*), y no es una equivocación: es la variación natural que todo experimento tiene.

**Definición 1.5** (error experimental). El **error experimental** es la variación entre las respuestas de unidades experimentales que recibieron el mismo tratamiento. Su varianza, $\sigma^2$, es la escala con la que se juzga si una diferencia entre tratamientos es grande.

Sus fuentes, en la panadería, son cinco: la variación inherente de las unidades (cada masa tiene su humedad); la falta de uniformidad en la conducción (un pan se amasó un minuto más, otro quedó junto a la puerta del horno); el error de medición; las variables perturbadoras no controladas (la humedad del día), y la interacción entre unidad y tratamiento (una masa húmeda puede favorecer más a la integral que a la de fuerza).

El error experimental es el enemigo, porque tapa las diferencias, y es la vara de medir, porque sin una estimación de $\sigma^2$ no se puede decir si una diferencia es mayor que la que produce el azar. Los tres principios de la última sección atienden los dos papeles: la replicación estima $\sigma^2$, el bloqueo lo achica y la aleatorización garantiza que la estimación sea honesta.

*Diagrama: **De dónde sale el error experimental.** Un árbol con la raíz «variación entre panes tratados igual» y cinco ramas: unidades (la masa), conducción (amasado, posición en el horno), medición (regla, quien mide), perturbadoras (humedad del día, temperatura de la cocina) e interacción unidad × tratamiento. Al pie de cada rama, en gris, qué la controla: técnica uniforme, protocolo de medición, bloqueo y aleatorización.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-3))

**Proposición 1.6** (la varianza de la diferencia de medias). Si cada tratamiento se aplica a $r$ unidades y las respuestas son $y_{ij}=\mu+\tau_i+\varepsilon_{ij}$, con errores independientes de media cero y varianza $\sigma^2$, la diferencia de medias de dos tratamientos $i\neq k$ cumple

$$
E(\bar y_{i\cdot}-\bar y_{k\cdot})=\tau_i-\tau_k,\qquad \operatorname{Var}(\bar y_{i\cdot}-\bar y_{k\cdot})=\frac{2\sigma^2}{r}.\tag{1.1}
$$

**Demostración · [Proposición 1.6](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#dde01-var-dif).** La media del tratamiento $i$ es $\bar y_{i\cdot}=\mu+\tau_i+\bar\varepsilon_{i\cdot}$, con $\bar\varepsilon_{i\cdot}=\frac1r\sum_{j=1}^r\varepsilon_{ij}$. Por linealidad, $E\bar\varepsilon_{i\cdot}=0$, así que $E\bar y_{i\cdot}=\mu+\tau_i$ y la diferencia de esperanzas es $\tau_i-\tau_k$. Por independencia, $\operatorname{Var}\bar\varepsilon_{i\cdot}=\frac1{r^2}\sum_j\operatorname{Var}\varepsilon_{ij}=\frac{r\sigma^2}{r^2}=\frac{\sigma^2}r$. Las medias de dos tratamientos distintos usan errores distintos, que son independientes, así que la covarianza es cero y $\operatorname{Var}(\bar y_{i\cdot}-\bar y_{k\cdot})=\frac{\sigma^2}r+\frac{\sigma^2}r=\frac{2\sigma^2}r$. $\blacksquare$

∎

La consecuencia práctica está en la raíz: el error estándar de la diferencia es $\sigma\sqrt{2/r}$, así que **para reducir a la mitad el ancho del intervalo hay que cuadruplicar las réplicas**. Con $\sigma=0{,}5$ cm y 4 panes por harina, el error estándar es $0{,}354$ cm y el intervalo del 95 % para la diferencia, que usa $t_{9;0{,}025}=2{,}262$ (12 panes menos 3 medias), mide unos $\pm0{,}80$ cm. Con 16 panes por harina, $t_{45;0{,}025}=2{,}014$ y el intervalo baja a $\pm0{,}36$ cm. El [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) convierte esa cuenta en un cálculo de tamaño de muestra con la F no central.

> **Laboratorio interactivo: Mueve el número de réplicas y mira cómo se angosta el intervalo de la diferencia entre dos harinas**
>
> El laboratorio simula, con semilla, 20 experimentos completos de fuerza contra panadera (diferencia verdadera 1,2 cm, $\sigma$ ajustable) con $r$ panes por harina, y dibuja los 20 intervalos del 95 % alrededor de la línea de la verdad. Mueve $r$ de 2 a 40 y $\sigma$ de 0,2 a 1,5 cm. La lectura da el error estándar teórico $\sigma\sqrt{2/r}$, el ancho medio de los intervalos simulados, cuántos de los 20 contienen la verdad y cuántos excluyen el cero (es decir, cuántos detectan la diferencia). Busca el $r$ con el que el intervalo mide la mitad que con $r=4$.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-lab-2

Una variable perturbadora que no se controla no desaparece: se mete en el error. Si los panes se hornean a lo largo de cuatro días y la humedad cambia de un día a otro, la variación entre días se suma a la variación entre panes, y el $\sigma^2$ que se estima es más grande que el que habría con humedad fija. El tercer laboratorio lo muestra con números.

> **Laboratorio interactivo: Una variable perturbadora oculta, la humedad del día: sube su efecto y mira cómo infla el error experimental si no se controla y cómo desaparece si se bloquea**
>
> Se hornean 12 panes en cuatro días, uno de cada harina por día. Cada día tiene una humedad distinta que suma o resta altura; el deslizador fija cuánto (la desviación del efecto del día, de 0 a 1,5 cm). El laboratorio simula con semilla y analiza los mismos datos de dos maneras: ignorando el día (el día se va al error) y con el día como bloque (el día se resta antes de comparar). Las barras comparan el cuadrado medio del error de los dos análisis con la $\sigma^2$ verdadera, y la lectura da la F de las harinas en cada caso. Con el efecto del día en cero, los dos análisis coinciden; súbelo y mira cómo el análisis que ignora el día pierde la diferencia entre harinas.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-lab-3

## Clasificación de las variables: de respuesta, de tratamiento, de bloqueo y perturbadoras

Todo lo que puede cambiar en un experimento cae en una de cuatro clases, y el diseño consiste en decidir qué hacer con cada una.

**Definición 1.7** (clases de variables)

- Una **variable de respuesta** (*response variable*) es la que se mide para comparar los tratamientos.
- Una **variable de tratamiento** (*treatment variable*), o factor de diseño, es la que el investigador fija a propósito para estudiar su efecto.
- Una **variable de bloqueo** (*blocking variable*) es una fuente de variación conocida que no interesa estudiar pero que se puede medir o controlar, y que se usa para agrupar unidades parecidas.
- Una **variable perturbadora** (*nuisance variable*) es una fuente de variación que no interesa y que no se controla: o no se conoce, o no se puede fijar ni agrupar.

Una misma variable puede cambiar de clase según el propósito. La temperatura del horno es una variable de tratamiento en el [cap. 7](https://aaramirez.github.io/mate-diseno-de-experimentos/07-factoriales-de-dos-y-tres-factores.html), donde se estudia su efecto; es una variable de bloqueo si la panadería solo quiere comparar harinas y usa los cuatro hornos como cuatro grupos, y es una perturbadora si nadie la registra. La clasificación es una decisión del diseño, no una propiedad de la variable.

*Diagrama: **Cuatro clases de variables y qué se hace con cada una.** Cuatro cajas en una cuadrícula de 2 × 2. Respuesta (altura del pan, volumen): se mide. Tratamiento (harina, levadura, temperatura cuando se estudia): se fija a propósito. Bloqueo (horno, día, panadero que amasa): se agrupa y se compara dentro de cada grupo. Perturbadora (humedad no medida, orden de horneado, temperatura de la cocina): se aleatoriza para que se vuelva ruido parejo. Una flecha cruzada recuerda que una variable puede pasar de una caja a otra según la pregunta.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-4))

Para cada clase hay una acción. La respuesta se mide con un protocolo fijo. Los tratamientos se asignan con un plan. Las variables de bloqueo se usan para formar grupos homogéneos dentro de los cuales se comparan los tratamientos ([cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) con una variable, [cap. 5](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html) con dos). Y las perturbadoras se dejan al azar: como no se pueden controlar, se garantiza al menos que no favorezcan sistemáticamente a ningún tratamiento.

> **Laboratorio interactivo: Clasifica las variables: arrastra cada variable de la panadería (harina, horno, humedad, altura del pan…) a respuesta, tratamiento, bloqueo o perturbadora y mira la explicación de cada caso**
>
> Hay doce tarjetas con variables de la panadería y cuatro cajas. Arrastra cada tarjeta a su caja, o haz clic en la tarjeta y luego en la caja (sirve también con el dedo en el celular). Las tarjetas se colocan sin decir si acertaste; «Comprobar» pinta cada una de verde o de rojo y la lectura explica cada caso, incluidas las que dependen de la pregunta (la temperatura, el panadero). Lleva la cuenta de aciertos.
>
> Arrastra cada tarjeta a su caja, o toca la tarjeta y después la caja. Para devolver una tarjeta, tócala y toca la bandeja.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-lab-4

## Diseño de experimentos y diseño de tratamientos

Planear un experimento tiene dos partes que conviene separar, porque se combinan con libertad.

**Definición 1.8** (diseño de tratamientos y diseño del experimento). El **diseño de tratamientos** (*treatment design*) elige qué tratamientos se comparan: los factores, sus niveles y qué combinaciones se prueban. El **diseño del experimento** (*experimental design*, también llamado diseño de control del error) decide cómo se asignan esos tratamientos a las unidades: cuántas réplicas, qué agrupación en bloques y qué aleatorización.

Los caps. 3 a 6 son diseños del experimento: completamente aleatorizado, bloques completos, cuadrados latinos y bloques incompletos. Los caps. 7, 8, 10 y 12 son diseños de tratamientos: factoriales, $2^n$, fracciones y superficies. Se combinan con libertad: un factorial de harina por levadura puede correrse completamente aleatorizado o en bloques de hornos. Los caps. 9 y 11 viven en la frontera.

*Diagrama: **Dos decisiones que se cruzan.** Una tabla de doble entrada. Filas, el diseño de tratamientos: un factor (cap. 3), factorial (cap. 7), $2^n$ y $3^n$ (cap. 8), fracción (cap. 10), superficie (cap. 12). Columnas, el diseño del experimento: completamente aleatorizado (cap. 3), bloques completos (cap. 4), cuadrado latino (cap. 5), bloques incompletos (cap. 6), parcelas divididas (cap. 11). Las celdas marcadas son combinaciones que el curso usa con la panadería, como «$2^3$ en bloques de hornos» (cap. 9). La lección: la fila y la columna se eligen por separado.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-5))

Hay una tercera parte, el **diseño de la medición** (*observation design*): medir cada pan en tres puntos reduce el error de medición, pero no el error entre unidades, y no convierte las mediciones en réplicas.

Con las dos decisiones tomadas, todo experimento recorre los mismos pasos. Cada capítulo de diseño del curso tiene su propio diagrama de flujo, que es una especialización de este.

*Diagrama: **El ciclo de un experimento.** Seis pasos de izquierda a derecha y de arriba abajo, unidos por flechas: planear (la pregunta, la respuesta, los factores y sus niveles, las unidades y las variables de bloqueo), aleatorizar (sortear la asignación con semilla y guardarla), correr (seguir el orden sorteado y anotar todo lo que se desvíe), analizar (el modelo del diseño y la tabla de análisis de varianza, ANOVA, *analysis of variance*), verificar supuestos (residuos, varianzas, independencia) y decidir (la receta, o un experimento nuevo). Una flecha vuelve de «decidir» a «planear»: la experimentación es secuencial.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-6))

## Replicación, bloqueo y aleatorización: los tres principios, de Rothamsted a las pruebas A/B

En 1919, Ronald A. Fisher entró a trabajar en la estación experimental de Rothamsted, al norte de Londres, donde se cultivaba trigo en las mismas parcelas desde 1843. Lo contrataron para analizar esos registros, y descubrió que décadas de datos observacionales no podían separar el efecto de los abonos del efecto del clima, del suelo y del orden de las parcelas. Su respuesta fue cambiar cómo se planeaban los ensayos. En el artículo «The Arrangement of Field Experiments» (1926) y en el libro *The Design of Experiments* (1935) fijó los tres principios que siguen vigentes.

*Diagrama: **El triángulo de Fisher.** Un triángulo con un principio en cada vértice. Replicar: estima el error experimental y lo achica con $\sigma\sqrt{2/r}$. Bloquear: compara dentro de grupos parecidos y saca del error la variación entre grupos. Aleatorizar: hace insesgada la comparación y válida la prueba. En los lados, lo que une cada par: replicar y aleatorizar dan una estimación honesta del error; bloquear y aleatorizar, sortear dentro de cada bloque; replicar y bloquear, repetir el tratamiento en cada bloque. En el centro, la frase del capítulo.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-7))

**Replicar** es aplicar cada tratamiento a varias unidades independientes. Sin réplicas no hay manera de estimar $\sigma^2$: con un pan por harina, la diferencia observada puede ser toda error. La replicación da los grados de libertad del error y, por la [Proposición 1.6](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#dde01-var-dif), achica la varianza de la diferencia como $1/r$.

**Bloquear** es agrupar las unidades parecidas y comparar los tratamientos dentro de cada grupo. Si los hornos difieren, hornear las tres harinas en cada horno hace que la diferencia entre hornos se reste antes de comparar. El tercer laboratorio lo mostró: la variación entre bloques sale del error. El lema que el [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) desarrolla con su eficiencia relativa es «bloquea lo que puedas y aleatoriza lo que no».

**Aleatorizar** es asignar los tratamientos a las unidades con un mecanismo de azar conocido. Su justificación es un teorema, que se demuestra ahora bajo un supuesto sencillo: cada unidad trae su propio aporte a la respuesta, que no depende del tratamiento que reciba.

**Teorema 1.9** (aleatorizar hace insesgada la comparación). Hay $N=ar$ unidades y $a$ tratamientos. Si la unidad $k$ recibe el tratamiento $i$, su respuesta es

$$
y_k=u_k+\tau_i+e_k,\tag{1.2}
$$

donde $u_k$ es un número fijo propio de la unidad (su horno, su masa, su humedad) y los $e_k$ son errores independientes, de media cero y varianza $\sigma^2$, independientes de la asignación. Si la asignación se elige al azar entre las $N!/(r!)^a$ que dan $r$ unidades a cada tratamiento, todas con la misma probabilidad, entonces para dos tratamientos $A\neq B$

$$
E(\bar y_A-\bar y_B)=\tau_A-\tau_B,\qquad \operatorname{Var}(\bar y_A-\bar y_B)=\frac{2\,(S_u^2+\sigma^2)}{r},\tag{1.3}
$$

donde $S_u^2=\frac1{N-1}\sum_{k=1}^N(u_k-\bar u)^2$ es la varianza de los aportes de las unidades. La esperanza se toma sobre las asignaciones y los errores.

La idea: con el sorteo, cada unidad tiene la misma probabilidad $r/N$ de caer en cualquier tratamiento, así que en promedio cada tratamiento recibe el mismo «horno medio» $\bar u$. Lo que no se controló no desaparece: se convierte en varianza, $2S_u^2/r$, que la replicación achica.

**Demostración · [Teorema 1.9](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#dde01-aleatorizar).** **Indicadoras.** Sea $I_k^A=1$ si la unidad $k$ recibe $A$ y $0$ si no. Como todas las asignaciones son igualmente probables, la etiqueta de cada unidad es una extracción sin reposición de una urna con $r$ etiquetas de cada tratamiento. Entonces, para $k\neq l$:

$$
P(I_k^A=1)=\frac rN,\qquad P(I_k^A=I_l^A=1)=\frac{r(r-1)}{N(N-1)},\qquad P(I_k^A=I_l^B=1)=\frac{r^2}{N(N-1)},
$$

y $I_k^AI_k^B=0$, porque una unidad recibe un solo tratamiento.

**Esperanza.** Con $d_k=u_k-\bar u$, que suman cero, la media del tratamiento $A$ es $\bar y_A=\bar u+\tau_A+\frac1r\sum_kI_k^Ad_k+\frac1r\sum_kI_k^Ae_k$. El tercer término tiene esperanza $\frac1r\sum_k\frac rNd_k=\frac1N\sum_kd_k=0$. El cuarto tiene esperanza cero condicionada a cualquier asignación, porque los errores son independientes de ella y de media cero. Luego $E\bar y_A=\bar u+\tau_A$ y $E(\bar y_A-\bar y_B)=\tau_A-\tau_B$.

**Varianza de la parte de las unidades.** Sea $D=\sum_kd_k^2=(N-1)S_u^2$. Como $\sum_kd_k=0$, $\sum_{k\neq l}d_kd_l=\bigl(\sum_kd_k\bigr)^2-D=-D$. Entonces

$$
E\Bigl(\sum_kI_k^Ad_k\Bigr)^2=\frac rND+\frac{r(r-1)}{N(N-1)}(-D)=\frac{r(N-r)}{N(N-1)}D,\qquad
E\Bigl(\sum_kI_k^Ad_k\Bigr)\Bigl(\sum_lI_l^Bd_l\Bigr)=\frac{r^2}{N(N-1)}(-D).
$$

Con $U_A=\frac1r\sum_kI_k^Ad_k$, que tiene media cero,

$$
\operatorname{Var}(U_A-U_B)=\frac1{r^2}\Bigl[2\,\frac{r(N-r)}{N(N-1)}D+2\,\frac{r^2}{N(N-1)}D\Bigr]=\frac{2D}{r(N-1)}=\frac{2S_u^2}r.
$$

**Varianza total.** Condicionada a la asignación, la parte de los errores, $\bar e_A-\bar e_B$, tiene media cero y varianza $2\sigma^2/r$ (la [Proposición 1.6](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#dde01-var-dif)), sin importar cuál sea la asignación. Por la fórmula de la varianza total, $\operatorname{Var}(\bar y_A-\bar y_B)=\operatorname{Var}(U_A-U_B)+E\bigl[\operatorname{Var}(\bar e_A-\bar e_B\mid\text{asignación})\bigr]=\frac{2S_u^2}r+\frac{2\sigma^2}r$, porque la esperanza condicional de la parte de los errores es cero y no aporta a la varianza. $\blacksquare$

∎

Tres lecturas. **Sin conocer los $u_k$, el sorteo garantiza que no sesgan la comparación**: el horno, la humedad o lo que el panadero ni sospecha están dentro de los $u_k$. El precio de no controlarlos es varianza, $2S_u^2/r$, y si se agrupan en bloques, $S_u^2$ se reduce a la variación dentro de cada bloque. Y la insesgadez es un promedio sobre las asignaciones, no una propiedad de cada una: una asignación concreta puede salir desequilibrada.

**Ejemplo 1.10** (el horno que suma 2 cm). Los 12 panes se reparten 4 por harina y el horno suma 2 cm a los seis primeros: $u_k=2$ para $k\le6$ y $u_k=0$ para $k>6$, con $\bar u=1$, $D=12$ y $S_u^2=12/11=1{,}0909$. Hay $12!/(4!)^3=34\,650$ asignaciones posibles. En cada una, el sesgo del horno en la diferencia fuerza − panadera es $2\,(k_F-k_P)/4$, donde $k_F$ y $k_P$ son los panes de fuerza y de panadera que cayeron en el horno caliente. Contando las asignaciones por $(k_F,k_P)$, el sesgo toma los valores $-2;\,-1{,}5;\,\dots;\,2$ cm con frecuencias $225$, $1200$, $4050$, $7200$, $9300$, $7200$, $4050$, $1200$ y $225$: es simétrico, su media es cero y su varianza es $2S_u^2/4=6/11=0{,}5455$, como dice el teorema. Con $\sigma=0{,}5$ cm, la desviación de la diferencia es $\sqrt{2(1{,}0909+0{,}25)/4}=0{,}819$ cm, más del doble de los $0{,}354$ cm que tendría sin el horno. Y en el $31{,}6\,\%$ de las asignaciones el sesgo es de 1 cm o más en valor absoluto: el sorteo no sesga en promedio, pero una sola asignación puede salir mal. Por eso, si se sabe del horno, conviene hacerlo bloque.

*Diagrama: **La mesa de los 12 panes.** Dos filas de seis moldes: arriba, el horno que suma 2 cm (en el color del horno 1), y abajo, el otro (en el del horno 4). A la izquierda, la asignación del panadero: los cuatro moldes de fuerza (verde) en el horno caliente, panadera (azul) repartida, integral (roja) toda en el frío; el sesgo en fuerza − panadera es +1 cm. A la derecha, una asignación sorteada: los colores mezclados entre las dos filas, con dos panes de fuerza y dos de panadera arriba; el sesgo es 0. Debajo, el dado del sorteo con su semilla, 2026.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-8))

*Diagrama: **El sesgo del horno en las 34 650 asignaciones.** Barras verticales de la distribución exacta del sesgo $2(k_F-k_P)/4$ en la diferencia fuerza − panadera: nueve valores, de −2 a 2 cm, con alturas 225, 1200, 4050, 7200, 9300, 7200, 4050, 1200 y 225 asignaciones. La barra del cero, la más alta, en verde; las de $|{\text{sesgo}}|\ge1$ cm sombreadas en rojo, con su proporción, 31,6 %. Una marca en +1 cm señala dónde cae la asignación del panadero. Rótulos: media 0, varianza 6/11.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-9))

La aleatorización tiene una segunda virtud: hace válida la prueba. Si las harinas no tuvieran efecto, cada pan habría dado la misma altura con cualquier harina, y las diferencias entre grupos vendrían solo del sorteo. Repetir el sorteo en la computadora da la distribución exacta de cualquier estadístico bajo esa hipótesis, sin suponer normalidad: es la **prueba de aleatorización** (*randomization test*), que el [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) compara con la F. Fisher la ilustró en 1935 con la dama que decía distinguir si se había servido primero la leche o el té: ocho tazas, cuatro de cada clase, en orden al azar, y solo una de las $\binom84=70$ maneras de elegir cuatro tazas acierta todas.

### Práctica (en la terminal): Prepara la carpeta del curso y aleatoriza 3 harinas en 12 panes

Vas a crear la carpeta de prácticas del curso, `diseno-de-experimentos`, con su entorno virtual y el programa de los datos de la panadería, y a simular el horno que suma 2 cm. Necesitas Python 3.10 o más reciente. Estos comandos crean la carpeta, que usan todas las prácticas, e instalan NumPy, SciPy, pandas, statsmodels, Matplotlib y pyDOE3.

```
# Windows
mkdir $HOME\diseno-de-experimentos
cd $HOME\diseno-de-experimentos
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy pandas statsmodels matplotlib pyDOE3

# macOS y Linux
mkdir -p ~/diseno-de-experimentos
cd ~/diseno-de-experimentos
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy pandas statsmodels matplotlib pyDOE3
```

1. Guarda este programa como `panaderia.py` dentro de `diseno-de-experimentos`. Es el que generó los datos del curso; los demás capítulos lo importan con `from panaderia import cargar`.

```
"""Los experimentos de la panadería del curso «Diseño de experimentos».

Datos ficticios, generados con NumPy y semilla 2026 (cada experimento empieza su
propio generador con esa semilla, así no depende del orden en que se llamen).
La respuesta es la altura del pan en centímetros. En los 2^k, las columnas a, b, c…
son los niveles codificados (−1 y +1) de los factores A, B, C… (en minúscula para que
no choquen con C() de las fórmulas de statsmodels).

Uso:
    python panaderia.py            # escribe los doce CSV en la carpeta actual
    from panaderia import cargar   # cargar("dca") devuelve un DataFrame

Experimentos (nombre → capítulo donde se usa):
    dca         3 harinas, 6 panes cada una (cap. 3)
    levadura    4 dosis de levadura, 5 panes cada una (cap. 3)
    bloques     3 harinas en 4 hornos, un pan por celda (cap. 4)
    latino      4 recetas en un cuadrado latino 4 x 4 de días y hornos (cap. 5)
    incompleto  7 recetas en 7 hornadas de 3 bandejas, plano de Fano (cap. 6)
    factorial   3 harinas x 3 dosis de levadura, 3 réplicas (cap. 7)
    f2a3        2^3: harina, levadura y temperatura, 2 réplicas (caps. 7 y 8)
    f2a4        2^4 de una réplica: + tiempo de fermentación (cap. 8)
    confundido  2^3 en dos hornos por réplica, ABC y luego AB confundidos (cap. 9)
    fraccion    2^(7-4) de resolución III y su plegado (cap. 10)
    parcelas    parcelas divididas: temperatura por hornada, harina por bandeja (cap. 11)
    superficie  levadura (g/kg) y temperatura (°C): 2^2 con centros, máximo ascenso y central compuesto (cap. 12)
"""
from itertools import product
from pathlib import Path

import numpy as np
import pandas as pd

SEMILLA = 2026
HARINAS = ["panadera", "fuerza", "integral"]
EF_HARINA = {"panadera": 0.0, "fuerza": 1.2, "integral": -0.8, "mezcla": 0.4}
EF_HORNO = {1: 1.5, 2: 0.3, 3: -0.6, 4: -1.2}

def _rng():
    return np.random.default_rng(SEMILLA)

def dca():
    rng = _rng()
    harina = np.repeat(HARINAS, 6)
    orden = rng.permutation(18) + 1
    altura = 10.0 + np.array([EF_HARINA[h] for h in harina]) + rng.normal(0, 0.7, 18)
    return pd.DataFrame({"pan": range(1, 19), "orden": orden, "harina": harina,
                         "altura": altura.round(2)})

def levadura():
    rng = _rng()
    dosis = np.repeat([10, 15, 20, 25], 5)
    media = 7.0 + 0.30 * (dosis - 10) - 0.010 * (dosis - 10) ** 2
    altura = media + rng.normal(0, 0.5, 20)
    return pd.DataFrame({"pan": range(1, 21), "levadura": dosis, "altura": altura.round(2)})

def bloques():
    rng = _rng()
    filas = []
    for horno in [1, 2, 3, 4]:
        orden = rng.permutation(HARINAS)
        for k, h in enumerate(orden, start=1):
            y = 10.0 + 0.75 * EF_HARINA[h] + EF_HORNO[horno] + rng.normal(0, 0.35)
            filas.append({"horno": horno, "bandeja": k, "harina": h, "altura": round(y, 2)})
    return pd.DataFrame(filas)

def _cuadrado_latino(n, rng):
    base = np.add.outer(np.arange(n), np.arange(n)) % n
    base = base[rng.permutation(n)][:, rng.permutation(n)]
    return rng.permutation(n)[base]

def latino():
    rng = _rng()
    recetas = ["panadera", "fuerza", "integral", "mezcla"]
    cuadro = _cuadrado_latino(4, rng)
    ef_dia = {1: 0.4, 2: -0.2, 3: 0.1, 4: -0.3}
    filas = []
    for i, j in product(range(4), range(4)):
        r = recetas[cuadro[i, j]]
        y = 10.0 + 0.75 * EF_HARINA[r] + ef_dia[i + 1] + EF_HORNO[j + 1] + rng.normal(0, 0.3)
        filas.append({"dia": i + 1, "horno": j + 1, "receta": r, "altura": round(y, 2)})
    return pd.DataFrame(filas)

def incompleto():
    rng = _rng()
    ef_receta = [0.0, 0.5, -0.3, 0.8, 0.2, -0.6, 0.4]
    ef_hornada = rng.normal(0, 0.8, 7)
    filas = []
    for b in range(7):
        bloque = [(d + b) % 7 for d in (0, 1, 3)]
        for k, t in enumerate(rng.permutation(bloque), start=1):
            y = 10.0 + ef_receta[t] + ef_hornada[b] + rng.normal(0, 0.3)
            filas.append({"hornada": b + 1, "bandeja": k, "receta": int(t) + 1, "altura": round(y, 2)})
    return pd.DataFrame(filas)

def factorial():
    rng = _rng()
    filas = []
    for h, lev, rep in product(HARINAS, [15, 20, 25], range(1, 4)):
        x = (lev - 20) / 5
        pend = {"panadera": 0.5, "fuerza": 1.2, "integral": 0.0}[h]
        y = 10.0 + EF_HARINA[h] + pend * x - 0.3 * x ** 2 + rng.normal(0, 0.4)
        filas.append({"harina": h, "levadura": lev, "replica": rep, "altura": round(y, 2)})
    df = pd.DataFrame(filas)
    df.insert(0, "orden", rng.permutation(len(df)) + 1)
    return df

# Efectos del 2^3 (cada efecto es el doble del coeficiente en la escala ±1).
EFECTOS_2A3 = {"A": 1.2, "B": 0.8, "C": -0.6, "AB": 0.5, "AC": 0.0, "BC": 0.4, "ABC": 0.0}
NIVELES = {"A": ("panadera", "fuerza"), "B": (15, 25), "C": (180, 220), "D": (60, 90)}

def _signos(k):
    return np.array(list(product([-1, 1], repeat=k)))[:, ::-1]  # orden estándar de Yates

def _respuesta(x, efectos, base=10.0):
    letras = "ABCDEFG"
    y = base
    for nombre, ef in efectos.items():
        s = np.prod([x[letras.index(c)] for c in nombre])
        y += ef / 2 * s
    return y

def _etiqueta(x):
    t = "".join(c.lower() for c, s in zip("ABCDEFG", x) if s > 0)
    return t or "(1)"

def f2a3():
    rng = _rng()
    filas = []
    for rep in (1, 2):
        for x in _signos(3):
            y = _respuesta(x, EFECTOS_2A3) + rng.normal(0, 0.4)
            filas.append({"replica": rep, "tratamiento": _etiqueta(x), "a": x[0], "b": x[1], "c": x[2],
                          "harina": NIVELES["A"][int(x[0] > 0)], "levadura": NIVELES["B"][int(x[1] > 0)],
                          "temperatura": NIVELES["C"][int(x[2] > 0)], "altura": round(y, 2)})
    return pd.DataFrame(filas)

EFECTOS_2A4 = {"A": 1.2, "C": 0.9, "D": 1.0, "AD": 0.7}

def f2a4():
    rng = _rng()
    filas = []
    for x in _signos(4):
        y = _respuesta(x, EFECTOS_2A4) + rng.normal(0, 0.25)
        filas.append({"tratamiento": _etiqueta(x), "a": x[0], "b": x[1], "c": x[2], "d": x[3],
                      "harina": NIVELES["A"][int(x[0] > 0)], "levadura": NIVELES["B"][int(x[1] > 0)],
                      "temperatura": NIVELES["C"][int(x[2] > 0)], "fermentacion": NIVELES["D"][int(x[3] > 0)],
                      "altura": round(y, 2)})
    return pd.DataFrame(filas)

def confundido():
    rng = _rng()
    ef_horno = {1: 1.5, 2: 0.3, 3: -0.6, 4: -1.2}
    filas = []
    for rep, confundir, hornos in ((1, "ABC", (1, 2)), (2, "AB", (3, 4))):
        for x in _signos(3):
            s = np.prod([x["ABC".index(c)] for c in confundir])
            horno = hornos[0] if s < 0 else hornos[1]
            y = _respuesta(x, EFECTOS_2A3) + ef_horno[horno] + rng.normal(0, 0.4)
            filas.append({"replica": rep, "horno": horno, "tratamiento": _etiqueta(x),
                          "a": x[0], "b": x[1], "c": x[2], "altura": round(y, 2)})
    return pd.DataFrame(filas)

EFECTOS_FRACCION = {"A": 1.2, "D": 1.0, "G": 0.8, "AD": 0.6}
FACTORES_FRACCION = {
    "A": ("harina", "panadera", "fuerza"), "B": ("levadura (g/kg)", 15, 25),
    "C": ("temperatura (°C)", 180, 220), "D": ("fermentación (min)", 60, 90),
    "E": ("sal (%)", 1.5, 2.5), "F": ("azúcar (%)", 2, 6), "G": ("hidratación (%)", 60, 70),
}

def fraccion():
    """2^(7-4) con D = AB, E = AC, F = BC, G = ABC (corridas 1-8) y su plegado completo (9-16)."""
    rng = _rng()
    filas = []
    for parte, signo in (("original", 1), ("plegado", -1)):
        for x3 in _signos(3):
            a, b, c = x3
            x = signo * np.array([a, b, c, a * b, a * c, b * c, a * b * c])
            y = _respuesta(x, EFECTOS_FRACCION) + rng.normal(0, 0.25)
            fila = {"corrida": len(filas) + 1, "parte": parte}
            fila.update({k: int(v) for k, v in zip("abcdefg", x)})
            fila["altura"] = round(y, 2)
            filas.append(fila)
    return pd.DataFrame(filas)

def parcelas():
    rng = _rng()
    temps = [180, 200, 220]
    ef_temp = {180: -0.5, 200: 0.3, 220: 0.2}
    filas = []
    for dia in range(1, 5):
        ef_dia = rng.normal(0, 0.3)
        for hornada, t in enumerate(rng.permutation(temps), start=1):
            ef_hornada = rng.normal(0, 0.5)
            for bandeja, h in enumerate(rng.permutation(HARINAS), start=1):
                inter = 0.3 if (h == "fuerza" and t == 220) else 0.0
                y = 10.0 + ef_dia + ef_temp[t] + EF_HARINA[h] + inter + ef_hornada + rng.normal(0, 0.3)
                filas.append({"dia": dia, "hornada": f"{dia}-{hornada}", "temperatura": int(t),
                              "bandeja": bandeja, "harina": h, "altura": round(y, 2)})
    return pd.DataFrame(filas)

def altura_verdadera(lev, temp):
    """La superficie que la panadería no conoce: máximo cerca de 22 g/kg y 205 °C."""
    u, v = lev - 22.0, temp - 205.0
    q = 0.012 * u ** 2 + 0.0012 * v ** 2 - 0.0005 * u * v
    return 11.5 - 1.5 * (1 - np.exp(-q / 1.5))  # cerca del máximo es casi 11,5 − q

def superficie():
    """Etapa 1: 2^2 con 4 centros en (12 g/kg, 180 °C), pasos de 2 g/kg y 10 °C.
    Etapa 2: máximo ascenso desde el centro (8 corridas).
    Etapa 3: central compuesto rotable (alfa = raíz de 2, 5 centros) en el mejor punto del camino."""
    rng = _rng()
    filas = []

    def correr(etapa, lev, temp):
        y = altura_verdadera(lev, temp) + rng.normal(0, 0.15)
        filas.append({"corrida": len(filas) + 1, "etapa": etapa, "levadura": round(float(lev), 2),
                      "temperatura": round(float(temp), 1), "altura": round(float(y), 2)})

    c1, d1 = np.array([12.0, 180.0]), np.array([2.0, 10.0])
    pts = [(-1, -1), (1, -1), (-1, 1), (1, 1), (0, 0), (0, 0), (0, 0), (0, 0)]
    for x1, x2 in pts:
        correr("factorial", *(c1 + d1 * [x1, x2]))
    e1 = pd.DataFrame(filas)
    X = np.column_stack([np.ones(8), [p[0] for p in pts], [p[1] for p in pts]])
    b = np.linalg.lstsq(X, e1["altura"].to_numpy(), rcond=None)[0]
    paso = b[1:] / abs(b[1])  # un paso codificado en la levadura
    for k in range(1, 9):
        correr("ascenso", *(c1 + d1 * paso * k))
    asc = pd.DataFrame(filas[8:])
    mejor = asc.loc[asc["altura"].idxmax()]
    c3 = np.array([round(mejor["levadura"]), round(mejor["temperatura"] / 5) * 5])
    a = np.sqrt(2)
    ccd = [(-1, -1), (1, -1), (-1, 1), (1, 1), (-a, 0), (a, 0), (0, -a), (0, a)] + [(0, 0)] * 5
    for x1, x2 in ccd:
        correr("central compuesto", *(c3 + d1 * [x1, x2]))
    return pd.DataFrame(filas)

EXPERIMENTOS = {f.__name__: f for f in (dca, levadura, bloques, latino, incompleto, factorial, f2a3,
                                        f2a4, confundido, fraccion, parcelas, superficie)}

def cargar(nombre):
    """Devuelve el experimento como DataFrame (lo genera; no hace falta el CSV)."""
    return EXPERIMENTOS[nombre]()

def guardar(carpeta="."):
    for nombre, f in EXPERIMENTOS.items():
        f().to_csv(Path(carpeta) / f"{nombre}.csv", index=False)

if __name__ == "__main__":
    guardar()
    print("Escritos:", ", ".join(f"{n}.csv" for n in EXPERIMENTOS))
```

2. Ejecútalo una vez: escribe los doce archivos CSV (*comma-separated values*, texto separado por comas) que usan las prácticas en R (`dca.csv`, `bloques.csv`, …).

```
python panaderia.py
```

3. Guarda este programa como `asignar_harinas.py`. Sortea las 3 harinas en los 12 panes con `permutation`, simula 10 000 experimentos al azar y con la asignación del panadero, y cuenta las 34 650 asignaciones para el sesgo exacto.

```
"""Asignar al azar 3 harinas a 12 panes con un horno que suma 2 cm a los primeros seis.

Uso: python asignar_harinas.py   (en la carpeta diseno-de-experimentos)
Datos simulados: la panadería no conoce los efectos verdaderos de EFECTO.
"""
from math import factorial as fac

import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(2026)
HARINAS = ["panadera", "fuerza", "integral"]
EFECTO = {"panadera": 0.0, "fuerza": 1.2, "integral": -0.8}   # la verdad, en cm
HORNO = np.where(np.arange(12) < 6, 2.0, 0.0)                 # panes 1 a 6: el horno que suma 2 cm
base = np.repeat(HARINAS, 4)                                  # 4 panes de cada harina

def hornear(asignacion):
    efecto = np.array([EFECTO[h] for h in asignacion])
    return 10.0 + efecto + HORNO + rng.normal(0, 0.5, 12)

def diferencia(asignacion, altura):
    """Media de fuerza menos media de panadera (la verdad es 1,2 cm)."""
    return altura[asignacion == "fuerza"].mean() - altura[asignacion == "panadera"].mean()

una = rng.permutation(base)
print("Una asignacion al azar, pan 1 a 12:")
print(" ", " ".join(h[:3] for h in una))

# Sin azar: el panadero llena los primeros cuatro moldes con fuerza, luego panadera y al final integral
sistematica = np.repeat(["fuerza", "panadera", "integral"], 4)

R = 10_000
azar = np.empty(R)
sesgada = np.empty(R)
for k in range(R):
    a = rng.permutation(base)
    azar[k] = diferencia(a, hornear(a))
    sesgada[k] = diferencia(sistematica, hornear(sistematica))

print(f"\nDiferencia fuerza - panadera (verdad 1,20 cm), {R} experimentos:")
print(f"  al azar:      media {azar.mean():.3f}  desviacion {azar.std():.3f}")
print(f"  sistematica:  media {sesgada.mean():.3f}  desviacion {sesgada.std():.3f}")
print(f"  sin el horno: raiz(2 x 0,5^2 / 4) = {np.sqrt(2 * 0.25 / 4):.3f}")

# Exacto: cuántas de las 34 650 asignaciones posibles ponen k panes de fuerza y m de panadera en el horno
total, sesgo_medio = 0, 0.0
for kf in range(5):
    for kp in range(5):
        ki = 6 - kf - kp
        if 0 <= ki <= 4:
            # maneras de repartir las etiquetas en los panes 1 a 6 y en los panes 7 a 12
            n = (fac(6) // (fac(kf) * fac(kp) * fac(ki))) * (fac(6) // (fac(4 - kf) * fac(4 - kp) * fac(4 - ki)))
            total += n
            sesgo_medio += n * 2.0 * (kf - kp) / 4
print(f"\nAsignaciones posibles: {total}; sesgo del horno promediado sobre todas: {sesgo_medio / total:.3f} cm")

plt.hist(azar, bins=50, alpha=0.7, label="al azar")
plt.hist(sesgada, bins=50, alpha=0.7, label="sistemática")
plt.axvline(1.2, color="k", ls="--", label="verdad: 1,2 cm")
plt.xlabel("fuerza - panadera (cm)")
plt.legend()
plt.savefig("asignar_harinas.png", dpi=120)
plt.show()
```

4. Ejecútalo:

```
python asignar_harinas.py
```

5. Ahora en R, con `sample`. Si no tienes R instalado, abre webR en el navegador (https://webr.r-wasm.org/latest/) y pega el guion en la consola; no necesita ningún archivo. Con R instalado, guárdalo como `asignar_harinas.R` en la misma carpeta y córrelo con `Rscript asignar_harinas.R`.

```
set.seed(2026)
harinas <- rep(c("panadera", "fuerza", "integral"), each = 4)
efecto <- c(panadera = 0, fuerza = 1.2, integral = -0.8)
horno <- ifelse(1:12 <= 6, 2, 0)
hornear <- function(asig) 10 + efecto[asig] + horno + rnorm(12, 0, 0.5)
dif <- function(asig, y) mean(y[asig == "fuerza"]) - mean(y[asig == "panadera"])
print(sample(harinas))
sistematica <- rep(c("fuerza", "panadera", "integral"), each = 4)
azar <- replicate(10000, {a <- sample(harinas); dif(a, hornear(a))})
sesgada <- replicate(10000, dif(sistematica, hornear(sistematica)))
cat("al azar:     media", round(mean(azar), 3), " desviacion", round(sd(azar), 3), "\n")
cat("sistematica: media", round(mean(sesgada), 3), " desviacion", round(sd(sesgada), 3), "\n")
hist(azar, breaks = 50, col = rgb(0, 0, 1, 0.4), main = "fuerza - panadera", xlab = "cm")
hist(sesgada, breaks = 50, col = rgb(1, 0, 0, 0.4), add = TRUE)
abline(v = 1.2, lty = 2)
```

**Qué observar:** con la semilla 2026, Python da para las 10 000 asignaciones al azar una diferencia media de $1{,}199$ cm, casi exactamente la verdad ($1{,}2$), con desviación $0{,}821$ cm; la asignación del panadero da $2{,}202$ cm, con el sesgo de 1 cm del horno, y desviación $0{,}351$. La desviación del azar supera los $0{,}354$ cm de un experimento sin horno: es el $0{,}819$ del teorema. La cuenta exacta da 34 650 asignaciones y sesgo medio $0{,}000$. R usa otro generador y sus decimales cambian (en webR, $1{,}19$ y $0{,}818$ al azar; $2{,}193$ y $0{,}352$ la del panadero), pero la historia es la misma: promediado sobre muchas aleatorizaciones, el horno no sesga la comparación; solo la hace más ruidosa.

### De Rothamsted a las pruebas A/B

Los tres principios salieron del campo y llegaron a todas partes: Frank Yates, sucesor de Fisher en Rothamsted, desarrolló los factoriales y la confusión ([cap. 9](https://aaramirez.github.io/mate-diseno-de-experimentos/09-confusion.html)); George Box llevó el diseño a la industria química en los años 1950 ([cap. 12](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html)); Genichi Taguchi y luego el movimiento Six Sigma lo hicieron parte de la mejora de procesos, y en medicina los ensayos aleatorizados se registran antes de empezar en bases públicas como ClinicalTrials.gov.

La versión más masiva es digital. Una **prueba A/B** (*A/B test*) muestra a cada usuario una de dos versiones de un sitio, elegida al azar, y compara una métrica: es un experimento completamente aleatorizado con dos tratamientos y millones de unidades. Ron Kohavi y sus colegas documentaron cómo se hacen bien en artículos públicos y en el libro *Trustworthy Online Controlled Experiments* (2020). La replicación es el tamaño de la muestra; la aleatorización, un sorteo por usuario, y el bloqueo aparece como estratificación o como el ajuste por una covariable previa (la técnica CUPED, *controlled-experiment using pre-experiment data*). El curso de [Analítica de datos para el negocio](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) cuenta las pruebas A/B desde el negocio, y el de agentes de inteligencia artificial (*artificial intelligence*, IA), [Agentes de IA para operadores](https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html), el grupo de control en una campaña.

*Diagrama: **De Rothamsted a las pruebas A/B.** Una línea de tiempo horizontal con hitos: 1843, empiezan los ensayos de Rothamsted; 1919, Fisher llega a Rothamsted; 1926, «The Arrangement of Field Experiments»; 1935, *The Design of Experiments* y la dama del té; 1948, el ensayo aleatorizado de la estreptomicina; 1951, Box y Wilson, superficies de respuesta; años 1980, Taguchi y el diseño en la manufactura; años 2000, las pruebas A/B en los productos digitales; 2013, CUPED. Cada hito lleva el color de su campo: agronomía, estadística, medicina, industria o el mundo digital.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#01-diagrama-10))

> **En la práctica.** **Dónde viven los tres principios hoy.** Las plataformas de experimentación de los productos digitales asignan a cada usuario con un hash de su identificador más una sal por experimento, que hace de semilla: la misma persona ve siempre la misma versión. Vigilan el **desbalance en la muestra** (*sample ratio mismatch*): si se pidió mitad y mitad y llegan 50,6 % contra 49,4 % con millones de usuarios, algo rompió la aleatorización. En los ensayos clínicos, la asignación la hace un sistema central, oculto para el médico. En la industria, programas comerciales como Minitab y bibliotecas abiertas como `pyDOE3` en Python o `agricolae` y `FrF2` en R generan el plan con su orden aleatorio.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Una cadena de cafeterías prueba dos recetas de pan en 10 sucursales: cada sucursal hornea las dos recetas cada día durante una semana, y un cliente al azar califica cada pan. Identifica la unidad experimental, el factor, sus niveles, la respuesta y una variable de bloqueo.

**Pista.** Pregúntate a qué porción de material se le asigna la receta de manera independiente.

**Solución.** La unidad experimental es cada hornada de un pan (una receta, una sucursal, un día). El factor es la receta, con dos niveles. La respuesta es la calificación. La sucursal es una variable de bloqueo natural, y el día también: cada sucursal y cada día reciben las dos recetas, así que las dos se comparan en las mismas condiciones.

**Ejercicio 1.2** ★☆☆. Con $\sigma=0{,}7$ cm, ¿cuántos panes por harina hacen falta para que el error estándar de la diferencia entre dos harinas sea a lo sumo $0{,}25$ cm?

**Pista.** Usa $\sigma\sqrt{2/r}\le0{,}25$ y despeja $r$.

**Solución.** $r\ge2\sigma^2/0{,}25^2=2\cdot0{,}49/0{,}0625=15{,}68$, así que $r=16$ panes por harina.

**Ejercicio 1.3** ★★☆. Un ensayo compara dos variedades de trigo en 20 parcelas en fila; las parcelas del norte reciben más agua. El agrónomo pone la variedad A en las 10 del norte «para no mezclar». Usa el modelo [(1.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#eq:dde01-aditivo) para escribir el sesgo de la diferencia $\bar y_A-\bar y_B$ en función de los $u_k$ y explica qué cambia si sortea.

**Pista.** Con la asignación fija, $\bar y_A-\bar y_B=\tau_A-\tau_B+(\bar u_{\text{norte}}-\bar u_{\text{sur}})+\text{error}$.

**Solución.** Con A en el norte, $E(\bar y_A-\bar y_B)=\tau_A-\tau_B+\bar u_{\text{norte}}-\bar u_{\text{sur}}$: el sesgo es la diferencia de agua, inseparable del efecto de la variedad. Si sortea, por el [Teorema 1.9](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#dde01-aleatorizar) el sesgo promedio es cero y la diferencia pasa a la varianza, $2S_u^2/10$. Mejor aún: bloques de dos parcelas vecinas, con sorteo dentro de cada par.

**Ejercicio 1.4** ★★☆. En el ejemplo del horno que suma 2 cm, verifica que 4050 de las 34 650 asignaciones dan un sesgo de $+1$ cm en la diferencia fuerza − panadera.

**Pista.** El sesgo es $(k_F-k_P)/2$: vale $+1$ cuando $k_F-k_P=2$. Para cada caso, cuenta las maneras de ordenar las etiquetas en los panes 1 a 6 y en los panes 7 a 12.

**Solución.** Con $k_F-k_P=2$ y $k_F+k_P+k_I=6$ hay tres casos. $(k_F,k_P,k_I)=(3,1,2)$: en el horno caliente $\frac{6!}{3!\,1!\,2!}=60$ órdenes y en el frío, con $(1,3,2)$, otros $60$: $3600$. $(4,2,0)$: $\frac{6!}{4!\,2!}=15$ arriba y, con $(0,2,4)$, $15$ abajo: $225$. $(2,0,4)$: $15\cdot15=225$. Total $3600+225+225=4050$, la frecuencia de la tabla.

**Ejercicio 1.5** ★★☆. Demuestra que, en el [Teorema 1.9](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html#dde01-aleatorizar), $\operatorname{Var}(U_A)=\frac{S_u^2}r\bigl(1-\frac rN\bigr)$, la fórmula del muestreo sin reposición, y que la covarianza de $U_A$ y $U_B$ es $-S_u^2/N$.

**Pista.** Usa las dos esperanzas de la demostración y divide entre $r^2$.

**Solución.** $\operatorname{Var}(U_A)=\frac1{r^2}\frac{r(N-r)}{N(N-1)}D=\frac{N-r}{rN}\cdot\frac{D}{N-1}=\frac{S_u^2}r\cdot\frac{N-r}N$. $\operatorname{Cov}(U_A,U_B)=\frac1{r^2}\cdot\frac{-r^2D}{N(N-1)}=-\frac{S_u^2}N$. Entonces $\operatorname{Var}(U_A-U_B)=2\frac{S_u^2}r\frac{N-r}N+2\frac{S_u^2}N=\frac{2S_u^2}r$.

**Ejercicio 1.6** ★★★. Supón que el aporte de cada unidad depende del tratamiento: $y_k=u_k+\tau_i+\gamma_{ik}$, con $\sum_k\gamma_{ik}=0$ para cada $i$. Demuestra que la aleatorización sigue haciendo insesgada la diferencia $\bar y_A-\bar y_B$ como estimador de $\tau_A-\tau_B$ (el efecto promedio sobre las $N$ unidades).

**Pista.** Repite el paso de la esperanza con $d_k+\gamma_{Ak}$ en lugar de $d_k$ para el tratamiento $A$.

**Solución.** $\bar y_A=\bar u+\tau_A+\frac1r\sum_kI_k^A(d_k+\gamma_{Ak})$ (sin errores, o sumándolos aparte como antes). La esperanza del último término es $\frac1r\cdot\frac rN\sum_k(d_k+\gamma_{Ak})=0$. Lo mismo con $B$. Luego $E(\bar y_A-\bar y_B)=\tau_A-\tau_B$, donde $\tau_A-\tau_B$ es la diferencia de los promedios de $u_k+\tau_i+\gamma_{ik}$ sobre todas las unidades: el efecto causal promedio. La varianza sí cambia, porque ya no hay un solo $S_u^2$.

**Ejercicio 1.7** ★★★. En la prueba de la dama del té, con ocho tazas y cuatro de cada clase, calcula la probabilidad de acertar exactamente 3 de las 4 tazas con leche primero si la dama adivina al azar, y explica por qué Fisher no habría rechazado con 3 aciertos al 5 %.

**Pista.** Elegir 4 tazas de 8 es elegir cuántas de las 4 correctas entran: es una hipergeométrica.

**Solución.** $P(3)=\binom43\binom41/\binom84=16/70=0{,}229$, y la de 3 o más aciertos, $17/70=0{,}243$, muy por encima de 0,05: solo el acierto perfecto ($1/70=0{,}014$) es raro bajo el azar.

## Con la IA

### Prompt para la IA: Diseña conmigo un experimento

```
Quiero comparar tres recetas de algo que hago en casa. Pregúntame cuál es la respuesta, qué es la unidad experimental y qué fuentes de variación conozco; luego ayúdame a clasificar las variables, a decidir las réplicas y a escribir el plan con su aleatorización. Corrígeme en cada paso, sin darme el plan entero.
```

### Prompt para la IA: Revisa mi demostración

```
Te voy a pasar mi demostración de que aleatorizar hace insesgada la diferencia de medias en el modelo $y_k=u_k+\tau_i+e_k$. Revisa en particular las probabilidades conjuntas de las indicadoras, el uso de que los $u_k-\bar u$ suman cero y cómo separo la parte de los errores. Señala el primer paso flojo sin darme la demostración correcta.
```

## La idea clave

Un estudio observacional mezcla el efecto del tratamiento con todo lo que decidió quién recibe qué; un experimento lo separa porque es el investigador quien decide. Para decidir bien, el diseño fija qué es la unidad, qué se mide, qué factores se varían y qué hacer con cada fuente de variación: las que se conocen se bloquean y las que no, se dejan al azar. El teorema del capítulo dice el precio exacto: con un sorteo, cualquier causa no controlada deja de sesgar la comparación y aparece como varianza, $2(S_u^2+\sigma^2)/r$, que la replicación divide entre $r$ y el bloqueo achica. **Aleatorizar convierte las causas que no se controlan en ruido, y el ruido se mide con la replicación.**

## Pruébate

### Pruébate

- **¿Por qué un estudio observacional no prueba que la harina de fuerza da panes más altos?**
  Respuesta: Porque lo que decidió la harina (el horno, el día) también puede afectar la altura, y los dos efectos quedan confundidos.
- **¿Qué es la unidad experimental cuando una masa se divide en cuatro panes después de elegir la harina?**
  Respuesta: La masa: la harina se asignó a ella, y los cuatro panes son unidades observacionales, no réplicas.
- **¿Cuántas veces hay que multiplicar las réplicas para dividir a la mitad el error estándar de una diferencia?**
  Respuesta: Cuatro, porque el error estándar es $\sigma\sqrt{2/r}$.
- **¿Qué le pasa a una variable perturbadora no controlada si se aleatoriza?**
  Respuesta: No sesga la comparación en promedio, pero se suma a la varianza del error.
- **¿Por qué se bloquea una variable conocida en lugar de solo aleatorizar?**
  Respuesta: Porque el sorteo solo garantiza insesgadez en promedio; el bloqueo además quita esa variación del error y evita asignaciones desequilibradas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el modelo de resultados potenciales de Neyman y Rubin, y cómo se relaciona con el supuesto de aditividad de unidad y tratamiento de este capítulo?
   Pista: busca «potential outcomes framework Neyman 1923 Rubin causal model».
2. ¿Qué es el supuesto SUTVA (*stable unit treatment value assumption*) y por qué falla en una prueba A/B de una red social?
   Pista: busca «SUTVA interference network experiments».
3. ¿Qué métodos usan los estudios observacionales para acercarse a conclusiones causales, como el puntaje de propensión o las variables instrumentales, y qué suponen?
   Pista: busca «propensity score matching assumptions».
4. ¿Qué es la aleatorización por bloques permutados en un ensayo clínico y por qué se oculta el tamaño del bloque al médico?
   Pista: busca «permuted block randomization allocation concealment».

## Para saber más

### Para saber más

- [Design of experiments](https://en.wikipedia.org/wiki/Design_of_experiments) · panorama del diseño de experimentos y su historia, en inglés
- [The Design of Experiments](https://en.wikipedia.org/wiki/The_Design_of_Experiments) · el libro de Fisher de 1935 y sus ideas, en inglés
- [Lady tasting tea](https://en.wikipedia.org/wiki/Lady_tasting_tea) · el experimento de la dama del té y la prueba exacta, en inglés
- [Rothamsted Research](https://en.wikipedia.org/wiki/Rothamsted_Research) · la estación agrícola donde Fisher fijó los principios, en inglés
- [NIST/SEMATECH e-Handbook: Process Improvement](https://www.itl.nist.gov/div898/handbook/pri/pri.htm) · el diseño de experimentos en la industria, del instituto de normas de Estados Unidos, en inglés
- [Trustworthy Online Controlled Experiments](https://experimentguide.com/) · el sitio del libro de Kohavi, Tang y Xu sobre pruebas A/B, en inglés
