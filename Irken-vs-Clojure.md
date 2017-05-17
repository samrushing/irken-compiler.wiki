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

## Lots of surface similarity

Because Irken and Clojure are both s-expression languages based on Lisp and Scheme, lots of code looks incredibly similar. As you consider the examples below, pay attention to how much similarity between the languages there is, given that Irken can type-infer and statically type-check programs at compile time.

```clojure
;; Clojure
(defn add_one [x] (+ x 1))
(map add_one '(1 2 3))       ;; -> (2 3 4)
(sort < '(3 45 2 88))        ;; -> (2 3 45 88)
```

```scheme
;; Irken
(define (add_one x) (+ x 1))
(map add_one '(1 2 3))       ;; -> (2 3 4)      : (list int)
(sort < '(3 45 2 88))        ;; -> (2 3 45 88)  : (list int)
```

### Tuples

In Clojure, like Lisp, tuples are represented as lists. However, the semantics of tuples and lists are very different. Tuples are of fixed size where position has meaning, while (unsorted) lists are of variable size where position has no meaning. Here are some tuples and lists in Clojure

```clojure
(x y z)                ;; a 3d vector tuple
(username password)    ;; a username and password tuple 
(1 2 3 4 5 2 3 4)      ;; a list of numbers
```

In Irken, tuples and lists are represented by different data-structures. Lists are represented by `list` and are homomorphic, meaning they always contain elements of the same type. Obviously this makes them ill-suited to represent tuples, as tuple elements often vary in type. Instead tuples are represented by a data-structure called a `variant`, which may be either static or polymorphic.  Static variants are declared in a type-declaration, while polymorphic variants may be used ad-hoc. Here we will consider only polymorphic variants, since they are closer to programming in Clojure. For more information about type declarations, see [[Datatypes]].

```scheme
(:vec3d  x y z)              ;; a 3d vector tuple
(:user   username password)  ;; a user tuple
(list 1 2 3 4 5 2 3 4)       ;; a list of numbers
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

### Clojure Metadata

Clojure has a really great facility for attaching metadata to symbols and collections. One way this is used is docstrings. For example:

```clojure
(def ^{:doc "Number of executions required"
       :dynamic true} *sample-count* 60)
```

Irken currently has no such facility.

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

### Macros

Both Clojure and Irken support creating macros with a pattern matching style, variable hygiene, and quoting.

Here is a simple Clojure macro, which both prints the value of an expression and returns it. We place the result of the expression into `result` so it isn't evaluated twice. Because of the way Clojure macros are evaluted, we need to explicitly make `list`s for the output forms, and quote symbols we don't want defmacro to resolve.

```clojure
;; clojure
(defmacro my-print
  [expression]
  (list 'let ['result expression]
        (list 'println 'result)
        'result))
```

Irken's macros are based on [Scheme syntax-rules](http://www.willdonnelly.net/blog/scheme-syntax-rules/), modified to fit Irken's pattern matching syntax. This style does not require the forms to be quoted in the result expression, making writing macros a bit simpler. You write the shape of the input form on the left, and the output form on the right. 

```clojure
;; Irken
(defmacro my-print
  (my-print expr) ->  (let ((result expr))
                        (printn result)
                         result))
```

Let's look at an example with multiple pattern cases. Here is an example of Clojure's `or` macro:

```clojure
;; Clojure
(defmacro or
  ([] nil)
  ([x] x)
  ([x & next]
      `(let [or# ~x]
         (if or# or# (or ~@next)))))
```

Below we see the same macro in Irken. It's easy to see the similarities, but it's also easy to see some differences. Clojure uses `or#` for hygenic alpha renamed variables, while Irken uses `$or`. Clojure uses `& next` to match against the rest of a list in the source, and `~@next` to place that pattern into the output, while Irken uses `rest ...` in both cases. Clojure requires syntax quoting the output expression with back-tick, while Irken does not.

```clojure
;; Irken
(defmacro or
   (or ()) -> '()
   (or x)  -> x
   (or x rest ...) -> (let (($or x))
                        (if $or $or (or rest ...))))
```

For more detail, see Irken's [[macros]] documentation.

#### TODO:

* add examples similar to [Clojure JSON](https://github.com/dakrone/cheshire)

