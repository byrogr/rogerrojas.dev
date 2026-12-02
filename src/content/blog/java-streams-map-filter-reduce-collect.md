---
title: 'Java Streams paso a paso: map, filter, reduce y collect'
description: 'Cómo funciona un stream por dentro y un caso completo, el cierre del día de un sistema de pagos: juntar lotes con flatMap, quitar reenvíos con toMap, totalizar por moneda con groupingBy y separar montos grandes con partitioningBy. Además, cuándo usar streams paralelos y cuándo un for sigue siendo mejor. Tercer artículo de una serie de ocho.'
pubDate: 2026-12-02
tags: ['Java', 'Java 21', 'Programación funcional', 'Backend']
draft: false
---

En los dos artículos anteriores ya usaste `filter`, `map` y `reduce`: para calcular la [rentabilidad de un portafolio](/blog/programacion-funcional-java-21/) en el primero y para [conciliar un pago](/blog/lambdas-interfaces-funcionales-java/) en el segundo. Hoy toca entender qué pasa realmente cuando escribes `.stream()`.

En el primer artículo también quedó una promesa: si piden el total por moneda, basta con cambiar el `reduce` por un `Collectors.groupingBy(...)`. Aquí la cumplimos con un caso completo, el cierre del día de un sistema de pagos, y de paso vemos `flatMap`, `toMap`, `partitioningBy`, los streams paralelos y cuándo un `for` sigue siendo mejor.

## El caso: el cierre del día

Un proveedor nos envía los pagos del día en lotes. Al cierre hay que juntar los lotes, quitar los pagos reenviados por error, calcular el total liquidado por moneda, contar cuántos hay en cada estado y separar los montos grandes para revisión manual.

El modelo es pequeño:

```java
enum Status { SETTLED, REJECTED, PENDING }

record Payment(String operationId, String currency, BigDecimal amount, Status status) {}
record Batch(String batchId, List<Payment> payments) {}

static final BigDecimal REVIEW_THRESHOLD = new BigDecimal("10000");
```

Y estos son los datos del ejemplo. Hay una trampa a propósito: `P-002` llega dos veces.

| Lote | Operación | Moneda | Monto | Estado |
| --- | --- | --- | --- | --- |
| B-01 | P-001 | PEN | 1,200.00 | SETTLED |
| B-01 | P-002 | USD | 350.00 | SETTLED |
| B-01 | P-003 | PEN | 80.50 | REJECTED |
| B-02 | P-004 | USD | 15,000.00 | SETTLED |
| B-02 | P-005 | PEN | 4,300.00 | PENDING |
| B-02 | P-002 | USD | 350.00 | SETTLED (reenvío) |
| B-03 | P-006 | PEN | 25,000.00 | SETTLED |
| B-03 | P-007 | EUR | 900.00 | SETTLED |

## Cómo funciona un stream por dentro

Todo stream tiene tres partes:

1. **Una fuente:** la colección de donde salen los datos, como `payments.stream()`.
2. **Operaciones intermedias:** `filter`, `map`, `flatMap`, `sorted`. Cada una devuelve otro stream, por eso se encadenan.
3. **Una operación terminal:** `toList`, `collect`, `reduce`, `count`, `findFirst`, `anyMatch`. Produce el resultado y cierra el stream.

Lo importante: **las intermedias no hacen nada hasta que llega la terminal**. Y cuando llega, los elementos no avanzan etapa por etapa en bloque, sino que recorren la cadena completa uno por uno. La excepción son operaciones como `sorted`, que necesitan ver todos los elementos antes de dejar pasar el primero.

Se ve con `peek`, una operación intermedia pensada para depurar. Sobre los ocho pagos de la tabla (en el paso 1 vemos cómo se arma esa lista):

```java
Optional<Payment> firstLarge = payments.stream()
    .peek(p -> System.out.println("revisa " + p.operationId()))
    .filter(p -> p.amount().compareTo(REVIEW_THRESHOLD) >= 0)
    .findFirst();
```

```text
revisa P-001
revisa P-002
revisa P-003
revisa P-004
```

De ocho pagos solo se revisan cuatro: `findFirst` se detiene en el primero que cumple, igual que `anyMatch`. Y si quitas `findFirst`, no se imprime nada, porque sin operación terminal el stream nunca se ejecuta. Usa `peek` para observar, nunca para lógica de negocio.

Otra regla: **un stream se usa una sola vez**. Si lo guardas en una variable y llamas dos veces a `count()`, la segunda lanza `IllegalStateException: stream has already been operated upon or closed`. Para recorrer los datos otra vez, crea un stream nuevo desde la colección.

## Paso 1: juntar los lotes con flatMap

`map` transforma cada elemento en otro. Pero cada lote contiene una lista de pagos, y queremos un solo stream de pagos, no un stream de listas. Para eso está `flatMap`: convierte cada elemento en un stream y los aplana en uno solo.

```java
List<Payment> payments = batches.stream()
    .flatMap(batch -> batch.payments().stream())
    .toList();
```

De tres lotes salen ocho pagos. Con `map(Batch::payments)` obtendrías un `Stream<List<Payment>>`: tres listas, una por lote.

`toList()` (Java 16) devuelve una lista inmodificable: `payments.add(...)` lanza `UnsupportedOperationException`. Para los datos de un cierre es justo lo que quieres.

## Paso 2: quitar reenvíos con toMap

Como `P-002` llegó dos veces, hay que quedarse con un solo pago por número de operación. Un `Map` con `operationId` como clave lo resuelve, con la trampa que ya vimos en el primer artículo: `Collectors.toMap` con dos argumentos lanza `IllegalStateException: Duplicate key P-002` al encontrar una clave repetida.

La solución es el tercer argumento, la **función de merge**, que decide qué hacer cuando dos elementos tienen la misma clave:

```java
Map<String, Payment> byOperation = payments.stream()
    .collect(Collectors.toMap(
        Payment::operationId,      // la clave
        payment -> payment,        // el valor
        (first, resent) -> first   // si se repite, quédate con el primero
    ));
```

Quedan siete pagos únicos. La función de merge es un `BinaryOperator<Payment>` como los del artículo anterior: recibe dos pagos y devuelve uno. Si el reenvío pudiera traer datos más recientes, aquí decides cuál conservar. El problema de los duplicados en pagos lo traté más a fondo en [Idempotencia en órdenes asíncronas](/blog/idempotencia-ordenes-asincronas-event-grid-redis/).

Un detalle: `toMap` devuelve un `HashMap`, así que `byOperation.values()` ya no respeta el orden original de los lotes. Para este cierre da igual, porque todo lo que sigue agrega datos.

## Paso 3: total liquidado por moneda con groupingBy

Esta es la promesa del primer artículo. `groupingBy` agrupa los elementos según una clave y, con un segundo collector, decide qué hacer con cada grupo:

```java
Map<String, BigDecimal> settledByCurrency = byOperation.values().stream()
    .filter(p -> p.status() == Status.SETTLED)
    .collect(Collectors.groupingBy(
        Payment::currency,
        TreeMap::new,
        Collectors.reducing(BigDecimal.ZERO, Payment::amount, BigDecimal::add)
    ));
```

```text
{EUR=900.00, PEN=26200.00, USD=15350.00}
```

Son tres piezas:

- **La clave:** `Payment::currency` dice a qué grupo va cada pago.
- **El tipo de mapa:** `TreeMap::new` hace que las monedas salgan ordenadas. Sin este argumento obtienes un `HashMap`, sin orden garantizado.
- **Qué hacer con cada grupo:** `reducing` es el mismo `reduce(BigDecimal.ZERO, BigDecimal::add)` del primer artículo, aplicado dentro de cada moneda y con un paso previo que extrae el monto. `Collectors` no trae un `summingBigDecimal`, y `summingDouble` trabaja con `double`, que con dinero no se usa.

Fíjate en el orden de los pasos. Si agrupas la lista original, antes de quitar el reenvío, USD da 15700.00: 350 dólares de más que nadie notaría en un reporte. En un cierre, el orden de las operaciones también es regla de negocio.

Y si luego comparas un total con el esperado, usa `compareTo(...) == 0`, nunca `equals`: `new BigDecimal("2.0").equals(new BigDecimal("2.00"))` es `false`, porque `equals` también compara la escala.

El collector de cada grupo puede ser otro `groupingBy`. En producción lo uso para el gráfico de evolución de un portafolio: por cada moneda, las compras de cada día.

```java
Map<String, Map<LocalDate, List<Purchase>>> byCurrencyAndDay = purchases.stream()
    .collect(Collectors.groupingBy(
        Purchase::currency,
        LinkedHashMap::new,
        Collectors.groupingBy(Purchase::date, LinkedHashMap::new, Collectors.toList())
    ));
```

Aquí el tipo de mapa es `LinkedHashMap::new`, que conserva el orden en que aparece cada clave: si las compras llegan ordenadas por fecha, los días del gráfico también. Con el `HashMap` por defecto, los puntos podrían salir desordenados.

## Paso 4: contar por estado y separar lo que requiere revisión

El mismo `groupingBy`, con otro collector, cuenta pagos por estado:

```java
Map<Status, Long> countByStatus = byOperation.values().stream()
    .collect(Collectors.groupingBy(Payment::status, TreeMap::new, Collectors.counting()));
```

```text
{SETTLED=5, REJECTED=1, PENDING=1}
```

Con un `enum` como clave, el `TreeMap` ordena los estados en el orden en que los declaraste.

Contar por clave también sirve para encontrar duplicados cuando no quieres descartarlos, sino rechazar el lote. En una campaña que reparte montos a beneficiarios desde un CSV, un documento repetido es un error:

```java
List<String> duplicated = rows.stream()
    .collect(Collectors.groupingBy(PaymentRow::documentNumber, Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey)
    .toList();

if (!duplicated.isEmpty()) {
    throw new DuplicatedBeneficiaryException(duplicated);
}
```

Se cuenta, se vuelve a hacer stream sobre las entradas del mapa y se filtran las que aparecen más de una vez.

Cuando el criterio es de sí o no, `partitioningBy` es más claro que `groupingBy`: recibe un `Predicate` y siempre devuelve un mapa con las dos claves, `true` y `false`, aunque una lista quede vacía.

```java
Predicate<Payment> needsReview = p -> p.amount().compareTo(REVIEW_THRESHOLD) >= 0;

Map<Boolean, List<Payment>> byReview = byOperation.values().stream()
    .filter(p -> p.status() == Status.SETTLED)
    .collect(Collectors.partitioningBy(needsReview));
```

En `byReview.get(true)` quedan `P-004` y `P-006`, los dos pagos de 10,000 o más, y en `false` los otros tres liquidados.

Para elegir el collector:

| Necesitas | Usa | Obtienes |
| --- | --- | --- |
| Una lista | `toList()` | `List<T>` inmodificable |
| Indexar por una clave | `toMap(clave, valor, merge)` | `Map<K, V>` |
| Grupos por una clave | `groupingBy(clave)` | `Map<K, List<T>>` |
| Contar por grupo | `groupingBy(clave, counting())` | `Map<K, Long>` |
| Sumar `BigDecimal` por grupo | `groupingBy(clave, reducing(ZERO, valor, BigDecimal::add))` | `Map<K, BigDecimal>` |
| Dividir en dos según una condición | `partitioningBy(predicado)` | `Map<Boolean, List<T>>` |
| Un texto, como «Operaciones no encontradas: 1, 2» | `map(...).collect(joining(", "))` | `String` |

## Streams paralelos: no son un botón de «más rápido»

Cambiar `stream()` por `parallelStream()` reparte el trabajo entre varios hilos. Suena a mejora gratis, pero tiene condiciones:

- **Solo compensa con muchos datos y trabajo pesado por elemento.** Con los cientos de pagos de un cierre, coordinar los hilos cuesta más de lo que se gana.
- **Usa un pool compartido.** `parallelStream()` corre en el `ForkJoinPool` común de la JVM. En un servicio con Quarkus o Spring, una operación paralela pesada compite con el resto del trabajo del servidor.
- **Exige operaciones sin estado compartido.** `reduce(BigDecimal.ZERO, BigDecimal::add)` es seguro en paralelo porque la suma es asociativa y `ZERO` no altera el resultado. Llenar una lista externa desde `forEach` no lo es:

```java
// Mal: ArrayList no es seguro entre hilos; puede perder elementos o lanzar excepciones
List<Payment> settled = new ArrayList<>();
payments.parallelStream().filter(p -> p.status() == Status.SETTLED).forEach(settled::add);
```

```java
// Bien: deja que el stream arme el resultado
List<Payment> settled = payments.parallelStream().filter(p -> p.status() == Status.SETTLED).toList();
```

Regla práctica: empieza siempre en secuencial, y pasa a paralelo solo si mediste un problema de rendimiento y comprobaste que el paralelo lo resuelve.

## Cuándo un for sigue siendo mejor

- **Varios cálculos sobre muchos datos en un solo recorrido.** Como vimos en el primer artículo, tres pipelines recorren la lista tres veces. Si son dos resultados, `Collectors.teeing` (Java 12) los combina en un solo recorrido; con más, un bucle que acumula todo de una vez suele leerse mejor.
- **Lógica que depende del elemento anterior.** Por ejemplo, detectar saltos en una secuencia de números de operación. Un stream procesa cada elemento por separado y no ve a su vecino.
- **Salidas anticipadas con varias condiciones o excepciones chequeadas.** `break`, `continue` y `throw` dentro de un bucle son más directos que forzarlos en lambdas. Las excepciones las resolveremos en el artículo 7.

> Si para escribir el stream necesitas variables externas que cambian, probablemente ese problema pedía un `for`.

## Resumen y qué sigue

- Un stream tiene fuente, operaciones intermedias y una terminal. Nada se ejecuta hasta la terminal, los elementos pasan uno por uno y el stream se usa una sola vez.
- `flatMap` aplana listas de listas, y `toMap` con función de merge evita la excepción por claves duplicadas.
- `groupingBy` agrupa y, con un segundo collector, cuenta (`counting`) o suma (`reducing`); `partitioningBy` divide en dos según un `Predicate`.
- Los streams paralelos solo convienen con muchos datos, trabajo pesado y sin estado compartido.

En el próximo artículo vamos con `Optional`. Ya apareció hoy sin presentarse: `findFirst()` no devuelve un `Payment`, sino un `Optional<Payment>`, porque puede que ningún pago cumpla la condición. Veremos cómo usarlo bien y qué antipatrones evitar.

Si quieres practicar antes, busca en tu código un reporte que agrupe datos con un `Map` y un `for`, y reescríbelo con `groupingBy`. Y si quieres contarme cómo te fue, escríbeme por [LinkedIn](https://www.linkedin.com/in/roger-rojas-effio/).
