# Diseño de experimentos

> Cómo planear un experimento para que los datos respondan la pregunta: replicación, bloqueo y aleatorización, el modelo de rango incompleto, diseños completamente aleatorizados, en bloques, cuadrados latinos y bloques incompletos, factoriales 2ⁿ y 3ⁿ, confusión, fracciones, parcelas divididas y superficies de respuesta.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-diseno-de-experimentos/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Principios

Qué es un experimento comparativo, de dónde sale el error y el modelo lineal que lo analiza.

### 01. El método experimental: replicación, bloqueo y aleatorización

Los tres principios de Fisher y el vocabulario de todo diseño.

- Observar frente a experimentar: por qué solo el experimento prueba causas
- Experimentos comparativos y absolutos
- Unidad experimental, tratamiento, factor, nivel y respuesta
- El error experimental y sus fuentes
- Clasificación de las variables: de respuesta, de tratamiento, de bloqueo y perturbadoras
- Diseño de experimentos y diseño de tratamientos
- Replicación, bloqueo y aleatorización: los tres principios, de Rothamsted a las pruebas A/B

**Laboratorios**

- Asigna tú las harinas a los panes y luego deja que el azar lo haga: mira cómo tu asignación se confunde con el horno y la aleatoria no
- Mueve el número de réplicas y mira cómo se angosta el intervalo de la diferencia entre dos harinas
- Una variable perturbadora oculta, la humedad del día: sube su efecto y mira cómo infla el error experimental si no se controla y cómo desaparece si se bloquea
- Clasifica las variables: arrastra cada variable de la panadería (harina, horno, humedad, altura del pan…) a respuesta, tratamiento, bloqueo o perturbadora y mira la explicación de cada caso

**Prácticas**

- Genera en R con `sample` o en Python con `numpy.random.permutation` una asignación aleatoria de 3 harinas a 12 panes, y simula un horno que suma 2 cm de altura a los primeros seis. Qué observar: que, promediado sobre muchas aleatorizaciones, el efecto del horno no sesga la comparación de harinas

**La idea clave:** Aleatorizar convierte las causas que no se controlan en ruido, y el ruido se mide con la replicación.

### 02. El modelo lineal asociado al diseño: rango incompleto y funciones estimables

En un diseño, la matriz X no tiene rango completo: no todo se puede estimar, pero los contrastes sí.

- El modelo con efectos de tratamiento y su matriz de diseño de rango incompleto
- Ecuaciones normales sin solución única: inversas generalizadas
- Funciones estimables y el teorema de Gauss-Markov para ellas
- Restricciones de identificación y por qué no cambian lo estimable
- La hipótesis lineal general en un diseño
- Contrastes ortogonales y la partición de la suma de cuadrados
- Inferencia simultánea en el diseño (los métodos de Tukey y Scheffé están en Modelos lineales)

**Laboratorios**

- Cambia la inversa generalizada y mira cómo cambian las soluciones de las ecuaciones normales y no cambian las diferencias entre tratamientos
- Escribe una combinación lineal de los efectos y mira si es estimable: el laboratorio verifica si está en el espacio de filas de X
- La matriz de diseño construida: agrega tratamientos y réplicas y mira la columna que es suma de las otras, el rango y la dimensión del espacio de funciones estimables
- Contrastes ortogonales: elige dos contrastes entre tres harinas y mira cómo sus sumas de cuadrados suman exactamente la de tratamientos; prueba unos no ortogonales y mira que ya no

**Prácticas**

- Con `numpy.linalg.pinv` resuelve las ecuaciones normales de un diseño de un factor y compara con la solución bajo la restricción de suma cero. Qué observar: que μ y cada τᵢ cambian y τ₁ − τ₂ es idéntico en las dos

**La idea clave:** En un diseño solo se estima lo que está en el espacio de filas de X: los contrastes, no los efectos sueltos.

## Parte 2 · Controlar el ruido

Diseños que agrupan las unidades parecidas para que la variación ajena al tratamiento no tape el efecto.

### 03. El diseño completamente aleatorizado

Tratamientos asignados al azar a unidades homogéneas, el análisis de la varianza de un factor y el tamaño de muestra.

- Descripción y condiciones para su uso
- Aleatorización y el modelo de un factor
- Análisis confirmatorio: estimación de parámetros y prueba F
- Curvas de respuesta con polinomios ortogonales para factores cuantitativos
- Potencia y tamaño de muestra: la F no central
- La prueba de aleatorización como respaldo de la F
- Ventajas y desventajas

**Laboratorios**

- Tres harinas: mueve la diferencia entre medias y la varianza dentro de grupos y mira la tabla ANOVA, la F y su valor p
- Cantidad de levadura en cuatro niveles: mira cómo los contrastes lineal, cuadrático y cúbico reparten la suma de cuadrados
- Potencia con la F no central: mueve el número de réplicas y las diferencias entre harinas y mira cómo la F no central se separa de la central y crece la potencia
- La prueba de aleatorización: reasigna los panes a las harinas mil veces con semilla fija y mira cómo la distribución de la F por permutaciones se parece a la F teórica

**Prácticas**

- Calcula en Python con `statsmodels.stats.power.FTestAnovaPower` el número de panes por harina para detectar un efecto dado con potencia 0,8, y verifícalo simulando. Qué observar: que la potencia simulada coincide con la calculada

**La idea clave:** Si las unidades son homogéneas, basta aleatorizar y replicar: la F compara la variación entre tratamientos con la de dentro.

### 04. El diseño en bloques completos al azar

Agrupar las unidades por horno o por día y aleatorizar dentro de cada grupo para quitar esa variación del error.

- Descripción y condiciones para su uso
- Aleatorización dentro de cada bloque
- El modelo aditivo y su análisis: estimación y pruebas
- Eficiencia relativa frente al completamente aleatorizado
- Estimación de observaciones perdidas
- La prueba de no aditividad de Tukey
- Ventajas y desventajas

**Laboratorios**

- Aumenta la diferencia entre hornos y mira cómo el diseño sin bloques pierde la diferencia de harinas y el de bloques la conserva
- Borra un pan y mira cómo se estima su valor para que el análisis siga balanceado
- La eficiencia relativa paso a paso: con tus datos de hornos, mira la cuenta del cuadrado medio que habría tenido un diseño completamente aleatorizado
- No aditividad de Tukey: introduce una interacción multiplicativa horno × harina y mira cómo los residuos contra los ajustados se curvan y la prueba lo detecta

**Prácticas**

- Analiza en R los mismos datos con `aov(altura ~ harina)` y con `aov(altura ~ harina + horno)`. Qué observar: que la suma de cuadrados de los hornos sale del error y la prueba de harinas se vuelve significativa

**La idea clave:** Bloquear es comparar dentro de grupos parecidos: la variación entre bloques sale del error.

### 05. El diseño en cuadrados latinos y sus generalizaciones

Dos fuentes de variación bloqueadas a la vez con un arreglo donde cada tratamiento aparece una vez por fila y por columna.

- Descripción y condiciones para su uso: horno y día a la vez
- Construcción y propiedades combinatorias de los cuadrados latinos
- Aleatorización: permutar filas, columnas y símbolos
- Análisis confirmatorio: estimación y pruebas
- Estimación de observaciones perdidas
- Cuadrados latinos ortogonales y grecolatinos (y el problema de los 36 oficiales de Euler)
- Ventajas y desventajas

**Laboratorios**

- Arma un cuadrado latino de 4 × 4 arrastrando letras: el laboratorio marca las repeticiones en filas y columnas
- Superpón dos cuadrados latinos y mira si son ortogonales: cada par de letras debe aparecer una sola vez
- Aleatoriza un cuadrado latino: permuta filas, columnas y letras con la animación y mira que sigue siendo latino
- Busca un grecolatino de orden 2 y mira por qué es imposible; para 3, 4 y 5 el laboratorio lo construye con aritmética modular, y para 6 cuenta el problema de los 36 oficiales

**Prácticas**

- Construye en Python los cuadrados latinos cíclicos de orden n y los de la forma (i + kj) mod p para p primo, y verifica su ortogonalidad. Qué observar: que para p primo hay p − 1 cuadrados mutuamente ortogonales

**La idea clave:** Un cuadrado latino bloquea dos fuentes de variación con tantas unidades como tratamientos al cuadrado.

### 06. Diseños en bloques incompletos

Cuando no caben todos los tratamientos en un bloque: diseños balanceados y parcialmente balanceados.

- El problema: siete recetas y un horno de tres bandejas
- Diseños en bloques incompletos balanceados: parámetros (v, b, r, k, λ) y sus relaciones
- La desigualdad de Fisher, demostrada
- Construcciones: el plano de Fano y los conjuntos de diferencias
- Análisis intrabloque: estimación y pruebas
- Diseños parcialmente balanceados
- Ventajas y desventajas

**Laboratorios**

- Siete recetas en siete hornadas de tres: arma el diseño sobre el plano de Fano y mira que cada par de recetas comparte exactamente una hornada
- Mueve v, k y r y mira si existe un diseño balanceado con esos parámetros
- La desigualdad de Fisher paso a paso: arma la matriz de incidencia N, calcula NNᵀ = (r − λ)I + λJ y mira por qué su rango obliga a que b ≥ v
- Conjuntos de diferencias: toma {0, 1, 3} módulo 7, súmale cada número y mira aparecer los siete bloques; prueba otro conjunto y mira si sigue balanceado

**Prácticas**

- Genera en R un diseño balanceado con `crossdes::find.BIB` o `AlgDesign::optBlock` y verifica con una matriz de incidencia en NumPy que NNᵀ = (r − λ)I + λJ. Qué observar: que la igualdad se cumple exactamente solo para diseños balanceados

**La idea clave:** Si cada par de tratamientos comparte bloque el mismo número de veces, todas las comparaciones tienen la misma precisión.

## Parte 3 · Varios factores a la vez

Cruzar factores para ver sus interacciones y reducir el número de pruebas con confusión y fracciones.

### 07. Diseño de tratamientos con dos y tres factores

Cruzar todos los niveles para estimar efectos principales e interacciones con las mismas unidades.

- Un factor a la vez frente al factorial: por qué cruzar ahorra pruebas
- El factorial completamente aleatorizado con dos factores
- Efectos principales e interacción, y el gráfico de interacción
- Análisis confirmatorio sin interacción y con interacción
- Tres factores: interacciones de segundo y tercer orden
- Otros experimentos factoriales y factores con varios niveles
- Ventajas y desventajas

**Laboratorios**

- Harina × levadura: mueve la interacción y mira cómo las líneas del gráfico dejan de ser paralelas
- Un factor a la vez contra factorial: con el mismo número de pruebas, mira cuál encuentra la mejor receta
- La interacción de tres factores: mueve la interacción triple y mira cómo cambia el gráfico harina × levadura de una temperatura del horno a la otra
- Predice la tabla ANOVA: mira el gráfico de interacción, apuesta qué efectos saldrán significativos y compruébalo

**Prácticas**

- Ajusta en `statsmodels` la fórmula `altura ~ C(harina) * C(levadura)` y dibuja `interaction_plot`. Qué observar: que cuando la interacción es significativa, el efecto principal de un factor deja de tener una sola interpretación

**La idea clave:** Una interacción significa que el efecto de un factor depende del nivel del otro: solo se ve si se cruzan.

### 08. Diseños factoriales 2ⁿ, 3ⁿ y pⁿ

Factores con dos o tres niveles: notación, efectos como contrastes y el algoritmo de Yates.

- Sistemas de notación: (1), a, b, ab… y los signos ±1
- Efectos principales e interacciones como contrastes ortogonales
- El algoritmo de Yates para estimar los efectos
- Una sola réplica: el gráfico de probabilidad normal de Daniel
- El factorial 3ⁿ y la partición de las interacciones en componentes
- La generalización a pⁿ con aritmética módulo p

**Laboratorios**

- El cubo del 2³: pinta las ocho recetas en los vértices y mira cada efecto como la diferencia entre dos caras
- El algoritmo de Yates columna por columna sobre tus propios datos
- El gráfico de Daniel: en un 2⁴ de una réplica, mueve el tamaño de dos efectos reales y mira cómo se separan de la recta que forman los efectos nulos
- El 3² y sus componentes: mira la interacción AB partida en AB y AB², con los nueve tratamientos agrupados según x₁ + x₂ y x₁ + 2x₂ módulo 3

**Prácticas**

- Escribe el algoritmo de Yates en Python y compáralo con los coeficientes de `OLS` sobre la matriz ±1 de un 2⁴. Qué observar: que cada efecto es el doble del coeficiente y que los nulos se alinean en el gráfico normal

**La idea clave:** En un 2ⁿ cada efecto es un contraste de signos ±1, y todos son ortogonales entre sí.

### 09. Diseños factoriales confundidos

Partir un factorial en bloques sacrificando una interacción alta que se confunde con los bloques.

- Cuando el factorial no cabe en un bloque
- Construcción de diseños confundidos: el contraste definidor
- La aritmética de los efectos: un grupo sobre GF(2)
- Confusión completa y confusión parcial
- Confusión en factoriales 2ⁿ y 3ⁿ
- Análisis estadístico de resultados
- La confusión como forma de replicación fraccional; ventajas y desventajas

**Laboratorios**

- Elige la interacción que se confunde con los hornos y mira cómo se reparten las ocho recetas en dos bloques
- Confusión parcial: en cada réplica confunde una interacción distinta y mira qué información se recupera de cada una
- El grupo de los efectos: multiplica letras (AB · BC = AC) en la tabla y mira que la interacción generalizada confundida sale sola al elegir dos contrastes definidores
- Un 2⁴ en cuatro bloques: elige dos contrastes definidores, predice cuál es el tercero que queda confundido y compruébalo

**Prácticas**

- Genera en R con `FrF2(8, 3, blocks = 2)` un 2³ en dos bloques y verifica con la tabla de signos qué efecto quedó confundido. Qué observar: que es el producto de los generadores y que el resto de los efectos sigue estimable

**La idea clave:** Para bloquear un factorial se sacrifica la interacción que menos importa: queda igual a la diferencia entre bloques.

### 10. Diseños factoriales fraccionales

Correr solo una fracción del factorial y aceptar que unos efectos se confundan con otros.

- El principio de esparcidad de efectos: pocas cosas importan
- Construcción de fracciones 2ⁿ⁻ᵖ con generadores
- La relación definidora y la estructura de alias
- Resolución III, IV y V: qué se puede separar
- Fracciones de diseños 3ⁿ
- Análisis estadístico, plegado de la fracción y Plackett-Burman
- Ventajas y desventajas

**Laboratorios**

- Siete factores en ocho pruebas: elige los generadores y mira la tabla de alias que resulta y su resolución
- Pliega la fracción y mira qué alias se rompen
- Esparcidad de efectos: simula con semilla fija un proceso con muchos factores y pocos efectos activos, corre una fracción de resolución III y mira cuántas veces se detectan los verdaderos
- Plackett-Burman de 12 corridas: mira la matriz construida desplazando su primera fila y cómo cada interacción se reparte en parte sobre varios efectos principales

**Prácticas**

- Con `FrF2` en R o `pyDOE3.fracfact` en Python, construye un 2⁵⁻¹ de resolución V y un 2⁵⁻² y compara sus alias. Qué observar: que el segundo confunde efectos principales con interacciones dobles y el primero no

**La idea clave:** Una fracción bien elegida confunde los efectos importantes solo con interacciones que se suponen nulas.

## Parte 4 · Diseños para el mundo real

Factores que no se pueden aleatorizar del todo y la búsqueda de la mejor receta.

### 11. Factores aleatorios, anidados y parcelas divididas

Cuando un factor es difícil de cambiar o es una muestra de muchos posibles, el diseño tiene dos tamaños de error.

- Factores fijos y aleatorios en un diseño (los componentes de la varianza están en Modelos lineales)
- Esperanzas de los cuadrados medios y cómo arman la prueba F
- Factores anidados: lotes dentro de proveedores
- Parcelas divididas: la temperatura del horno se cambia una vez por hornada
- Los dos errores: de parcela completa y de subparcela
- Medidas repetidas como parcelas divididas en el tiempo

**Laboratorios**

- Mira qué cuadrado medio va en el denominador de cada F según los factores sean fijos o aleatorios
- Parcela dividida contra factorial aleatorizado: mira cómo cambia la precisión de cada factor
- Anidado contra cruzado: arrastra los lotes de un proveedor a otro y mira por qué el lote 1 del proveedor A no tiene nada que ver con el lote 1 del B
- Medidas repetidas: mide la altura del mismo pan a los 10, 20 y 30 minutos, mueve la correlación entre tiempos y mira cuándo el análisis como parcela dividida deja de ser válido

**Prácticas**

- Analiza un diseño de parcelas divididas en R con `aov(y ~ temp * harina + Error(hornada))` y con `lmer`. Qué observar: que la temperatura se prueba con el error de las hornadas y la harina con el de las subparcelas

**La idea clave:** Cada factor se prueba contra el error de la unidad a la que se le aplicó.

### 12. Superficies de respuesta y la búsqueda del óptimo

Experimentar en secuencia para subir por la superficie hasta la mejor receta.

- Del factorial a la superficie: factores cuantitativos y respuesta continua
- El modelo de primer orden y el camino de máximo ascenso
- Detectar la curvatura con puntos centrales
- Diseños de segundo orden: central compuesto y Box-Behnken
- Rotabilidad y ortogonalidad
- Análisis canónico del punto estacionario (la superficie cuadrática está en Modelos lineales)
- Del laboratorio a la industria: experimentación secuencial

**Laboratorios**

- Sube la colina a ciegas: corre un 2² con centros, sigue el máximo ascenso y cambia a un diseño central compuesto cuando aparezca la curvatura
- Mueve α del diseño central compuesto y mira cuándo es rotable
- Puntos centrales: agrega centros a un 2² sobre una superficie curva y mira cómo la prueba de curvatura compara la media de los centros con la de los vértices
- Central compuesto contra Box-Behnken en 3D: mira dónde cae cada punto de los dos diseños respecto del cubo y cuántas corridas pide cada uno

**Prácticas**

- Con el paquete `rsm` de R, ajusta un modelo de segundo orden a un diseño central compuesto simulado y usa `canonical`. Qué observar: dónde queda el punto estacionario respecto de la región experimentada y si es un máximo

**La idea clave:** El óptimo se busca en secuencia: modelos simples para moverse y uno de segundo orden para llegar.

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

---

# El modelo lineal asociado al diseño: rango incompleto y funciones estimables

*Tres harinas, 18 panes y un modelo con cuatro parámetros: una media general y un efecto por harina. Las ecuaciones normales tienen infinitas soluciones, y cada programa elige una distinta: NumPy dice que el efecto de la harina panadera es 2,34 cm; R, que es 0; la restricción de suma cero, que es −0,20. Los tres tienen razón, porque ese efecto suelto no se puede estimar. Lo que sí se estima, y da lo mismo en los tres, es la diferencia entre dos harinas: 1,14 cm a favor de la de fuerza. Este capítulo demuestra por qué: las inversas generalizadas, las funciones estimables y su teorema de Gauss-Markov, las restricciones de identificación, la hipótesis lineal general en un diseño y la partición de la suma de cuadrados en contrastes ortogonales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html.

El material de Matemática está en proceso de curado: puede tener errores.

En [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/), la matriz $X$ tenía rango completo: $X^\top X$ era invertible y $\hat\beta=(X^\top X)^{-1}X^\top y$ era el único estimador. En un diseño experimental, el modelo natural tiene un parámetro de más, y esa comodidad desaparece. Este capítulo arma la teoría para ese caso: usa la proyección y la matriz sombrero del [cap. 2 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/02-modelo-lineal-como-proyeccion.html), el teorema de Gauss-Markov de rango completo de su [cap. 4](https://aaramirez.github.io/mate-modelos-lineales/04-gauss-markov.html) y la prueba F de su [cap. 5](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html), y los pasa al diseño.

**Observación 2.1** (La panadería). El ejemplo del capítulo es el experimento `dca` de `panaderia.py` (datos simulados con semilla 2026), que el [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) analiza a fondo: 18 panes, 6 de cada harina, en orden de horneado al azar. Con las harinas numeradas $i=1$ panadera, $i=2$ fuerza e $i=3$ integral, los totales son $y_{1\cdot}=59{,}66$, $y_{2\cdot}=66{,}50$ y $y_{3\cdot}=56{,}41$, con $y_{\cdot\cdot}=182{,}57$; las medias, $\bar y_{1\cdot}=9{,}9433$, $\bar y_{2\cdot}=11{,}0833$ y $\bar y_{3\cdot}=9{,}4017$, y la general, $\bar y_{\cdot\cdot}=10{,}1428$.

## El modelo con efectos de tratamiento y su matriz de diseño de rango incompleto

> **Imagínalo así.** Tres amigos se pesan en una balanza que puede tener un error de calibración. Pesan 61, 75 y 58 kilos. ¿Cuánto pesa cada uno y cuánto es el error de la balanza? No se puede saber: si la balanza suma 2 kilos, pesan 59, 73 y 56; si suma 10, pesan 51, 65 y 48. Cualquier reparto explica las lecturas. Pero hay cosas que sí se saben sin importar el reparto: el segundo pesa 14 kilos más que el primero. La diferencia no depende del error de calibración, porque se cancela.

El modelo de un factor con $a$ tratamientos y $r$ réplicas escribe cada respuesta como una media general más un efecto del tratamiento más un error:

$$
y_{ij}=\mu+\tau_i+\varepsilon_{ij},\qquad i=1,\dots,a,\quad j=1,\dots,r,\tag{2.1}
$$

con los $\varepsilon_{ij}$ independientes, de media cero y varianza $\sigma^2$. En forma matricial, $y=X\beta+\varepsilon$ con $\beta=(\mu,\tau_1,\dots,\tau_a)^\top$ de $p=a+1$ parámetros y $X$ de $N\times(a+1)$, $N=ar$: la primera columna es $\mathbf 1$ y la columna $i+1$ es la **indicadora** (*indicator*) del tratamiento $i$, que vale 1 en las filas de ese tratamiento y 0 en las demás.

**Proposición 2.2** (el rango de la matriz de diseño de un factor). La matriz $X=[\mathbf 1\;Z]$, donde $Z$ es la matriz $N\times a$ de las indicadoras de los tratamientos y cada tratamiento tiene al menos una unidad, tiene rango $a$. Su núcleo es la recta generada por $n=(1,-1,\dots,-1)^\top$.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-rango).** **Las indicadoras son independientes.** Cada fila de $Z$ tiene un solo 1, así que dos columnas distintas de $Z$ no tienen unos en la misma fila y su producto interno es cero; cada columna tiene al menos un 1, así que no es nula. Columnas no nulas y perpendiculares dos a dos son linealmente independientes, y $\operatorname{rango}Z=a$.

**La primera columna sobra.** Como cada fila tiene exactamente un 1 en $Z$, $Z\mathbf 1_a=\mathbf 1_N$: la columna de unos es la suma de las indicadoras. Entonces $\operatorname{col}(X)=\operatorname{col}(Z)$ y $\operatorname{rango}X=a$.

**El núcleo.** Por el teorema de la dimensión, el núcleo de $X$ tiene dimensión $(a+1)-a=1$. El vector $n=(1,-1,\dots,-1)^\top$ cumple $Xn=\mathbf 1_N-Z\mathbf 1_a=0$ y no es nulo, así que genera el núcleo. $\blacksquare$

∎

Con la panadería, $X$ es de $18\times4$ y tiene rango 3. El vector $n=(1,-1,-1,-1)^\top$ dice exactamente lo de la balanza: sumar una cantidad $t$ a $\mu$ y restarla a los tres $\tau_i$ no cambia ningún valor ajustado, porque $X(\beta+tn)=X\beta$. Los datos no pueden distinguir $\beta$ de $\beta+tn$.

*Diagrama: **La matriz de diseño del experimento de las tres harinas.** Una cuadrícula de 18 filas (los panes, agrupados por harina en tres franjas de seis) por 4 columnas: $\mathbf 1$, panadera, fuerza e integral. Los unos de cada indicadora se pintan del color de su harina (azul, verde, rojo); los ceros, en gris claro. A la derecha, la cuenta columna a columna: la primera columna es la suma de las otras tres, así que el rango es 3 y no 4. Debajo, el vector del núcleo $n=(1,-1,-1,-1)$ y la igualdad $Xn=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-1))

¿Por qué no quitar la columna que sobra? Se puede, y es lo que hace R por omisión, pero el modelo con $a+1$ parámetros es el que expresa la pregunta del diseño: una media general y lo que cada tratamiento se aparta de ella. Además, en diseños con varios factores (bloques, cuadrados latinos, factoriales) cada factor agrega su propia columna sobrante, y es más limpio tener una teoría que funcione con $X$ de cualquier rango que elegir a mano qué columnas borrar en cada caso.

## Ecuaciones normales sin solución única: inversas generalizadas

Las **ecuaciones normales** (*normal equations*) $X^\top Xb=X^\top y$ siguen caracterizando a los mínimos cuadrados: $b$ minimiza $\|y-Xb\|^2$ si y solo si las cumple ([cap. 2 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/02-modelo-lineal-como-proyeccion.html)). Siempre tienen solución, porque $X^\top y\in\operatorname{col}(X^\top)=\operatorname{col}(X^\top X)$. Lo que cambia es que $X^\top X$ es singular. Con la panadería,

$$
X^\top X=\begin{pmatrix}18&6&6&6\\6&6&0&0\\6&0&6&0\\6&0&0&6\end{pmatrix},\qquad X^\top y=\begin{pmatrix}182{,}57\\59{,}66\\66{,}50\\56{,}41\end{pmatrix},
$$

y la primera fila de $X^\top X$ es la suma de las otras tres.

**Definición 2.3** (inversa generalizada). Una **inversa generalizada** (*generalized inverse*, o inversa g) de una matriz $A$ es cualquier matriz $G$ con

$$
AGA=A.
$$

Se escribe $G=A^-$. Si $A$ es invertible, la única es $A^{-1}$. La **pseudoinversa de Moore-Penrose** (*Moore-Penrose pseudoinverse*) $A^+$ es la única que además cumple $GAG=G$ y que $AG$ y $GA$ son simétricas.

Para $A=X^\top X$ de un factor, una inversa generalizada se obtiene borrando una fila y la columna correspondiente, invirtiendo lo que queda y poniendo ceros en el lugar borrado. Si se borra la primera (la de $\mu$), queda $G_0=\operatorname{diag}(0,\tfrac16,\tfrac16,\tfrac16)$; si se borra la de la panadera, queda la inversa de la matriz de $3\times3$ del modelo con la panadera como referencia. La pseudoinversa se calcula con la descomposición en valores singulares ([Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html)).

**Lema 2.4** (las soluciones de las ecuaciones normales). Si $G$ es una inversa generalizada de $X^\top X$, entonces:

1. $b=GX^\top y$ resuelve las ecuaciones normales.
2. $XGX^\top X=X$, y la matriz $H=XGX^\top$ no depende de $G$: es simétrica, idempotente y es la proyección ortogonal sobre $\operatorname{col}(X)$.
3. Todas las soluciones son $b+t$, con $t$ en el núcleo de $X$.

**Demostración · [Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion).** **Un paso previo.** Si $X^\top XA=X^\top XB$, entonces $XA=XB$: en efecto, $(XA-XB)^\top(XA-XB)=(A-B)^\top(X^\top XA-X^\top XB)=0$, y una matriz $M$ con $M^\top M=0$ es nula, porque la diagonal de $M^\top M$ tiene las normas al cuadrado de sus columnas.

**Parte 2.** Por definición, $X^\top X(GX^\top X)=X^\top X\cdot I$, y el paso previo da $XGX^\top X=X$. Como $X^\top X$ es simétrica, trasponer $X^\top XGX^\top X=X^\top X$ muestra que $G^\top$ también es inversa generalizada, así que $XG^\top X^\top X=X$, y trasponiendo, $X^\top XGX^\top=X^\top$. Si $G_1$ y $G_2$ son dos inversas generalizadas, $XG_1X^\top=XG_1(X^\top XG_2X^\top)=(XG_1X^\top X)G_2X^\top=XG_2X^\top$. Tomando $G_2=G_1^\top$ sale $XG_1X^\top=XG_1^\top X^\top=(XG_1X^\top)^\top$: es simétrica. Es idempotente: $XGX^\top XGX^\top=(XGX^\top X)GX^\top=XGX^\top$. Su imagen está en $\operatorname{col}(X)$ y la contiene, porque $HX=X$. Una matriz simétrica e idempotente con imagen $\operatorname{col}(X)$ es la proyección ortogonal sobre $\operatorname{col}(X)$.

**Parte 1.** $X^\top Xb=X^\top XGX^\top y=X^\top y$, por la igualdad $X^\top XGX^\top=X^\top$ de la parte 2.

**Parte 3.** Si $b$ y $b'$ son soluciones, $X^\top X(b'-b)=0$, y el paso previo (con $A=b'-b$, $B=0$) da $X(b'-b)=0$. Al revés, si $Xt=0$, $X^\top X(b+t)=X^\top Xb=X^\top y$. $\blacksquare$

∎

La parte 2 es la buena noticia: aunque $b$ cambie con $G$, los valores ajustados $\hat y=Xb=Hy$ y los residuos $y-\hat y$ no cambian. La suma de cuadrados del error (*error sum of squares*, SCE), $\text{SCE}=\|y-Hy\|^2$, es la misma con cualquier solución, y con ella $s^2=\text{SCE}/(N-\operatorname{rango}X)$. Con la panadería, $\text{SCE}=5{,}2096$ con $18-3=15$ grados de libertad y $s^2=\text{CME}=0{,}3473$ (el cuadrado medio del error, *mean square error*, CME).

**Ejemplo 2.5** (tres soluciones, los mismos ajustados). Con la panadería, tres inversas generalizadas dan tres soluciones (en cm):

|  | $\mu$ | $\tau_1$ panadera | $\tau_2$ fuerza | $\tau_3$ integral |
|---|---|---|---|---|
| Moore-Penrose | 7,6071 | 2,3362 | 3,4762 | 1,7946 |
| $G_0$ (sin $\mu$) | 0 | 9,9433 | 11,0833 | 9,4017 |
| panadera de referencia | 9,9433 | 0 | 1,14 | −0,5417 |

Las tres difieren en un múltiplo de $n=(1,-1,-1,-1)$: de la primera a la tercera, $t=2{,}3362$. En las tres, $\mu+\tau_i$ es la media de la harina $i$ y $\tau_2-\tau_1=1{,}14$.

*Diagrama: **La recta de las soluciones.** Plano con $\mu$ en el eje horizontal (de −1 a 12) y $\tau_1$, el efecto de la panadera, en el vertical (de −1 a 11). Todas las soluciones de las ecuaciones normales proyectadas en ese plano forman la recta $\mu+\tau_1=9{,}9433$, de pendiente −1. Sobre ella, cuatro puntos: Moore-Penrose (7,61; 2,34), el más cercano al origen en $\mathbb R^4$; suma cero (10,14; −0,20); panadera de referencia (9,94; 0), y sin $\mu$ (0; 9,94). Rótulo: «$\mu$ y $\tau_1$ cambian a lo largo de la recta; su suma, no».* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-2))

*Diagrama: **Tres inversas generalizadas de $X^\top X$.** Tres matrices de $4\times4$ lado a lado. $G_0$: diagonal $(0,\tfrac16,\tfrac16,\tfrac16)$, la fila y la columna de $\mu$ en gris. $G_1$: la panadera de referencia, con la fila y la columna de $\tau_1$ en ceros y el bloque de $3\times3$ invertido. $(X^\top X)^+$: llena, simétrica, sin ceros. Debajo de cada una, la solución $b=GX^\top y$ y una marca verde en lo que coincide: $\tau_2-\tau_1=1{,}14$ y $\mu+\tau_1=9{,}9433$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-3))

> **Laboratorio interactivo: Cambia la inversa generalizada y mira cómo cambian las soluciones de las ecuaciones normales y no cambian las diferencias entre tratamientos**
>
> El laboratorio usa los 18 panes del experimento de las tres harinas. Elige la inversa generalizada (Moore-Penrose, sin $\mu$, panadera, fuerza o integral de referencia, suma cero) o recorre todas las soluciones con el deslizador $t$, que suma $t\,(1,-1,-1,-1)$. Las barras de la izquierda ($\mu$ y los tres $\tau_i$) se mueven; las de la derecha (las tres diferencias $\tau_i-\tau_k$ y las tres medias $\mu+\tau_i$) se quedan quietas. La lectura muestra $G$, la comprobación $X^\top XGX^\top X=X^\top X$, la solución $b$ y la SCE, que tampoco cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-lab-1

## Funciones estimables y el teorema de Gauss-Markov para ellas

Si el parámetro no está determinado por los datos, ¿qué se puede estimar? La respuesta es una definición y un teorema.

**Definición 2.6** (función estimable). Una combinación lineal $\lambda^\top\beta$ de los parámetros es **estimable** (*estimable*) si existe un estimador lineal insesgado de ella: un vector $c\in\mathbb R^N$ con $E(c^\top y)=\lambda^\top\beta$ para todo $\beta$.

**Teorema 2.7** (estimable si y solo si está en el espacio de filas). $\lambda^\top\beta$ es estimable si y solo si $\lambda$ está en el espacio de filas de $X$, es decir, $\lambda=X^\top c$ para algún $c$. Equivalentemente, si y solo si $\lambda$ es perpendicular al núcleo de $X$.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-espacio-filas).** $E(c^\top y)=c^\top X\beta=(X^\top c)^\top\beta$. Esto es igual a $\lambda^\top\beta$ para todo $\beta$ si y solo si $X^\top c=\lambda$ (tomando $\beta$ igual a cada vector de la base canónica). Así que existe tal $c$ si y solo si $\lambda\in\operatorname{col}(X^\top)$, el espacio de filas de $X$. La equivalencia final es el teorema fundamental del álgebra lineal: el espacio de filas es el complemento ortogonal del núcleo. $\blacksquare$

∎

En el modelo de un factor, el núcleo es la recta de $n=(1,-1,\dots,-1)$, así que $\lambda=(\lambda_0,\lambda_1,\dots,\lambda_a)$ es estimable si y solo si $\lambda^\top n=0$:

$$
\lambda_0=\lambda_1+\dots+\lambda_a.\tag{2.2}
$$

**Corolario 2.8** (los contrastes son estimables). En el modelo de un factor: $\mu+\tau_i$ es estimable para cada $i$; $\mu$ y cada $\tau_i$ por separado no lo son, y un **contraste** (*contrast*) $\sum_ic_i\tau_i$ con $\sum_ic_i=0$ siempre es estimable.

**Demostración · [Corolario 2.8](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-contrastes).** Se aplica [(2.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#eq:dde02-condicion). Para $\mu+\tau_i$, $\lambda_0=1$ y $\lambda_i=1$: se cumple. Para $\mu$, $\lambda_0=1\neq0$; para $\tau_i$, $\lambda_0=0\neq1$: no se cumple. Para el contraste, $\lambda_0=0=\sum_ic_i$: se cumple. Explícitamente, $\sum_ic_i\tau_i=\sum_ic_i(\mu+\tau_i)$ porque $\sum_ic_i\mu=0$, una combinación de filas de $X$. $\blacksquare$

∎

*Diagrama: **El espacio de filas y el núcleo.** Una vista en perspectiva de $\mathbb R^3$ que representa el espacio de los $\lambda$ (con $a=2$ tratamientos: $\lambda=(\lambda_0,\lambda_1,\lambda_2)$). Un plano azul es el espacio de filas, $\lambda_0=\lambda_1+\lambda_2$, generado por las filas $(1,1,0)$ y $(1,0,1)$. Una flecha roja perpendicular al plano es el núcleo, $n=(1,-1,-1)$. Sobre el plano, en verde, el contraste $\tau_2-\tau_1=(0,-1,1)$ y la media $\mu+\tau_1=(1,1,0)$: estimables. Fuera del plano, en rojo, $\tau_1=(0,1,0)$, con una línea punteada paralela a $n$ hasta su sombra en el plano: no es estimable, porque tiene componente en la dirección de $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-4))

**Teorema 2.9** (la estimación no depende de la inversa generalizada). Si $\lambda^\top\beta$ es estimable y $b=GX^\top y$ con $G$ cualquier inversa generalizada de $X^\top X$, entonces $\lambda^\top b$ es el mismo para toda $G$, es insesgado y $\operatorname{Var}(\lambda^\top b)=\sigma^2\lambda^\top G\lambda$, que tampoco depende de $G$. Si $\lambda^\top\beta$ no es estimable, $\lambda^\top b$ cambia con la solución elegida.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-invariancia).** Con $\lambda=X^\top c$, $\lambda^\top b=c^\top XGX^\top y=c^\top Hy$, y $H$ no depende de $G$ por el [Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion). Es insesgado: $E(c^\top Hy)=c^\top HX\beta=c^\top X\beta=\lambda^\top\beta$. Su varianza es $\sigma^2\|Hc\|^2=\sigma^2c^\top Hc=\sigma^2c^\top XGX^\top c=\sigma^2\lambda^\top G\lambda$, usando que $H$ es simétrica e idempotente.

Si $\lambda$ no está en el espacio de filas, no es perpendicular al núcleo: hay $t$ con $Xt=0$ y $\lambda^\top t\neq0$. Por el [Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion), $b+t$ también es solución, y $\lambda^\top(b+t)\neq\lambda^\top b$. $\blacksquare$

∎

Con la panadería, $\tau_2-\tau_1$ tiene $\lambda=(0,-1,1,0)$ y $\lambda^\top G_0\lambda=\tfrac16+\tfrac16=\tfrac13$: la varianza de la diferencia estimada es $\sigma^2/3=2\sigma^2/6$, la fórmula $2\sigma^2/r$ del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html).

**Teorema 2.10** (Gauss-Markov para funciones estimables). Si $E(y)=X\beta$ y $\operatorname{Var}(y)=\sigma^2I$, y $\lambda^\top\beta$ es estimable, entonces $\lambda^\top b$ es el **mejor estimador lineal insesgado** de $\lambda^\top\beta$ (MELI, *best linear unbiased estimator*, BLUE): cualquier otro estimador lineal insesgado $d^\top y$ tiene $\operatorname{Var}(d^\top y)\ge\operatorname{Var}(\lambda^\top b)$, con igualdad solo si $d^\top y=\lambda^\top b$.

La idea: todos los estimadores insesgados $d^\top y$ tienen la misma proyección $Hd$ sobre $\operatorname{col}(X)$; el mejor es el que no tiene nada fuera de $\operatorname{col}(X)$, porque lo de afuera solo agrega varianza.

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-gauss-markov).** Por el [Teorema 2.7](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-espacio-filas), $d^\top y$ es insesgado si y solo si $X^\top d=\lambda$. Sea $c$ con $X^\top c=\lambda$, de modo que $\lambda^\top b=c^\top Hy=(Hc)^\top y$. Como $H=XGX^\top$, $Hd=XG(X^\top d)=XG\lambda=XG(X^\top c)=Hc$. Escribe $d=Hd+(I-H)d=Hc+(I-H)d$. Los dos sumandos son perpendiculares, porque $H$ es la proyección ortogonal, así que

$$
\operatorname{Var}(d^\top y)=\sigma^2\|d\|^2=\sigma^2\|Hc\|^2+\sigma^2\|(I-H)d\|^2=\operatorname{Var}(\lambda^\top b)+\sigma^2\|(I-H)d\|^2.
$$

El último término es mayor o igual que cero, y es cero solo si $d=Hc$, es decir, si $d^\top y=\lambda^\top b$. $\blacksquare$

∎

*Diagrama: **Por qué el MELI vive en $\operatorname{col}(X)$.** En $\mathbb R^N$, dibujado como un plano: una recta horizontal azul es $\operatorname{col}(X)$. Los vectores $d$ de los estimadores insesgados ($X^\top d=\lambda$) forman una recta vertical punteada que corta a $\operatorname{col}(X)$ en el punto $Hc$. Tres vectores $d$ desde el origen hasta esa recta: el más corto termina en $Hc$ (verde, el MELI); los otros dos tienen la misma componente $Hc$ más un tramo rojo $(I-H)d$ perpendicular. Rótulo: varianza $=\sigma^2\|d\|^2=\sigma^2\|Hc\|^2+\sigma^2\|(I-H)d\|^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-5))

> **Laboratorio interactivo: Escribe una combinación lineal de los efectos y mira si es estimable: el laboratorio verifica si está en el espacio de filas de X**
>
> Elige los coeficientes de $\lambda^\top\beta=\lambda_0\mu+\lambda_1\tau_1+\lambda_2\tau_2+\lambda_3\tau_3$ con los botones de cada uno (de −3 a 3), o usa los ejemplos ($\tau_2-\tau_1$, $\mu+\tau_2$, $\tau_1$, $\mu$, $2\tau_2-\tau_1-\tau_3$). Antes de comprobar, apuesta si es estimable. El laboratorio escalona la matriz $X$ con la fila $\lambda$ agregada y compara rangos: si el rango no sube, $\lambda$ está en el espacio de filas. La gráfica muestra $\lambda^\top b$ calculado con cinco soluciones distintas de las ecuaciones normales: cinco barras iguales si es estimable, cinco distintas si no; la lectura da además $\lambda^\top n$ y, si es estimable, el valor, su error estándar $s\sqrt{\lambda^\top G\lambda}$ y su intervalo del 95 %.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-lab-2

> **Laboratorio interactivo: La matriz de diseño construida: agrega tratamientos y réplicas y mira la columna que es suma de las otras, el rango y la dimensión del espacio de funciones estimables**
>
> Mueve el número de tratamientos $a$ (de 2 a 6) y de réplicas $r$ (de 1 a 6), o desbalancea quitando unidades a un tratamiento. La gráfica dibuja $X$ como una cuadrícula de colores, con la columna $\mathbf 1$ partida en los tramos de cada indicadora para que se vea que es su suma, y $X^\top X$ al lado. La lectura da $N$, el número de columnas, el rango (calculado por eliminación), la dimensión del núcleo, la de las funciones estimables (el rango) y la de los contrastes ($a-1$), y los grados de libertad del error, $N-a$. Prueba $r=1$: todo sigue estimable, pero el error se queda sin grados de libertad.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-lab-3

*Diagrama: **¿Se puede estimar esto?** Un flujo de arriba abajo. Escribir la pregunta como $\lambda^\top\beta$. ¿$\lambda$ está en el espacio de filas de $X$ (en un factor: ¿$\lambda_0=\sum\lambda_i$?)? Si no: no es estimable; ningún programa la estima, aunque imprima un número; reformular como contraste o agregar una restricción solo para fijar la escala. Si sí: tomar cualquier solución $b=GX^\top y$; informar $\lambda^\top b$ con su error estándar $s\sqrt{\lambda^\top G\lambda}$ y su intervalo $t_{N-\operatorname{rango}X}$; si son varias a la vez, pasar a la sección de inferencia simultánea.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-6))

## Restricciones de identificación y por qué no cambian lo estimable

Los programas no muestran infinitas soluciones: eligen una agregando una **restricción de identificación** (*identifiability constraint*), una condición lineal que deja una sola. Las tres más comunes en un factor son la de **suma cero** (*sum-to-zero*), $\sum_i\tau_i=0$, en la que $\mu$ es la media general y $\tau_i$ es lo que cada tratamiento se aparta de ella; la de **tratamiento de referencia** (*treatment coding*), $\tau_1=0$, que usa R por omisión y en la que $\mu$ es la media de la referencia, y la de **último nivel cero**, $\tau_a=0$, la de algunos programas comerciales como SAS (un paquete estadístico comercial). El [cap. 10 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/10-variables-cualitativas.html) las trata como codificaciones de las indicadoras; aquí interesa por qué ninguna cambia lo que se puede estimar.

**Teorema 2.11** (restricciones de identificación). Sea $X$ de $N\times p$ con rango $k<p$ y sea $R$ una matriz de $(p-k)\times p$ tal que la matriz apilada $\binom XR$ tiene rango $p$. Entonces hay exactamente una solución de las ecuaciones normales que cumple $Rb=0$, y para toda función estimable $\lambda^\top\beta$, $\lambda^\top b$ es el mismo que con cualquier otra solución.

**Demostración · [Teorema 2.11](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-identificacion).** Sea $b_0$ una solución. Por el [Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion), las soluciones son $b_0+t$ con $t\in\mathcal N(X)$, el núcleo de $X$, de dimensión $p-k$. Considera la función lineal $t\mapsto Rt$ de $\mathcal N(X)$ en $\mathbb R^{p-k}$. Es inyectiva: si $t\in\mathcal N(X)$ y $Rt=0$, entonces $\binom XRt=0$ y $t=0$, porque la matriz apilada tiene rango $p$. Una función lineal inyectiva entre espacios de la misma dimensión $p-k$ es biyectiva, así que hay un único $t$ con $Rt=-Rb_0$, y $b_0+t$ es la única solución con $Rb=0$. La segunda parte es el [Teorema 2.9](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-invariancia). $\blacksquare$

∎

La condición sobre $R$ dice que la restricción no debe ser estimable: si una fila de $R$ estuviera en el espacio de filas de $X$, la restricción le pondría un valor a algo que los datos sí determinan, y la apilada no ganaría rango. En un factor, $R=(0,1,\dots,1)$ (suma cero) funciona porque $R\,n=-a\neq0$: la restricción corta la recta de soluciones en un punto.

*Diagrama: **Cuatro restricciones, los mismos contrastes.** Una tabla de cuatro columnas: sin $\mu$ ($\mu=0$), suma cero, panadera de referencia (R) e integral de referencia (último nivel). Filas de arriba, en gris: $\mu$, $\tau_1$, $\tau_2$, $\tau_3$, con valores distintos en cada columna (por ejemplo, $\mu$ = 0; 10,1428; 9,9433; 9,4017). Filas de abajo, en verde, idénticas en las cuatro: $\tau_2-\tau_1=1{,}14$, $\tau_2-\tau_3=1{,}6817$, $\tau_1-\tau_3=0{,}5417$, $\mu+\tau_2=11{,}0833$. Una línea separa lo que depende de la restricción de lo que no.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-7))

### Práctica (en la terminal): Dos soluciones de las ecuaciones normales con NumPy

Vas a resolver las ecuaciones normales del experimento de las tres harinas con la pseudoinversa de `numpy.linalg.pinv`, con la restricción de suma cero y con la panadera de referencia, y a comparar. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `inversas_generalizadas.py` dentro de `diseno-de-experimentos`.

```
"""Las ecuaciones normales del diseño de un factor (los 18 panes de dca), sin solución única.

Uso: python inversas_generalizadas.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
import matplotlib.pyplot as plt
import numpy as np
from panaderia import cargar

d = cargar("dca")
HARINAS = ["panadera", "fuerza", "integral"]
y = d["altura"].to_numpy()
X = np.column_stack([np.ones(len(d))] + [(d["harina"] == h).to_numpy(float) for h in HARINAS])
print("X es de", X.shape, "y tiene rango", np.linalg.matrix_rank(X))
XtX, Xty = X.T @ X, X.T @ y

# 1. Moore-Penrose: la solución de norma mínima
b_mp = np.linalg.pinv(X) @ y

# 2. Restricción de suma cero: agregar la fila (0, 1, 1, 1) con respuesta 0 da rango completo
Xr = np.vstack([X, [0, 1, 1, 1]])
b_sc = np.linalg.solve(Xr.T @ Xr, Xr.T @ np.append(y, 0))

# 3. Otra inversa generalizada: invertir el bloque sin la columna de panadera (la de R)
G = np.zeros((4, 4))
quedan = [0, 2, 3]
G[np.ix_(quedan, quedan)] = np.linalg.inv(XtX[np.ix_(quedan, quedan)])
print("G cumple X'X G X'X = X'X:", np.allclose(XtX @ G @ XtX, XtX))
b_r = G @ Xty

nombres = ["mu", "tau panadera", "tau fuerza", "tau integral"]
print(f"\n{'':14s}{'pinv':>10s}{'suma cero':>11s}{'panadera=0':>12s}")
for k, n in enumerate(nombres):
    print(f"{n:14s}{b_mp[k]:10.4f}{b_sc[k]:11.4f}{b_r[k]:12.4f}")

# Lo que no cambia: las funciones estimables
for b, rotulo in ((b_mp, "pinv"), (b_sc, "suma cero"), (b_r, "panadera=0")):
    print(f"{rotulo:11s} tau1 - tau2 = {b[1] - b[2]:.4f}   mu + tau2 = {b[0] + b[2]:.4f}"
          f"   ajustados iguales: {np.allclose(X @ b, X @ b_mp)}")

# Todas las soluciones: b_mp + t (1, -1, -1, -1), la dirección del núcleo de X
n = np.array([1, -1, -1, -1])
print("mayor |X n| =", np.abs(X @ n).max(), "(cero: n esta en el nucleo de X)")
t = np.linspace(-8, 4, 100)
plt.plot(b_mp[0] + t, b_mp[1] - t, label="soluciones: (mu, tau panadera)")
for b, rotulo in ((b_mp, "pinv"), (b_sc, "suma cero"), (b_r, "panadera = 0")):
    plt.plot(b[0], b[1], "o", label=rotulo)
plt.xlabel("mu")
plt.ylabel("tau panadera")
plt.title("En toda la recta, mu + tau panadera = 9,9433")
plt.legend()
plt.savefig("inversas_generalizadas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python inversas_generalizadas.py
```

**Qué observar:** $X$ es de $18\times4$ con rango 3. La tabla muestra tres soluciones distintas: $\mu$ vale $7{,}6071$ con la pseudoinversa, $10{,}1428$ con suma cero y $9{,}9433$ con la panadera de referencia, y el efecto de la panadera, $2{,}3362$, $-0{,}1994$ y $0$. Pero las tres líneas siguientes dan lo mismo: $\tau_1-\tau_2=-1{,}1400$ y $\mu+\tau_2=11{,}0833$ (la media de la harina de fuerza), y los ajustados son idénticos. La gráfica pone las tres soluciones sobre una misma recta de pendiente −1: es el núcleo de $X$ visto en el plano de $\mu$ y $\tau_1$.

## La hipótesis lineal general en un diseño

La prueba F del [cap. 5 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html) suponía $X$ de rango completo. Con rango incompleto funciona igual, con una condición: que la hipótesis hable solo de cosas estimables.

**Definición 2.12** (hipótesis contrastable). Una hipótesis $H_0:C\beta=0$, con $C$ de $q\times p$ y rango $q$, es **contrastable** (*testable*) si cada fila de $C$ está en el espacio de filas de $X$, es decir, si cada $c_j^\top\beta$ es estimable.

**Teorema 2.13** (la prueba F con rango incompleto). Sea $y\sim N_N(X\beta,\sigma^2I)$, con $X$ de rango $k$, y $H_0:C\beta=0$ contrastable con $C$ de rango $q$. Con cualquier inversa generalizada $G$ de $X^\top X$ y $b=GX^\top y$, la matriz $CGC^\top$ es invertible, no depende de $G$, y bajo $H_0$

$$
F=\frac{(Cb)^\top(CGC^\top)^{-1}(Cb)/q}{\text{SCE}/(N-k)}\sim F_{q,\,N-k}.\tag{2.3}
$$

El numerador es la diferencia $\text{SCE}_0-\text{SCE}$ entre el modelo restringido por $H_0$ y el completo.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-f).** **No depende de $G$.** Como las filas de $C$ están en el espacio de filas, $C=LX$ para alguna $L$ de $q\times N$. Entonces $Cb=LHy$ y $CGC^\top=LXGX^\top L^\top=LHL^\top$, y $H$ no depende de $G$ ([Lema 2.4](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-solucion)).

**Es invertible.** $CGC^\top=LHL^\top=(HL^\top)^\top(HL^\top)$, porque $H$ es simétrica e idempotente, y $HL^\top=XGX^\top L^\top=XGC^\top$. Su rango es el de $HL^\top$. Si $HL^\top a=0$, entonces $C^\top a=X^\top L^\top a=X^\top HL^\top a=0$ (porque $X^\top H=X^\top$), y $a=0$ porque las filas de $C$ son independientes. Luego $HL^\top$ tiene rango $q$ y $CGC^\top$, de $q\times q$, es invertible.

**Se reduce al caso de rango completo.** Elige $k$ columnas independientes de $X$ y llama $X_1$ a la matriz que forman: $\operatorname{col}(X_1)=\operatorname{col}(X)$ y cada columna de $X$ es $X_1$ por algo, así que $X=X_1T$ con $T$ de $k\times p$ y rango $k$. El modelo es $y=X_1\gamma+\varepsilon$ con $\gamma=T\beta$, de rango completo. Como $C=LX=(LX_1)T$, la hipótesis es $C_1\gamma=0$ con $C_1=LX_1$ de rango $q$ (porque $C$ lo tiene). Para ese modelo, el [cap. 5 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html) prueba que $(C_1\hat\gamma)^\top(C_1(X_1^\top X_1)^{-1}C_1^\top)^{-1}(C_1\hat\gamma)=\text{SCE}_0-\text{SCE}$ y que la F tiene distribución $F_{q,N-k}$. Y $C_1\hat\gamma=LX_1\hat\gamma=LHy=Cb$, $C_1(X_1^\top X_1)^{-1}C_1^\top=LX_1(X_1^\top X_1)^{-1}X_1^\top L^\top=LHL^\top=CGC^\top$, porque la proyección sobre $\operatorname{col}(X_1)=\operatorname{col}(X)$ es $H$. $\blacksquare$

∎

**Ejemplo 2.14** (las tres harinas valen lo mismo). $H_0:\tau_1=\tau_2=\tau_3$ se escribe con dos filas estimables, $C=\begin{pmatrix}0&1&-1&0\\0&1&0&-1\end{pmatrix}$, de rango $q=2$. Con $G_0$, $Cb=(\bar y_{1\cdot}-\bar y_{2\cdot},\,\bar y_{1\cdot}-\bar y_{3\cdot})=(-1{,}14;\,0{,}5417)$ y $CG_0C^\top=\tfrac16\begin{pmatrix}2&1\\1&2\end{pmatrix}$, cuya inversa es $2\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$. El numerador sin dividir vale $(Cb)^\top(CG_0C^\top)^{-1}Cb=8{,}842$, la suma de cuadrados de las harinas, y

$$
F=\frac{8{,}842/2}{5{,}2096/15}=\frac{4{,}421}{0{,}3473}=12{,}73
$$

con 2 y 15 grados de libertad, valor p $0{,}0006$: las harinas no dan la misma altura. Es la tabla ANOVA (*analysis of variance*, análisis de varianza) del [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html).

¿Y si la hipótesis no es contrastable? «$\tau_1=0$» no lo es: imponerla es solo elegir la restricción de la panadera de referencia, que no cambia los ajustados, así que $\text{SCE}_0=\text{SCE}$ y no hay nada que probar. Un programa que acepte la hipótesis y devuelva un número está contestando otra pregunta, la que implica su codificación (en R, «la panadera vale lo mismo que la referencia»), y conviene saber cuál.

## Contrastes ortogonales y la partición de la suma de cuadrados

Un contraste $L=\sum_ic_i\tau_i$ se estima con $\hat L=\sum_ic_i\bar y_{i\cdot}$, que con $r$ réplicas tiene varianza $\sigma^2\sum_ic_i^2/r$. Su suma de cuadrados (*sum of squares*, SC) es el numerador de su F con un grado de libertad:

$$
\text{SC}(L)=\frac{\hat L^2}{\sum_ic_i^2/r}.\tag{2.4}
$$

**Definición 2.15** (contrastes ortogonales). Dos contrastes $\sum c_i\tau_i$ y $\sum d_i\tau_i$ de un diseño balanceado son **ortogonales** (*orthogonal*) si $\sum_ic_id_i=0$. (Con $n_i$ réplicas distintas, la condición es $\sum_ic_id_i/n_i=0$.)

Bajo normalidad, dos contrastes ortogonales tienen estimadores independientes: $\operatorname{Cov}(\hat L_c,\hat L_d)=\sigma^2\sum_ic_id_i/r=0$, y dos normales conjuntas sin correlación son independientes. Por eso sus sumas de cuadrados se pueden sumar.

**Teorema 2.16** (la partición de la suma de cuadrados de tratamientos). En el diseño de un factor con $a$ tratamientos y $r$ réplicas, si $c_1,\dots,c_{a-1}$ son contrastes ortogonales dos a dos y no nulos, entonces

$$
\text{SC}_{\text{trat}}=r\sum_{i=1}^a(\bar y_{i\cdot}-\bar y_{\cdot\cdot})^2=\sum_{k=1}^{a-1}\text{SC}(c_k).\tag{2.5}
$$

La idea: los contrastes normalizados son una base ortonormal del plano de los vectores que suman cero, y la suma de cuadrados de tratamientos es la norma al cuadrado de un vector de ese plano; Pitágoras hace el resto.

**Demostración · [Teorema 2.16](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-particion).** Sea $S=\{v\in\mathbb R^a:\sum_iv_i=0\}$, de dimensión $a-1$, y sea $v=\sqrt r\,(\bar y_{1\cdot}-\bar y_{\cdot\cdot},\dots,\bar y_{a\cdot}-\bar y_{\cdot\cdot})^\top$. Como el diseño es balanceado, $\bar y_{\cdot\cdot}$ es el promedio de las $\bar y_{i\cdot}$, así que $v\in S$ y $\|v\|^2=\text{SC}_{\text{trat}}$. Cada $c_k$ está en $S$ y los $u_k=c_k/\|c_k\|$ son ortonormales; $a-1$ vectores ortonormales en un espacio de dimensión $a-1$ son una base. Por Pitágoras, $\|v\|^2=\sum_k(u_k^\top v)^2$. Y como $\sum_ic_{ki}=0$, el término $\bar y_{\cdot\cdot}$ se cancela:

$$
u_k^\top v=\frac{\sqrt r}{\|c_k\|}\sum_ic_{ki}\bar y_{i\cdot}=\frac{\sqrt r\,\hat L_k}{\|c_k\|},\qquad(u_k^\top v)^2=\frac{\hat L_k^2}{\sum_ic_{ki}^2/r}=\text{SC}(c_k).\qquad\blacksquare
$$

∎

**Ejemplo 2.17** (fuerza contra las demás). Con las harinas en el orden panadera, fuerza, integral, dos preguntas naturales son «¿la de fuerza supera al promedio de las otras dos?», $c_1=(-1,2,-1)$, y «¿difieren la panadera y la integral?», $c_2=(1,0,-1)$. Son ortogonales: $-1+0+1=0$. Con $r=6$:

- $\hat L_1=-9{,}9433+2\cdot11{,}0833-9{,}4017=2{,}8217$, $\text{SC}(c_1)=2{,}8217^2/(6/6)=7{,}9618$, $F=7{,}9618/0{,}3473=22{,}93$, valor p $0{,}0002$.
- $\hat L_2=9{,}9433-9{,}4017=0{,}5417$, $\text{SC}(c_2)=0{,}5417^2/(2/6)=0{,}8802$, $F=2{,}53$, valor p $0{,}13$.

Y $7{,}9618+0{,}8802=8{,}8420$, la SC de las harinas. Toda la diferencia entre harinas está en la de fuerza; la panadera y la integral no se distinguen con estos datos. Con dos contrastes no ortogonales, como fuerza − panadera, $(−1,1,0)$, con $\text{SC}=3{,}8988$, y panadera − integral, $\text{SC}=0{,}8802$, la suma da $4{,}779$, no $8{,}842$: comparten información y la partición se rompe.

*Diagrama: **Contrastes en el plano de suma cero.** El plano $S=\{c\in\mathbb R^3:c_1+c_2+c_3=0\}$ visto de frente, con los tres ejes del triángulo (panadera, fuerza, integral) a 120°. Dos flechas verdes en ángulo recto: $c_1=(-1,2,-1)$, «fuerza contra las demás», y $c_2=(1,0,-1)$, «panadera contra integral». Una flecha roja, $(-1,1,0)$, «fuerza contra panadera», a 30° de $c_1$ y 120° de $c_2$: no es perpendicular a $c_2$. Rótulo: un par ortogonal es una base del plano y reparte la SC sin sobrantes.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-8))

*Diagrama: **La partición de la suma de cuadrados de harinas.** Arriba, una barra de largo 8,8420 (SC de harinas, 2 gl). En el medio, la misma barra partida en dos tramos ortogonales: 7,9618 (fuerza contra las demás, verde) y 0,8802 (panadera contra integral, azul), que llenan la barra exacta. Abajo, dos tramos no ortogonales: 3,8988 (fuerza − panadera) y 0,8802 (panadera − integral), que suman 4,779 y dejan un hueco rayado: la suma no es la SC de harinas.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-9))

> **Laboratorio interactivo: Contrastes ortogonales: elige dos contrastes entre tres harinas y mira cómo sus sumas de cuadrados suman exactamente la de tratamientos; prueba unos no ortogonales y mira que ya no**
>
> Con los 18 panes del experimento de las tres harinas, elige los coeficientes de dos contrastes (el tercero de cada uno se ajusta solo para que sumen cero) o usa los pares guardados: Helmert (fuerza contra las demás y panadera contra integral), polinomial, y uno no ortogonal. La gráfica dibuja los dos contrastes como flechas en el plano de suma cero, con el ángulo entre ellos, y una barra con sus dos SC frente a la SC de harinas, 8,8420. La lectura da cada $\hat L$, su SC, su F y su valor p, el producto $\sum c_id_i$ y la diferencia entre la suma de las SC y la SC de harinas.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-lab-4

Si los dos contrastes se eligen después de mirar los datos (por ejemplo, porque la fuerza salió la más alta), la F de cada uno ya no tiene la distribución que dice la tabla: el valor p está sesgado hacia abajo. Para preguntas planeadas antes del experimento, los contrastes ortogonales son la herramienta natural. Para preguntas sugeridas por los datos, se necesita la inferencia simultánea de la sección siguiente.

## Inferencia simultánea en el diseño (los métodos de Tukey y Scheffé están en Modelos lineales)

Los métodos de comparaciones múltiples (Bonferroni, Tukey, Scheffé) están demostrados en el [cap. 6 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/06-comparaciones-multiples.html). Lo que el diseño agrega es qué familia de comparaciones tiene sentido, y eso lo dice este capítulo: solo las funciones estimables. En un factor, la familia natural son los contrastes, que forman un espacio de dimensión $a-1$, y esa dimensión es la que aparece en la constante de Scheffé.

**Proposición 2.18** (Scheffé sobre los contrastes estimables). En el modelo de un factor con $a$ tratamientos, $r$ réplicas y errores normales, con probabilidad $1-\alpha$, simultáneamente para todos los contrastes $\sum c_i\tau_i$,

$$
\sum_ic_i\tau_i\in\sum_ic_i\bar y_{i\cdot}\pm\sqrt{(a-1)F_{a-1,N-a;\alpha}}\;s\sqrt{\textstyle\sum_ic_i^2/r}.
$$

La justificación es la del [cap. 6 de Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/06-comparaciones-multiples.html) con el espacio de contrastes en el lugar del espacio de coeficientes: por Cauchy-Schwarz, el máximo de la $t$ de un contraste, sobre todos los contrastes, es la raíz de $(a-1)$ veces la F de la [Teorema 2.13](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#dde02-f) con $q=a-1$, así que el intervalo de Scheffé falla para algún contraste exactamente cuando esa F rechaza.

**Ejemplo 2.19** (las tres diferencias de harinas a la vez). Con $s^2=0{,}3473$, 15 grados de libertad y error estándar de una diferencia $s\sqrt{2/6}=0{,}3402$, los semianchos de los intervalos del 95 % para las tres diferencias son:

| método | constante | semiancho |
|---|---|---|
| $t$ individual (sin corregir) | $t_{15;0{,}025}=2{,}131$ | 0,725 |
| Tukey | $q_{3,15;0{,}05}/\sqrt2=2{,}597$ | 0,884 |
| Bonferroni (3 comparaciones) | $t_{15;0{,}05/6}=2{,}694$ | 0,917 |
| Scheffé (todos los contrastes) | $\sqrt{2F_{2,15;0{,}05}}=2{,}714$ | 0,923 |

Con Tukey: fuerza − panadera $1{,}14\pm0{,}884$, de $0{,}256$ a $2{,}024$; fuerza − integral $1{,}6817\pm0{,}884$, de $0{,}798$ a $2{,}566$; panadera − integral $0{,}5417\pm0{,}884$, que contiene el cero. La de fuerza supera a las dos y las otras dos no se distinguen, como dijo la partición. Scheffé es el más ancho para pares, pero cubre además cualquier contraste: «fuerza contra el promedio de las otras dos», $1{,}4108\pm0{,}800$, que no estaba en la lista de Tukey.

*Diagrama: **Cuatro maneras de proteger tres comparaciones.** Un gráfico de intervalos con las tres diferencias en filas (fuerza − panadera 1,14; fuerza − integral 1,68; panadera − integral 0,54) y el eje horizontal de −0,5 a 2,8 cm con una línea vertical en el cero. En cada fila, cuatro intervalos apilados con el mismo centro: $t$ individual (±0,725, gris), Tukey (±0,884, verde), Bonferroni (±0,917, azul) y Scheffé (±0,923, rojo). Solo los de panadera − integral cruzan el cero.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#02-diagrama-10))

La regla práctica: si las comparaciones son todas las parejas, Tukey; si son unas pocas planeadas, Bonferroni o contrastes ortogonales con su F; si se buscan en los datos, Scheffé. Y en cualquier caso, solo funciones estimables: un intervalo para «el efecto de la panadera» no tiene sentido, porque depende de la restricción que eligió el programa.

> **En la práctica.** **El rango incompleto en el software.** NumPy resuelve con `numpy.linalg.lstsq` o `pinv`, que dan la solución de Moore-Penrose; `statsmodels` con fórmulas (`ols("altura ~ C(harina)")`) quita una columna con la codificación de referencia, y `C(harina, Sum)` usa la de suma cero; R hace lo mismo con `contrasts(f) <- contr.sum`, y `lm` marca con `NA` los coeficientes de las columnas que sobran si la matriz tiene más dependencias de las previstas. SAS usa una inversa generalizada que pone en cero el último nivel e imprime la advertencia «the X'X matrix has been found to be singular»: es la forma de avisar que los coeficientes sueltos no son estimables. Las bibliotecas de aprendizaje automático tienen el mismo problema con la **codificación one-hot** (*one-hot encoding*) completa más un intercepto, la «trampa de las variables ficticias», y la resuelven con `drop="first"` o con regularización, que elige la solución de norma mínima como la pseudoinversa.

## Ejercicios

**Ejercicio 2.1** ★☆☆. En el modelo de un factor con $a=4$ tratamientos, ¿cuáles son estimables? (a) $\tau_1-\tau_3$; (b) $\mu+\tfrac14\sum_i\tau_i$; (c) $\tau_1+\tau_2$; (d) $2\mu+\tau_1+\tau_4$.

**Pista.** Usa [(2.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#eq:dde02-condicion): $\lambda_0=\lambda_1+\lambda_2+\lambda_3+\lambda_4$.

**Solución.** (a) Sí: $0=1-1$. (b) Sí: $1=4\cdot\frac14$; es la media de las cuatro medias de tratamiento. (c) No: $0\neq2$. (d) Sí: $2=1+1$; es $(\mu+\tau_1)+(\mu+\tau_4)$.

**Ejercicio 2.2** ★☆☆. Con los datos de la panadería, calcula $\text{SC}$ y $F$ del contraste «fuerza contra integral», $(0,1,-1)$, y di si es ortogonal a «fuerza contra panadera», $(-1,1,0)$.

**Pista.** $\text{SC}=\hat L^2/(\sum c_i^2/r)$ con $r=6$, y la ortogonalidad es $\sum c_id_i=0$.

**Solución.** $\hat L=11{,}0833-9{,}4017=1{,}6817$, $\text{SC}=1{,}6817^2/(2/6)=8{,}484$ y $F=8{,}484/0{,}3473=24{,}43$. El producto es $0\cdot(-1)+1\cdot1+(-1)\cdot0=1\neq0$: no son ortogonales.

**Ejercicio 2.3** ★★☆. Verifica que $G_0=\operatorname{diag}(0,\tfrac16,\tfrac16,\tfrac16)$ es una inversa generalizada de la $X^\top X$ de la panadería, calcula $b=G_0X^\top y$ y comprueba que no es la de Moore-Penrose.

**Pista.** Multiplica $X^\top XG_0$ primero: sus columnas son fáciles.

**Solución.** $X^\top XG_0$ tiene primera columna nula y las otras tres son las columnas 2 a 4 de $X^\top X$ divididas entre 6: $(1,1,0,0)^\top$, $(1,0,1,0)^\top$ y $(1,0,0,1)^\top$. Multiplicada por $X^\top X$, la primera columna del producto es $(1,1,0,0)^\top6+(1,0,1,0)^\top6+(1,0,0,1)^\top6=(18,6,6,6)^\top$ y las otras dan las columnas 2 a 4 de $X^\top X$: se recupera $X^\top X$. $b=G_0X^\top y=(0;\,9{,}9433;\,11{,}0833;\,9{,}4017)$. No es la de Moore-Penrose, porque esa exige que $X^\top XG$ sea simétrica, y $X^\top XG_0$ tiene la primera columna nula y la primera fila igual a $(0,1,1,1)$.

**Ejercicio 2.4** ★★☆. Encuentra un tercer contraste ortogonal a $c_1=(-1,2,-1)$ en el caso de las tres harinas, distinto de múltiplos de $c_2=(1,0,-1)$, o demuestra que no existe.

**Pista.** El plano de suma cero tiene dimensión 2.

**Solución.** No existe. Los contrastes viven en $S$, de dimensión $a-1=2$; los perpendiculares a $c_1$ dentro de $S$ forman una recta, que es la de $c_2$. Por eso la partición [(2.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html#eq:dde02-particion) usa exactamente $a-1$ contrastes.

**Ejercicio 2.5** ★★☆. Demuestra que si $\lambda^\top\beta$ y $\gamma^\top\beta$ son estimables, $\operatorname{Cov}(\lambda^\top b,\gamma^\top b)=\sigma^2\lambda^\top G\gamma$, sin importar $G$.

**Pista.** Escribe $\lambda=X^\top c$ y $\gamma=X^\top e$, y usa que $\lambda^\top b=c^\top Hy$.

**Solución.** $\operatorname{Cov}(c^\top Hy,e^\top Hy)=\sigma^2c^\top HHe=\sigma^2c^\top He=\sigma^2c^\top XGX^\top e=\sigma^2\lambda^\top G\gamma$. Como $H$ no depende de $G$, tampoco el resultado.

**Ejercicio 2.6** ★★☆. Con réplicas desiguales $n_1,\dots,n_a$, demuestra que $\operatorname{Var}(\sum c_i\bar y_{i\cdot})=\sigma^2\sum c_i^2/n_i$ y que dos contrastes tienen estimadores incorrelacionados si y solo si $\sum c_id_i/n_i=0$.

**Pista.** Las medias de tratamientos distintos son independientes, con varianza $\sigma^2/n_i$.

**Solución.** $\operatorname{Var}(\sum c_i\bar y_{i\cdot})=\sum c_i^2\sigma^2/n_i$ por independencia. $\operatorname{Cov}(\sum c_i\bar y_{i\cdot},\sum d_i\bar y_{i\cdot})=\sum_ic_id_i\operatorname{Var}\bar y_{i\cdot}=\sigma^2\sum c_id_i/n_i$, que es cero si y solo si $\sum c_id_i/n_i=0$.

**Ejercicio 2.7** ★★★. Demuestra que la pseudoinversa da la solución de norma mínima: si $b^+=X^+y$ y $b$ es otra solución de las ecuaciones normales, $\|b\|\ge\|b^+\|$. Úsalo para explicar por qué, en la panadería, $\mu^+=\tfrac34\bar y_{\cdot\cdot}$.

**Pista.** $b^+$ está en el espacio de filas de $X$ y $b-b^+$ en el núcleo. Para la segunda parte, minimiza $\|b^++tn\|^2$ en $t$.

**Solución.** $X^+=X^\top(XX^\top)^+$, así que $b^+=X^\top w$ está en el espacio de filas, perpendicular al núcleo, y $b-b^+\in\mathcal N(X)$. Por Pitágoras $\|b\|^2=\|b^+\|^2+\|b-b^+\|^2\ge\|b^+\|^2$. En la panadería, las soluciones son $(t,\bar y_{1\cdot}-t,\bar y_{2\cdot}-t,\bar y_{3\cdot}-t)$; la norma al cuadrado $t^2+\sum_i(\bar y_{i\cdot}-t)^2$ tiene derivada $2t-2\sum_i(\bar y_{i\cdot}-t)=8t-6\bar y_{\cdot\cdot}$, que se anula en $t=\tfrac34\bar y_{\cdot\cdot}=\tfrac34\cdot10{,}1428=7{,}6071$.

**Ejercicio 2.8** ★★★. En un diseño en bloques completos, $y_{ij}=\mu+\tau_i+\beta_j+\varepsilon_{ij}$ con $a$ tratamientos y $b$ bloques. Demuestra que el rango de $X$ es $a+b-1$ y que $\tau_1-\tau_2$ es estimable pero $\tau_1+\beta_1$ no.

**Pista.** Hay dos columnas sobrantes: $\mathbf 1$ es la suma de las indicadoras de tratamiento y también la suma de las de bloque. El núcleo lo generan $(1,-\mathbf 1_a,0)$ y $(1,0,-\mathbf 1_b)$.

**Solución.** $X=[\mathbf 1\;Z_\tau\;Z_\beta]$ con $1+a+b$ columnas. Los vectores $n_1=(1,-\mathbf 1_a,\mathbf 0_b)$ y $n_2=(1,\mathbf 0_a,-\mathbf 1_b)$ están en el núcleo y son independientes. Si $X(\mu,\tau,\beta)=0$, la celda $(i,j)$ da $\mu+\tau_i+\beta_j=0$ para todo $i,j$; restando celdas, $\tau_i=\tau_1$ y $\beta_j=\beta_1$, y el vector es $(\mu,\tau_1\mathbf 1,\beta_1\mathbf 1)$ con $\mu=-\tau_1-\beta_1$, una combinación de $n_1$ y $n_2$. El núcleo tiene dimensión 2 y el rango es $a+b-1$. $\tau_1-\tau_2$, con $\lambda=(0,1,-1,0,\dots,0)$, es perpendicular a $n_1$ y a $n_2$: estimable. $\tau_1+\beta_1$ tiene $\lambda^\top n_1=-1\neq0$: no. El [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) usa este modelo.

## Con la IA

### Prompt para la IA: ¿Es estimable?

```
Dame funciones lineales de los parámetros de un modelo de un factor o de bloques completos (por ejemplo, $\mu+\tau_2$, $\tau_1-\beta_2$, $\tau_1+\tau_2-2\tau_3$) de a una. Yo diré si son estimables y por qué, usando el espacio de filas o el núcleo. Corrígeme sin darme la respuesta antes de que conteste.
```

### Prompt para la IA: Revisa mi demostración

```
Te voy a pasar mi demostración de que $\lambda^\top b$ no depende de la inversa generalizada cuando $\lambda^\top\beta$ es estimable. Revisa dónde uso que $XGX^\top$ no depende de $G$ y si probé eso o lo supuse. Señala el primer paso flojo sin darme la demostración.
```

## La idea clave

En un diseño, el modelo con una media y un efecto por tratamiento tiene una columna de más: la de unos es la suma de las indicadoras, y la matriz $X$ pierde rango. Las ecuaciones normales tienen infinitas soluciones, una por cada inversa generalizada o por cada restricción de identificación, y todas dan los mismos ajustados, porque $XGX^\top$ es siempre la proyección sobre $\operatorname{col}(X)$. Lo que los datos determinan son las funciones estimables, las que están en el espacio de filas de $X$: en un factor, las medias de tratamiento y los contrastes. Para ellas el estimador no depende de la solución, es el mejor lineal insesgado y entra en las pruebas F y en los intervalos simultáneos. **En un diseño solo se estima lo que está en el espacio de filas de X: los contrastes, no los efectos sueltos.**

## Pruébate

### Pruébate

- **¿Por qué la matriz de diseño de un factor con intercepto no tiene rango completo?**
  Respuesta: Porque la columna de unos es la suma de las indicadoras de los tratamientos.
- **¿Qué cosas no cambian al cambiar la inversa generalizada?**
  Respuesta: Los ajustados, los residuos, la SCE y toda función estimable con su varianza.
- **¿Cómo se reconoce una función estimable en un factor?**
  Respuesta: $\lambda_0=\lambda_1+\dots+\lambda_a$: el coeficiente de $\mu$ es la suma de los de los $\tau_i$.
- **¿Por qué el efecto $\tau_1$ de la panadera no es estimable?**
  Respuesta: Porque sumar $t$ a $\mu$ y restarlo a todos los $\tau_i$ no cambia los ajustados, y $\tau_1$ cambia.
- **¿Cuántos contrastes ortogonales parten la SC de tratamientos con $a$ tratamientos?**
  Respuesta: $a-1$, los grados de libertad de los tratamientos.
- **¿Por qué Scheffé usa $a-1$ en su constante?**
  Respuesta: Porque es la dimensión del espacio de contrastes estimables.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la descomposición en valores singulares (SVD, *singular value decomposition*) y cómo se usa para calcular la pseudoinversa en la práctica numérica?
   Pista: busca «SVD pseudoinverse numerical rank tolerance».
2. ¿Qué es la inversa generalizada reflexiva y en qué se diferencia de la de mínimos cuadrados?
   Pista: busca «reflexive generalized inverse least squares g-inverse Rao».
3. ¿Por qué la regularización de cresta da, en el límite de penalización cero, la solución de Moore-Penrose?
   Pista: busca «ridge regression limit minimum norm solution».
4. ¿Qué son las funciones estimables en los modelos de efectos aleatorios y cómo cambia la pregunta en un modelo mixto?
   Pista: busca «estimable functions mixed models SAS ESTIMATE statement».
5. ¿Qué son las codificaciones de Helmert y polinomial en R y cómo se relacionan con contrastes ortogonales?
   Pista: busca «contr.helmert contr.poly orthogonal».

## Para saber más

### Para saber más

- [Generalized inverse](https://en.wikipedia.org/wiki/Generalized_inverse) · tipos de inversas generalizadas y sus propiedades, en inglés
- [Moore–Penrose inverse](https://en.wikipedia.org/wiki/Moore%E2%80%93Penrose_inverse) · la pseudoinversa y la solución de norma mínima, en inglés
- [Contrast (statistics)](https://en.wikipedia.org/wiki/Contrast_%28statistics%29) · contrastes y contrastes ortogonales, en inglés
- [Scheffé's method](https://en.wikipedia.org/wiki/Scheff%C3%A9%27s_method) · intervalos simultáneos para todos los contrastes, en inglés
- [numpy.linalg.pinv](https://numpy.org/doc/stable/reference/generated/numpy.linalg.pinv.html) · la pseudoinversa en NumPy, en inglés
- [Contrasts en statsmodels](https://www.statsmodels.org/stable/contrasts.html) · codificaciones de tratamiento, suma, Helmert y polinomial, en inglés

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

---

# El diseño en cuadrados latinos y sus generalizaciones

*Los hornos de la panadería no calientan igual y, además, cada día la humedad cambia. Bloquear solo por horno deja el día en el error; bloquear por horno y por día con un diseño en bloques pediría 16 bloques. El cuadrado latino lo resuelve con 16 panes: cuatro recetas en una cuadrícula de días por hornos, donde cada receta aparece una vez en cada fila y una vez en cada columna. Este capítulo lo construye con aritmética modular, cuenta cuántos hay, lo aleatoriza, lo analiza con tres sumas de cuadrados que se demuestran perpendiculares, estima una observación perdida y llega a los cuadrados ortogonales y grecolatinos: los que existen para todo orden salvo 2 y 6, como no supo Euler con sus 36 oficiales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) quitó del error la variación de los hornos. Pero la masa también leuda distinto un día húmedo que uno seco. Este capítulo bloquea horno y día a la vez, con el mínimo de panes. Usa el modelo de rango incompleto y las funciones estimables del [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html), la F del [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html), el teorema de Cochran de [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/03-normal-en-rn-y-cochran.html) y la aritmética módulo $p$ de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html).

## Descripción y condiciones para su uso: horno y día a la vez

> **Imagínalo así.** Un sudoku de 4 × 4 sin las cajas: en cada fila y cada columna van los números del 1 al 4, sin repetir. Si las filas son los días, las columnas los hornos y los números las recetas, cada receta pasa una vez por cada horno y una vez por cada día: si el horno 1 calienta de más o el martes fue húmedo, todas las recetas lo sufren una vez, y al compararlas se cancela.

**Observación 5.1** (La panadería). La panadería del curso tiene cuatro hornos (el 1 calienta más, el 4 menos) y quiere el pan más alto. En este capítulo compara **cuatro recetas**: las harinas panadera, de fuerza e integral y una cuarta, la **mezcla**. Hornea durante cuatro días, un pan por horno y por día: 16 panes. Los datos son ficticios; los genera `panaderia.py` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html) con semilla 2026 (`cargar("latino")`). La altura del pan, en centímetros:

| día | horno 1 | horno 2 | horno 3 | horno 4 |
|---|---|---|---|---|
| 1 | mezcla 12,11 | panadera 10,61 | fuerza 10,79 | integral 8,52 |
| 2 | fuerza 12,13 | integral 9,72 | mezcla 9,65 | panadera 8,58 |
| 3 | panadera 11,57 | fuerza 11,35 | integral 8,72 | mezcla 9,08 |
| 4 | integral 10,76 | mezcla 10,26 | panadera 8,69 | fuerza 9,26 |

**Definición 5.2** (cuadrado latino). Un **cuadrado latino** (*Latin square*) de orden $p$ es una matriz de $p\times p$ con entradas en un conjunto de $p$ símbolos tal que cada símbolo aparece exactamente una vez en cada fila y exactamente una vez en cada columna.

El nombre viene de Euler, que usaba letras latinas. La matriz de recetas de la tabla es un cuadrado latino de orden 4. Un contraejemplo: con filas ABCD, BADC, CDAB y DCAB, la columna 3 tiene dos A y deja de serlo.

**Definición 5.3** (diseño en cuadrado latino). Un **diseño en cuadrado latino** (*Latin square design*) asigna $p$ tratamientos a $p^2$ unidades clasificadas por dos factores de bloqueo de $p$ niveles cada uno, las **filas** y las **columnas**, según un cuadrado latino elegido al azar: la unidad de la fila $i$ y la columna $k$ recibe el tratamiento que está en esa celda.

Cuándo conviene:

- Hay **dos fuentes de variación cruzadas**: cualquier día se puede usar cualquier horno. En el campo, la fertilidad que cambia en dos direcciones; en un laboratorio, el analista y el aparato.
- Las dos tienen **tantos niveles como tratamientos**: cuatro recetas, cuatro días y cuatro hornos.
- Ni el día ni el horno **interactúan** con el tratamiento: el horno 1 suma lo mismo a todas las recetas.
- El orden es moderado: con $p=3$ el error tiene 2 grados de libertad y con $p$ mayor que 8 cuesta hallar tantos días y hornos.

*Diagrama: **Qué diseño elegir según las fuentes de variación.** Un árbol de decisión que empieza en «¿qué varía además de la receta?». Si las unidades son parecidas, completamente aleatorizado ([cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html)). Si no caben todas las recetas en un grupo, bloques incompletos ([cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html)). Si caben, se cuentan las fuentes cruzadas: una (el horno), bloques completos; dos (horno y día), cuadrado latino, resaltado; tres (más el panadero), grecolatino. Abajo, la condición del latino: $p\times p$ y sin interacción con la receta.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-1))

*Diagrama: **El cuadrado latino de la panadería.** Cuatro filas (días) por cuatro columnas (hornos, con su color). Cada celda tiene el color de su receta (panadera azul, fuerza verde, integral roja, mezcla violeta) y la altura del pan. A la derecha, la media de cada día; abajo, la de cada horno: 11,64; 10,49; 9,46 y 8,86 cm. Se ve a simple vista que el horno pesa más que la receta, y que cada color aparece una vez por fila y por columna.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-2))

> **Laboratorio interactivo: Arma un cuadrado latino de 4 × 4 arrastrando letras: el laboratorio marca las repeticiones en filas y columnas**
>
> Arrastra las recetas (o toca una y luego la celda) para llenar la cuadrícula de días por hornos. Si activas «Marcar repeticiones», el laboratorio pinta en rojo cada celda que repite su receta en la fila o en la columna; si no, arma primero y pulsa «Comprobar». La lectura cuenta celdas llenas, repeticiones y, si el cuadrado está completo y es latino, dice si es el cíclico, si es reducido y en qué clase de las dos de orden 4 cae.
>
> Arrastra una receta a una celda, o tócala y luego toca la celda. La goma borra. Filas: días; columnas: hornos.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-lab-1

## Construcción y propiedades combinatorias de los cuadrados latinos

Siempre hay al menos un cuadrado latino de cada orden, y la aritmética módulo $n$ lo da.

**Proposición 5.4** (el cuadrado cíclico). Para todo $n\ge1$, la matriz $L(i,j)=(i+j)\bmod n$, con $i,j\in\{0,\dots,n-1\}$, es un cuadrado latino de orden $n$.

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-ciclico).** Fija la fila $i$. Si $L(i,j)=L(i,j')$, entonces $i+j\equiv i+j'\pmod n$, y restando $i$, $j\equiv j'$; como $0\le j,j'<n$, $j=j'$. Así, los $n$ valores de la fila son distintos y, al ser $n$ valores en un conjunto de $n$ símbolos, aparecen todos una vez. El mismo argumento, restando $j$, vale para cada columna. $\blacksquare$

∎

Cada fila del cíclico es la anterior corrida un lugar. Para contar todos los cuadrados conviene fijar una forma normal.

**Definición 5.5** (cuadrado reducido). Con los símbolos ordenados, un cuadrado latino es **reducido** (o estándar, *reduced* o *standard*) si su primera fila y su primera columna están en el orden natural.

**Proposición 5.6** (cuántos cuadrados hay). Si $R(n)$ es el número de cuadrados reducidos de orden $n$, el número total de cuadrados latinos de orden $n$ es

$$
L(n)=n!\,(n-1)!\,R(n).\tag{5.1}
$$

La idea: todo cuadrado se lleva a uno reducido de una sola manera, ordenando primero las columnas y luego las filas.

**Demostración · [Proposición 5.6](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-conteo).** Sea $S$ un cuadrado de orden $n$. Hay una única permutación $\pi$ de las columnas que deja su primera fila en orden natural; después, la primera columna empieza con el primer símbolo y hay una única permutación $\sigma$ de las filas $2,\dots,n$ que la ordena sin tocar la primera fila. Permutar no crea repeticiones ([Proposición 5.7](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-permutar)), así que el resultado $R_S$ es reducido. La función $S\mapsto(R_S,\pi,\sigma)$ es una biyección entre los cuadrados de orden $n$ y las ternas (reducido, permutación de $n$ columnas, permutación de $n-1$ filas): su inversa aplica $\sigma^{-1}$ y luego $\pi^{-1}$ a cualquier reducido, y da un cuadrado latino cuya terna es la original por la unicidad de $\pi$ y $\sigma$. Contando ternas, $L(n)=R(n)\cdot n!\cdot(n-1)!$. $\blacksquare$

∎

Con $n=4$ hay 4 reducidos y $4!\cdot3!\cdot4=576$ cuadrados; con $n=5$, 56 y 161 280. No hay fórmula cerrada para $R(n)$: se cuentan por computadora ([Matemáticas discretas, cap. 2](https://aaramirez.github.io/matematicas-discretas/02-conteo.html) tiene el conteo de permutaciones).

*Diagrama: **Construcción y conteo.** A la izquierda, el cíclico $i+j$ módulo 4, con flechas que muestran cada fila corrida un lugar. Al centro, los cuatro cuadrados reducidos de orden 4, uno con la tabla del grupo de Klein y tres con la estructura cíclica. A la derecha, la tabla de reducidos y totales de orden 2 a 6 y la fórmula $n!(n-1)!R(n)$. Abajo, la nota: los 9408 reducidos de orden 6 son los casos que hubo que revisar para resolver el problema de Euler.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-4))

Tres de los reducidos de orden 4 tienen la estructura de la suma módulo 4; el cuarto es la tabla del **grupo de Klein** (suma de pares de bits sin acarreo), y ninguna permutación de filas, columnas y símbolos lo lleva a los otros: hay dos **clases de isotopía** (*isotopy classes*). La tabla de todo grupo finito es un cuadrado latino ([Álgebra, cap. 1](https://aaramirez.github.io/mate-algebra/01-grupos.html)).

## Aleatorización: permutar filas, columnas y símbolos

El cuadrado no se elige a mano. El cíclico pone la misma receta en toda la diagonal: si algo creciera a lo largo de esa diagonal, esa receta quedaría favorecida sin que nadie lo notara. Aleatorizar protege contra lo que no se conoce, como en el [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html).

**Proposición 5.7** (permutar conserva lo latino). Si $S$ es un cuadrado latino, también lo son el que resulta de permutar sus filas, el de permutar sus columnas y el de aplicar una biyección a sus símbolos.

**Demostración · [Proposición 5.7](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-permutar).** Permutar las filas cambia el orden de las filas pero no su contenido: cada fila sigue teniendo los $p$ símbolos una vez; cada columna sigue teniendo las mismas entradas en otro orden, de nuevo todos los símbolos una vez. Lo mismo, cambiando los papeles, al permutar columnas. Una biyección $\phi$ de los símbolos manda $p$ símbolos distintos de una fila a $p$ símbolos distintos, y lo mismo en cada columna. $\blacksquare$

∎

La receta clásica, con las tablas de cuadrados de las *Statistical Tables* de Fisher y Yates (1938), es tomar un cuadrado y permutar al azar sus filas, sus columnas y los símbolos. Pero desde un solo cuadrado no se alcanzan todos: desde el cíclico de orden 4 se llega a 432 de los 576. La biyección de [Proposición 5.6](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-conteo) da la manera correcta.

**Corolario 5.8** (un cuadrado al azar, con todos igual de probables). Si se eligen al azar, independientes y uniformes, un cuadrado reducido, una permutación de las $p$ columnas y otra de las filas $2,\dots,p$, el cuadrado resultante es uniforme entre los $L(p)$ de orden $p$, y sigue siéndolo si además se permutan los símbolos al azar.

**Demostración · [Corolario 5.8](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-uniforme).** Por la biyección de [Proposición 5.6](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-conteo), cada cuadrado corresponde a una sola terna (reducido, $\pi$, $\sigma$), y la terna es uniforme entre las $R(p)\,p!\,(p-1)!$. Si $U$ es uniforme y $\phi$ permuta los símbolos, $\phi(U)$ es uniforme porque $\phi$ es una biyección del conjunto de cuadrados; promediando sobre $\phi$ independiente de $U$, también. $\blacksquare$

∎

En la práctica, la diferencia entre 432 y 576 casi nunca importa: permutar filas y columnas ya rompe la asociación con cualquier patrón. `panaderia.py` hace la receta simple con semilla 2026: el azar dio las filas en el orden 4, 2, 1, 3 y dejó columnas y símbolos como estaban (0 panadera, 1 fuerza, 2 integral, 3 mezcla). Que una permutación salga igual a la identidad tiene probabilidad $1/24$; prohibirlo sesgaría el sorteo.

*Diagrama: **De cíclico a cuadrado de la panadería.** Cuatro cuadrículas de izquierda a derecha unidas por flechas: el cíclico con símbolos 0 a 3; el mismo con las filas en el orden 4, 2, 1, 3; las columnas, que el azar dejó en su orden; y los símbolos convertidos en recetas, coloreadas (0 panadera, 1 fuerza, 2 integral, 3 mezcla). Abajo, la nota: permutar nunca crea repeticiones, y desde el cíclico se alcanzan 432 de los 576 cuadrados de orden 4.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-5))

> **Laboratorio interactivo: Aleatoriza un cuadrado latino: permuta filas, columnas y letras con la animación y mira que sigue siendo latino**
>
> Pulsa «Permutar filas», «Permutar columnas» o «Permutar letras» y mira moverse las celdas; «Las tres» hace la receta completa. Todas las permutaciones salen de un generador con semilla 2026 y «Otra semilla» cambia la tanda. La lectura dice qué permutación se aplicó, comprueba que el cuadrado sigue siendo latino y cuenta cuántos cuadrados distintos llevas, con una barra que los compara con los 432 que se alcanzan desde el cíclico y los 576 que hay. «Partir del de Klein» cambia el cuadrado de partida: mira qué pasa con el contador.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-lab-3

*Diagrama: **El cuadrado latino de la panadería, de principio a fin.** Seis pasos en columna, cada uno con su detalle a la derecha. Planear: 4 recetas, 4 días, 4 hornos, 16 panes, sin interacción con la receta. Aleatorizar: permutar filas, columnas y símbolos con una semilla anotada. Correr: cada día, cada receta en su horno, midiendo sin saber la receta si se puede. Analizar: ANOVA con día, horno y receta, F con 3 y 6 grados de libertad, Tukey con el CME del cuadrado. Verificar supuestos: residuos contra ajustados, gráfico normal, residuos por fila y columna. Decidir: la de fuerza es la más alta y la eficiencia frente al completamente aleatorizado es 44,7.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-3))

## Análisis confirmatorio: estimación y pruebas

En la notación del curso, la fila es $i$, el tratamiento $j$ y la columna $k$, todos de 1 a $p$. Solo hay $p^2$ observaciones: en la celda $(i,k)$ está el tratamiento $j=L(i,k)$ que dice el cuadrado, así que la terna $(i,j,k)$ queda determinada por dos de sus índices.

**Definición 5.9** (modelo del cuadrado latino)

$$
y_{ijk}=\mu+\alpha_i+\tau_j+\beta_k+\varepsilon_{ijk},\qquad \varepsilon_{ijk}\sim N(0,\sigma^2)\ \text{independientes},\tag{5.2}
$$

para las $p^2$ ternas del cuadrado, con $\alpha_i$ el efecto de la fila (el día), $\tau_j$ el del tratamiento (la receta) y $\beta_k$ el de la columna (el horno).

Tiene $1+3p$ parámetros y rango $1+3(p-1)$, porque las indicadoras de cada factor suman la columna de unos. Por el [cap. 2](https://aaramirez.github.io/mate-diseno-de-experimentos/02-modelo-de-rango-incompleto.html), lo estimable son los contrastes dentro de cada factor; con las restricciones $\sum\alpha_i=\sum\tau_j=\sum\beta_k=0$, que no cambian lo estimable, los estimadores son las medias marginales menos la media general: $\hat\mu=\bar y_{\cdot\cdot\cdot}$, $\hat\alpha_i=\bar y_{i\cdot\cdot}-\bar y_{\cdot\cdot\cdot}$, $\hat\tau_j=\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot\cdot}$ y $\hat\beta_k=\bar y_{\cdot\cdot k}-\bar y_{\cdot\cdot\cdot}$. Cada media marginal promedia $p$ observaciones.

La pieza clave es que las tres clasificaciones son **ortogonales**: lo que una fila suma o resta se reparte por igual entre todos los tratamientos.

**Teorema 5.10** (la descomposición del cuadrado latino). En [(5.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-modelo), la suma de cuadrados total se parte en

$$
\text{SCT}=\text{SC}_{\text{fila}}+\text{SC}_{\text{trat}}+\text{SC}_{\text{col}}+\text{SCE},\tag{5.3}
$$

con $\text{SC}_{\text{trat}}=p\sum_j(\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot\cdot})^2$, y análogas para filas y columnas, con $p-1$ grados de libertad cada una, y $\text{SCE}=\sum(y_{ijk}-\bar y_{i\cdot\cdot}-\bar y_{\cdot j\cdot}-\bar y_{\cdot\cdot k}+2\bar y_{\cdot\cdot\cdot})^2$ con $(p-1)(p-2)$. Las cuatro, divididas por $\sigma^2$, son independientes; $\text{SCE}/\sigma^2\sim\chi^2_{(p-1)(p-2)}$,

$$
E\,\text{CM}_{\text{trat}}=\sigma^2+\frac{p\sum_j\tau_j^2}{p-1},\tag{5.4}
$$

y bajo $H_0:\tau_1=\dots=\tau_p$, $F=\text{CM}_{\text{trat}}/\text{CME}\sim F_{p-1,(p-1)(p-2)}$.

La idea: las indicadoras centradas de filas, tratamientos y columnas generan tres subespacios perpendiculares entre sí y a la constante, porque cada par de factores está balanceado; las sumas de cuadrados son las normas de las proyecciones sobre ellos y Cochran hace el resto.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-anova).** Mira el vector $y\in\mathbb R^{p^2}$, con una coordenada por celda. Sea $W_F$ el conjunto de vectores de la forma $(a_i)$ (el valor depende solo de la fila) con $\sum_ia_i=0$; $W_T$ y $W_C$ se definen igual con el tratamiento y la columna, y $V_0=\operatorname{span}(\mathbf 1)$. Cada uno de $W_F,W_T,W_C$ tiene dimensión $p-1$.

**Perpendicularidad.** Sean $a\in W_F$ y $t\in W_T$. En la fila $i$ aparecen todos los tratamientos una vez, así que

$$
\langle a,t\rangle=\sum_i\sum_k a_i\,t_{L(i,k)}=\sum_ia_i\sum_jt_j=0.
$$

El mismo argumento, con «en cada columna aparecen todos los tratamientos una vez» y «cada fila cruza cada columna una vez», da $W_T\perp W_C$ y $W_F\perp W_C$. Además cada $W$ es perpendicular a $\mathbf 1$ porque sus coordenadas suman $p\sum a_i=0$. El espacio columna de la matriz de diseño es $V_0\oplus W_F\oplus W_T\oplus W_C$, de dimensión $1+3(p-1)$.

**Proyecciones.** Proyectar $y$ sobre las funciones de la fila da las medias de fila; restando la proyección sobre $\mathbf 1$ queda $P_{W_F}y=(\bar y_{i\cdot\cdot}-\bar y_{\cdot\cdot\cdot})$, de norma al cuadrado $\text{SC}_{\text{fila}}$, y lo mismo con tratamientos y columnas. Como los subespacios son perpendiculares, la proyección sobre su suma es la suma de las proyecciones: el ajustado es $\bar y_{\cdot\cdot\cdot}+\hat\alpha_i+\hat\tau_j+\hat\beta_k$ y Pitágoras da [(5.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-sc). El residuo vive en el complemento, de dimensión $p^2-1-3(p-1)=(p-1)(p-2)$.

**Distribución.** La media $E\,y$ está en $V_0\oplus W_F\oplus W_T\oplus W_C$, así que $P_{W^\perp}y=P_{W^\perp}\varepsilon$ y, por el teorema de Cochran ([Modelos lineales, cap. 3](https://aaramirez.github.io/mate-modelos-lineales/03-normal-en-rn-y-cochran.html)), las normas al cuadrado de las proyecciones de $\varepsilon$ sobre subespacios perpendiculares, divididas por $\sigma^2$, son χ² independientes con las dimensiones como grados de libertad. Para el tratamiento, $P_{W_T}y=P_{W_T}Ey+P_{W_T}\varepsilon$, y $P_{W_T}Ey$ es el vector $(\tau_j-\bar\tau)$, que con la restricción vale $(\tau_j)$ y tiene norma al cuadrado $p\sum\tau_j^2$ (cada tratamiento ocupa $p$ celdas). Como $E\|P_{W_T}\varepsilon\|^2=(p-1)\sigma^2$ y el término cruzado tiene media cero, $E\,\text{SC}_{\text{trat}}=p\sum\tau_j^2+(p-1)\sigma^2$, que dividido entre $p-1$ es [(5.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-ecm). Bajo $H_0$, $P_{W_T}y=P_{W_T}\varepsilon$ y el cociente de las dos χ² independientes divididas por sus grados de libertad es $F_{p-1,(p-1)(p-2)}$ ([Probabilidad, cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html)). $\blacksquare$

∎

*Diagrama: **Por qué el error tiene $(p-1)(p-2)$ grados de libertad.** Una barra de 16 unidades partida en la media (1), los días (3), los hornos (3), las recetas (3) y el error (6). Debajo, la cuenta $p^2-1-3(p-1)=(p-1)(p-2)$ y tres cajas con los tres balances que dan la perpendicularidad: cada día cruza cada horno una vez, cada receta aparece una vez por día y una vez por horno. Al pie: con $p=3$ quedan 2 grados de libertad y con $p=2$, ninguno.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-7))

Con [(5.4)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-ecm), el parámetro de no centralidad de la F es $\lambda=p\sum\tau_j^2/\sigma^2$, el mismo del diseño de un factor del [cap. 3](https://aaramirez.github.io/mate-diseno-de-experimentos/03-completamente-aleatorizado.html) con $p$ réplicas: lo que cambia es el $\sigma^2$, que ya no lleva la variación de días ni de hornos. La diferencia de dos tratamientos se estima con $\hat\tau_j-\hat\tau_{j'}=\bar y_{\cdot j\cdot}-\bar y_{\cdot j'\cdot}$, de varianza $2\sigma^2/p$.

**Ejemplo 5.11** (la ANOVA de la panadería)

| Fuente | gl | SC | CM | F | p |
|---|---|---|---|---|---|
| Días | 3 | 1,2242 | 0,4081 | 14,13 | 0,0040 |
| Hornos | 3 | 17,8837 | 5,9612 | 206,4 | $<10^{-5}$ |
| Recetas | 3 | 4,5904 | 1,5301 | 52,99 | 0,0001 |
| Error | 6 | 0,1733 | 0,0289 |  |  |
| Total | 15 | 23,8716 |  |  |  |

Medias: fuerza $10{,}8825$, mezcla $10{,}275$, panadera $9{,}8625$ e integral $9{,}43$. El error estándar de una diferencia es $\sqrt{2\cdot0{,}028875/4}=0{,}120$ cm. Con el método de Tukey ([Modelos lineales, cap. 6](https://aaramirez.github.io/mate-modelos-lineales/06-comparaciones-multiples.html)) y el CME del cuadrado, la diferencia honestamente significativa al 5 % es $q_{4,6;0{,}05}\sqrt{\text{CME}/p}=4{,}896\cdot0{,}085=0{,}416$ cm: todas las parejas difieren salvo mezcla contra panadera ($0{,}4125$, $p=0{,}052$). La de fuerza es la más alta.

*Diagrama: **La tabla ANOVA como barras.** Arriba, la suma de cuadrados total, 23,87 con 15 grados de libertad, partida en tramos proporcionales: hornos 17,88, recetas 4,59, días 1,22 y error 0,17. Abajo, los cuatro cuadrados medios en escala logarítmica: hornos 5,96, recetas 1,53, días 0,41 y error 0,0289. Al pie, las tres F con 3 y 6 grados de libertad: recetas 52,99, días 14,13 y hornos 206,4.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-6))

¿Cuánto ganó la panadería? Sin bloquear nada, la F de recetas con los mismos 16 panes es $0{,}95$ ($p=0{,}45$); bloqueando solo por horno, $9{,}86$. La **eficiencia relativa** del [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) se adapta así: un diseño completamente aleatorizado habría juntado en su error los días, los hornos y el error, con cuadrado medio estimado

$$
\hat\sigma^2_{\text{DCA}}=\frac{\text{CM}_{\text{fila}}+\text{CM}_{\text{col}}+(p-1)\,\text{CME}}{p+1}=\frac{0{,}4081+5{,}9612+3\cdot0{,}0289}{5}=1{,}291,
$$

(se suman las sumas de cuadrados de filas, columnas, error y tratamientos, estos con su esperanza bajo $H_0$, y se divide entre $p^2-1$). La eficiencia es $1{,}291/0{,}0289=44{,}7$: cada pan del cuadrado valió por casi 45. Frente a bloques solo por horno, la cuenta es $(\text{CM}_{\text{fila}}+(p-1)\text{CME})/(p\,\text{CME})=4{,}28$.

El precio es la aditividad: si la integral sufriera más en el horno frío, esa interacción no tiene fila en la tabla y se mezcla con el error y con la receta. Antes de creerle a la F se miran los residuos por fila y columna ([Modelos lineales, cap. 7](https://aaramirez.github.io/mate-modelos-lineales/07-diagnostico.html)); la prueba de Tukey del [cap. 4](https://aaramirez.github.io/mate-diseno-de-experimentos/04-bloques-completos-al-azar.html) se adapta al cuadrado.

## Estimación de observaciones perdidas

Supón que el primer día se cae la bandeja del horno 1 y se pierde el pan de mezcla. El cuadrado deja de ser balanceado y la tabla del teorema ya no vale tal cual. La solución clásica, de Yates (1933), es rellenar la celda con el valor que **menos** desajusta el modelo.

**Teorema 5.12** (la observación perdida en un cuadrado latino). Si falta la observación de la fila $i$, la columna $k$ y el tratamiento $j$, y $R$, $C$ y $T$ son los totales observados de esa fila, esa columna y ese tratamiento y $G$ el total general observado, el valor $x$ que minimiza la SCE del cuadrado completado es

$$
\hat x=\frac{p\,(R+C+T)-2G}{(p-1)(p-2)}.\tag{5.5}
$$

Con él, la SCE es la de mínimos cuadrados con los $p^2-1$ datos, con $(p-1)(p-2)-1$ grados de libertad.

La idea: la SCE es una parábola en $x$; se deriva y se iguala a cero. Y como el valor que minimiza queda exactamente sobre el ajuste, no aporta residuo.

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-perdida).** Por [(5.3)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-sc), con los totales $Y_{i\cdot\cdot}$, $Y_{\cdot j\cdot}$ y $Y_{\cdot\cdot k}$ y el total general $Y$ del cuadrado completo,

$$
\text{SCE}=\sum y^2-\frac1p\sum_iY_{i\cdot\cdot}^2-\frac1p\sum_jY_{\cdot j\cdot}^2-\frac1p\sum_kY_{\cdot\cdot k}^2+\frac{2Y^2}{p^2},
$$

porque $\text{SC}_{\text{fila}}=\frac1p\sum Y_{i\cdot\cdot}^2-Y^2/p^2$ y análogas, y $\text{SCT}=\sum y^2-Y^2/p^2$. Con el valor $x$ en la celda, solo dependen de $x$ los términos con $x^2$, $(R+x)^2$, $(C+x)^2$, $(T+x)^2$ y $(G+x)^2$. Derivando,

$$
\frac{d\,\text{SCE}}{dx}=2x-\frac2p(R+x)-\frac2p(C+x)-\frac2p(T+x)+\frac4{p^2}(G+x).
$$

Igualar a cero y multiplicar por $p^2/2$ da $x\,(p^2-3p+2)=p(R+C+T)-2G$, y $p^2-3p+2=(p-1)(p-2)>0$ para $p\ge3$. El coeficiente de $x^2$ en SCE es $1-3/p+2/p^2=(p-1)(p-2)/p^2>0$, así que es un mínimo.

Para cada $x$, $\text{SCE}(x)=\min_\theta\|y(x)-X\theta\|^2$, donde $y(x)$ es el vector completado. Entonces $\min_x\text{SCE}(x)=\min_\theta\min_x\|y(x)-X\theta\|^2$, y para $\theta$ fijo el mínimo en $x$ se alcanza con $x$ igual al ajustado $(X\theta)_{\text{celda}}$, que anula ese sumando. Queda $\min_\theta\sum_{\text{observadas}}(y-X\theta)^2$, la SCE con los $p^2-1$ datos, con un grado de libertad menos. $\blacksquare$

∎

**Ejemplo 5.13** (el pan de mezcla del día 1). Sin el pan del día 1 en el horno 1 (mezcla, 12,11 cm): el día 1 suma $R=29{,}92$, el horno 1 $C=34{,}46$, la mezcla $T=28{,}99$ y los 15 panes $G=149{,}69$. Entonces

$$
\hat x=\frac{4\,(29{,}92+34{,}46+28{,}99)-2\cdot149{,}69}{3\cdot2}=\frac{373{,}48-299{,}38}{6}=12{,}35.
$$

El real era 12,11. Con el cuadrado rellenado, la SCE es $0{,}1516$ y el error tiene 5 grados de libertad; la F de recetas sale $51{,}43$. La prueba exacta, que compara el modelo con y sin recetas sobre los 15 datos, da $F=50{,}58$ ($p=0{,}0004$).

La F con el valor rellenado sale un poco **inflada**: la SCE es correcta, pero la de tratamientos se calcula como si la tabla estuviera completa. Lo directo es comparar el modelo completo con el reducido sobre los datos que hay, como en [Modelos lineales, cap. 5](https://aaramirez.github.io/mate-modelos-lineales/05-hipotesis-lineal-general.html); con varias faltantes, igual.

*Diagrama: **Qué hacer si falta una observación.** Un flujo de arriba abajo. «Falta el pan del día $i$, horno $k$». ¿La falta depende de la receta (por ejemplo, la masa integral se pega y se rompe)? Si sí, no se estima: es un resultado y se informa. Si no, se estima con [(5.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-perdida), se analiza con el error de $(p-1)(p-2)-1$ grados de libertad y la F queda algo inflada, o se usa la exacta del modelo completo contra el reducido. Al costado: si faltan varias, ajustar el modelo a lo que hay. Al pie, el ejemplo: estimado 12,35, F 51,43 aproximada y 50,58 exacta.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-8))

La primera pregunta del diagrama es la importante: si la mezcla se derrumba en el horno caliente, el pan perdido dice algo de la mezcla, y rellenarlo borra justo lo que había que ver.

## Cuadrados latinos ortogonales y grecolatinos (y el problema de los 36 oficiales de Euler)

La panadería tiene cuatro panaderos que amasan distinto. Para bloquear también por panadero sin más panes, hace falta un segundo cuadrado, el de panaderos, en el que cada receta caiga una vez con cada panadero.

**Definición 5.14** (cuadrados ortogonales y grecolatinos). Dos cuadrados latinos $L_1$ y $L_2$ de orden $n$ son **ortogonales** (*orthogonal*) si, al superponerlos, cada uno de los $n^2$ pares ordenados de símbolos $(L_1(i,j),L_2(i,j))$ aparece exactamente una vez. Un conjunto de cuadrados es **mutuamente ortogonal** (*mutually orthogonal Latin squares*, MOLS) si lo son de dos en dos. Dos cuadrados ortogonales superpuestos, con letras latinas y griegas, forman un **cuadrado grecolatino** (*Graeco-Latin square*).

El **diseño grecolatino** agrega al modelo [(5.2)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-modelo) un cuarto factor, $y=\mu+\alpha_i+\tau_j+\beta_k+\gamma_l+\varepsilon$, con $p-1$ grados de libertad propios: al error le quedan $(p-1)(p-3)$, que con $p=4$ son solo 3. La demostración del [Teorema 5.10](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-anova) vale palabra por palabra, porque la ortogonalidad de los cuadrados es exactamente el balance entre el factor griego y el latino. Un contraejemplo de orden 4: el cíclico $i+j$ y $i+3j$ módulo 4 son latinos los dos, pero no ortogonales: en la celda $(0,0)$ y en la $(2,2)$ los dos dan $(0,0)$.

Para órdenes primos hay una construcción explícita.

**Teorema 5.15** (cuadrados ortogonales módulo un primo). Sea $p$ primo y, para $k\in\{1,\dots,p-1\}$, $L_k(i,j)=(i+kj)\bmod p$ con $i,j\in\{0,\dots,p-1\}$. Entonces cada $L_k$ es un cuadrado latino y, si $k\ne m$, $L_k$ y $L_m$ son ortogonales. Hay así $p-1$ cuadrados latinos mutuamente ortogonales de orden $p$. Lo mismo vale para un orden $q=p^n$, potencia de primo, reemplazando la aritmética módulo $p$ por la del cuerpo finito de $q$ elementos.

La idea: lo único que se usa es que cada número no nulo tiene inverso. Con eso, las ecuaciones lineales que definen «la misma entrada dos veces» tienen solución única.

**Demostración · [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp).** Como $p$ es primo, todo $c\not\equiv0$ tiene inverso módulo $p$ ([Matemáticas discretas, cap. 13](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html)).

**Latino.** En la fila $i$, si $i+kj\equiv i+kj'$, entonces $k(j-j')\equiv0$, y multiplicando por $k^{-1}$, $j\equiv j'$: los valores de la fila son distintos. En la columna $j$, si $i+kj\equiv i'+kj$, entonces $i\equiv i'$. Cada fila y cada columna tienen $p$ valores distintos de $p$ posibles: todos, una vez.

**Ortogonales.** Fija un par $(a,b)$ y busca las celdas con $L_k(i,j)=a$ y $L_m(i,j)=b$:

$$
i+kj\equiv a,\qquad i+mj\equiv b\pmod p.
$$

Restando, $(k-m)j\equiv a-b$, y como $k\ne m$ son distintos módulo $p$, $k-m$ tiene inverso: $j\equiv(k-m)^{-1}(a-b)$, único, y luego $i\equiv a-kj$, único. Cada par aparece exactamente una vez.

**Potencias de primo.** Todo el argumento usa solo que los elementos no nulos tienen inverso para la multiplicación y las reglas de la suma y el producto: vale en cualquier cuerpo. El cuerpo finito $\mathrm{GF}(q)$ tiene $q$ elementos ([Álgebra, cap. 12](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html)); se numeran sus elementos de $0$ a $q-1$ y se toma $L_k(i,j)=i+k\cdot j$ en el cuerpo, con $k$ recorriendo los $q-1$ elementos no nulos. $\blacksquare$

∎

Con $q=4$ no sirve la aritmética módulo 4: el 2 no tiene inverso, y $i+2j$ ni siquiera es latino (en la fila 0, $j=0$ y $j=2$ dan lo mismo). El cuerpo de cuatro elementos es $\{0,1,x,x+1\}$ con $x^2=x+1$, donde la suma es el «o exclusivo» de dos bits y el producto se reduce con esa regla. Sus tres elementos no nulos dan los tres cuadrados mutuamente ortogonales de orden 4.

*Diagrama: **Un grecolatino de orden 4 con el cuerpo de cuatro elementos.** Tres cuadrículas: a la izquierda, $L_1=i+j$ con las recetas A a D coloreadas; al centro, $L_2=i+x\cdot j$ con los panaderos α a δ; a la derecha, los dos superpuestos, con las 16 parejas Aα, …, Dδ, cada una una vez. Abajo, el cuerpo $\{0,1,x,x+1\}$ con $x^2=x+1$, por qué falla el módulo 4 y el tercer cuadrado, $i+(x+1)j$, que completa los $n-1=3$ ortogonales.* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-9))

> **Laboratorio interactivo: Superpón dos cuadrados latinos y mira si son ortogonales: cada par de letras debe aparecer una sola vez**
>
> Elige el orden y los dos cuadrados: los de la forma $i+kj$ módulo $p$, los del cuerpo de cuatro elementos y el de la panadería. La cuadrícula muestra los dos superpuestos, letra latina y letra griega, y al lado una tabla de $n\times n$ cuenta cuántas veces sale cada pareja: si todas valen 1, son ortogonales. Toca una celda de la tabla para ver dónde cae esa pareja. La lectura dice si los dos son latinos, si son ortogonales y, si no, qué pareja se repite.
>
> Ortogonales = cada casilla de la tabla vale 1. Las letras griegas α, β, γ, δ, ε son los símbolos del segundo cuadrado; en la panadería serían los panaderos.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-lab-2

¿Hasta cuántos se puede llegar? El teorema dice que con $p$ primo hay $p-1$, y no se puede más.

**Teorema 5.16** (a lo sumo n − 1 cuadrados mutuamente ortogonales). Si $L_1,\dots,L_m$ son cuadrados latinos de orden $n\ge2$ mutuamente ortogonales, entonces $m\le n-1$.

La idea: se renombran los símbolos para que todos tengan la misma primera fila; entonces la celda debajo de la esquina obliga a usar un símbolo distinto en cada cuadrado, y no hay suficientes.

**Demostración · [Teorema 5.16](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-cota).** Renombrar los símbolos de un cuadrado no cambia que sea latino ([Proposición 5.7](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-permutar)) ni que sea ortogonal a otro: una biyección de los símbolos de $L_1$ manda pares distintos a pares distintos. Renombra los de cada $L_s$ para que su primera fila sea $0,1,\dots,n-1$. Mira la celda $(2,1)$, en la segunda fila y la primera columna. Su símbolo $c_s=L_s(2,1)$ no es 0, porque la primera columna de $L_s$ ya tiene un 0 en la fila 1. Si dos cuadrados distintos tuvieran $c_s=c_t=c$, el par $(c,c)$ aparecería en la celda $(2,1)$ y también en la celda $(1,c+1)$ de la primera fila, donde los dos valen $c$: dos veces, contra la ortogonalidad de $L_s$ y $L_t$. Así, los $c_s$ son $m$ símbolos distintos entre los $n-1$ no nulos, y $m\le n-1$. $\blacksquare$

∎

Un conjunto de $n-1$ cuadrados mutuamente ortogonales es **completo** y existe exactamente cuando existe un **plano proyectivo** (*projective plane*) de orden $n$, la estructura del [cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html). Con potencias de primo siempre existe; el orden 10 se descartó en 1989 con una búsqueda por computadora y el 12 sigue abierto.

> **Laboratorio interactivo: Busca un grecolatino de orden 2 y mira por qué es imposible; para 3, 4 y 5 el laboratorio lo construye con aritmética modular, y para 6 cuenta el problema de los 36 oficiales**
>
> Elige el orden y apuesta primero: «Creo que existe» o «Creo que no existe». Después pulsa «Revelar». Con 2, el laboratorio prueba los dos únicos cuadrados de orden 2 y muestra la pareja que se repite; con 3 y 5, construye $L_1$ y $L_2$ módulo $p$; con 4, con el cuerpo de cuatro elementos, y con 6 cuenta la historia: Euler, Tarry y los 9408 reducidos. La lectura lleva tu marcador de aciertos.
>
> Un grecolatino de orden n: dos cuadrados latinos superpuestos en los que cada pareja de letra latina y letra griega aparece una sola vez.
>
> Se usa en la página: https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-lab-4

Euler publicó en 1782 un trabajo sobre una «nueva especie de cuadrados mágicos» con el problema de los **36 oficiales**: seis regimientos, seis grados, un oficial de cada combinación; ¿se pueden formar en un cuadro de $6\times6$ sin repetir regimiento ni grado en ninguna fila ni columna? Es pedir un grecolatino de orden 6. Euler conjeturó que no existen para ningún orden $4k+2$. Para 6 tenía razón: Gaston Tarry lo demostró en 1900 revisando por clases todos los cuadrados de orden 6. Para los demás se equivocó.

**Teorema 5.17** (Bose, Shrikhande y Parker). Existe un cuadrado grecolatino de orden $n$ para todo $n\ge3$ salvo $n=6$. Para $n=2$ y $n=6$ no existe.

No se demuestra aquí. Las potencias de primo están en el [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp), y el producto de dos grecolatinos da uno del orden producto (ejercicio): eso cubre todo $n\not\equiv2\pmod4$. Para los órdenes $4k+2$, Bose y Shrikhande construyeron uno de orden 22, Parker uno de orden 10 con una computadora, y los tres anunciaron en 1959 la demostración para todo $n\ge10$ (el artículo salió en 1960). En 2022, un grupo de físicos resolvió una versión cuántica del problema de 6, con oficiales «entrelazados».

*Diagrama: **El problema de los 36 oficiales en el tiempo.** Arriba, la pregunta: 36 oficiales, 6 grados por 6 regimientos, en un cuadro de 6 × 6 sin repetir grado ni regimiento en filas ni columnas. Una línea de tiempo con cinco hitos: 1782, Euler plantea el problema y conjetura que no hay grecolatinos de orden $4k+2$; 1900, Tarry prueba que no hay de orden 6; 1938, Bose construye $n-1$ ortogonales con cuerpos finitos; 1959, Bose, Shrikhande y Parker muestran que hay para todo $n$ salvo 2 y 6; 2022, la versión cuántica. Al pie: Euler acertó en 2 y en 6 y se equivocó en 10, 14, 18…* ([ver el diagrama](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#05-diagrama-10))

### Práctica (en la terminal): Cuadrados latinos con aritmética modular y la ANOVA de la panadería

Vas a construir los cuadrados $(i+kj)\bmod n$ para varios órdenes, comprobar cuáles son latinos y cuáles mutuamente ortogonales, y analizar el cuadrado de la panadería. Trabaja en la carpeta `diseno-de-experimentos` del [cap. 1](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html), con el entorno activado:

```
# Windows
cd $HOME\diseno-de-experimentos
.venv\Scripts\activate

# macOS y Linux
cd ~/diseno-de-experimentos
source .venv/bin/activate
```

1. Guarda este programa como `cuadrados_latinos.py` dentro de `diseno-de-experimentos`.

```
"""Cuadrados latinos cíclicos y de la forma (i + k j) mod p: ¿son latinos?, ¿son ortogonales?
Al final, el análisis del cuadrado latino de la panadería.

Uso: python cuadrados_latinos.py   (en la carpeta diseno-de-experimentos, junto a panaderia.py)
"""
from itertools import combinations

import matplotlib.pyplot as plt
import numpy as np
import statsmodels.formula.api as smf
from scipy import stats
from statsmodels.stats.anova import anova_lm

from panaderia import cargar

def cuadrado(n, k):
    """L_k(i, j) = (i + k j) mod n."""
    i, j = np.indices((n, n))
    return (i + k * j) % n

def es_latino(L):
    n = len(L)
    filas = all(len(set(f)) == n for f in L)
    columnas = all(len(set(c)) == n for c in L.T)
    return filas and columnas

def ortogonales(L, M):
    """Cada par (L[i, j], M[i, j]) aparece una sola vez."""
    pares = set(zip(L.ravel(), M.ravel()))
    return len(pares) == L.size

for n in (4, 5, 6, 7):
    latinos = [k for k in range(1, n) if es_latino(cuadrado(n, k))]
    familia = [cuadrado(n, k) for k in latinos]
    orto = all(ortogonales(A, B) for A, B in combinations(familia, 2))
    print(f"n = {n}: k que dan latino = {latinos};"
          f" mutuamente ortogonales: {orto} ({len(latinos)} cuadrados)")

print("\nEl cíclico de orden 5 (k = 1) superpuesto con el de k = 2:")
L1, L2 = cuadrado(5, 1), cuadrado(5, 2)
for f1, f2 in zip(L1, L2):
    print("  ".join(f"{'ABCDE'[a]}{'abcde'[b]}" for a, b in zip(f1, f2)))

# El cuadrado latino de la panadería: días en filas, hornos en columnas
d = cargar("latino")
print("\n", d.pivot(index="dia", columns="horno", values="receta"))
m = smf.ols("altura ~ C(dia) + C(horno) + C(receta)", data=d).fit()
print(anova_lm(m).round(4))
print(d.groupby("receta")["altura"].mean().sort_values(ascending=False).round(4))

# Tukey con el error del cuadrado latino: (p - 1)(p - 2) = 6 gl
p, cme = 4, m.mse_resid
medias = d.groupby("receta")["altura"].mean()
for a, b in combinations(medias.index, 2):
    dif = medias[a] - medias[b]
    q = abs(dif) / np.sqrt(cme / p)
    print(f"{a:>8} - {b:<8} {dif:+.4f}  p Tukey = {stats.studentized_range.sf(q, p, m.df_resid):.4f}")

fig, ax = plt.subplots(figsize=(5, 4))
for r, g in d.groupby("receta"):
    ax.plot(g["horno"], g["altura"], "o-", label=r)
ax.set_xlabel("horno"); ax.set_ylabel("altura (cm)"); ax.set_xticks([1, 2, 3, 4]); ax.legend()
ax.set_title("Cada receta pasa una vez por cada horno")
plt.tight_layout()
plt.savefig("cuadrados_latinos.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python cuadrados_latinos.py
```

3. Cambia la lista `(4, 5, 6, 7)` por `(8, 9, 11, 13)` y vuelve a correrlo.

**Qué observar:** con $n=5$ y $n=7$ todos los $k$ dan cuadrados latinos mutuamente ortogonales: 4 y 6, la cota $n-1$ del [Teorema 5.16](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-cota). Con $n=4$ solo $k=1$ y $k=3$ dan latinos, y no ortogonales; con $n=6$, solo $k=1$ y $k=5$: módulo un compuesto la construcción falla. Las 25 parejas de orden 5 (Aa, Bc, Ce, …) son distintas. La ANOVA da recetas $F=52{,}99$, días $14{,}13$ y hornos $206{,}45$, y Tukey separa todas las parejas salvo mezcla contra panadera ($p=0{,}0517$). En la gráfica las cuatro líneas bajan juntas del horno 1 al 4.

## Ventajas y desventajas

**Ventajas.** Bloquea **dos fuentes de variación** con $p^2$ unidades, las mismas que pide un diseño en bloques de $p$ bloques que bloquea una sola: en la panadería, eficiencia 44,7 frente al diseño sin bloques. El análisis es tan simple como el de bloques, con sumas de cuadrados que no dependen del orden. Y se generaliza: el grecolatino bloquea tres fuentes.

**Desventajas.**

- **Pocos grados de libertad del error** con $p$ chico (6 con $p=4$). La solución es **replicar el cuadrado** con otros días y sumar los errores.
- Exige **tantos niveles** de fila y de columna como tratamientos. Con cuatro hornos y siete recetas no hay cuadrado: hay un **rectángulo de Youden**, incompleto por un lado y completo por el otro ([cap. 6](https://aaramirez.github.io/mate-diseno-de-experimentos/06-bloques-incompletos.html)).
- Supone **aditividad**: una interacción con la fila o la columna sesga la comparación sin poder verse.

> **En la práctica.** **Cuadrados latinos fuera de la panadería.** El cuadrado latino nació en los ensayos de campo de Rothamsted. En los **ensayos clínicos cruzados** (*crossover trials*) paciente y periodo son las filas y las columnas, y los **diseños de Williams** eligen el cuadrado para que el efecto que arrastra el tratamiento anterior no sesgue la comparación. En la simulación por computadora, el **hipercubo latino** (*Latin hypercube sampling*), de McKay, Beckman y Conover (1979), reparte puntos en muchas dimensiones con la idea de «una vez por fila y por columna»; está en `scipy.stats.qmc.LatinHypercube` y `pyDOE3.lhs` y elige corridas de simuladores e hiperparámetros. En R, `agricolae::design.lsd` y `design.graeco` generan el cuadrado aleatorizado y `aov` lo analiza; en Python, `statsmodels`. Y todo sudoku resuelto es un cuadrado latino de orden 9.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Escribe un cuadrado latino de orden 5 y comprueba que es latino. ¿Cuántos cuadrados latinos de orden 3 hay? Escríbelos todos en forma reducida.

**Pista.** Para el de orden 3, la primera fila y la primera columna son $0,1,2$; mira qué queda para la celda $(1,1)$.

**Solución.** El cíclico $(i+j)\bmod5$ sirve: cada fila es la anterior corrida un lugar. En un reducido de orden 3, la segunda fila empieza con 1, así que su segunda celda no es 1; si fuera 0, la fila sería $1,0,2$ y la tercera columna tendría dos 2. Debe ser 2, y lo demás queda forzado: el único reducido es $\begin{smallmatrix}0&1&2\\1&2&0\\2&0&1\end{smallmatrix}$. Por [(5.1)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-conteo), hay $3!\cdot2!\cdot1=12$ cuadrados de orden 3.

**Ejercicio 5.2** ★★☆. Si el pan del día 3 en el horno 2 (fuerza, 11,35) se hubiera perdido, estima su valor con [(5.5)](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#eq:dde05-perdida).

**Pista.** Calcula los totales sin ese pan: el día 3 suma $40{,}72$ con él; el horno 2, $41{,}94$; la fuerza, $43{,}53$; el total, $161{,}8$.

**Solución.** $R=40{,}72-11{,}35=29{,}37$, $C=41{,}94-11{,}35=30{,}59$, $T=43{,}53-11{,}35=32{,}18$ y $G=161{,}8-11{,}35=150{,}45$. Entonces $\hat x=[4(29{,}37+30{,}59+32{,}18)-2\cdot150{,}45]/6=(368{,}56-300{,}9)/6=11{,}28$, cerca del real 11,35.

**Ejercicio 5.3** ★★☆. Demuestra que en el cuadrado latino $\operatorname{Var}(\bar y_{\cdot j\cdot}-\bar y_{\cdot j'\cdot})=2\sigma^2/p$ y que su esperanza es $\tau_j-\tau_{j'}$, sin restricciones sobre los parámetros. ¿Por qué no aparecen los $\alpha_i$ ni los $\beta_k$?

**Pista.** El tratamiento $j$ aparece una vez en cada fila y una vez en cada columna: escribe $\bar y_{\cdot j\cdot}$ con el modelo.

**Solución.** $\bar y_{\cdot j\cdot}=\mu+\bar\alpha+\tau_j+\bar\beta+\bar\varepsilon_{\cdot j\cdot}$, con $\bar\alpha$ y $\bar\beta$ las medias de todos los efectos de fila y de columna. En la diferencia, $\mu$, $\bar\alpha$ y $\bar\beta$ se cancelan y queda $\tau_j-\tau_{j'}+\bar\varepsilon_{\cdot j\cdot}-\bar\varepsilon_{\cdot j'\cdot}$. Las dos medias de error promedian $p$ errores distintos e independientes: varianza $\sigma^2/p+\sigma^2/p$.

**Ejercicio 5.4** ★★☆. Construye un cuadrado grecolatino de orden 3 con [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp) y escribe sus nueve parejas.

**Pista.** Toma $L_1=i+j$ y $L_2=i+2j$ módulo 3.

**Solución.** $L_1$ tiene filas $012$, $120$, $201$ y $L_2$, $021$, $102$, $210$. Superpuestos: $(0,0)(1,2)(2,1)$; $(1,1)(2,0)(0,2)$; $(2,2)(0,1)(1,0)$. Las nueve parejas son distintas.

**Ejercicio 5.5** ★★☆. Demuestra que no hay un cuadrado grecolatino de orden 2.

**Pista.** ¿Cuántos cuadrados latinos de orden 2 hay?

**Solución.** Solo dos: $\begin{smallmatrix}0&1\\1&0\end{smallmatrix}$ y $\begin{smallmatrix}1&0\\0&1\end{smallmatrix}$. Un cuadrado con sí mismo repite $(0,0)$ en la diagonal. Los dos distintos dan $(0,1)$ en las celdas $(1,1)$ y $(2,2)$: repetido. También sale del [Teorema 5.16](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-cota): con $n=2$, a lo sumo $n-1=1$ cuadrado.

**Ejercicio 5.6** ★★★. Demuestra que si existen dos cuadrados ortogonales de orden $a$ y dos de orden $b$, existen dos de orden $ab$. Con eso y [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp), muestra que hay grecolatinos de todo orden $n\not\equiv2\pmod4$, $n\ge3$.

**Pista.** Indexa las filas de orden $ab$ con pares $(i,i')$ y las columnas con $(j,j')$, y define $L((i,i'),(j,j'))=(A(i,j),B(i',j'))$.

**Solución.** Sean $A_1\perp A_2$ de orden $a$ y $B_1\perp B_2$ de orden $b$. Define $L_s((i,i'),(j,j'))=(A_s(i,j),B_s(i',j'))$, con símbolos en pares. $L_s$ es latino: en la fila $(i,i')$, si $(j,j')$ y $(k,k')$ dan lo mismo, $j=k$ y $j'=k'$ porque $A_s$ y $B_s$ son latinos; igual por columnas. Ortogonales: un par de símbolos $((x,y),(x',y'))$ pide $A_1(i,j)=x$, $A_2(i,j)=x'$, con $(i,j)$ única por la ortogonalidad de los $A$, y $(i',j')$ única por la de los $B$. Si $n\not\equiv2\pmod4$, cada potencia de primo de su factorización es impar o al menos 4, y tiene grecolatino por [Teorema 5.15](https://aaramirez.github.io/mate-diseno-de-experimentos/05-cuadrados-latinos.html#dde05-modp); multiplicándolas, hay de orden $n$.

## Con la IA

### Prompt para la IA: Revisa mi cuadrado latino

```
Te pego un cuadrado latino que armé para un experimento. Revisa que sea latino, dime de qué reducido sale y propón cómo aleatorizarlo con una semilla. Antes de analizarlo, pregúntame si filas y columnas pueden interactuar con los tratamientos.
```

### Prompt para la IA: Revisa mi demostración de la cota n − 1

```
Te paso mi demostración de que hay a lo sumo n − 1 cuadrados latinos mutuamente ortogonales de orden n. Revisa dónde uso que renombrar conserva la ortogonalidad y por qué dos cuadrados no comparten el símbolo de la celda (2,1). Señala el primer paso flojo sin corregirlo.
```

## La idea clave

Un cuadrado latino pone cada tratamiento una vez en cada fila y en cada columna, y con eso las tres clasificaciones quedan perpendiculares: la suma de cuadrados se parte en filas, columnas, tratamientos y un error de $(p-1)(p-2)$ grados de libertad, y la F de tratamientos no ve ni el día ni el horno. La aritmética de los cuerpos finitos construye los cuadrados y sus familias ortogonales, que nunca pasan de $n-1$; los grecolatinos existen para todo orden salvo 2 y 6. **Un cuadrado latino bloquea dos fuentes de variación con tantas unidades como tratamientos al cuadrado.**

## Pruébate

### Pruébate

- **¿Cuántas unidades pide un cuadrado latino con 5 tratamientos, y cuántos grados de libertad tiene su error?**
  Respuesta: 25 unidades; el error tiene $(5-1)(5-2)=12$ grados de libertad.
- **¿Por qué la suma de cuadrados de tratamientos no depende de si se ajustan antes las filas o las columnas?**
  Respuesta: Porque cada tratamiento aparece una vez en cada fila y en cada columna: los tres subespacios centrados son perpendiculares.
- **¿Por qué no se puede usar $i+2j$ módulo 4 para construir un cuadrado latino?**
  Respuesta: Porque 2 no tiene inverso módulo 4: en una fila, $j$ y $j+2$ dan el mismo símbolo.
- **¿Qué supone el modelo del cuadrado latino sobre el horno y la receta?**
  Respuesta: Que no interactúan: el horno suma lo mismo a todas las recetas.
- **¿Para qué órdenes no existe un cuadrado grecolatino?**
  Respuesta: Solo para 2 y 6.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un diseño de Williams para ensayos cruzados y cómo se construye para un número par de tratamientos?
   Pista: busca «Williams design crossover balanced for first-order carryover».
2. ¿Qué es un rectángulo de Youden y en qué se diferencia de un cuadrado latino incompleto?
   Pista: busca «Youden square design».
3. ¿Cómo se demostró en 1989 que no existe un plano proyectivo de orden 10, y por qué hizo falta una computadora?
   Pista: busca «Lam projective plane of order 10».
4. ¿Cuántos cuadrados latinos reducidos de orden 11 se conocen, y con qué método se contaron?
   Pista: busca «number of reduced Latin squares order 11 McKay Wanless».

## Para saber más

### Para saber más

- [Latin square](https://en.wikipedia.org/wiki/Latin_square) · definición, conteo, clases y aplicaciones de los cuadrados latinos, en inglés
- [Mutually orthogonal Latin squares](https://en.wikipedia.org/wiki/Mutually_orthogonal_Latin_squares) · cuadrados ortogonales, grecolatinos y el problema de Euler, en inglés
- [Latin squares, NIST/SEMATECH e-Handbook](https://www.itl.nist.gov/div898/handbook/pri/section3/pri3321.htm) · el diseño en cuadrado latino en el manual de estadística de ingeniería del NIST, en inglés
- [Thirty-six officers problem, MathWorld](https://mathworld.wolfram.com/36OfficerProblem.html) · el problema de los 36 oficiales y sus referencias, en inglés
- [Latin hypercube sampling en SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.qmc.LatinHypercube.html) · el hipercubo latino para simulación, en inglés
- [design.lsd en agricolae](https://rdrr.io/cran/agricolae/man/design.lsd.html) · cómo genera R un cuadrado latino aleatorizado, en inglés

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
