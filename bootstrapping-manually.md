First, git a copy of the repository:

`[rushing@dark ~/src/git]$ git clone git@github.com:samrushing/irken-compiler.git`

`[rushing@dark ~/src/git]$ cd irken-compiler/`

In this example, we're using clang, so switch to the 'no-nested-funs' branch:

`[rushing@dark ~/src/git/irken-compiler]$ git checkout no-nested-funs`

Build the pre-compiled binary:

`[rushing@dark ~/src/git/irken-compiler]$ /usr/local/bin/clang -I. self/compile.c -o self/compile`

Set CC and CFLAGS:

[`rushing@dark ~/src/git/irken-compiler]$ export CC=/usr/local/bin/clang`

`[rushing@dark ~/src/git/irken-compiler]$ export CFLAGS="-I."`

Bootstrap:

`[rushing@dark ~/src/git/irken-compiler]$ self/compile self/compile.scm `


