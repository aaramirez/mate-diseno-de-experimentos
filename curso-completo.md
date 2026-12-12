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
