

## Runtime Polymorphism over Hetrogenous Collections

This is the cornerstone of OO style programming, whether Python dynamic Duck Typing, or C++/Java Class/Interface programming.

For this to scale reasonably, we need a method-table per-class, not per instance.

#### Non working simple existential type iteration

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

;; should print --> 3 4
;; instead is a compiler error....

ubuntu@ip-172-30-1-159:~/irken-test$ irken exten_typing.scm
read...
transform...
opt1...
opt2...
depgraph...
typing...
  6449    1  100                       varref i_703_i77 : int
  6450    6 1101                   call : undefined
  6451    1  100                     varref $loop1_702_i77 : (int -> undefined)
  6452    3  100                     cexp (int int -> int) %0+%1 : int
  6453    1  100                       varref i_703_i77 : int
  2913    1  100                       literal 1 : int
  6454    3                  call : undefined
  6455    1  100               varref $loop1_702_i77 : (int -> undefined)
  2921    1  100               literal 0 : int
  5988   19 1100     call : ?
  5970    1  100       varref for-each_120 : ((t351 -> t350) (list t351) -> undefined)
  5971    1  100       varref foo_236 : ({c=int ...} -> undefined)
  6479   18  100       let (arg0_18_i30 arg0_18_i32 arg1_19_i33 arg1_19_i31) : ?
  5979    7  100         primapp %rextend a : {a=int b=int c=int }
  5977    5  100           primapp %rextend b : {b=int c=int }
  5975    3  100             primapp %rextend c : {c=int }
  5973    1  100               primapp %rmake #f : {}
  5974    1  100               literal 3 : int
  5976    1  100             literal 2 : int
  5978    1  100           literal 1 : int
  5983    3  100         primapp %rextend c : {c=int }
  5981    1  100           primapp %rmake #f : {}
  5982    1  100           literal 4 : int
  6468    1  100         primapp %dtcon list:nil : (list {c=int })
  6462    3  100         primapp %dtcon list:cons : (list {c=int })
  6465    1  100           varref arg0_18_i32 : {c=int }
  6466    1  100           varref arg1_19_i33 : (list {c=int })
  6456    3  100         primapp %dtcon list:cons : ?
  6459    1  100           varref arg0_18_i30 : {c=int }
  6460    1  100           varref arg1_19_i31 : (list {c=int })
node id=6460

Type Error:
        abs
        (pre int)

***
Runtime Error, halting: "type error"
-1


```








#### Seems to work, but has a method-table per instance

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


## Eventually The OO methods should have features like:

* function argument type overloading - like Type Classes, name-mangled overloading, etc.
* add method implementations to existing objects - like Obj-C Categories
* static dispatch and inlining when possible - like Type Classes, non-virtual methods
* dynamic dispatch / vtable when necessary - like Existential Types, virtual methods

#### Notes about Ocaml

* [Ocaml Objects](https://realworldocaml.org/v1/en/html/objects.html)
* It looks like Ocaml uses dynamic dispatch binary search on a method table (not even a hash lookup)
  * ref: http://stackoverflow.com/questions/13783307/why-is-method-dispatch-sometimes-slow

