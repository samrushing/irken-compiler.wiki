The OO methods should have features like:

* function argument type overloading - like Type Classes, name-mangled overloading, etc.
* add method implementations to existing objects - like Obj-C Categories
* static dispatch and inlining when possible - like Type Classes, non-virtual methods
* dynamic dispatch / vtable when necessary - like Existential Types, virtual methods



Notes about Ocaml

* [Ocaml Objects](https://realworldocaml.org/v1/en/html/objects.html)
* It looks like Ocaml uses dynamic dispatch binary search on a method table (not even a hash lookup)
  * ref: http://stackoverflow.com/questions/13783307/why-is-method-dispatch-sometimes-slow
* 