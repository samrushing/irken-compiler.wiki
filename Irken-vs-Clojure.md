One way to understand a language is to compare it to its contemporaries. Since Clojure and Irken are both s-expression languages with compile time macros, it's a good comparison to make to learn something about Irken.

Before we get into the details, two of the biggest differences between the languages, and which we'd like to call out first, are..

* Clojure is mature, while Irken still in it's infancy with few programs written in it
* Clojure has extensive libraries and documentation, while Irken is sparsely documented with few libraries

In other words, Irken is very much still a research project, while Clojure has lots of 'real things' written in it. With that disclaimer aside...

#### Similarities

Both languages:

* use an s-expression syntax
* use Tracing Garbage Collection (though Irken's is much simpler and less performant)
* keep functions and data in the same namespace (like Scheme and Lisp-1)
* have compile time macros
* have [[Exceptions]] 
* may be written with or without type specifications
* support functional and imperative programming (though Clojure prefers functional)
* support tail-recursion optimization (though Clojure requires explicit `recur`, while Irken's TCO is automatic)

#### Differences

* Irken is statically type-checked at compile time, while Clojure is dynamically typed
* Irken is compiled to native code or run on it's own VM, while Clojure runs on the JVM
* Irken supports first-class continuations, while Clojure and the JVM do not
* Irken supports lightweight threading, while Clojure has [core.async](https://github.com/clojure/core.async) to explicitly convert some code into continuation passing form (like C# async)
* Irken supports pattern matching with exhaustive checking, while Clojure does not
* Irken does not allow null pointers, while Clojure has runtime null pointer exceptions
* Clojure supports runtime type casts, while Irken does not (it uses [[Row Polymorphism]] instead)
* Clojure has a module and namespacing system, while Irken does not
* Clojure supports program transformation at runtime, while Irken does not
* Clojure has a REPL, while Irken (currently) does not
* Clojure has nice syntax for creating vectors, maps, and sets, while Irken does not
* Clojure's focus is lazy functional programming with immutable data-structures, while Irken is more hybrid
* Clojure has thread-local `var`s and STM datatypes for concurrency, Irken doesn't yet have a concurrency story


## Some simple differences

```scheme
;; Irken
(define (foo a b) (+ a b))

;; automatic tail recursion
(define (some-join coll result)
  (if (= 1 (length coll)) (format result (car coll))
    (some-join (cdr coll) (format result (car coll) ", "))
  ))
(some-join (LIST "hello" "world" "love" "coding") "Words: ")
;; -> "Words: hello, world, love, coding"


;; automatic tail recursion and pattern matching
(define sum-up
    () result             -> result
    (first . rest) result -> (sum-up rest (+ result first)))
(sum-up (range 100000) 0)   
;; --> 4999950000

```

```clojure
;; Clojure
(defn foo [a b] (+ a b))

;; explicit tail recursion
(defn some-join [coll result]
        (if (= 1 (count coll)) (str result (first coll))
          (recur (rest coll) (str result (first coll) ", "))))
(some-join ["hello" "world" "love" "coding"] "Words: ")
;; -> "Words: hello, world, love, coding"

;; explicit tail recursion
(defn sum-up-with-recur [coll result]
        (if (empty? coll) result
          (recur (rest coll) (+ result (first coll)))))
(sum-up-with-recur (range 100000) 0)
```

