<!---
 Licensed to the Apache Software Foundation (ASF) under one or more
 contributor license agreements.  See the NOTICE file distributed with
 this work for additional information regarding copyright ownership.
 The ASF licenses this file to You under the Apache License, Version 2.0
 (the "License"); you may not use this file except in compliance with
 the License.  You may obtain a copy of the License at

      https://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
-->

# Código limpio y refactorización en Apache Commons Collections

Repositorio del **Equipo 13** para el **Bloque 2: Código limpio y refactorización** de la asignatura **Modelado y Diseño Avanzado de Software (MDAS)** en la Escuela Politécnica Superior de Córdoba (Universidad de Córdoba).

A partir de un fork de [Apache Commons Collections](https://github.com/apache/commons-collections), se han analizado y mejorado diversas clases del paquete [`org.apache.commons.collections4`](src/main/java/org/apache/commons/collections4) aplicando principios de **código limpio** (*Clean Code*) y técnicas de **refactorización** —tanto manuales como asistidas con Visual Studio Code— con el objetivo de mejorar la legibilidad, cohesión y mantenibilidad del código preservando su comportamiento.

---

## Resumen de clases modificadas

| Clase | Mejoras aplicadas |
| :--- | :--- |
| [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java) | Reglas de nombrado, limpieza de Javadoc redundante, formato, extracción de funciones auxiliares, eliminación de argumento de bandera y eliminación de código duplicado |
| [`ArrayStack.java`](src/main/java/org/apache/commons/collections4/ArrayStack.java) | Contexto semántico en variables, supresión de Javadoc redundante, extracción de condicionales complejos y separación de validaciones |
| [`MapUtils.java`](src/main/java/org/apache/commons/collections4/MapUtils.java) | Descomposición de método largo y cadena condicional por tipos (`instanceof`), extracción de constantes y variables locales e inversión condicional con IDE |
| [`ListUtils.java`](src/main/java/org/apache/commons/collections4/ListUtils.java) | Descomposición de condicionales mediante métodos descriptivos y extracción de variable local con IDE |
| [`IterableUtils.java`](src/main/java/org/apache/commons/collections4/IterableUtils.java) | Extracción de variable local y de constante para eliminar *magic strings* con IDE |
| [`ClosureUtils.java`](src/main/java/org/apache/commons/collections4/ClosureUtils.java) | Expansión de abreviaturas crípticas a identificadores pronunciables y buscables |
| [`ArrayUtils.java`](src/main/java/org/apache/commons/collections4/ArrayUtils.java) | Aplicación de reglas de formato horizontal en asignaciones y operadores |

---

## Trabajo realizado

### Semana 1: Reglas de nombrado

1. **Eliminación de variables de una sola letra** (*Nombres que revelen la intención*) — [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java)
   - `collate()`: renombrado de los parámetros `a`, `b` y `c` a `iterableA`, `iterableB` y `comparator`.
   - `subtract()`: renombrado de los parámetros `a`, `b` y `p` a `collectionA`, `collectionB` y `condition`.
   - `isEqualCollection()`: renombrado de los parámetros `a` y `b` a `collectionA` y `collectionB`.

2. **Expansión de abreviaturas crípticas** (*Nombres pronunciables y buscables*) — [`ClosureUtils.java`](src/main/java/org/apache/commons/collections4/ClosureUtils.java), [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java)
   - `ClosureUtils.switchMapClosure()`: renombrado de `def`, `trs` y `preds` a `defaultClosure`, `closuresArray` y `predicatesArray`.
   - `CollectionUtils.containsAny()`: sustitución de `coll1` y `coll2` por `firstCollection` y `secondCollection`.
   - `CollectionUtils.getCardinalityMap()`: sustitución de `coll` por `collection` y de la variable temporal `c` por `currentCount`.

3. **Aportación de contexto semántico y gramatical** (*Contexto significativo y sustantivos para variables*) — [`ArrayStack.java`](src/main/java/org/apache/commons/collections4/ArrayStack.java), [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java)
   - `ArrayStack.peek()`: renombrado de las variables matemáticas opacas `n` y `m` a `depth` y `targetIndex`.
   - `ArrayStack.search()`: sustitución del contador `n` por `currentDistance`, evitando la dependencia de comentarios aclaratorios.
   - `CollectionUtils.removeAll()`: sustitución del parámetro verbal `remove` por el sustantivo `elementsToRemove`.

---

### Semana 2: Reglas de comentarios y formato

1. **Revisión de marcadores de posición y ruido visual** — [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java), [`ListUtils.java`](src/main/java/org/apache/commons/collections4/ListUtils.java), [`ClosureUtils.java`](src/main/java/org/apache/commons/collections4/ClosureUtils.java)
   - Revisión de comentarios separadores y ruido visual; se verificó que las clases analizadas ya separaban adecuadamente sus métodos mediante espaciado vertical limpio, sin requerir modificaciones.

2. **Supresión de comentarios redundantes e históricos** — [`ArrayStack.java`](src/main/java/org/apache/commons/collections4/ArrayStack.java), [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java)
   - Constructor `ArrayStack()`: eliminación del comentario Javadoc redundante que repetía lo ya indicado por el propio constructor, y verificación de que la cabecera de la clase no mantenía registros históricos obsoletos.
   - `CollectionUtils.addIgnoreNull()`: supresión de etiquetas `@param` redundantes que solo replicaban el nombre de las variables.

3. **Aplicación de formato y legibilidad estructural** — [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java), [`ArrayUtils.java`](src/main/java/org/apache/commons/collections4/ArrayUtils.java)
   - `CollectionUtils.addAll()`: eliminación de la separación vertical innecesaria al inicio del cuerpo de la función.
   - `ArrayUtils.indexOf()`: verificación y ajuste del espaciado horizontal alrededor de asignaciones y operadores en bucles, manteniendo indentación y uso consistente de llaves.

---

### Semana 3: Reglas de funciones

1. **Encapsulación y un único nivel de abstracción por función** — [`ArrayStack.java`](src/main/java/org/apache/commons/collections4/ArrayStack.java), [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java)
   - `ArrayStack.search()`: extracción del condicional compuesto de coincidencia al método privado `isMatch()`.
   - `CollectionUtils.containsAny()`: extracción de la comprobación de tamaños al método auxiliar `isSmallerCollection()`.
   - `CollectionUtils.getCardinalityMap()`: extracción de la lógica de actualización del contador en el mapa al método auxiliar `incrementFrequency()`.

2. **Funciones pequeñas que hacen una sola cosa (SRP)** — [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java), [`ArrayStack.java`](src/main/java/org/apache/commons/collections4/ArrayStack.java)
   - `CollectionUtils.containsAny()`: extracción de los bucles de búsqueda de las ramas `if`/`else` al método privado `hasCommonElements()`.
   - `CollectionUtils.subtract()`: extracción de la construcción filtrada del `HashBag` al método privado `buildFilteredBag()`.
   - `ArrayStack.peek()`: separación de la validación del índice y lanzamiento de `EmptyStackException` en el método privado `validateTargetIndex()`.

3. **Eliminación de argumentos de bandera y reducción de complejidad** — [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java)
   - `CollectionUtils.collate()`: eliminación del argumento booleano de bandera (`boolean includeDuplicates`) en la sobrecarga pública con `Comparator`, dividiéndola en `collateIncludingDuplicates()` y `collateIgnoringDuplicates()` con delegación en el método privado `collateInternal()`.
   - `CollectionUtils.addIgnoreNull()`: extracción de las comprobaciones de nulidad a los métodos auxiliares `validateCollectionNotNull()` e `isNotNull()`.

---

### Semana 4: Refactorizaciones (Parte 1)

1. **Descomposición de métodos largos y cadenas condicionales por tipo** — [`MapUtils.java`](src/main/java/org/apache/commons/collections4/MapUtils.java)
   - *Code smells*: *Long Method* y *Switch Statements* (cadena `if-else if` basada en `instanceof` en `putAll()`).
   - *Técnica aplicada*: **Extract Method** — extracción del procesamiento de `Map.Entry` y `Object[]` a los métodos privados `populateFromMapEntries()` y `populateFromObjectArrays()`.

2. **Descomposición de condicionales complejos** — [`ListUtils.java`](src/main/java/org/apache/commons/collections4/ListUtils.java)
   - *Code smells*: *Complex Conditionals* y *Long Method*.
   - *Técnicas aplicadas*: **Decompose Conditional** y **Extract Method** — en `intersection()` se aisló la selección de listas según su tamaño mediante `getSmallerList()` y `getLargerList()`. También se revisó `isEqualList()`, confirmando que ya encapsulaba adecuadamente la lógica de comparación.

3. **Eliminación de código duplicado** — [`CollectionUtils.java`](src/main/java/org/apache/commons/collections4/CollectionUtils.java)
   - *Code smell*: *Duplicate Code*.
   - *Técnica aplicada*: **Extract Method** — en `containsAny(Collection, T...)` se extrajo el bucle de búsqueda duplicado al método privado `hasAnyElement()`, y en `getCardinalityMap()` se aisló el incremento de cardinalidad en `incrementCardinality()` para unificar el nivel de abstracción del bucle principal.

---

### Semana 5: Refactorizaciones asistidas con IDE (Parte 2 — VS Code)

1. **Aislamiento de expresiones en colecciones** — [`ListUtils.java`](src/main/java/org/apache/commons/collections4/ListUtils.java), [`IterableUtils.java`](src/main/java/org/apache/commons/collections4/IterableUtils.java)
   - *Code smell*: *Complex Expressions* dentro de constructores de colecciones y arrays.
   - *Técnica aplicada*: **Extract to local variable** en VS Code.
   - `ListUtils.union()`: extracción de `list1.size() + list2.size()` a la variable local `combinedSize`.
   - `IterableUtils.zippingIterable()`: extracción del cálculo de capacidad `others.length + 1` a la variable local `totalIteratorsCount`.

2. **Limpieza de literales y operadores ternarios** — [`IterableUtils.java`](src/main/java/org/apache/commons/collections4/IterableUtils.java), [`MapUtils.java`](src/main/java/org/apache/commons/collections4/MapUtils.java)
   - *Code smells*: *Magic Strings* y *Complex Expressions* en llamadas recursivas.
   - *Técnicas aplicadas*: **Extract to constant** y **Extract to local variable** en VS Code.
   - `IterableUtils.zippingIterable()`: extracción del literal `"iterable"` a la constante estática `ITERABLE_PARAM_NAME`.
   - `MapUtils.verbosePrintInternal()`: extracción del operador ternario `childKey == null ? "null" : childKey` a la variable local `formattedKey`.

3. **Inversión condicional y constantes de impresión** — [`MapUtils.java`](src/main/java/org/apache/commons/collections4/MapUtils.java)
   - *Code smells*: *Magic Strings* y *Nested Conditionals*.
   - *Técnicas aplicadas*: **Extract to constant** e **Invert If Condition** en VS Code.
   - `MapUtils.verbosePrintInternal()`: extracción del literal `"(this Map)"` a la constante estática `THIS_MAP_STRING` e inversión segura del condicional `if (debug && childValue != null)` a `if (!debug || childValue == null)` aplicando las leyes de De Morgan.

---

## Equipo y contribuyentes

Este trabajo ha sido desarrollado de manera colaborativa por los integrantes del **Equipo 13**:

| Contribuyente | GitHub | Principales aportaciones |
| :--- | :--- | :--- |
| **Sergio Sampedro Guerrero** | [@i22sagus](https://github.com/i22sagus) | Eliminación de variables de una sola letra en `CollectionUtils`; encapsulación y niveles de abstracción en `ArrayStack` y `CollectionUtils`; extracción de métodos en `MapUtils.putAll()`; extracción de variables locales con VS Code en `ListUtils` e `IterableUtils`; correcciones de integración y mantenimiento del repositorio. |
| **José Trujillo Medina** | [@trujmedj](https://github.com/trujmedj) | Expansión de abreviaturas crípticas en `ClosureUtils` y `CollectionUtils`; supresión de comentarios redundantes en `ArrayStack` y `CollectionUtils`; descomposición en funciones pequeñas en `CollectionUtils` y `ArrayStack`; descomposición condicional en `ListUtils.intersection()`; extracción de constante y variable local con VS Code en `IterableUtils` y `MapUtils`. |
| **Jorge González Vidal** | [@i82govij](https://github.com/i82govij) | Contexto semántico y gramatical en `ArrayStack` y `CollectionUtils`; reglas de formato en `CollectionUtils` y `ArrayUtils`; eliminación de argumento de bandera en `CollectionUtils.collate()` y simplificación de `addIgnoreNull()`; eliminación de código duplicado en `CollectionUtils`; extracción de constante e inversión condicional con VS Code en `MapUtils.verbosePrintInternal()`. |

---

## Proyecto base y licencia

Este repositorio está basado en [Apache Commons Collections](https://github.com/apache/commons-collections) y conserva la licencia original **Apache License 2.0** ([LICENSE.txt](LICENSE.txt)).
