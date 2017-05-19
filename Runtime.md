Irken's runtime is a static tagged runtime, which does not perform parametric instantiation. This makes it a mixture of what you normally see in static and dynamic runtimes. In the future, Irken could have a static tagless runtime with parametric instantiation, like C++, OCaml, or CLR.

Like a dynamic runtime, every piece of data in Irken's runtime is tagged with it's type. It uses runtime type tags to perform record field lookups on polymorphic record types (see below). It also uses runtime type tagging to enable the garbage collector to work without needing extra data from the compiler on the composition of the stack and the layout of aggregate types. This simplifies debugging enormously, and allows the runtime to print out objects in a useful manner. However, there is nothing in the language that requires runtime type tagging. 

Like a static runtime, Irken emits efficient static code for non-polymorphic operations, such as integer arithmetic, or field access in non-polymorphic record types.

### Record field lookup

Records in Irken are structurally typed, meaning when we write the function `(define (fun a) a.x)`, it works for any record which contains a `.x` field. However, all records don't put their `.x` field in the same place. How does Irken deal with this?

If a function is inferred to only receive one type of record, such as the record `{x=1 y=1}`, then there is no runtime polymorphism, and the Irken compiler emits a specialized version of `fun` which only accepts `{x=1 y=1}` and statically hard codes the position of the `.x` field.

If a function is inferred to receive multiple types of records, such as records `{x=1 b=1}` and `{foo=1 x=1}`, then there is runtime polymorphism, because the `.x` field can be found at different offsets depending on which record is handed to the function. In this case Irken emits one _dynamic_ version of `fun` which accepts either type of record. When that code accesses `.x` it uses a `loopup_field(record_ptr,field_id)` implementation which examines the runtime type tag of the record, and looks up the offset of the corresponding field_id. 

Because the Irken C-backend is currently a whole-program compiler only, `lookup_field()` is implemented as a nested-switch dispatch table, which a C compiler [will optimize into jump table or linked branch (binary search)](http://stackoverflow.com/questions/14067547/how-switch-case-statement-implemented-or-works-internally).

TODO: explain how the VM implements record field lookup

### Continuation Passing Style

After typing and optimization, the program is transformed into a Continuation Passing Style register-machine language before the final output. This allows Irken to support continuations, and heap-allocated stack frames. As a result, user-space threading is extremely lightweight and memory efficient, as pre-allocated stacks are not required. 

### Type Tagging

#### Integers

Integers are tagged with a single bit, the least significant. This allows the runtime to distinguish an integer by looking only at this bit. Any odd value is an integer. This means our int datatype loses one bit of information. In the 16-bit days, this was horribly painful. In the 32-bit days, it was a mild inconvenience. Today, with 64 bits, I would claim that it hardly matters at all.

#### Other immediate types

Characters, Booleans(`#t`, `#f`), Undefined (`#u`) `list:nil`, variant types, etc... are all represented with the second bit set and lowest bit cleared (i.e., multiples of 2, but not 4). A datatype declaration with an empty variant constructor is also represented from this code space. This allows all these values to be stored in a single word, and thus in a register.

#### Pointer Types

All pointer types have a one-word header stored on the heap. The lowest byte of this header gives a type code (allowing the runtime to distinguish between the variants of datatypes, and between builtin types). The remainder of the word gives the number of words to follow. Pointer types are distinguished at runtime by having their lowest two bits cleared - in other words, they are aligned to (at least) a 32-bit boundary.

### The Garbage Collector

The garbage collector is a very simple Cheney two-space copying collector. It consists of 153 lines of C. Someday, someone will write a generational collector for Irken.

### Image Dump/Load

The copying collector enables Irken to have a dump/load facility. An image of the running system can be dumped to disk and reloaded later very quickly. This would be useful for things like moving or distributing a computation, checkpointing, or to get a CGI to load quickly.  [Note: this requires disabling Address Space Layout Randomization, and assumes the code is not holding any foreign C-pointer references.]