# Lógica matemática avanzada

> Ordinales y cardinales, ZFC a fondo, el universo construible, forcing e independencia de la hipótesis del continuo, teoría de modelos (ultraproductos, tipos, eliminación de cuantificadores), aritmética de Peano y teoría de la demostración, con las demostraciones completas de los teoremas centrales.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-logica-matematica-avanzada/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-logica-matematica-avanzada/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Ordinales y cardinales

Contar más allá del infinito: los ordinales miden el orden y los cardinales el tamaño, y ambos se construyen dentro de ZF.

### 01. Ordinales, inducción y recursión transfinitas

Los ordinales de von Neumann, la clasificación de los buenos órdenes y cómo definir y demostrar a lo largo de una sucesión transfinita.

- Los buenos órdenes y el buen orden de los naturales (en Sistemas numéricos y en Lógica y conjuntos)
- Conjuntos transitivos y la definición de ordinal de von Neumann
- Ordinales sucesores y límites: 0, 1, 2, …, ω, ω + 1, …
- La clase de los ordinales está bien ordenada por ∈, y la paradoja de Burali-Forti
- Todo buen orden es isomorfo a un único ordinal, con demostración
- Inducción transfinita: el caso cero, el sucesor y el límite
- Recursión transfinita: el teorema, con demostración, y el axioma de reemplazo que la sostiene

**Laboratorios**

- La escalera de ordinales: avanza paso a paso de 0 a ω, ω·2, ω² y ω^ω y mira cada ordinal dibujado como una fila de palitos que se encogen
- ¿Es un buen orden? Arma un orden total sobre una lista de elementos y el laboratorio busca una sucesión descendente infinita o confirma que no existe
- El isomorfismo con un ordinal: construye un buen orden por bloques y mira cómo la página lo aplasta, elemento por elemento, sobre su ordinal
- La inducción transfinita animada: elige una propiedad y mira cómo se propaga por sucesores y se recoge en cada límite
- Burali-Forti a la vista: intenta juntar todos los ordinales en un conjunto y mira el ordinal nuevo que siempre queda fuera

**Prácticas**

- En Python, representa los ordinales menores que ω^ω como tuplas de coeficientes y escribe la comparación lexicográfica. Qué observar: que ordenar una lista de estos ordinales con `sorted` y una clave adecuada nunca encuentra un ciclo, y que toda sucesión decreciente que generes termina.

**La idea clave:** Todo buen orden es un ordinal disfrazado, y lo que vale en cero, pasa al sucesor y se conserva en los límites, vale para todos.

### 02. Aritmética ordinal y la forma normal de Cantor

Suma, producto y potencia de ordinales, que no conmutan, la forma normal de Cantor y el ordinal ε₀.

- Suma y producto por concatenación y por copias, y por recursión transfinita
- 1 + ω = ω pero ω + 1 ≠ ω: la aritmética que no conmuta
- Leyes que sí valen: asociatividad, distributiva por la izquierda, monotonía
- La exponenciación ordinal y por qué 2^ω = ω
- La forma normal de Cantor, con demostración de existencia y unicidad
- El ordinal ε₀ = ω^ω^ω^…: el primer punto fijo de α ↦ ω^α
- Un adelanto: las sucesiones de Goodstein (el teorema completo está en el último capítulo)

**Laboratorios**

- Suma de ordinales con bloques: arrastra ω y 1 en los dos órdenes y mira por qué 1 + ω se traga el 1 y ω + 1 no
- El producto como copias: compara ω·2 (dos copias de ω) con 2·ω (ω copias de 2) dibujados lado a lado
- La calculadora de formas normales: escribe una expresión con ω, +, · y potencias y obtén su forma normal de Cantor
- La torre de ε₀: apila exponentes de ω y mira cómo cada nivel queda debajo de ε₀
- Goodstein en vivo: elige un número inicial, escríbelo en base hereditaria y mira crecer la sucesión mientras su ordinal asociado baja

**Prácticas**

- Implementa en Python la suma y el producto de ordinales en forma normal de Cantor (listas de pares exponente-coeficiente). Qué observar: que `suma(1, omega) == omega` y `suma(omega, 1) != omega`, y que el producto distribuye por la izquierda pero no por la derecha.

**La idea clave:** La aritmética ordinal es la aritmética del orden: cuenta posiciones, no tamaños, y por eso el orden de los sumandos importa.

### 03. Cardinales, los álefs y la cofinalidad

Los cardinales como ordinales iniciales, la jerarquía de los álefs, la aritmética cardinal con elección y el teorema de König.

- La cardinalidad, Cantor y Schröder-Bernstein están en Lógica y conjuntos; aquí, qué objeto es un cardinal
- Ordinales iniciales y la función ℵ: ℵ₀, ℵ₁, …, ℵ_ω
- El número de Hartogs: siempre hay un cardinal más grande, sin elección
- κ · κ = κ para todo cardinal infinito, con la demostración del buen orden de Gödel en κ × κ
- Cofinalidad, cardinales regulares y singulares
- El teorema de König y por qué 2^ℵ₀ no puede ser ℵ_ω
- La hipótesis del continuo y la generalizada: lo que está en juego en el resto del curso

**Laboratorios**

- El buen orden de κ × κ: recorre la cuadrícula en el orden de Gödel (por máximo, luego lexicográfico) y mira por qué cada segmento inicial es más pequeño
- Cofinalidad visual: elige un ordinal límite y busca la sucesión más corta que lo alcanza; compara ω, ω·2, ω² y ℵ_ω
- El diagonal de König: arma una matriz de conjuntos pequeños y mira cómo la diagonal produce una función que ninguna fila cubre
- La tabla de valores posibles del continuo: elige ℵ_α y el laboratorio dice si König lo prohíbe o si queda abierto

**Prácticas**

- En Python, enumera los pares (i, j) con i, j < 20 en el orden de Gödel y en el orden de Cantor, y grafica con Matplotlib el índice de cada par. Qué observar: que en el orden de Gödel los pares por debajo de un máximo m forman un cuadrado, la idea de κ · κ = κ.

**La idea clave:** Con elección, el tamaño se mide con ordinales iniciales; la cofinalidad dice cuán lejos está un cardinal de alcanzarse por debajo.

## Parte 2 · ZFC a fondo y el universo construible

Los axiomas vistos como la descripción de un universo que crece por etapas, los modelos de ZFC y el modelo mínimo L de Gödel.

### 04. La jerarquía acumulativa y el axioma de fundación

El universo V como unión de las etapas V_α, el rango de un conjunto, la fundación y el principio de reflexión.

- Los axiomas de ZF uno por uno están en Lógica y conjuntos; aquí, qué universo describen juntos
- Las etapas V_α: el vacío, las partes y las uniones en los límites
- El axioma de fundación y la ∈-inducción
- Fundación equivale a V = ⋃ V_α, con demostración
- El rango de un conjunto y el truco de Scott para definir clases de equivalencia
- Clases y conjuntos: la teoría de von Neumann-Bernays-Gödel en una sección
- El principio de reflexión de Lévy y por qué ZF no es finitamente axiomatizable

**Laboratorios**

- Subir por la jerarquía: avanza de V₀ a V₅ y mira el número de elementos y el árbol de pertenencia de cada conjunto
- El rango de un conjunto: escribe un conjunto anidado con llaves y mira su árbol de ∈ y la etapa en que aparece
- Un conjunto sin fundación: dibuja un grafo de pertenencia con un ciclo (x ∈ x) y mira qué axioma rompe y qué pasa con el rango
- La ∈-inducción paso a paso: elige una propiedad y mira cómo se demuestra subiendo por el árbol de pertenencia
- Reflexión: elige una fórmula y el laboratorio busca la etapa V_α donde ya vale lo mismo que en todo V

**Prácticas**

- En Python, representa los conjuntos hereditariamente finitos con `frozenset`, genera V₀ a V₄ y calcula sus tamaños. Qué observar: la sucesión 0, 1, 2, 4, 16, el salto a 65 536 en V₅, y que cada etapa es el conjunto de partes de la anterior.

**La idea clave:** Todo conjunto aparece en alguna etapa: el universo de ZF se construye de abajo arriba, sin ciclos de pertenencia.

### 05. Modelos de la teoría de conjuntos y absolutez

Modelos transitivos, el colapso de Mostowski, qué fórmulas significan lo mismo dentro y fuera de un modelo, y los cardinales inaccesibles.

- Un modelo de la teoría de conjuntos es una estructura como cualquier otra (las estructuras están en Lógica simbólica)
- Relativizar una fórmula a una clase
- Modelos transitivos y el lema del colapso de Mostowski, con demostración
- Fórmulas Δ₀ y su absolutez, con demostración; ser ordinal, ser función y ω son absolutos
- Lo que no es absoluto: ser numerable, el conjunto de partes y la paradoja de Skolem
- Cardinales inaccesibles: V_κ es un modelo de ZFC
- Por qué ZFC no puede demostrar que existen inaccesibles (el segundo teorema de Gödel, enunciado en Lógica simbólica)
- Pruebas de consistencia relativa: qué se demuestra cuando se dice «Con(ZF) implica Con(ZFC + HC)»

**Laboratorios**

- El colapso de Mostowski: dibuja una relación bien fundada y extensional y mira cómo se transforma en la pertenencia de un conjunto transitivo
- ¿Absoluta o no? Elige una fórmula y el laboratorio cuenta sus cuantificadores no acotados y dice si se conserva entre un modelo y V
- La paradoja de Skolem: un modelo numerable que cree que los reales no son numerables; mira la biyección que existe afuera y falta adentro
- Universos dentro de universos: arrastra una línea de corte en la jerarquía V_α y mira qué axiomas se cumplen en V_ω, V_{ω+ω} y V_κ

**Prácticas**

- En Python, implementa la relativización de fórmulas escritas como árboles (tuplas) a un conjunto finito dado. Qué observar: que una fórmula Δ₀ da el mismo valor en V₅ y en un subconjunto transitivo, y que una con un cuantificador no acotado puede cambiar.

**La idea clave:** Un modelo transitivo ve las mismas cosas simples que el universo, pero puede equivocarse sobre lo grande: numerable, partes, cardinales.

### 06. El universo construible L

La jerarquía de lo definible, el modelo mínimo de Gödel y la demostración de que en L valen el axioma de elección y la hipótesis del continuo generalizada.

- Def(X): los subconjuntos definibles con parámetros
- Las etapas L_α y el universo L
- L es un modelo de ZF, con demostración
- El axioma de constructibilidad V = L y por qué vale dentro de L
- Un buen orden definible de L: el axioma de elección en L
- El lema de condensación y la hipótesis del continuo generalizada en L
- Consecuencia: si ZF es consistente, también lo es ZFC + HCG (Gödel, 1938)
- Lo que no decide L: grandes cardinales, 0# y el programa de Woodin, en una mirada

**Laboratorios**

- Definibles frente a todos: sobre un conjunto finito, compara el conjunto de partes con los subconjuntos definibles por fórmulas de tamaño creciente
- L frente a V: avanza las etapas de las dos jerarquías en paralelo y mira en qué momento L empieza a quedarse atrás
- El buen orden de L: elige dos conjuntos construibles y mira cuál aparece antes, por etapa y luego por la fórmula que lo define
- La condensación a la vista: toma una subestructura elemental de un L_α y mira cómo el colapso de Mostowski la devuelve a un L_β más pequeño
- El mapa de las pruebas de consistencia: arrastra axiomas (AC, HC, HCG) dentro y fuera de L y mira qué consistencia relativa queda demostrada

**Prácticas**

- En Python, enumera las fórmulas de primer orden en el lenguaje {∈} hasta cierta longitud y evalúalas sobre V₄ para listar sus subconjuntos definibles sin parámetros. Qué observar: que son muchos menos que sus 2^16 subconjuntos, la diferencia entre L y V en pequeño.

**La idea clave:** Tomar solo lo definible da un universo pequeño y ordenado donde la hipótesis del continuo es verdadera.

## Parte 3 · Forcing e independencia

Para mostrar que algo no se demuestra, se construye un universo donde es falso: el método de Cohen.

### 07. Forcing: condiciones, filtros genéricos y extensiones

Órdenes de condiciones, filtros genéricos, nombres y la extensión M[G], con el teorema fundamental del forcing.

- La idea de Cohen: agregar a un modelo un real que no estaba
- Órdenes parciales de condiciones: información finita sobre el objeto nuevo
- Conjuntos densos y filtros genéricos; el lema de Rasiowa-Sikorski para modelos numerables
- Nombres y la interpretación: cómo se describe M[G] desde M
- La relación de forcing y el teorema de la verdad y la definibilidad
- M[G] es un modelo de ZFC, con la idea de cada axioma
- Forcing con álgebras de Boole y los modelos booleanos, en una sección

**Laboratorios**

- El real genérico de Cohen: elige condiciones finitas (sucesiones de 0 y 1) y mira cómo el filtro decide bit a bit un real nuevo
- Densos y genéricos: dibuja conjuntos densos en el árbol binario y mira cómo el filtro tiene que tocarlos a todos
- Un filtro que no es genérico: construye un real que está en el modelo y mira el conjunto denso que lo esquiva
- Nombres que se evalúan: arma un nombre como árbol de pares (nombre, condición) y mira su valor según el filtro que elijas
- La relación de forcing en el árbol: elige una fórmula y mira qué condiciones la fuerzan, cuáles la niegan y cuáles no deciden

**Prácticas**

- En Python, construye un filtro genérico sobre las condiciones de Cohen que encuentra uno por uno 100 conjuntos densos dados como funciones. Qué observar: que el real resultante difiere de cada real de una lista fija, porque cada uno se evita con un denso.

**La idea clave:** Un objeto genérico es el que no satisface ninguna propiedad especial que el modelo pueda nombrar.

### 08. La independencia de la hipótesis del continuo

Agregar ℵ₂ reales de Cohen sin colapsar cardinales: Con(ZFC + ¬HC), y lo que vino después.

- El plan: ℵ₂ reales nuevos y los mismos cardinales
- La condición de cadena contable y el lema del Δ-sistema, con demostración
- Los forcing ccc conservan cofinalidades y cardinales
- Contar nombres: en M[G], 2^ℵ₀ = ℵ₂
- Con(ZFC) implica Con(ZFC + ¬HC) (Cohen, 1963): la otra mitad de la independencia
- El teorema de Easton: el continuo puede ser casi cualquier cosa que König permita
- El axioma de Martin y la iteración de forcing, en una mirada
- ¿Tiene la hipótesis del continuo un valor de verdad? Las posturas actuales

**Laboratorios**

- El Δ-sistema: genera muchos conjuntos finitos al azar y mira cómo el laboratorio encuentra una subfamilia con raíz común
- Anticadenas en el forcing de Cohen: intenta armar una anticadena no numerable y mira por qué toda anticadena se queda contable
- El colapso que no ocurre: compara el forcing de Cohen con el de Lévy, que sí colapsa ℵ₁, y mira la función nueva que aparece
- Elige el continuo: fija un valor de 2^ℵ₀ y el laboratorio dice si Easton lo permite y qué forcing lo produce

**Prácticas**

- En Python, genera 2 000 subconjuntos finitos de los naturales al azar y aplica una búsqueda voraz de un Δ-sistema de 200 elementos. Qué observar: la raíz común que aparece y cómo el tamaño de la raíz depende del tamaño de los conjuntos.

**La idea clave:** Para que un axioma nuevo no rompa nada, el forcing tiene que agregar lo que se busca sin agregar lo que colapsa.

## Parte 4 · Teoría de modelos

Estudiar las estructuras a través de lo que se puede decir de ellas: subestructuras elementales, ultraproductos, tipos y eliminación de cuantificadores.

### 09. Subestructuras elementales y los teoremas de Löwenheim-Skolem

Cuándo una estructura es elemental en otra, el criterio de Tarski-Vaught, cadenas elementales y la versión fuerte de Löwenheim-Skolem.

- Estructuras, compacidad y Löwenheim-Skolem básico están en Lógica simbólica; aquí, su versión fuerte
- Inmersiones y subestructuras elementales: mismas verdades con parámetros
- El criterio de Tarski-Vaught, con demostración
- Funciones de Skolem y el teorema de Löwenheim-Skolem descendente fuerte
- Cadenas elementales y el lema de Tarski
- Diagramas: el método de los diagramas y el ascendente fuerte
- Teorías completas y el test de Łoś-Vaught: los órdenes densos sin extremos

**Laboratorios**

- ¿Subestructura elemental? Elige un subconjunto de (Q, <) o de (Z, <) y el laboratorio busca la fórmula que distingue
- Tarski-Vaught paso a paso: cierra un conjunto bajo testigos y mira cómo crece hasta ser elemental
- Funciones de Skolem: elige fórmulas existenciales y mira el casco de Skolem de un punto
- Una cadena elemental: apila modelos cada vez más grandes y mira la unión, que sigue siendo elemental
- El vaivén de Cantor: construye, movida por movida, un isomorfismo entre dos órdenes densos numerables

**Prácticas**

- En Python, implementa el vaivén entre los racionales diádicos y los racionales con denominador potencia de 3 en (0, 1). Qué observar: que tras 200 pasos el emparejamiento conserva el orden y que cada lado agrega el punto que le toca.

**La idea clave:** Lo que una fórmula con parámetros pide existir, una subestructura elemental lo contiene.

### 10. Ultrafiltros, ultraproductos y el teorema de Łoś

Votar con un ultrafiltro, el ultraproducto de estructuras, el teorema de Łoś y una demostración nueva de la compacidad.

- Filtros y ultrafiltros: principales y no principales; existencia con el lema de Zorn
- El ultraproducto: coordenadas que se identifican si coinciden en un conjunto grande
- El teorema de Łoś, con demostración por inducción en la fórmula
- La compacidad como corolario de Łoś
- Ultrapotencias y la inmersión diagonal elemental
- Los hiperreales: infinitesimales con rigor y el análisis no estándar en una sección
- Ultraproductos de cuerpos finitos: el puente con la característica cero

**Laboratorios**

- La votación del ultrafiltro: elige sucesiones y mira qué propiedades «gana» la mayoría en conjuntos grandes
- Un ultrafiltro no principal no se puede mostrar: mira cómo cada intento de describirlo deja una decisión arbitraria
- Los hiperreales en la recta: haz zoom sobre un número estándar y mira la nube de infinitesimales a su alrededor
- Łoś por inducción: elige una fórmula y mira, conectivo por conectivo, por qué vale en el ultraproducto
- La derivada sin límites: calcula la parte estándar de (f(x + ε) − f(x))/ε para una función que eliges

**Prácticas**

- En Python con SymPy, trata ε como símbolo positivo y calcula la parte estándar de cocientes de diferencias de polinomios y de `sin`, quitando los términos con ε. Qué observar: que se obtiene la derivada sin escribir un límite.

**La idea clave:** Una propiedad vale en el ultraproducto si vale en casi todos los factores: la mayoría la decide el ultrafiltro.

### 11. Tipos, saturación y omisión de tipos

Los tipos como descripciones completas de un elemento posible, los modelos que los realizan todos y los que omiten algunos.

- Tipos: lo que se sabe de un elemento que tal vez no existe
- El espacio de tipos y su topología (la de Stone): compacto y totalmente disconexo
- Realizar y omitir un tipo
- Modelos saturados y su unicidad
- El teorema de omisión de tipos, con demostración por el método de Henkin
- Modelos primos y atómicos; teorías ω-categóricas y el teorema de Ryll-Nardzewski
- Un adelanto de la estabilidad: contar tipos y el teorema de Morley (enunciado)

**Laboratorios**

- Los tipos sobre (Q, <): elige parámetros y mira todos los tipos posibles como cortes de la recta
- El espacio de Stone: navega el árbol de fórmulas que deciden un tipo y mira los tipos como ramas
- Omitir un tipo: construye un modelo de la aritmética, paso a paso, que evita realizar un número no estándar
- Contar tipos: compara cuántos tipos tienen (Q, <), (Z, <) y un cuerpo algebraicamente cerrado y mira cuál es estable

**Prácticas**

- En Python, enumera los tipos de un elemento sobre un conjunto finito de racionales en el orden denso (los cortes y los puntos). Qué observar: que con n parámetros hay 2n + 1 tipos, y que todos se realizan en Q.

**La idea clave:** Un tipo es un elemento posible descrito por completo; la saturación los hace existir todos y la omisión deja fuera los que se pide.

### 12. Eliminación de cuantificadores: órdenes, cuerpos y geometría

Teorías en las que toda fórmula equivale a una sin cuantificadores, con los cuerpos algebraicamente cerrados y los reales cerrados como ejemplos centrales.

- Qué es eliminar cuantificadores y por qué da decidibilidad
- El criterio de la extensión de un solo cuantificador existencial
- Órdenes densos sin extremos, con demostración
- Cuerpos algebraicamente cerrados: el Nullstellensatz desde la lógica
- Reales cerrados: el teorema de Tarski-Seidenberg y la geometría semialgebraica
- El principio de Lefschetz y el teorema de Ax-Grothendieck
- La o-minimalidad en una sección

**Laboratorios**

- Elimina el ∃ en los reales: escribe «existe x con ax² + bx + c = 0» y mira la condición equivalente sin x
- Proyecciones semialgebraicas: dibuja una región del plano con desigualdades polinomiales y mira su sombra sobre el eje, una unión de intervalos
- Ax-Grothendieck en cuerpos finitos: elige un polinomio de Fₚ² en Fₚ² y mira que inyectivo implica sobreyectivo, contando
- La celda de una descomposición cilíndrica: mueve los coeficientes y mira cómo el plano se parte en celdas donde el signo no cambia
- Un ∃ que no se elimina: en (Z, +, <) busca la congruencia que hace falta agregar al lenguaje (la aritmética de Presburger)

**Prácticas**

- Con SymPy, usa `reduce_inequalities` y `solve_poly_system` para eliminar la variable de «existe x con x² + bx + c < 0» y compara con b² − 4c > 0. Qué observar: que la condición resultante no tiene cuantificadores y decide la fórmula para todo b y c.

**La idea clave:** Si toda fórmula equivale a una sin cuantificadores, la teoría es decidible y sus conjuntos definibles se pueden dibujar.

## Parte 5 · Aritmética y teoría de la demostración

La aritmética de Peano vista desde adentro: lo que define, lo que no puede probar de sí misma y la fuerza que mide un ordinal.

### 13. Aritmética de Peano, funciones recursivas y definibilidad

Las funciones recursivas representadas en PA, la jerarquía aritmética, el lema diagonal, Tarski, Löb y los modelos no estándar.

- Los axiomas de Peano (en Sistemas numéricos) como teoría de primer orden: PA y la aritmética de Robinson Q
- Funciones recursivas primitivas y recursivas; su equivalencia con las máquinas de Turing está en Teoría de la computación
- Representabilidad: toda función recursiva se representa en Q, con la función β de Gödel
- La jerarquía aritmética: Σₙ, Πₙ y el teorema de Post
- El lema diagonal y la indefinibilidad de la verdad de Tarski, con demostración
- Las condiciones de derivabilidad y el teorema de Löb (los teoremas de Gödel, explicados en Lógica simbólica)
- Modelos no estándar de PA y el teorema de Tennenbaum: ninguno es computable

**Laboratorios**

- La función β de Gödel: escribe una sucesión finita y mira los dos números que la codifican y cómo se recupera cada término
- La jerarquía aritmética: arrastra cuantificadores delante de una fórmula y mira en qué nivel Σₙ o Πₙ queda
- El lema diagonal armado a mano: elige una propiedad y mira la oración que dice de sí misma que la tiene
- Un modelo no estándar dibujado: los naturales seguidos de copias de Z ordenadas como Q, con la suma y el sucesor
- Recursiva primitiva o no: construye funciones por composición y recursión y compáralas con la de Ackermann, que las supera a todas

**Prácticas**

- En Python, implementa la función de Ackermann con memoria y tabla sus valores para m ≤ 3, y compara su crecimiento con 2ⁿ, n! y torres de potencias. Qué observar: que A(4, 2) ya no se puede calcular, aunque la función sea total.

**La idea clave:** La aritmética puede hablar de sí misma por códigos, y por eso no puede definir su propia verdad.

### 14. Teoría de la demostración: Gentzen, ε₀ y verdades que PA no alcanza

La consistencia de PA por inducción hasta ε₀, el análisis ordinal y dos teoremas combinatorios verdaderos que PA no demuestra.

- El cálculo de secuentes y la eliminación del corte están en Lógica simbólica; aquí se usan sobre la aritmética
- La demostración de consistencia de Gentzen (1936): asignar ordinales a las demostraciones
- Por qué hace falta inducción hasta ε₀ y por qué PA no la demuestra
- El análisis ordinal: la fuerza de una teoría medida con un ordinal
- Funciones demostrablemente totales y la jerarquía de crecimiento rápido
- El teorema de Goodstein y su independencia de PA (Kirby y Paris)
- El teorema de Paris-Harrington: un Ramsey que PA no puede demostrar
- Matemática inversa: los cinco grandes subsistemas, en una mirada

**Laboratorios**

- La reducción de Gentzen: aplica pasos de reducción a una demostración con corte y mira cómo baja su ordinal en cada paso
- La jerarquía de crecimiento rápido: elige un ordinal α < ε₀ y mira crecer f_α frente a f_ω y f_ω^ω
- La hidra de Kirby-Paris: corta cabezas y mira cómo se regeneran, aunque el ordinal del árbol siempre baja y la hidra muere
- Paris-Harrington en pequeño: colorea subconjuntos y busca un conjunto homogéneo «relativamente grande»
- El mapa de la fuerza: ubica Q, PA, ACA₀ y ZFC en una escala de ordinales y mira qué demuestra cada una

**Prácticas**

- En Python, simula la batalla contra la hidra con una estrategia de corte que elijas y cuenta los pasos hasta que muere, para árboles de profundidad 2 y 3. Qué observar: que siempre termina, pero el número de pasos explota, la huella de ε₀.

**La idea clave:** La fuerza de una teoría se mide con el ordinal más grande sobre el que sabe hacer inducción, y lo que necesita más allá no lo puede demostrar.
