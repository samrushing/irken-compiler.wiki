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

## Irken's Row Polymorphism vs Google Go's Structural Subtyping

One of the most unique things about both Irken and Golang, is their use of Structural Typing. This means that type-compatibility is not specified explicitly, as in Java's `class Foo implements Bar`, but instead an object is made compatible by giving it the same _structure_. This is often called Duck Typing, because if a function is expecting an object to `quack`, then any object which can `quack` is compatible. However, the ways the two languages use Structural Typing is not the same. There are three main differences:

1. In Irken, all `record` data-structures are Structurally Typed, and `records` are Irken's equivalent to both structs and interfaces. In Google Go, only `interfaces` are Structurally Typed, `structs` are not.
2. In Irken, `record` structures can be inferred, while in Google Go, `structs` and `interfaces` must be declared.
3. In Irken, `record`s are [[Row Polymorphic|Row Polymorphism]], while Google Go `interfaces` use a less flexible model called Structural Subtyping

#### Examples

Let's start with an example of their similar Structural Typing capabilities, first in Irken:

(note: this example explicitly passes the `self` parameter in the expression `(to.whom to)`. This will be fixed when we finalize Irken's OO syntax.)

```scheme
(include "lib/basis.scm")

;; optional declaration of interface
;; (typealias Whomer { 
;;    whom = ( -> string ) 
;; } )

;; define a function that 
(define (say_hello to) ;; optional type of function : ( {whom=(->string) ...} -> #u )
    (printf "hello " (to.whom to) "\n") 
   )

(define (world/whom w) "world")
(define (world/www w) "another world method")
(define (world/make) { whom=world/whom www=world/www })

(define (family/whom f) "family")
(define (family/fff f) "another family method")
(define (family/make) { whom=family/whom fff=family/fff })

(say_hello (world/make) )
(say_hello (family/make) )
```

And now in Google Go:

```golang
package main
import "fmt"

type Whomer interface {
   whom() string
}

func say_hello(to Whomer) {
   fmt.Println("Hello " + to.whom())
}

type world struct {}
func (w world) whom() string { return "world" }
func (w world) www() string { return "another world method" }

type family struct {}
func (f family) whom() string { return "family" }
func (f family) fff() string { return "another family method" }

func main() {   
    say_hello(world{})  
    say_hello(family{})
}
```

The two examples above are essentially the same. Both `world` and `family` define a `whom()` method which they structurally share in common. Google Go requires we declare the `Whomer` interface, while in Irken that declaration is optional.

```scheme
(include "lib/basis.scm")

(define (fa x) 
   (begin 
       (printf x.a) 
       x
    ))

(define (fb x) 
   (begin 
       (printf x.b) 
       x
    ))
(define (fc x) 
   (begin 
       (printf x.c) 
       x
    ))

(fc (fb (fa {a="1" b="2" c="3"})))
;; prints "123"
```


### References

* [How to use Interfaces in Go](http://jordanorelli.com/post/32665860244/how-to-use-interfaces-in-go)