Irken's exceptions are polymorphic variants, and the current syntax is derived from Python instead of Scheme. 

One interesting gotcha about catching exceptions is that because everything is an expression and statically typed, the exception handler expressions all need to evaluate to the same type as the try block. In this case, the `try` block is an `int`, so we put a "2" at the end of our exception block to also return an `int`. If the exception handler `re-raises`, then the expression never exits and it isn't required to have a matching return value.


```scheme
(include "lib/basis.scm")

(define (a)
   (raise (:mySillyException "yo"))
   1)

 (try
     (a)
  except
     (:mySillyException e) ->
        (begin (printf "caught exception: " e "\n")
               2 ;; we have to result in the same type as the try expression
        )
  )

```

----

Next: [[Tail Recursion]]