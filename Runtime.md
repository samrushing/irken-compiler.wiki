Irken currently has a very Scheme-like runtime. It uses runtime type tagging to enable the garbage collector to work without needing extra data from the compiler on the composition of the stack. This simplifies debugging enormously, and allows the runtime to print out objects in a useful manner. Do not underestimate the importance of this! However, there is nothing in the language that requires runtime type tagging. At some point in the future, a tagless, unboxed runtime could be designed (similar to OCaml, MLton, or CLR), that would cut down on some of the heap and runtime overhead.

### Continuation Passing Style

After typing and optimization, the program is transformed into a Continuation Passing Style register-machine language before the final output. This allows the language to support continuations, and heap-allocated stack frames. As a result, user-space threading is extremely lightweight and memory efficient, as pre-allocated stacks are not required. 

### Integers

Integers are tagged with a single bit, the least significant. This allows the runtime to distinguish an integer by looking only at this bit. Any odd value is an integer. This means our int datatype loses one bit of information. In the 16-bit days, this was horribly painful. In the 32-bit days, it was a mild inconvenience. Today, with 64 bits, I would claim that it hardly matters at all.

### Other immediate types

Characters, Booleans(`#t`, `#f`), Undefined (`#u`) `list:nil`, variant types, etc... are all represented with the second bit set and lowest bit cleared (i.e., multiples of 2, but not 4). A datatype declaration with an empty variant constructor is also represented from this code space. This allows all these values to be stored in a single word, and thus in a register.

### Pointer Types

All pointer types have a one-word header stored on the heap. The lowest byte of this header gives a type code (allowing the runtime to distinguish between the variants of datatypes, and between builtin types). The remainder of the word gives the number of words to follow. Pointer types are distinguished at runtime by having their lowest two bits cleared - in other words, they are aligned to (at least) a 32-bit boundary.

### The Garbage Collector

The garbage collector is a very simple Cheney two-space copying collector. It consists of 153 lines of C. Someday, someone will write a generational collector for Irken.

### Image Dump/Load

The copying collector enables Irken to have a dump/load facility. An image of the running system can be dumped to disk and reloaded later very quickly. This would be useful for things like moving or distributing a computation, checkpointing, or to get a CGI to load quickly.  [Note: this requires disabling Address Space Layout Randomization]