# 📘 Sorting Algorithms in Java — DSA Interview Handbook

*Target: Senior Java Developer / Technical Lead (10–15+ years) · Includes full Java implementations, a one-page cheat sheet and interview Q&A*

Sorting is the most frequently asked data-structures topic because it tests algorithm design, complexity analysis and JVM knowledge together. At senior level you are not asked to *recite* bubble sort. You are asked **which sort the JDK uses and why, when stability matters, and how you would sort 500 million trades that do not fit in memory.**

> 🎞 **Appendix A** at the end has a step-by-step pictorial trace of every sort. The core handbook (everything before the appendix) is the part to revise.
>
> 📎 **Companion file:** `SortingAlgorithms.java` — all 10 algorithms, one file, verified against `Arrays.sort()` on 30,000 random arrays plus edge cases. Run with `java SortingAlgorithms.java`.
 
---

## 📖 What is Sorting?

| Aspect | Detail |
|---|---|
| **Definition** | Rearranging elements into a defined order (ascending/descending, or by a comparator) |
| **Why it exists** | Ordered data enables binary search (O(log n)), merging, de-duplication, range queries, and ranking |
| **Problem it solves** | Turns an O(n) scan per lookup into O(log n); makes group/merge/join operations linear |
| **Key characteristics** | Comparison vs non-comparison, stable vs unstable, in-place vs extra memory, adaptive (faster on nearly sorted data) |

**Two families**

| Family | How it works | Best possible speed | Examples |
|---|---|---|---|
| **Comparison sorts** | Decide order by comparing two elements | Ω(n log n) — a proven lower bound | Bubble, Selection, Insertion, Shell, Merge, Quick, Heap, TimSort |
| **Non-comparison sorts** | Use the *value itself* (digits, range, buckets) | O(n + k), can beat n log n | Counting, Radix, Bucket |

**Four properties to state for every algorithm**

| Property | Meaning | Why it matters |
|---|---|---|
| **Stable** | Equal elements keep their original relative order | Multi-key sorting (sort by date, then by amount) |
| **In-place** | O(1) or O(log n) extra memory | Memory-constrained services |
| **Adaptive** | Faster when input is already partly sorted | Real data is rarely random |
| **Online** | Can sort as elements arrive | Streaming scenarios |

**Key Takeaway:** Pick a sort by its *properties* (stability, memory, input shape), not by name. Any comparison sort needs Ω(n log n); only counting/radix/bucket beat it, and only for restricted data.
 
---

## ❓ Why do we need to know the different sorts?

| Concern | Detail |
|---|---|
| **Business problem** | Statements sorted by date, leaderboards, top-N risky loans, reconciliation of two ledgers, regulatory reports in account order |
| **Technical problem** | "Just call `sort()`" fails when the data is huge, nearly sorted, full of duplicates, needs a stable multi-key order, or has a tiny integer range |
| **Advantages of knowing** | You choose the right tool, explain JDK behaviour, and avoid O(n²) traps in production |
| **Limitation of naive approaches** | Bubble/selection/insertion are O(n²): 40,000 elements took ~1.9 s with bubble sort versus ~3 ms with `Arrays.sort` (measured below) |

**Key Takeaway:** The difference between O(n²) and O(n log n) is the difference between a batch finishing in seconds versus hours.
 
---

## ⚙️ Internal Working

### The three core strategies

```
 INCREMENTAL (insertion, selection, bubble)     DIVIDE & CONQUER (merge, quick)      DISTRIBUTION (counting, radix, bucket)
 -------------------------------------------    -------------------------------      --------------------------------------
 grow a sorted prefix one element at a time     split -> sort parts -> combine       no comparisons: place by value/digit
 O(n^2)                                         O(n log n)                           O(n + k)
```

### Algorithm-by-algorithm

| # | Algorithm | How it works (one line) | Real-life analogy |
|---|---|---|---|
| 1 | **Bubble** | Swap adjacent out-of-order pairs; the largest "bubbles" to the end each pass | Bubbles rising in water |
| 2 | **Selection** | Find the minimum of the unsorted part, put it at the front | Picking the shortest person to stand first in a line |
| 3 | **Insertion** | Take the next item and insert it into its place in the sorted prefix | Sorting playing cards in your hand |
| 4 | **Shell** | Insertion sort over shrinking gaps so distant items move fast | Pre-sorting a deck in big jumps, then fine-tuning |
| 5 | **Merge** | Split in half, sort each half, merge two sorted halves | Two sorted stacks of cheques merged into one |
| 6 | **Quick** | Choose a pivot, partition smaller/equal/larger, recurse | Splitting a class into "shorter" and "taller" than one student |
| 7 | **Heap** | Build a max-heap, repeatedly move the max to the end | Tournament bracket, champion removed each round |
| 8 | **Counting** | Count occurrences per value, derive positions from prefix sums | Tallying votes per candidate |
| 9 | **Radix (LSD)** | Stable counting sort digit by digit, least significant first | Post office sorting by last digit of the PIN, then the next |
| 10 | **Bucket** | Spread into value-range buckets, sort each, concatenate | Sorting letters into A–Z pigeonholes |

### Merge sort flow

```
 [38 27 43 3 9 82 10]
        /            \
 [38 27 43]        [3 9 82 10]          <- divide
   /     \           /      \
[38]  [27 43]     [3 9]   [82 10]
        / \        / \      / \
      [27][43]   [3][9]  [82][10]
        \ /        \ /      \ /
      [27 43]     [3 9]    [10 82]      <- merge (compare heads, take smaller; <= keeps stability)
   \     /           \      /
  [27 38 43]       [3 9 10 82]
        \            /
   [3 9 10 27 38 43 82]
```

### Quick sort partition flow (3-way, as implemented)

```
 pivot = 5         [ 7 2 5 9 5 1 8 ]
                     |
   walk i, keep three zones:
   [ < pivot ][ == pivot ][ unexplored ][ > pivot ]
        lt          i                      gt
   result:  [ 2 1 ][ 5 5 ][ 9 8 7 ]   -> recurse only on the outer zones
```

**Key Takeaway:** O(n²) sorts grow a sorted prefix; O(n log n) sorts divide and conquer; O(n) sorts exploit the value distribution.
 
---

## 🏗 Architecture / Internal Components

### What the JDK actually uses

| API | Algorithm | Stable | Why |
|---|---|---|---|
| `Arrays.sort(int[]/long[]/double[]...)` | **Dual-Pivot Quicksort** (with fallbacks for bad inputs, insertion sort for tiny ranges) | No — and irrelevant: equal primitives are indistinguishable | Fastest in practice, cache-friendly, in place |
| `Arrays.sort(Object[])`, `Collections.sort`, `List.sort` | **TimSort** (hybrid merge + insertion, since Java 7) | **Yes** | Objects need stability, and `compareTo` is expensive so fewer comparisons win |
| `Arrays.parallelSort(...)` | Fork/Join parallel merge of sorted chunks | Same as the underlying sort | Large arrays; falls back to sequential below ~8K elements |
| `Stream.sorted()` | Same as above (collects, then `Arrays.sort`/TimSort) | Stable for ordered streams | Convenience |
| `TreeMap` / `TreeSet` / `PriorityQueue` | Red-black tree / binary heap | — | Keep data *continuously* ordered (O(log n) per insert) |

### TimSort in brief

| Component | Responsibility |
|---|---|
| **Run detection** | Finds existing ascending/descending sequences ("runs") in the data |
| **Minrun** | Extends short runs with insertion sort to a minimum length (~32–64) |
| **Merge stack** | Merges runs with rules that keep merges balanced |
| **Galloping mode** | Skips ahead when one run keeps winning a merge |
| **Result** | O(n) on already-sorted data, O(n log n) worst case, stable, O(n) extra space |

### Comparator and Comparable

| Concept | Role |
|---|---|
| `Comparable<T>` | The natural order, defined inside the class |
| `Comparator<T>` | An external order; composable with `thenComparing`, `reversed`, `nullsFirst` |
| **Contract** | Must be consistent, antisymmetric and transitive; otherwise TimSort may throw `IllegalArgumentException: Comparison method violates its general contract!` |

**Key Takeaway:** The JDK already picked the right algorithm for each case: quicksort for primitives, TimSort for objects. Your job is to supply a correct comparator and choose the right *data structure*.
 
---

## 🔄 Visual Flow

### Choosing a sorting method

```
                       +----------------------+
                       |  What are you sorting?|
                       +----------+-----------+
                                  |
            +---------------------+----------------------+
            |                                            |
   primitives / small ints                          objects / records
            |                                            |
   small value range (k)?                        need stable multi-key?
     yes -> Counting / Radix                       yes -> List.sort / TimSort
     no  -> Arrays.sort (DPQS)                     |
            |                                 data too big for RAM?
   huge array, multi-core?                      yes -> External merge sort
     yes -> Arrays.parallelSort                       (sort chunks, k-way merge)
                                                no  -> done
   only need the top K?  -> PriorityQueue (O(n log k)), do NOT fully sort
   data arrives continuously? -> TreeMap / PriorityQueue
```

### Traditional flowchart (renders in Mermaid-aware viewers; the ASCII tree above is the fallback for Word/PDF)

```mermaid
flowchart TD
    A([Start: data must be ordered]) --> B{What do you need?}
    B -- Only the top K --> C[PriorityQueue of size K<br/>O n log k]
    B -- Order kept while data changes --> D[TreeMap / TreeSet / Redis sorted set]
    B -- Everything sorted --> E{Fits in memory?}
    E -- No --> F[External merge sort<br/>sort chunks, k-way merge]
    E -- Yes --> G{Objects or primitives?}
    G -- Objects --> H[List.sort / Arrays.sort<br/>TimSort, stable]
    G -- Primitives --> I{Small integer range?}
    I -- Yes --> J[Counting or Radix sort<br/>O n + k]
    I -- No --> K[Arrays.sort<br/>Dual-Pivot Quicksort<br/>parallelSort if huge]
```

**Key Takeaway:** Ask *what do I need from the order* (everything, top-K, continuously maintained?) before asking *how to sort*.
 
---

## 💻 Code Examples

> All code below is from `SortingAlgorithms.java` and `Snippets.java` and was compiled and run (Java 21).

### Basic Examples — the O(n²) family

```java
// BUBBLE SORT - O(n^2), O(n) best with the swapped flag, stable, in place
static void bubbleSort(int[] a) {
    for (int pass = 0; pass < a.length - 1; pass++) {
        boolean swapped = false;                       // no swaps in a pass => already sorted, stop early
        for (int i = 0; i < a.length - 1 - pass; i++) {
            if (a[i] > a[i + 1]) { swap(a, i, i + 1); swapped = true; }
        }
        if (!swapped) break;
    }
}
 
// SELECTION SORT - O(n^2) always, NOT stable, but only n-1 swaps (useful when writes are expensive)
static void selectionSort(int[] a) {
    for (int i = 0; i < a.length - 1; i++) {
        int min = i;
        for (int j = i + 1; j < a.length; j++) if (a[j] < a[min]) min = j;   // find the minimum
        if (min != i) swap(a, i, min);
    }
}
 
// INSERTION SORT - O(n) best, O(n^2) worst, stable, adaptive. Best for small or nearly sorted data
static void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) { a[j + 1] = a[j]; j--; }   // shift larger elements right
        a[j + 1] = key;                                          // drop the key in its slot
    }
}
```

### Intermediate Examples — O(n log n)

```java
// MERGE SORT - O(n log n) always, O(n) space, stable
static void mergeSort(int[] a) {
    if (a.length < 2) return;
    mergeSort(a, new int[a.length], 0, a.length - 1);          // one reusable buffer, not one per call
}
private static void mergeSort(int[] a, int[] tmp, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;                              // (lo+hi)/2 can overflow int
    mergeSort(a, tmp, lo, mid);
    mergeSort(a, tmp, mid + 1, hi);
    int i = lo, j = mid + 1, k = lo;
    while (i <= mid && j <= hi) tmp[k++] = (a[i] <= a[j]) ? a[i++] : a[j++];   // <= keeps stability
    while (i <= mid) tmp[k++] = a[i++];
    while (j <= hi)  tmp[k++] = a[j++];
    System.arraycopy(tmp, lo, a, lo, hi - lo + 1);
}
 
// QUICK SORT - O(n log n) average, O(n^2) worst, O(log n) stack, NOT stable
// Random pivot defeats adversarial/sorted input; 3-way partition handles many duplicates
private static final Random RND = new Random(42);
private static void quickSort(int[] a, int lo, int hi) {
    while (lo < hi) {
        swap(a, lo + RND.nextInt(hi - lo + 1), lo);            // random pivot to the front
        int pivot = a[lo], lt = lo, i = lo + 1, gt = hi;
        while (i <= gt) {                                      // [lo,lt) < pivot, [lt,i) == pivot, (gt,hi] > pivot
            if      (a[i] < pivot) swap(a, lt++, i++);
            else if (a[i] > pivot) swap(a, i, gt--);
            else                   i++;
        }
        // recurse into the SMALLER side and loop on the larger => stack depth O(log n), no StackOverflowError
        if (lt - lo < hi - gt) { quickSort(a, lo, lt - 1); lo = gt + 1; }
        else                   { quickSort(a, gt + 1, hi); hi = lt - 1; }
    }
}
 
// HEAP SORT - O(n log n) always, O(1) space, NOT stable. Guaranteed worst case, poor cache locality
static void heapSort(int[] a) {
    int n = a.length;
    for (int i = n / 2 - 1; i >= 0; i--) siftDown(a, i, n);    // build max-heap in O(n)
    for (int end = n - 1; end > 0; end--) {
        swap(a, 0, end);                                       // current max goes to its final slot
        siftDown(a, 0, end);                                   // restore the heap on the remaining part
    }
}
private static void siftDown(int[] a, int i, int n) {
    while (true) {
        int l = 2 * i + 1, r = l + 1, largest = i;
        if (l < n && a[l] > a[largest]) largest = l;
        if (r < n && a[r] > a[largest]) largest = r;
        if (largest == i) return;
        swap(a, i, largest);
        i = largest;
    }
}
```

### Shell, Counting, Radix and Bucket

```java
// SHELL SORT - insertion sort with shrinking gaps; ~O(n^1.3) in practice, O(1) space, NOT stable
static void shellSort(int[] a) {
    for (int gap = a.length / 2; gap > 0; gap /= 2)
        for (int i = gap; i < a.length; i++) {
            int tmp = a[i], j = i;
            while (j >= gap && a[j - gap] > tmp) { a[j] = a[j - gap]; j -= gap; }
            a[j] = tmp;
        }
}
 
// COUNTING SORT - O(n + k), stable. Supports negatives by offsetting with the minimum
static void countingSort(int[] a) {
    if (a.length < 2) return;
    int min = Arrays.stream(a).min().getAsInt(), max = Arrays.stream(a).max().getAsInt();
    int[] count = new int[max - min + 1];
    for (int v : a) count[v - min]++;
    for (int i = 1; i < count.length; i++) count[i] += count[i - 1];          // prefix sums = end positions
    int[] out = new int[a.length];
    for (int i = a.length - 1; i >= 0; i--) out[--count[a[i] - min]] = a[i];  // walk backwards => stable
    System.arraycopy(out, 0, a, 0, a.length);
}
 
// RADIX SORT (LSD) - O(d * (n + b)), stable, non-negative ints. Counting sort on each decimal digit
static void radixSort(int[] a) {
    if (a.length < 2) return;
    int max = Arrays.stream(a).max().getAsInt();
    for (long exp = 1; max / exp > 0; exp *= 10) countingByDigit(a, exp);     // units, tens, hundreds...
}
// (countingByDigit = counting sort keyed on (v / exp) % 10; see companion file)
 
// BUCKET SORT - O(n + k) average for uniformly spread data, O(n^2) worst case when everything lands in one bucket
// (see companion file: spread by value range, sort each small bucket, concatenate)
```

### Production Example — multi-key sort of trades (stability and comparators)

```java
record Trade(String id, int amount) {}
 
// Amount DESCENDING, then id ASCENDING. reversed() applies only to what it is called on - the chain BEFORE it
trades.sort(Comparator.comparingInt(Trade::amount).reversed()
                      .thenComparing(Trade::id));
// -> [T1, T3, T2, T4]
 
// TRAP: reversed() at the END reverses the WHOLE chain (amount desc AND id desc)
trades.sort(Comparator.comparingInt(Trade::amount).thenComparing(Trade::id).reversed());
// -> [T3, T1, T4, T2]   (ties now come out in reverse id order)
 
// TRAP: subtraction comparator overflows
Arrays.sort(big, (a, b) -> a - b);          // [2147483647, -5]  WRONG
Arrays.sort(big, Integer::compare);         // [-5, 2147483647]  correct
 
// Null-safe ordering
names.sort(Comparator.nullsFirst(Comparator.naturalOrder()));
```

### Production Example — top-K without sorting everything

```java
// Top-3 largest from n items in O(n log k) time and O(k) memory, using a min-heap of size k
PriorityQueue<Integer> heap = new PriorityQueue<>();
for (int v : data) {
    heap.offer(v);
    if (heap.size() > k) heap.poll();        // evict the smallest so only the k largest remain
}
// heap now holds the 3 largest: [9, 8, 7] for {5,1,9,3,7,2,8}
```

### Spring Boot / JPA example — let the database sort (not compiled here)

```java
// Sorting and paging belong in SQL (ORDER BY with an index), not in Java memory
Pageable page = PageRequest.of(0, 50,
        Sort.by(Sort.Order.desc("exposureAmount"), Sort.Order.asc("loanId")));  // deterministic tie-break on the key
Page<LoanExposure> top = loanRepository.findByPortfolio(portfolioId, page);
```

**Key Takeaway:** In production you rarely hand-write a sort. You write a *correct comparator*, pick *top-K or full sort*, and push ordering into the database when the data lives there.
 
---

## 🏦 Real Production Example

| Domain | Sorting problem | Right approach |
|---|---|---|
| **Online Banking** | Statement shown newest first, ties by transaction id | `ORDER BY posted_at DESC, txn_id DESC` with a composite index; stable, deterministic tie-break |
| **Payment Gateway** | Reconcile 20M settlement records against 20M bank records | Sort both by reference id (external merge sort), then a single linear merge-join pass |
| **Loan Processing / Credit Risk** | Rank the top 100 riskiest exposures out of 50M loans | `PriorityQueue` of size 100 (O(n log 100)), not a full sort |
| **End-of-day batch** | 500M trades larger than the heap | **External merge sort**: sort chunks that fit in memory, write runs to disk, k-way merge with a heap |
| **Insurance** | Claims ordered by severity then submission time | Stable sort, or one comparator with both keys |
| **E-Commerce** | Product listing sorted by rating, ties by price | Database sort with pagination; avoid loading everything into the JVM |
| **Ticket Booking** | Waiting list served by priority, then arrival | `PriorityQueue` with a comparator (priority, sequence number) to keep FIFO on ties |
| **Microservices** | Merge sorted event streams from several partitions | k-way merge using a min-heap on event timestamps |

```
 EXTERNAL MERGE SORT (data larger than memory)
 
 [ 500M trades on disk ]
        |  read 5M at a time
        v
 [ sort chunk in RAM ] --> run1.dat  run2.dat  run3.dat ... run100.dat   (each sorted)
        |
        v
 [ k-way merge using a min-heap of 100 heads ] --> [ fully sorted output ]
        total time O(n log n), memory O(chunk + k)
```

**Key Takeaway:** Real systems rarely sort a plain `int[]`. They merge sorted streams, keep top-K, or push ordering into an indexed database.
 
---

## ⚠ Common Mistakes

| ❌ Wrong approach | ⚠ Problem / production impact | ✅ Correct approach |
|---|---|---|
| Hand-rolled bubble/selection sort in a service | O(n²): a 40,000-element sort took ~1.9 s vs ~3 ms; latency spikes under load | `Arrays.sort` / `List.sort` |
| `(a, b) -> a - b` comparator | Integer overflow gives a wrong order with no exception, a silent data bug | `Integer.compare(a, b)` or `Comparator.comparingInt` |
| `.reversed()` at the end of a `thenComparing` chain | Reverses *every* key, so tie-breaks flip too (the `tree`/`door` bug) | Put `reversed()` right after the key it applies to, or use `Comparator.reverseOrder()` per key |
| Inconsistent comparator (random, or compares mutable state) | `IllegalArgumentException: Comparison method violates its general contract!` in production | Deterministic, transitive comparator on immutable keys |
| `(lo + hi) / 2` in merge/binary search | Overflows for very large arrays | `lo + (hi - lo) / 2` |
| Quicksort with fixed first/last pivot and Lomuto partition | O(n²) and deep recursion on sorted or all-equal input, possible `StackOverflowError` | Random or median-of-three pivot, 3-way partition, recurse on the smaller side |
| Assuming `Arrays.sort(int[])` is stable | Irrelevant for primitives, but wrong to assume for algorithms you write on objects | Use object sorts (TimSort) when stability matters |
| Sorting everything to get the top 10 | O(n log n) time and full memory | `PriorityQueue` of size k |
| Sorting in Java what the database already indexes | Pulls millions of rows into the heap | `ORDER BY` + index + pagination |
| Sorting repeatedly inside a loop | O(n² log n) accumulations | Sort once, or keep a `TreeMap`/`PriorityQueue` |

**Key Takeaway:** Most production sorting bugs come from *comparators and data-structure choice*, not from the algorithm itself.
 
---

## ✅ Best Practices

- **Coding standards:** Prefer `Comparator.comparing(...)`, `thenComparing`, `nullsFirst` over hand-written `compare`; extract comparators into named constants.
- **Correctness:** Use `Integer.compare`/`Long.compare`; always add a deterministic tie-breaker (unique id) for reproducible output and stable pagination.
- **Performance:** Use primitive arrays (`int[]`) over `Integer[]` when you can (no boxing, better cache locality); `Arrays.parallelSort` for very large arrays on multi-core machines.
- **Thread safety:** Never sort a collection other threads are modifying. `Collections.sort` on a `CopyOnWriteArrayList` copies; sort a snapshot copy instead.
- **Scalability:** Sort in the database with an index; for huge files use an external merge sort.
- **Logging:** Log input size and duration of large sorts; log the sort keys for reproducible reports.
- **Monitoring:** Watch GC and heap during large sorts (`Integer[]` of millions creates object pressure); alert on batch-duration drift.
- **Testing:** Property-test against `Arrays.sort`; include empty, single, sorted, reversed, all-equal and duplicate-heavy inputs.

**Key Takeaway:** Correct comparators + deterministic tie-breaks + "sort in the database" cover 90% of production needs.
 
---

## ⚡ Performance Considerations

**Measured here** (n = 40,000 random ints, single run on Java 21, no JIT warm-up control, so *indicative only*):

| Algorithm | Time (ms) | Algorithm | Time (ms) |
|---|---|---|---|
| Bubble | ~1,860 | Heap | ~4 |
| Selection | ~295 | Counting | ~4–5 |
| Insertion | ~225 | Radix | ~2 |
| Shell | ~4 | Bucket | ~5 |
| Merge | ~15 | `Arrays.sort` | ~3 |
| Quick | ~3 | | |

| Dimension | Consideration |
|---|---|
| **CPU / time complexity** | n² → n log n gives orders of magnitude; constants still matter (quicksort beats heapsort in practice) |
| **Memory** | Merge sort and TimSort need O(n); quick/heap/insertion are in place; boxing `Integer[]` multiplies memory several-fold |
| **Cache** | Quicksort scans sequentially (cache-friendly); heap sort jumps around the array (cache-unfriendly) |
| **Scalability** | `parallelSort` uses the Fork/Join common pool; external sort for data beyond RAM |
| **Network / IO** | For remote data, sort at the source (SQL), not after transfer |
| **Caching** | Cache sorted results if the data changes rarely; do not re-sort on every request |
| **Thread usage** | `parallelSort` competes with other tasks for the common pool; avoid it inside already-parallel code |

**Key Takeaway:** Complexity class first, then memory layout (primitives, cache), then parallelism.
 
---

## ⚖ Trade-offs

| Choice | ✅ Advantages | ❌ Disadvantages | Use when | Avoid when |
|---|---|---|---|---|
| **Insertion sort** | Simple, adaptive, stable, O(1) space | O(n²) worst | Tiny or nearly sorted arrays (used inside TimSort and DPQS) | Large random data |
| **Merge sort** | Guaranteed O(n log n), stable, great for linked lists and external sort | O(n) extra memory | Stability needed, data on disk, linked lists | Tight memory on arrays |
| **Quick sort** | Fastest average, in place, cache-friendly | O(n²) worst, not stable | General-purpose primitive sorting | Need stability or strict worst-case |
| **Heap sort** | O(n log n) guaranteed, O(1) space | Not stable, slow constants | Hard real-time worst-case, memory-tight | Where speed on average matters |
| **Counting / Radix** | Linear time | Only integer-like keys; needs O(k) or O(n) extra | Small value range (ages, scores, ids of fixed width) | Wide ranges, floating point, strings of varying length |

**Real-life analogy:** Quicksort is a fast-moving sorting clerk who occasionally has a bad day. Merge sort is a slower, methodical team that never has a bad day but needs extra desks. Heap sort is the careful clerk with no extra desk and a slow routine.

**Key Takeaway:** Every sort trades time, memory and stability. Name the trade-off when you pick one.
 
---

## 📊 Comparison Table — the Sorting Cheat Sheet

| Algorithm | Best | Average | Worst | Space | Stable | In-place | Adaptive | Best use case |
|---|---|---|---|---|---|---|---|---|
| **Bubble** | O(n)* | O(n²) | O(n²) | O(1) | ✅ | ✅ | ✅* | Teaching only |
| **Selection** | O(n²) | O(n²) | O(n²) | O(1) | ❌ | ✅ | ❌ | Minimise number of writes (n−1 swaps) |
| **Insertion** | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ | ✅ | Small or nearly sorted data; online |
| **Shell** | O(n log n) | ~O(n^1.3) | O(n²) | O(1) | ❌ | ✅ | ✅ | Medium arrays, no recursion allowed |
| **Merge** | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | ❌ | ❌ | Stable sort, linked lists, external sorting |
| **Quick** | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | ✅ | ❌ | General-purpose in-memory arrays |
| **Heap** | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | ✅ | ❌ | Guaranteed worst case, top-K via heap |
| **Counting** | O(n + k) | O(n + k) | O(n + k) | O(n + k) | ✅ | ❌ | ❌ | Small integer range |
| **Radix (LSD)** | O(d(n + b)) | O(d(n + b)) | O(d(n + b)) | O(n + b) | ✅ | ❌ | ❌ | Fixed-width integers or strings |
| **Bucket** | O(n + k) | O(n + k) | O(n²) | O(n + k) | ✅** | ❌ | ❌ | Uniformly distributed decimals |
| **TimSort** (JDK objects) | O(n) | O(n log n) | O(n log n) | O(n) | ✅ | ❌ | ✅ | Default for objects |
| **Dual-Pivot Quicksort** (JDK primitives) | O(n log n) | O(n log n) | O(n log n)† | O(log n) | ❌ | ✅ | ✅ | Default for primitives |

\* with the early-exit flag · \*\* if each bucket uses a stable sort · † the JDK adds fallbacks so degenerate inputs do not go quadratic · `k` = value range, `d` = digits, `b` = base

### One-glance decision table

| If you see… | Say… |
|---|---|
| "Sort objects, keep equal ones in order" | Stable: TimSort / merge sort |
| "Array of ints, ages 0–120" | Counting sort |
| "Nearly sorted" | Insertion sort / TimSort (adaptive) |
| "Only need the top 10 of 50M" | Min-heap of size 10 |
| "File bigger than RAM" | External merge sort |
| "Guarantee O(n log n) and O(1) space" | Heap sort |
| "Fastest in-memory for primitives" | Quicksort (what `Arrays.sort` uses) |
| "Sort a linked list" | Merge sort (O(1) extra with relinking) |

**Key Takeaway:** Memorise the table's *shape*: n² for the three simple sorts, n log n for merge/quick/heap, linear for counting/radix/bucket, and the stability column.
 
---

## 🎯 Interview Questions

| # | Question | Expected answer | Follow-up |
|---|---|---|---|
| 1 | Which sort does `Arrays.sort(int[])` use, and what about `Arrays.sort(Object[])`? | Primitives: Dual-Pivot Quicksort, fast and in place. Objects: TimSort, a stable hybrid of merge and insertion sort (since Java 7). | *Why different algorithms?* Stability is meaningless for primitives; for objects it matters, and merge-based sorts do fewer expensive comparisons. |
| 2 | What does "stable" mean and when does it matter? | Equal elements keep their input order. It matters for multi-key sorting, e.g. sort by amount after sorting by date. | *Which of your sorts are stable?* Bubble, insertion, merge, counting, radix; not selection, quick, heap, shell. |
| 3 | Why is quicksort's worst case O(n²) and how do you avoid it? | Bad pivots (min/max each time, as with sorted input and a fixed pivot) give unbalanced partitions. Use a random or median-of-three pivot, and 3-way partition for duplicates. | *How do you avoid stack overflow?* Recurse on the smaller partition and loop on the larger: O(log n) stack. |
| 4 | Why can't a comparison sort beat O(n log n)? | A decision tree must distinguish n! orderings, so its height is at least log₂(n!) ≈ n log n. | *How do counting/radix beat it?* They do not compare; they use the key's value, so they need restricted keys. |
| 5 | Merge sort vs quicksort — which and why? | Merge: guaranteed n log n, stable, needs O(n). Quick: faster in practice, in place, but unstable with an n² worst case. | *Which for a linked list?* Merge sort: no random access needed and O(1) extra space. |
| 6 | When is insertion sort the best choice? | Small arrays and nearly sorted data: O(n) when sorted, low overhead. | *Where does the JDK use it?* Inside TimSort (short runs) and quicksort (tiny ranges). |
| 7 | Explain heap sort and why it is rarely used in practice. | Build a max-heap in O(n), then extract the max n times at O(log n). It is guaranteed n log n and in place, but cache-unfriendly and unstable. | *Where does a heap shine?* Top-K, priority scheduling, k-way merge. |
| 8 | How do you find the top K elements efficiently? | Min-heap of size K: O(n log K) time and O(K) memory; or quickselect for O(n) average. | *Why not sort?* O(n log n) and needs all data in memory. |
| 9 | How would you sort 500M records that do not fit in memory? | External merge sort: sort chunks in RAM, write sorted runs, do a k-way merge with a min-heap. | *How do you choose chunk size and k?* Chunk = available memory; k limited by file handles/buffer memory. |
| 10 | What is TimSort? | Finds natural runs, extends short ones with insertion sort, merges them with balanced rules and galloping. O(n) on sorted data, O(n log n) worst, stable. | *Why does real data suit it?* Real data often has pre-existing order. |
| 11 | What is wrong with `(a, b) -> a - b`? | Integer subtraction can overflow, giving the wrong sign and a wrong order silently. Use `Integer.compare`. | *Show an example.* `Integer.MAX_VALUE - (-5)` overflows to negative. |
| 12 | What does "Comparison method violates its general contract" mean? | Your comparator is not consistent or transitive (random, or uses mutable state), and TimSort detected it. | *How do you prevent it?* Deterministic comparator on immutable keys; test with sorted-order properties. |
| 13 | When would you choose counting or radix sort? | Integer-like keys with a small range (counting) or fixed-width keys (radix): linear time. | *What are the costs?* Extra memory O(n + k), no use for wide ranges or floating point. |
| 14 | What does `Arrays.parallelSort` do and when is it worth it? | Splits the array, sorts chunks in the Fork/Join common pool and merges. Worthwhile for large arrays (tens of thousands of elements and more) on multi-core machines. | *Risks?* Competes for the common pool; no gain for small inputs. |
| 15 | `TreeMap` vs sorting a `List` repeatedly? | TreeMap keeps order incrementally at O(log n) per insert; sorting a list each time costs O(n log n) per sort. | *When is the list better?* Bulk-load once, read many times. |
| 16 | Is a sort that is "stable" also "adaptive"? | Different properties. Stable concerns equal elements; adaptive concerns speed on nearly sorted data. Insertion sort and TimSort are both; heap sort is neither. | *Example of stable but not adaptive?* Merge sort (the textbook version). |
| 17 | Why does selection sort do the fewest writes? | At most n−1 swaps, because it swaps once per pass after finding the minimum. | *When does that matter?* Flash/EEPROM or any medium where writes are costly. |
| 18 | How would you sort by several keys? | One comparator with `thenComparing`, or sort by the least significant key then the most significant using a stable sort. | *What goes wrong with an unstable sort?* Earlier ordering is lost for ties. |

**Key Takeaway:** Interviewers test *reasoning*: why a worst case occurs, when stability matters, and which tool fits the data shape.
 
---

## 🧠 Scenario-Based Questions

| Scenario | Strong answer |
|---|---|
| **What happens if** you run a fixed-pivot quicksort on an already sorted 1M array? | Partitions become 0 and n−1, giving O(n²) time and recursion depth up to n, so likely a `StackOverflowError`. Fix: random pivot, smaller-side recursion. |
| **What happens if** two trades have equal amounts and you sort with an unstable algorithm? | Their relative order (arrival time) can change; downstream reports become non-deterministic. Use a stable sort or add a unique tie-breaker. |
| **How would you optimise** a nightly job that sorts 100M loans and then picks the top 1000? | Replace the full sort with a size-1000 heap; or push `ORDER BY ... LIMIT 1000` into the database using an index. |
| **How would you troubleshoot** a service whose response time spikes on a statement endpoint? | Profile; check whether sorting happens in Java on large lists, whether the sort key is indexed in SQL, and whether a comparator does expensive work (parsing, DB calls) per comparison. |
| **How would you design** a leaderboard with millions of players and live updates? | Redis sorted set (skip list, O(log n) updates) or a `TreeMap`/balanced structure; do not re-sort the full list per update. |
| **How would you design** reconciliation of two 20M-row files? | Sort both by key (external merge sort if needed), then one linear two-pointer pass to find matches and breaks. |
| **What happens if** your comparator uses `Math.random()`? | Violates the contract; TimSort may throw `IllegalArgumentException` or give inconsistent results. To shuffle, use `Collections.shuffle`. |

**Key Takeaway:** For scenarios, state the bottleneck first (algorithm, comparator or data structure) and then the fix.
 
---

## 🛠 Debugging Tips

| Area | Technique |
|---|---|
| **Production issues** | Slow endpoints (sorting big lists in Java), wrong ordering from overflowing comparators, `IllegalArgumentException` from broken comparators, unstable pagination with non-unique sort keys |
| **Logs** | Log input size, sort key and elapsed time for large sorts; log comparator inputs only in debug and on a sample |
| **Monitoring** | Batch duration trend, GC pauses (boxing), heap use during sorting, slow-query logs for `ORDER BY` without an index |
| **Troubleshooting** | Run `EXPLAIN` on the SQL; check for `filesort`/`Sort` nodes; confirm the index matches the `ORDER BY` columns in order |
| **Debugging techniques** | Reproduce with a tiny dataset; assert `isSorted` after sorting; property-test comparators for antisymmetry and transitivity; compare against `Arrays.sort` as the oracle |
| **Stack traces** | `TimSort.mergeLo/mergeHi` + "violates its general contract" points at the *comparator*, not at TimSort |

**Key Takeaway:** When ordering looks wrong or slow, suspect the comparator, the missing tie-break or a missing index before you suspect the algorithm.
 
---

## 📌 When to Use Which Sort

- **`Arrays.sort` / `List.sort`:** the default, almost always.
- **Insertion sort:** tiny arrays, nearly sorted data, streaming insert.
- **Merge sort / TimSort:** stable ordering, linked lists, external sorting, merging sorted feeds.
- **Quicksort:** in-memory primitive arrays when stability is not needed.
- **Heap / `PriorityQueue`:** top-K, scheduling, k-way merge, guaranteed worst case.
- **Counting / Radix:** bounded integer keys such as ages, ratings, fixed-width IDs and dates.
- **Bucket sort:** uniformly distributed decimals.
- **`TreeMap` / Redis sorted set:** data that must stay ordered while it changes.

## 🚫 When NOT to Use

- **Bubble/selection sort:** in any production code path (only for teaching or tiny constant inputs).
- **Full sort for top-K:** use a heap.
- **Counting sort for wide ranges:** a range of 10⁹ allocates gigabytes for a few values.
- **Quicksort with a naive pivot:** on untrusted or sorted input.
- **Sorting in Java what the database can sort with an index.**
- **`parallelSort` on small arrays** or inside code that is already parallel.

**Key Takeaway:** "Don't sort at all" (heap, index, sorted structure) is often the best answer.
 
---

## 💡 Interview Tips

| Topic | Guidance |
|---|---|
| **What the interviewer expects** | Complexity with reasons, stability, in-place or not, and the JDK's choices. A senior candidate also brings top-K, external sort and comparator pitfalls without being asked. |
| **Common mistakes** | Reciting complexity without explaining *why*; forgetting stability; saying quicksort is always O(n log n); not knowing what the JDK uses; `a - b` comparators. |
| **How to answer confidently** | Structure: *idea → complexity → space/stability → when to use → what the JDK does.* Draw the partition or merge on the whiteboard. |
| **Likely follow-ups** | "Implement merge sort", "sort a linked list", "top-K", "sort 1 TB of data", "why TimSort?", "make it stable", "sort by two keys". |
| **Coding-round tip** | Write merge sort or quicksort cleanly with the `mid = lo + (hi - lo) / 2` form, handle empty and single-element arrays, and state the complexity afterwards. |

**Learning resources:** see *Useful Resources* near the end of this handbook.

**Key Takeaway:** Lead with the idea, then complexity, then trade-offs, then the JDK, in that order.
 
---

## 📝 Short Conclusion Summary

Sorting algorithms split into comparison sorts, which cannot beat O(n log n), and non-comparison sorts such as counting and radix, which are linear for restricted keys. Bubble, selection and insertion are O(n²) and suit only tiny or nearly sorted data; merge sort gives stable guaranteed O(n log n) at O(n) space; quicksort is the fastest in memory but unstable with an n² worst case unless the pivot is randomised; heap sort gives in-place guaranteed O(n log n). The JDK uses Dual-Pivot Quicksort for primitives and TimSort for objects because stability matters only for objects. In production the real decisions are correct comparators, deterministic tie-breaks, top-K via a heap, sorting in the database with an index, and external merge sort when data exceeds memory.
 
---

## ⚡ TL;DR

| Topic | Summary |
|---|---|
| **Purpose** | Order data to enable search, merge, ranking and reporting |
| **Internal Working** | Incremental (n²), divide-and-conquer (n log n), or distribution by value (linear) |
| **Best For** | `Arrays.sort`/`List.sort` by default; counting for small int ranges; heap for top-K; external merge for huge data |
| **Avoid** | Bubble/selection in production; full sort when you need top-K; fixed-pivot quicksort; `a - b` comparators |
| **Advantages** | n log n scales; stable sorts support multi-key ordering; non-comparison sorts run in linear time |
| **Disadvantages** | Stable sorts cost O(n) memory; quicksort is unstable with an n² worst case; counting/radix need restricted keys |
| **Performance** | n = 40,000 in this run: bubble ~1.9 s, insertion ~0.22 s, merge ~15 ms, quick ~3 ms, `Arrays.sort` ~3 ms |
| **Interview Keyword** | Stable · in-place · adaptive · n log n lower bound · TimSort · dual-pivot quicksort · top-K heap · external merge sort |
 
---

## 🚀 30-Second Interview Answer

"Sorting algorithms fall into two families. Comparison sorts can't beat O(n log n); the simple ones, bubble, selection and insertion, are O(n²), so I only use insertion sort for tiny or nearly sorted data. Merge sort is stable with guaranteed n log n but needs O(n) extra space. Quicksort is the fastest in memory but unstable, and its worst case is n² unless you randomise the pivot. Heap sort is in place with guaranteed n log n. For bounded integer keys, counting or radix sort runs in linear time. In Java, `Arrays.sort` on primitives uses dual-pivot quicksort, and on objects it uses TimSort, which is stable and adaptive. In real systems I rarely write a sort. I care about a correct comparator, a deterministic tie-break, top-K through a heap instead of a full sort, sorting in the database with an index, and external merge sort when the data doesn't fit in memory."
 
---

## 🚀 Cheat Sheet for Interview Preparation

Read each line aloud once; every row is a 10–20 second answer, and the five "power answers" at the bottom are the 30–60 second versions.

| Ask | Say this |
|---|---|
| **Bubble** | "Swap adjacent out-of-order pairs; O(n²), stable, O(n) only with the early-exit flag. I only use it to teach." |
| **Selection** | "Pick the minimum, swap it to the front; O(n²) always, unstable, but at most n−1 swaps." |
| **Insertion** | "Grow a sorted prefix like cards in hand; O(n) on sorted data, O(n²) worst, stable. Ideal for small or nearly sorted input." |
| **Shell** | "Insertion sort over shrinking gaps so far items move quickly; about O(n^1.3) in practice, unstable, in place." |
| **Merge** | "Split, sort halves, merge; O(n log n) always, stable, O(n) extra space. Best for linked lists and external sorting." |
| **Quick** | "Partition around a pivot; O(n log n) average, O(n²) worst, unstable. A random pivot and 3-way partition make the worst case unlikely." |
| **Heap** | "Build a max-heap, move the max to the end; O(n log n) guaranteed, in place, unstable, cache-unfriendly." |
| **Counting / Radix / Bucket** | "They don't compare. Counting is O(n + k) for small ranges, radix is O(d(n + b)) digit by digit, bucket is O(n + k) for evenly spread data." |
| **Java built-ins** | "Primitives use dual-pivot quicksort; objects use TimSort, which is stable and adaptive." |
| **Stability** | "Equal elements keep their input order; it matters for multi-key sorts such as date then amount." |
| **Lower bound** | "A comparison sort needs Ω(n log n) because n! orderings need a decision tree of height log n!." |

### Five power answers (30–60 seconds)

1. **"Which sort would you use?"** — "By default `Arrays.sort` or `List.sort`. If I need stability or I'm sorting objects, that is TimSort. For a small bounded integer range I'd use counting sort. If I only need the top K, I use a heap of size K, and if the data doesn't fit in memory, an external merge sort."
2. **"Quicksort vs merge sort?"** — "Merge sort guarantees O(n log n) and is stable but uses O(n) extra space. Quicksort is usually faster in memory and in place, but it is unstable and its worst case is O(n²), which a random pivot makes very unlikely. That is why Java uses quicksort for primitives and a merge-based TimSort for objects."
3. **"What is stability and why care?"** — "Stable sorting keeps equal items in their original order. In a trade report sorted by date and then by amount, an unstable sort can scramble the date order inside equal amounts. For primitives it doesn't matter, so Java uses the faster unstable algorithm there."
4. **"How do you get the top 10 of 50 million rows?"** — "I don't sort them all. I keep a min-heap of size 10, which costs O(n log 10) time and O(10) memory, or I push `ORDER BY ... LIMIT 10` into the database with an index."
5. **"Sort data larger than memory?"** — "External merge sort: sort chunks that fit in RAM, write them out as sorted runs, then do a k-way merge with a min-heap. Total time is O(n log n) and memory is bounded by the chunk size."

**Key Takeaway:** Lead with the idea, then complexity, then stability and space, then the Java choice, then the production angle.
 
---

## 📚 Useful Resources

Only links I opened in this session are listed. I could not rank the videos by view count; they are the ones that came back from search and that I could confirm.

| Type | Resource | What you get |
|---|---|---|
| 🎥 YouTube (English) | [CS50 Week 3 lecture (Harvard)](https://youtu.be/iCx3zwK8Ms8) | Bubble, selection and merge sort, big-O notation (O, Ω, Θ), recursion. Course page: [cs50.harvard.edu/x/2025/weeks/3](https://cs50.harvard.edu/x/2025/weeks/3), which also links short per-algorithm videos |
| 🎥 YouTube (English) | [Merge Sort in Data Structure](https://www.youtube.com/watch?v=lf_F_JZejko) (channel: How to crack Java Interview) | Merge sort with a worked example, step-by-step merging and the merge function code. Despite the Abdul Bari name in the title, the channel is not his |
| 🎥 YouTube channel | [Timo Bingmann](https://www.youtube.com/channel/UC9m2XDfCnrS4QTzVBTrD89w) | Channel confirmed; I could not confirm a specific sorting video there, so browse it for sorting visualisations |
| 📖 Book chapter | [Algorithms, 4th ed. — Sorting (Sedgewick & Wayne)](https://algs4.cs.princeton.edu/20sorting) | Sub-pages: [Elementary sorts](https://algs4.cs.princeton.edu/21elementary), [Mergesort](https://algs4.cs.princeton.edu/22mergesort), [Quicksort](https://algs4.cs.princeton.edu/23quicksort) |
| 🧪 Animation | [VisuAlgo — Sorting](https://visualgo.net/sorting) | Animates bubble, selection, insertion, merge, quick, random quick, counting and radix sort on your own input |
| 📘 Official docs | [`java.util.Arrays` (Java SE 21 Javadoc)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html) | States that `sort(int[])` uses a Dual-Pivot Quicksort with O(n log n) performance on all data sets |
| 🏋 Practice (search by name) | LeetCode: Sort an Array (912), Sort Colors (75), Sort List (148), Kth Largest Element in an Array (215), Top K Frequent Elements (347), Merge Intervals (56) | The patterns interviewers reuse: 3-way partition, merge sort on lists, heap top-K, interval sorting. I did not open these pages |

**Key Takeaway:** Watch one lecture for intuition, animate each sort on VisuAlgo, read the Sedgewick chapter for depth, then practise the six problems above.
 
---

## 🎞 Appendix A — Step-by-Step Visual Walkthrough (all 10 sorts)

Each trace below was generated by a script that follows the logic of `SortingAlgorithms.java` step for step and prints every move. Each trace ends in a sorted array, so you can use them to rehearse on a whiteboard.

**Input for sorts 1–7:** `[5, 2, 9, 1, 7, 3]` · counting, radix and bucket sort use their own inputs because they need integer ranges or digits.

```
Legend:  [n] = sorted / final position    <n> = being compared, moved or placed     n = not yet touched
```

### 1. Bubble Sort

*Idea: swap neighbours that are out of order; each pass floats the largest value to the end.*

```
Start       5  2  9  1  7  3 
-- pass 1 (compare up to index 4) --
swap 5<->2  <2><5> 9  1  7  3 
swap 9<->1   2  5 <1><9> 7  3 
swap 9<->7   2  5  1 <7><9> 3 
swap 9<->3   2  5  1  7 <3><9>
end pass 1   2  5  1  7  3 [9]
-- pass 2 (compare up to index 3) --
swap 5<->1   2 <1><5> 7  3 [9]
swap 7<->3   2  1  5 <3><7>[9]
end pass 2   2  1  5  3 [7][9]
-- pass 3 (compare up to index 2) --
swap 2<->1  <1><2> 5  3 [7][9]
swap 5<->3   1  2 <3><5>[7][9]
end pass 3   1  2  3 [5][7][9]
-- pass 4 (compare up to index 1) --
end pass 4   1  2 [3][5][7][9]
no swaps -> already sorted, stop early
```

### 2. Selection Sort

*Idea: find the smallest value in the unsorted part and swap it to the front. Exactly one swap per pass.*

```
Start       5  2  9  1  7  3 
pass 1: min=1 at index 3
   find     <5> 2  9 <1> 7  3 
   swap  -> [1] 2  9  5  7  3 
pass 2: min=2 at index 1
   find     [1]<2> 9  5  7  3 
   swap  -> [1][2] 9  5  7  3 
pass 3: min=3 at index 5
   find     [1][2]<9> 5  7 <3>
   swap  -> [1][2][3] 5  7  9 
pass 4: min=5 at index 3
   find     [1][2][3]<5> 7  9 
   swap  -> [1][2][3][5] 7  9 
pass 5: min=7 at index 4
   find     [1][2][3][5]<7> 9 
   swap  -> [1][2][3][5][7] 9 
```

### 3. Insertion Sort

*Idea: the left part is always sorted. Take the next card, shift larger cards right, drop it into the gap.*

```
Start      [5] 2  9  1  7  3 
take 2, shift 1 right -> <2>[5] 9  1  7  3 
take 9, shift 0 right -> [2][5]<9> 1  7  3 
take 1, shift 3 right -> <1>[2][5][9] 7  3 
take 7, shift 1 right -> [1][2][5]<7>[9] 3 
take 3, shift 3 right -> [1][2]<3>[5][7][9]
```

### 4. Shell Sort

*Idea: insertion sort on elements `gap` apart (gap 3, then 1). Far-away items jump quickly, so the final gap-1 pass has little left to do.*

```
Start       5  2  9  1  7  3 
-- gap = 3: compare items 3 apart --
i=3: 1 moved to index 0  <1> 2  9  5  7  3 
i=4: 7 stays   1  2  9  5 <7> 3 
i=5: 3 moved to index 2   1  2 <3> 5  7  9 
-- gap = 1: compare items 1 apart --
i=1: 2 stays   1 <2> 3  5  7  9 
i=2: 3 stays   1  2 <3> 5  7  9 
i=3: 5 stays   1  2  3 <5> 7  9 
i=4: 7 stays   1  2  3  5 <7> 9 
i=5: 9 stays   1  2  3  5  7 <9>
```

### 5. Merge Sort

*Idea: split until single elements, then merge sorted halves back together (compare the heads, take the smaller; `<=` keeps it stable).*

```
DIVIDE
[5 2 9 1 7 3]
  [5 2 9]
    [5 2]
      [5]
      [2]
    [9]
  [1 7 3]
    [1 7]
      [1]
      [7]
    [3]
 
MERGE (bottom-up, in the order the code executes)
    [5] + [2]  ->  [2, 5]
  [2, 5] + [9]  ->  [2, 5, 9]
    [1] + [7]  ->  [1, 7]
  [1, 7] + [3]  ->  [1, 3, 7]
[2, 5, 9] + [1, 3, 7]  ->  [1, 2, 3, 5, 7, 9]
```

### 6. Quick Sort

*Idea: pick a pivot, rearrange into `< pivot | == pivot | > pivot`, then sort the outer zones. The pivot (and equal values) are already in their final place.*

*(The code picks a random pivot; this trace uses the middle element so the picture is repeatable. The three zones are shown grouped for clarity; the in-place code swaps values into them one at a time, so the order inside a zone can differ.)*

```
sort [5, 2, 9, 1, 7, 3]  pivot=9  ->  [5, 2, 1, 7, 3] | [9] | []
  sort [5, 2, 1, 7, 3]  pivot=1  ->  [] | [1] | [5, 2, 7, 3]
    sort [5, 2, 7, 3]  pivot=2  ->  [] | [2] | [5, 7, 3]
      sort [5, 7, 3]  pivot=7  ->  [5, 3] | [7] | []
        sort [5, 3]  pivot=5  ->  [3] | [5] | []
          [3] single element, done
Result: [1, 2, 3, 5, 7, 9]
```

### 7. Heap Sort

*Idea: turn the array into a max-heap (every parent >= its children), then repeatedly swap the root (maximum) to the end and repair the heap.*

```
Array as a tree (index i has children 2i+1 and 2i+2):
        5
      /   \
     2     9
    / \   /
   1   7 3
 
BUILD MAX-HEAP (sift down from the last parent upwards)
sift down index 2       5  2  9  1  7  3 
sift down index 1       5  7  9  1  2  3 
sift down index 0       9  7  5  1  2  3 
 
Max-heap as a tree:
        9
      /   \
     7     5
    / \   /
   1   2 3
 
EXTRACT MAX n-1 times
swap root<->index 5      <3> 7  5  1  2 [9]
repair heap (size 5)     7  3  5  1  2 [9]
swap root<->index 4      <2> 3  5  1 [7][9]
repair heap (size 4)     5  3  2  1 [7][9]
swap root<->index 3      <1> 3  2 [5][7][9]
repair heap (size 3)     3  1  2 [5][7][9]
swap root<->index 2      <2> 1 [3][5][7][9]
repair heap (size 2)     2  1 [3][5][7][9]
swap root<->index 1      <1>[2][3][5][7][9]
repair heap (size 1)     1 [2][3][5][7][9]
Final                     [1][2][3][5][7][9]
```

### 8. Counting Sort

*Idea: no comparisons. Count each value, turn counts into end positions (prefix sums), then place elements from right to left so equal values keep their order (stable).*

```
Input: [4, 2, 2, 8, 3, 3, 1]   (min=1, max=8, so k=8 slots)
 
Step 1 - count occurrences
  value :  1  2  3  4  5  6  7  8
  count :  1  2  2  1  0  0  0  1
 
Step 2 - prefix sums (= number of items <= value = end position)
  value :  1  2  3  4  5  6  7  8
  cum   :  1  3  5  6  6  6  6  7
 
Step 3 - place from the right (stable)
  take 1 -> slot 0   out: 1 . . . . . .
  take 3 -> slot 4   out: 1 . . . 3 . .
  take 3 -> slot 3   out: 1 . . 3 3 . .
  take 8 -> slot 6   out: 1 . . 3 3 . 8
  take 2 -> slot 2   out: 1 . 2 3 3 . 8
  take 2 -> slot 1   out: 1 2 2 3 3 . 8
  take 4 -> slot 5   out: 1 2 2 3 3 4 8
```

### 9. Radix Sort (LSD)

*Idea: stable-sort by the units digit, then tens, then hundreds. Each pass is a counting sort on one digit; stability makes earlier passes count.*

```
Input: [170, 45, 75, 90, 802, 24, 2, 66]
 
-- digit = units --
  bucket 0: [170, 90]
  bucket 2: [802, 2]
  bucket 4: [24]
  bucket 5: [45, 75]
  bucket 6: [66]
  collect  -> [170, 90, 802, 2, 24, 45, 75, 66]
 
-- digit = tens --
  bucket 0: [802, 2]
  bucket 2: [24]
  bucket 4: [45]
  bucket 6: [66]
  bucket 7: [170, 75]
  bucket 9: [90]
  collect  -> [802, 2, 24, 45, 66, 170, 75, 90]
 
-- digit = hundreds --
  bucket 0: [2, 24, 45, 66, 75, 90]
  bucket 1: [170]
  bucket 8: [802]
  collect  -> [2, 24, 45, 66, 75, 90, 170, 802]
```

### 10. Bucket Sort

*Idea: spread values into buckets by range (bucket = (v - min) / range x n), sort each small bucket, then read the buckets in order. Fast when data is spread evenly.*

```
Input: [29, 25, 3, 49, 9, 37, 21, 43]   min=3 max=49  8 buckets
 
Distribute
  bucket 0: [3]
  bucket 1: [9]
  bucket 2: []
  bucket 3: [25, 21]
  bucket 4: [29]
  bucket 5: [37]
  bucket 6: [43]
  bucket 7: [49]
 
Sort each bucket
  bucket 3: [21, 25]
 
Concatenate -> [3, 9, 21, 25, 29, 37, 43, 49]
```

**Key Takeaway:** O(n²) sorts do many small moves (watch the number of lines); merge and quick sort do few, larger moves; counting, radix and bucket sort never compare two elements at all.
 
---