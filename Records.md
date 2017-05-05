
Now let's look at a more complex example. Type signatures of our functions are provided in comments for clarity, as they are not needed by the compiler.

```scheme
(include "lib/basis.scm")

(define (do_action a) (printf a "\n"))

(define (fa x) (do_action x.a))     ;; ( {a=string ...} )
(define (fb x) (do_action x.b))     ;; ( {b=string ...} )
(define (fc x) (do_action x.c))     ;; ( {c=string ...} )
(define (fea x) (do_action x.e.a))  ;; ( {e={a=string ...} ...} )

(define data { a="1" 
               b="2" 
               e=  { a="5" 
                     b="6" }
             })

(fa data)     (fb data)
(fa data.e)   (fb data.e)
(fea data)
; (fc data) ;; type error
; (fea data.e)  ;; type error
#u
```

While our record creation resembles a hashtable initialization; and our code resembles what you might find in a dynamic language like Python, Ruby, or Clojure; our compiler is able to produce compile-time type errors when we access fields that are not present in our record type. Further, we're able to pass the root `data` and the sub-record `data.e` into both `fa` and `fb`, because they both contain `.a` and `.b` fields. 

What is going on here? First our record is not a hashable. It's more like a C-struct. Each record is statically defined packed data which directly contains immediates and contains pointers to boxed types such as other records. Type inference allows us to omit our types, but type specifications are included for clarity. Each record type includes the required structure, and the ellipsis (`...`) indicates it is an open-record-type, which will match records with additional fields.

Let's look at an example of pattern matching on records. When a literal appears in the pattern match clause, such as the `2` in `b=2`, it becomes a match constraint which must be satisfied for that clause to match. When a symbol name appears in a pattern match clause, such as the `x` in `a=x` it becomes a destructuring variable, and `x` will contain the value of the `a` field in that match expression. (Note that it's currently only possible to match against literals. In order to pattern match against variables or expressions, one needs [match guards](https://doc.rust-lang.org/book/patterns.html#guards) which Irken does not have. To do this you can use `if` and `cond` constructs instead.

```scheme
(include "lib/core.scm")

(define thing
  {a=x b=2} -> x
  {a=3 b=y} -> y
  {a=m b=n} -> (+ m n)
  )

(printn (thing {a=3 b=1}))
(printn (thing {a=3 b=2}))
(printn (thing {a=4 b=5}))
```
