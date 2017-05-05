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

