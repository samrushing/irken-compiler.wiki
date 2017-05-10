The current Irken garbage collector is a very simple Cheney two-space copying collector. It consists of 153 lines of C. 

A simple optimization is to allocate large individual data-objects with no pointers, such as large buffers or vectors, outside the GC heap. (See [CLR large object heap](http://stackoverflow.com/questions/8951836/why-large-object-heap-and-why-do-we-care))

The next step is a generational collector. 

#### Beltway

One option is a generational collector known as Beltway. It's a flexible model for a non-concurrent non-parallel generational garbage collector. One advantage of Beltway is its relatively straightforward implementation. One disadvantage of Beltway is that as the tenured generation grows, like most generational collectors, it degenerates into the same worst-case as a single-generation collector, with long worst-case pause times, and half of memory reserved for copy-space. 

* [Beltway: Getting Around Garbage Collection Gridlock](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.139.6002&rep=rep1&type=pdf) 2002

#### C4

C4 is a collector available in the commercial Azul Zing JVM. One advantage of C4 is that it is pauseless, meaning it never needs to stop-the-world for a long period of time, even on heaps that are hundreds of gigabytes. It also only needs one vm-page (typically 4k) of copy-space overhead, regardless of heap-size, because once a page is relocated, it's physical backing store is relocated; while it's virtual address space is guarded to trap and fix forwarding references.  One disadvantage of C4, is that it's implementation is more complex, and it relies on virtual-memory guard-pages for a hard-ware assisted optimistic read-barrier, in order to handle concurrency and forwarding.

* [C4: The Continuously Concurrent Compacting Collector](http://www.azulsystems.com/sites/default/files/images/c4_paper_acm.pdf) 2011
  * [The Pauseless GC Algorithm](https://www.usenix.org/legacy/events/vee05/full_papers/p46-click.pdf)
  * note: the C4 paper discusses linux MMU kernel extensions, but their current product uses a different strategy which runs on regular kernels


### Other Notes

* [a collection of gc papers](http://www.cs.ucsb.edu/~ckrintz/racelab/gc/papers/)