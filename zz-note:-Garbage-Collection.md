The current Irken garbage collector is a very simple Cheney two-space copying collector. It consists of 153 lines of C. 

A simple optimization is to allocate large data-objects with no pointers, such as large buffers or vectors, outside the GC heap. (See [CLR large object heap](http://stackoverflow.com/questions/8951836/why-large-object-heap-and-why-do-we-care))

The next step is a better collector...

#### Beltway

One option is a generational collector known as Beltway. It's a flexible model for a non-concurrent non-parallel generational garbage collector. One advantage of Beltway is its relatively straightforward implementation. One disadvantage of Beltway is that as the tenured generation grows, like most generational collectors, it degenerates into the same worst-case as a single-generation collector, with long worst-case pause times, and half of memory reserved for copy-space. 

* [Beltway: Getting Around Garbage Collection Gridlock](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.139.6002&rep=rep1&type=pdf) 2002

#### Dijkstra Concurrent Collector

Another option is to use a __concurrent__ collector. [Google Go has gone this route](https://blog.golang.org/go15gc) and is having great success -- with pause times under 10ms even on 20GB heaps. They are using a fairly simple early concurrent design, from 1978. This effectively gives up GC throughput for lower latency, which is a reasonable choice to make in a world of huge heaps and lots of cores. One of the biggest drawbacks of this approach is that it also requires at least 100% memory overhead, for a huge copy-to space. 

* [On-the-Fly Garbage Collection: An Exercise in Cooperation, Dijkstra, 1978](http://lamport.azurewebsites.net/pubs/garbage.pdf)

#### C4 : The Continuously Concurrent Compacting Collector

The state of the art in pauseless concurrent collectors is C4. 

C4 is a collector available in the commercial Azul Zing JVM. One advantage of C4 is that it is truely __pauseless__, meaning it has zero heap-size proportional stop-the-world. It also __needs only one page__ (typically 4k) of copy-space overhead, regardless of heap-size, because once a page is relocated, it's physical backing store is relocated; while it's virtual address space is guarded to trap and fix forwarding references.  One disadvantage of C4, is that it's implementation is more complex, and it relies on virtual-memory guard-pages for a hard-ware assisted optimistic read-barrier, in order to handle concurrency and forwarding.

* [C4: The Continuously Concurrent Compacting Collector](http://www.azulsystems.com/sites/default/files/images/c4_paper_acm.pdf) 2011
  * [The Pauseless GC Algorithm](https://www.usenix.org/legacy/events/vee05/full_papers/p46-click.pdf)
  * note: the C4 paper discusses linux MMU kernel extensions, but their current product uses a different strategy which runs on regular kernels
* [Azul Zing JVM](https://www.azul.com/products/zing/) - a commercial JVM with C4

### Other Notes

* [a collection of gc papers](http://www.cs.ucsb.edu/~ckrintz/racelab/gc/papers/)