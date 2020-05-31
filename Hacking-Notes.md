
These are prefixed with "zz" so they sort at the bottom of the pages list.

* [[zzz-notes: OO methods, type classes, etc]]
* [[zz-note: assembler bug on OS X]]
* [[zz-note: bootstrapping manually]]
* [[zz-note: distributing irken output]]
* [[zz note: memory size]]
* [[zz-note: self brain surgery]]
* [[zz-note: Garbage Collection]]
* [[zz-note: inference predicate type args]]
* [[zz-note: thread safety in runtime]]
* [[zz-note: type-checked embedded DSLs with quotations]]
* [[zz-note: exception improvements]]
* [[zz-note: better compiler errors]]


### Dynamic Programming Gaps (things a LISPer would like)

* [[zz-note: important dynamic programming patterns]]
* [[zz-note: row optional polymorphic records]]
  * [[zz-node: heterogeneous lists of maps]]
  * [[zz-note: blurring row-typed records and JSON]]


### Debugger Support

Three possible options for debugging:

1. Add debugging support to the VM, teach the compiler to output debugging symbols for bytecode
2. adding [#line directives](https://gcc.gnu.org/onlinedocs/cpp/Line-Control.html) to the C output
3. add an LLVM backend, using [LLVMs debugging directives](http://llvm.org/docs/SourceLevelDebugging.html#llvm-dbg-declare)

For 2/3, gdb can be extended to support language specific commands. See [Google Go GDB extensions](https://golang.org/doc/gdb#Go_Extensions)


* [DWARF debugger symbol table format](https://en.wikipedia.org/wiki/DWARF)
* [VS Code example debugger](https://code.visualstudio.com/docs/extensions/example-debuggers)
* [VS Code debugger protocol json schema](https://github.com/Microsoft/vscode-debugadapter-node/blob/master/debugProtocol.json)
* [Source Level Debugging with LLVM](http://llvm.org/docs/SourceLevelDebugging.html)
* [GDB/MI command interface](http://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI.html)

* [Go and GDB](https://golang.org/doc/gdb)


### JIT VMs with Tail Call Optimization

CLR supports Tail Call Optimization.

LuaJIT supports Tail Call Optimization.

EcmaScript 6 requires proper tail call optimization. When [TCO is implemented in Google V8](https://bugs.chromium.org/p/v8/issues/detail?id=457), it could be an interesting backend target, because of its aggressive JIT, and support for [Source Map](https://docs.google.com/document/d/1U1RGAehQwRypUTovF1KRlpiOFze0b-_2gc6fAH0KY0k/edit), which is like debugging symbols for javascript transpilers.

* [EcmaScript 6 compatibility chart](https://kangax.github.io/compat-table/es6/)

### Future Directions

Research that might one day make it into Irken.

#### Garbage Collection

* Dijkstra, [On-the-fly Garbage Collection](http://lamport.azurewebsites.net/pubs/garbage.pdf), 1978
* [Beltway: Getting Around Garbage Collection Gridlock](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.139.6002&rep=rep1&type=pdf), 2002
* [C4: The Continuously Concurrent Compacting Collector](http://www.azulsystems.com/sites/default/files/images/c4_paper_acm.pdf), 2011

#### Type Inference 

* [Set-Theoretic Types for Polymorphic Variants](https://arxiv.org/pdf/1606.01106v1.pdf)
* [Polymorphism, Subtyping, and Type Inference in MLsub](http://www.cl.cam.ac.uk/~sd601/papers/mlsub-preprint.pdf) (see cool [online demo](http://www.cl.cam.ac.uk/~sd601/mlsub/))
* Smith, [Polymorphic Type Inference for Languages with Overloading and Subtyping](http://users.cis.fiu.edu/~smithg/papers/thesis91.pdf), 1991
  * is this the same as Type Classes? it sounds similar.
* [Coercion as Homomorphism: Type Inference
in a System with Subtyping and Overloading](http://uhra.herts.ac.uk/bitstream/handle/2299/6625/900920.pdf?sequence=1)
* [Coercion and Type Inference](http://dl.acm.org/citation.cfm?id=800529)
* [Type Reconstruction for Variable-Arity Procedures](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.40.3560&rep=rep1&type=pdf)

#### Syntax

* [Macros that Compose](http://okmij.org/ftp/Scheme/Macros-talk.pdf)

#### Fun References

* [Continuations by example: Exceptions, time-traveling search, generators, threads, and coroutines](http://matt.might.net/articles/programming-with-continuations--exceptions-backtracking-search-threads-generators-coroutines/)
* [Lisp Curse by Rudolf Winestock](http://www.winestockwebdesign.com/Essays/Lisp_Curse.html)
* [Arguments against call/cc](http://okmij.org/ftp/continuations/against-callcc.html)