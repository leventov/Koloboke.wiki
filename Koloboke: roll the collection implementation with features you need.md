Currently publically available and distributed collection implementations in Koloboke aim to be perfectly compatible with JDK implementations of the same interfaces in the first place, performant and memory efficient only after that. Despite this, Koloboke [seems to already be the most efficient collections library](https://github.com/OpenHFT/Koloboke#features), but it will gain even more, if it is allowed to sacrifice JDK compatibility, for example:
 - Store the data off-heap
 - Allow word tearing on the data (assuming the client code is correct: doesn't access not synchronized collection concurrently)
 - Don't perform fast-fail checks

We have started the new project, which will eventually replace [impl-generator](https://github.com/OpenHFT/Koloboke/tree/master/lib/impl-generator) in the place of the foundation of the public Koloboke distribution, but will be much more powerful, providing the ability to almost freely **compose collection features you actually need**, for example:
 - Interface
   - `List`
   - `Queue`
   - `Set`
   - `Map`
   - `Multimap`
     - `List` values
     - `Set` values
   + Java 8's `Stream` implementations
 - Keys/values/entries/elements arity
   - Single
   - Multi (e. g. multi-key map is `Table`)
 - Key/entries are
   - Iterated in unspecified order
   - Ordered
     - Insertion order
     - Least recently updated (LRU) order 
     - Sorted
 - Algorithm
   - Sequence
   - Hash
   - Tree
 - Concurrency
   - Not supported
   - Synchronized
   - Lock striping
   - Per-entry locks

And the performance options mentioned above:
 - Data is stored (for primitive collections only; for non-primitive, there is [ChronicleMap](https://github.com/OpenHFT/Chronicle-Map))
   - On heap
   - Off heap
 - Fail-fast semantics
   - Supported
   - Not supported
 - Word tearing
   - Always prohibited
   - "Allowed"

And many more...

So, for example, you will be able to obtain a `IntIntDoubleTable` (composite key of two `int`s mapped to `double` values), unordered by the first key and LRU ordered by the second, implemented as hash table, supporting concurrent updates (implemented internally by means of lock striping), with the data stored off-heap.

If you are interested in the possibilities the described project is going to give, please contact me and share your thoughts at roman.leventov@higherfrequencytrading.com, particularly I want to know
 - What collections features or final "combinations" you might be interested in.
 - Are you ready to commercially support the initial project development / pay for specific implementations, or not.