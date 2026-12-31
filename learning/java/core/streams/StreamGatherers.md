## What are Stream Gatherers?

A **Stream Gatherer** is a way to define a custom intermediate operation in the Java Stream API.

Java already has operations such as `map`, `filter`, and `sorted`. A gatherer lets you define an operation when those built-in operations do not express the transformation you need.

For example, suppose an online shop receives orders in this order:

```text
Order 1, Order 2, Order 3, Order 4, Order 5 ...
```

You want to process each **consecutive group of 3 orders**. Java streams do not have a standard `chunk(3)` operation. A gatherer can provide it.

Gatherers became a standard feature in **_Java 24_**. Java 22 and 23 offered them as preview features.

## How a gatherer works

Conceptually, a gatherer has four parts:

1. **Initializer** — creates state for this stream operation.
2. **Integrator** — receives each input element and decides what output to emit.
3. **Combiner** — combines state when the stream runs in parallel.
4. **Finisher** — emits or processes anything remaining when the input ends.

You can think of it this way:

```text
Stream elements → Gatherer + its state → Stream elements
```

Like `map` and `filter`, a gatherer is an intermediate operation. It is typically used with `.gather(...)`.

## Real-life example: grouping orders into batches

Here is a gatherer that groups items into consecutive batches of a requested size:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Gatherer;

public class BatchGatherer {
    static <T> Gatherer<T, ?, List<T>> batchesOf(int batchSize) {
        if (batchSize <= 0) {
            throw new IllegalArgumentException("batchSize must be positive");
        }

        class State {
            final List<T> batch = new ArrayList<>(batchSize);
        }

        return Gatherer.of(
            State::new,

            (state, item, downstream) -> {
                state.batch.add(item);

                if (state.batch.size() == batchSize) {
                    downstream.push(List.copyOf(state.batch));
                    state.batch.clear();
                }

                return true;
            },

            (state, downstream) -> {
                if (!state.batch.isEmpty()) {
                    downstream.push(List.copyOf(state.batch));
                }
            }
        );
    }

    public static void main(String[] args) {
        List<String> orders = List.of(
            "Order-101", "Order-102", "Order-103",
            "Order-104", "Order-105"
        );

        List<List<String>> batches = orders.stream()
            .gather(batchesOf(3))
            .toList();

        System.out.println(batches);
    }
}
```

Output:

```text
[[Order-101, Order-102, Order-103], [Order-104, Order-105]]
```

The integrator collects each order in the current batch. When the batch reaches three items, it pushes an immutable copy downstream and clears its working list. The finisher emits the last partial batch, so `Order-104` and `Order-105` are not lost.

## When to use a gatherer

Gatherers are useful for custom **stream-to-stream** transformations, such as:

- Grouping consecutive elements into batches
- Creating a sliding window over values
- Removing repeated adjacent values
- Producing running aggregates
- Building custom scanning or stateful transformations

For example, a sliding window of 3 temperatures could transform:

```text
[20, 21, 23, 22, 25]
```

into:

```text
[[20, 21, 23], [21, 23, 22], [23, 22, 25]]
```

## Gatherer vs. collector

The names sound similar, but they serve different purposes:

- A **gatherer** is an intermediate operation: it can turn one stream into another stream, then more stream operations can follow.
- A **collector** is a terminal operation: it consumes a stream and produces a final result, such as a `List`, `Map`, or summary value.

For example:

```java
orders.stream()
    .gather(batchesOf(3)) // intermediate: still a stream
    .filter(batch -> batch.size() == 3)
    .toList();            // terminal: produces the final list
```

One practical note: this batching implementation is intended for sequential streams. Parallel gatherers need a correct combiner strategy so partial batches from separate processing partitions are merged with the right ordering.