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
* support lightweight threading (though Clojure uses explicit decorators from [core.async](https://github.com/clojure/core.async))

#### Differences

* Irken is statically type-checked at compile time, while Clojure is dynamically typed
* Irken is compiled to native code or run on it's own VM, while Clojure runs on the JVM
* Irken supports first-class continuations, while Clojure and the JVM do not
* Irken supports tail-recursion optimization, while Clojure's explicit 'recur' only supports local loops in a single function (a JVM limitation)
* Irken supports pattern matching with exhaustive checking, while Clojure does not
* Irken does not allow null pointers, while Clojure has runtime null pointer exceptions
* Clojure supports runtime type casts, while Irken does not (it uses [[Row Polymorphism]] instead)
* Clojure has a module and namespacing system, while Irken does not
* Clojure supports program transformation at runtime, while Irken does not
* Clojure has a REPL, while Irken (currently) does not
* Clojure has nice syntax for creating vectors, maps, and sets, while Irken does not
* Clojure's focus is lazy functional programming with immutable data-structures, while Irken is more hybrid
* Clojure has thread-local `var`s and STM datatypes for concurrency, Irken doesn't yet have a concurrency story

## Mostly Similar Syntax

Because Irken and Clojure are both descendants of Lisp and Scheme, much of their syntax is very similar. They both use s-expressions and prefix notation. They both have first class functions. They both support syntax macros. Here are some examples of similar code fragments:

```clojure
;; Clojure
(defn add_one [x] (+ x 1))
(map add_one '(1 2 3))
```

```scheme
;; Irken
(define (add_one x) (+ x 1))
(map add_one '(1 2 3))
```

## Static vs Dynamic Checking

Irken is statically typed, where Clojure is Dynamically typed. Irken uses type-inference to determine the types of all variables at compile time, whereas in Clojure every variable is a dynamic type that can hold any value, and only at runtime does it know what type of value appeared. 

Static type-checking offers many benefits to performance and program correctness. In most static languages, those benefits come with great cost to program flexibility and code size. Irken, however, minimizes those costs. The few places where type-names are required, they need not be declared ahead of time. This means data can be used ad-hoc, just like in Clojure, and yet the Irken compiler can statically infer their types.

### Tuples : Vectors vs Variants

In Clojure, it is idiomatic to use vectors (or lists) as tuples. However, semantically tuples are very different from lists. A list is a variable length, possibly ordered, set of values where the position in the list has no meaning. For example, the list of numbers (1 22 34 2 109). A tuple is a fixed-size set of values, where the position has meaning, such as the 3d vector (x y z). Sorting a list has meaning. Sorting a tuple destroys it's meaning. Yet Clojure makes no distinction between them. 

```clojure
;; Clojure
(def list_of_numbers `(1 22 34 2 109))
(def vec3d [3 4 2])
(sort < list_of_numbers)  ;; makes sense  -> (1 2 22 34 109)
(sort < vec3d)            ;; Clojure allows, but it destroys our vector -> (2 3 4)
```

In Irken, we represent tuples as a `variant`. A variant is a tagged set of values, created with the colon(:) constructor. These take the form `[datatype]:[variant]`. If a datatype name is present, the type is a static variant and must match the datatype definition. If the datatype is absent, the type is a polymorphic variant which has no declaration, but which must match the type of other occurrences of the same polymorphic variant _along the same code path_. Further, the variant name may be the empty name, as in `(: 1 2 3)`. Let's look at our code in Irken:

```scheme
;; Irken
(define list_of_numbers '(1 22 34 2 109))
(define vec3d (:vec3d 3 4 2))    ;; we've named this variant vec3d
(sort < list_of_numbers)         ;; makes sense  -> (1 2 22 34 109)
(sort < vec3d)                   ;; compiler error 
```

### Tuple Destructuring

A typical way to unpack tuples is with a destructuring pattern match. Pattern matching is a way to match an input set against a shape, and destructuring is a way of assigning parts of a matching input set to local variables. In Clojure, we can destructure our 3d vector using `match`. However, once we write this function, Clojure can only report a runtime error if values do not match the pattern. 

```Clojure
(defn print-vec3d [vec]
  (match [vec]
    [x y z] (format "(%d,%d,%d)" x y z)))
(print-vec3d [3 4 2])
(print-vec3d [3 4 5 2 3])  ;; runtime error
```

In Irken, our destructuring pattern match is similar, but it takes a specific polymorphic variant type, and produces a compiler error if it doesn't match. Further, it's also a compiler error to supply a variant type for which there is no implemented match.

```Scheme
;; Irken
(define print-vec3d   ;; type of function is ( |vec3d=(int int int)| -> string )
   (:vec3d x y z) -> (format "(" (int x) "," (int y) "," (int z) ")"))
(print-vec3d (:vec3d 3 4 2))
(print-vec3d '(3 4 5 2 3))            ;; compile error, (list int) != |vec3d=(int int int)|
(print-vec3d (:user "Fred" "Jones")   ;; compile error, |user=(string string)|  != |vec3d=(int int int)|
```

If we wish for our function to handle our `:user` variant, we merely need to add the case:

`scheme
;; Irken
(define print-stuff
  (:vec3d x y z)     -> (format "vec3d (" (int x) "," (int y) "," (int z) ")")
  (:user first last) -> (format "user " first " " last))
(print-stuff (:vec3d 3 4 2))           ;; -> "vec3d (3,4,2)"
(print-stuff (:user "Fred" "Jones"))   ;; -> "user Fred Jones"
```

Another important capability of polymorphic variants, is their type only need to match _along the same code path_. This allows polymorphic variants of the same name to be used in different places in the program, with different tuple types, without colliding. For example, the following code is entirely valid:

```scheme
;; Irken
(match (: 1 2) with  (: a b) -> (do_with_int a b))   ;;   inferred as (: int int)
(match (: "1") with  (: x)   -> (do_with_string x))  ;;   inferred as (: string)
```

Here our variants carry the empty name and different types. Because they are not used on the same code path, there is no type error. In most cases variant names help readability, but if those extra names bother your dynamic typing sensibilities, by all means, omit them. In most cases Irken can still typecheck your program.

### Irken Records vs Clojure Maps

Another common way to represent tuples of data is in records, in which each field has a name. This is sometimes more convenient than elements only being available by position. In Clojure this is most commonly done with `maps`, though it may also be done with `defrecord`. For now we're focus on maps.

The following Clojure code uses a map as a structure, and handles it in a simple function. This code will throw a runtime exception, because we've mistakenly referenced a field with `:last` instead of `:lastName`:

```clojure
;; Clojure

(defn make-full-name [person_record]
   (format "%s %s" (:firstName person_record) (:last person_record))) ;; runtime error on :last

(make-full-name  {:firstName "Sam" :lastName "Rushing" } )
```

In Irken, `records` are statically typechecked. This means if you access a field not present in the record, it's a compiler error. Because of type inference and row polymorphism, no type declaration is required.

```Irken
(define (make-full-name person_record)
  (format person_record.firstName person_record.last))               ;; compile error on .last
(make-full-name {firstName="Sam" lastName="Rushing"} )
```

### Tail Recursion

Irken supports automatic tail-recursion optimization. Any call in the tail position of a function is tail recursive. This allows mutual tail recursion.

```scheme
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

Clojure is limited by running on the JVM, which does not support tail recursion. As a result, clojure has an explicit tail recursion construct called `recur`. This allows Clojure programs to achieve optimized tail-recursion for single function recursion only. It can not support TCO on mutual tail recursion.

```clojure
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



#### TODO:

* add examples similar to [Clojure JSON](https://github.com/dakrone/cheshire)

