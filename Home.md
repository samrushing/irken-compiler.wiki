# The Irken Language

Irken is a simplified, statically-typed dialect of Scheme. It uses an ML-like type system supporting parametric polymorphism (i.e., "let polymorphism") and algebraic datatypes. With type inference and a pattern-matching syntax, it could be considered ML with a lisp/scheme syntax.

### Syntax

Irken's syntax is nearly identical to Scheme's. The main differences are:

* postfix array-indexing (e.g., "(+ x[i] y[i]))"
* record literals (e.g., {field0=10 field1="foo" field2="bar"}).
* colon (":") is a reserved character (it identifies constructors).
* pattern-matching expressions (which use "->") and function definitions.


[A few other discrepancies will remain undocumented in the hope that they will someday be fixed]

### Simple Code Examples

Let's begin with a simple Hello World...

```scheme
(include "lib/basis.scm")
(define (main)
   (printf "hello world\n") ;; macro for (print (format ...))
  )
(main)
```
Because of type-inference, types may usually be omitted, making Irken feel very scheme-like. They may also be stated explicitly if you prefer.

```scheme
(define (addone x) (+ x 1))
(define (addten y) : (int -> int) (+ y 10))
(addone 30) ;; -> 31
(addten 30) ;; -> 40
```

One of the biggest departures from Scheme is that lists are statically typed and monomorphic, i.e. every element of a list must be of the same type. While this may sound horribly restrictive, in practice it is not; You may, for example, declare a variant datatype (i.e. a union) of multiple types, and make a list of __those__ objects. The type safety guarantees made by this type system make for a more secure design that can outperform dynamic languages because it needs no runtime type checking. Let's start with a few simple examples:

```scheme
(length '(1 2 3 4))  ;; -> 4
(define (double x) (* x 2))  ;; (int -> int)
(map double '(1 2 3))  ;; -> (2 4 6)
(map double '(1 2 "gotcha"))  ;; compile error
```

If we wish to make a list that may contain ints or string or symbols, we can define a variant datatype, i.e. a differentiated union. Then we can make a list of those types. Colon is a reserved character, and used for datatype constructors. 

```scheme
(datatype thing
  (:int int)
  (:str string)
  (:sym symbol)
  )
(LIST (thing:int 1) (thing:str "two") (thing:sym 'three))
```

Pattern matching makes operating on variant datatypes concise, and because pattern matching is exhaustive, the compiler will complain if you forget to handle a case. Here is a function to print the contents of our list. 

```scheme
(define print_things
  ()                      -> #u  ;; the undefined type, like void
  ((thing:int x) . tail)  -> (begin (printf (int x) "\n") (print_things tail))
  ((thing:str s) . tail)  -> (begin (printf s "\n") (print_things tail))
  ((thing:sym sy) . tail) -> (begin (printf (sym sy) "\n") (print_things tail))
 )
```
