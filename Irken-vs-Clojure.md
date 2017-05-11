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

### Static vs Dynamic Typing

Irken's type inference allows you omit most type declarations, and yet it can static typecheck your program. This comes with a set of benefits and a set of tradeoffs. The benefits are that you get static type-checking for function arguments, datatypes, and records, often without declarations. The tradeoffs are that some programs are expressed differently, to benefit from static type-checking; and truly dynamic programs are a bit more explicit in Irken.

Let's look at some examples. The following Clojure code creates some dynamic lists and hashmaps:

```clojure
;; Clojure
[1 "two" 3]
{:pretty true :eggplant [1 2 3]}
```

Irken's type system will not accept these data-structures exactly as expressed, because in Irken all datatypes are monomorphic. This means the list can't contain both int and string, and the hashmap can't be a map from symbol-to-bool and symbol-to-list at the same time. In order to properly express this data in Irken, we need to decide if it should be static or dynamic. 

If the structure of this data is static and won't change during the program, then perhaps it should be expressed as an Irken record (which is like a C struct). By using a record, we will get type checking over all users of the data, and if any code tries to access a field which is not present, or not of the expected type, we will get a compiler error. For example:

```scheme
;; Irken
(define my_data { pretty=true eggplant=(list 1 2 3) } )

(define (my_function my_foo)
   (begin 
       my_data.pretty ;; -> bool : true
       my_data.eggplant ;; -> list : (1 2 3)
       my_data.foo   ;; compiler error
  )
)

(my_function my_data)
```

We can also define a static data-structure we expect, and parse JSON data into this structure. Then work with the structure with static type checking.

```scheme
;; Irken
(typealias json_structure {pretty=bool eggplant=(list int)})

;; given json_string = { "pretty": true, "eggplant" : [ 1,2,3] }

(json-fill-record json_string json_structure) 
   ;; -> runtime error if it doesn't match structure
```

If, however, the structure of the data is truly dynamic, such as if this is the result of parsing an arbitrary JSON blob, then the different possible types need to be explicit. For example, our JSON library would define an 'atom' type for the possible types of json values, and after parsing our JSON, it would return a tree of atoms:

```scheme
;; Irken
(datatype atom
    (:list (list 'a))
    (:string string)
    (:number float)
    (:dict hashmap)
    (:bool bool)
)
;; once we json parse our data, it would have the following structure
;;
;; (atom:hashmap 
;;   (hashmap 
;;      :pretty   (atom:bool true) 
;;      :eggplant (atom:list (list (atom:number 1) (atom:number 2) (atom:number 3)))))
```

This resulting data-structure contains the dynamic type information that Clojure's data-structures always carry.

