One way to understand a language is to compare it to its contemporaries. Since Google Go and Irken both support Structural Typing, and that is a fairly rare feature among languages, it's a good comparison to make to understand something about Irken. 

Before we get into the details, two of the biggest differences between the languages, and which we'd like to call out first, are..

* Go is mature, while Irken still in it's infancy with few programs written in it
* Go has extensive libraries and documentation, while Irken is sparsely documented with few libraries

In other words, Irken is very much still a research project, while Google Go has lots of 'real things' written in it. With that disclaimer aside... 

#### Similarities

Both languages:

* Are Statically Typed, using Structural Typing
* Compile to (relatively fast) native code
* Are TypeSafe and Strongly Typed, forbidding direct access to pointers (except in Foreign Function Interfacing)
* Use Tracing Garbage Collectors (both of which lag behind the state-of-the-art) 
* Have non-overloaded function/method dispatch
* Have extremely lightweight co-routines (go-routines)
* Are _Stackless_, with stack frames stored in the heap

#### Differences

* Irken is a Scheme like s-expression language, while Go is a C-like syntax
* Irken supports global Type Inference using Hindley-Milner, allowing you to omit nearly all types, while Google Go only supports local type inference of assignment statements
* Irken supports compile time macros, while Go does not
* Irken has parametric typing, allowing the creation of generic data structures such as `(list 'a)`, and generic functions such as `(map fn lst) : (('a -> 'b) (list 'a) -> (list 'b))`, while Google Go has [no Generics](https://golang.org/doc/faq#generics), only the parametric built in types [Array, Slice, and Map](https://www.golang-book.com/books/intro/6) 
* Irken uses [[Row Polymorphism]], so operations on Structural Types do not lose their full type, while Google Go uses Structural Subtyping, so operations on Structural Types are coerced to the reduced type
* Irken has first class continuations, while [Go does not](http://stackoverflow.com/questions/1713907/is-it-possible-to-do-a-call-cc-in-go-golang-org)
* Irken has exceptions, while [Go does not](https://golang.org/doc/faq#exceptions) - though we use them sparingly
* Irken prevents accidental runtime null pointer exceptions, by requiring explicit exhaustive unfold during pattern matching, while Go allows any variable to be NULL

* Go has a structured concurrency design, while Irken's concurrency is still being flushed out 
* Go supports runtime dynamic casts, while Irken does not (though it also doesn't need them)
* Go has a built in build and testing system, while Irken is just a compiler
* Go supports value type arrays, while in Irken arrays (Vectors) are a reference type
* Go has a module and namespacing system, while currently Irken does not

#### TODO:

* compare FFIs
* code examples

### References

* [How to use Interfaces in Go](http://jordanorelli.com/post/32665860244/how-to-use-interfaces-in-go)