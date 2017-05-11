
These are prefixed with "zz" so they sort at the bottom of the pages list.

* [[zzz-notes: OO methods, type classes, etc]]
* [[zz-note: assembler bug on OS X]]
* [[zz-note: bootstrapping manually]]
* [[zz-note: distributing irken output]]
* [[zz note: memory size]]
* [[zz-note: self brain surgery]]
* [[zz-note: Garbage Collection]]

### Debugger Support

Three possible options for debugging:

1. Add debugging support to the VM, teach the compiler to output debugging symbols for bytecode
2. adding [#line directives](https://gcc.gnu.org/onlinedocs/cpp/Line-Control.html) to the C output (does clang also transfer these to the debug info like gdb?)
3. add an LLVM backend, using LLVMs debugging directives

For 2/3, gdb can be extended to support additional language specific commands. However, it won't understand or translate the continuation passing style well. This means it won't be able to properly report Irken's stack. It might be possible to overcome this with a frontend over gdb. 


* [DWARF debugger symbol table format](https://en.wikipedia.org/wiki/DWARF)
* [VS Code example debugger](https://code.visualstudio.com/docs/extensions/example-debuggers)
* [VS Code debugger protocol json schema](https://github.com/Microsoft/vscode-debugadapter-node/blob/master/debugProtocol.json)
* [Source Level Debugging with LLVM](http://llvm.org/docs/SourceLevelDebugging.html)
* [GDB/MI command interface](http://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI.html)

* [Go and GDB](https://golang.org/doc/gdb)


### V8, EcmaScript 6, and TCO

EcmaScript 6 requires proper tail call optimization. When [TCO is implemented in Google V8](https://bugs.chromium.org/p/v8/issues/detail?id=457), it could be an interesting backend target, because of its aggressive JIT, and support for [Source Map](https://docs.google.com/document/d/1U1RGAehQwRypUTovF1KRlpiOFze0b-_2gc6fAH0KY0k/edit), which is like debugging symbols for javascript transpilers.

* [EcmaScript 6 compatibility chart](https://kangax.github.io/compat-table/es6/)

### On Scheme

* [Lisp Curse by Rudolf Winestock](http://www.winestockwebdesign.com/Essays/Lisp_Curse.html)
* [Shenlanguage](http://www.shenlanguage.org/) - an explicitly typed scheme variant