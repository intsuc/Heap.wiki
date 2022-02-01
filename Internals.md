## Memory

Heap uses *list-mapped trie* to achieve random access in Ω(logN)-O(log²N) time.

## Allocator

Heap uses *ring queue* to keep track of free cells.

## Garbage collector

Heap uses *incremental reference counting* to automatically deallocate unreachable weak cells.
