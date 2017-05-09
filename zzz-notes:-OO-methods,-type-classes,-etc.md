## The OO methods should have features like:

* function argument type overloading - like Type Classes, name-mangled overloading, etc.
* add method implementations to existing objects - like Obj-C Categories
* static dispatch and inlining when possible - like Type Classes, non-virtual methods
* dynamic dispatch / vtable when necessary - like Existential Types, virtual methods

#### Notes about Ocaml

* [Ocaml Objects](https://realworldocaml.org/v1/en/html/objects.html)
* It looks like Ocaml uses dynamic dispatch binary search on a method table (not even a hash lookup)
  * ref: http://stackoverflow.com/questions/13783307/why-is-method-dispatch-sometimes-slow


## Runtime Polymorphism over Hetrogenous Collections

This is the cornerstone of OO style programming, whether Python dynamic Duck Typing, or C++/Java Class/Interface programming.

We have two non-working in-progress examples in Irken. First the simple one:

```scheme
(include "lib/basis.scm")

; simple flat list
; (for-each (lambda (x) (printf (int x) " ")) (LIST 1 2 3 4))


; row polymorphic list

(define (foo x) ;; : ({c=int ...} -> #u)
   (begin
    (printf (int x.c) " ")
     #u
    ))

(for-each
 ;   (lambda (x) (printf (int x.c) " "))
    foo
    (LIST {a=1 b=2 c=3} {c=4})
)

;; prints --> 3 4
```

Now that OO one:

```scheme
;; implement the polymorphic shapes example from
;; https://wiki.haskell.org/Existential_type

(include "lib/basis.scm")

(define pi 3)

;; define a type class "add"
(typealias typeclass/shape {
   perimeter=(-> int)
   area=(-> int)
 })


;; define an instance of typeclass shape for circle
(define (Circle r) : (int -> typeclass/shape)
   (let ((this {radius=r}))
   (define perimeter -> (* 2 (* pi this.radius)))
   (define area -> (* pi (* this.radius this.radius)))
   { perimeter=perimeter area=area }
   )
)

;; define an instance of typeclass shape for rectangle
(define (Rect w h) : (int int -> typeclass/shape)
   (let ((this {width=w height=h}))
   (define perimeter -> (* 2 (+ this.width this.height)))
   (define area -> (* this.width this.height))
   { perimeter=perimeter area=area }
   )
)

(define c (Circle 2))
(define r (Rect 2 2))

;; perform operations using add
(printf (int   (c.area)) "\n")
(printf (int   (r.area)) "\n")

(define objects  (LIST  (Circle 3) (Rect 3 3) ))

(map (lambda (x) (printf (int (x.area)) "\n")) objects)
```
