If you're making significant changes to the compiler design, especially ones that impact the code in header.c, gc.c, etc... it can be pretty tricky to bootstrap your new design using the old one.

Here's one way to do it:

1. make a 'tmphead' directory
1. copy header.c, gc.c, pxll.h, rdtsc.h into it
1. in tmphead, make a symbolic link to ../self
1. in the top, build your new compiler using the old one: $ self/compile.o3 self/compile.scm
1. cd tmphead
1. ../self/compile ../self/compile.scm -c
1. cd ..
1. $ /usr/local/bin/clang -Itmphead/ self/compile.c -o self/compile.new

Using the VM
------------

Now that there's a VM, self-neurosurgery can be done a little more safely by switching between the C and bytecode compilers.  (Unless you're messing with the runtime, if so see the above).

```shell
$ self/compile self/compile.scm -b
$ vm/irkvm self/compile.byc self/compile.scm -b
```
You can continue to make 'dangerous' changes to the bytecode-compiled compiler, and then when you're feeling lucky, compile to C.

Also note that the Makefile target 'make safe' is careful to keep the last ten copies of the C binary.
