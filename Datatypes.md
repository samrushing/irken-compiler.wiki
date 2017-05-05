In Irken all expressions are statically typed, and unspecified types are inferred using global type-inference. The built-in type constructs are:

- immediates : `int bool string char symbol undefined` (floats coming soon!)
- parametric typing : `(list 'a)` means a `list` of `'a`
- static variants : discriminated unions, declared with `datatype` form
- records, `{a=1 b=2}`, with Row Polymorphism (an advanced form of Structural Typing)
- polymorphic variants : declared implicitly, `(:thingy n)`


### Strong Static Typing, with Type-Inference

Static type checking helps catch errors at compile time, producing more solid code which often executes faster because expensive dynamic runtime type checks may be omitted. However, it usually hurts conciseness and expressiveness, because the meaning of code may be obscured by the weight of repeated type declarations. Further, some static type-checking can be overly restrictive, requiring rigid conformance to typenames to match type compatibility. 

Irken's Type-Inference attempts to provide all of the brevity and most of the flexibility of dynamic typed languages like Python, and Ruby; while also offering the compile time checking, performance, and type-documentation of static typed languages like Java, C#, C++, and Google Go. 

### Immediate Types

- `int` : `45`
- `bool` : `#t` `#f`
- `string` : `"abcd"`
- `char` : `#\C` `#\h` `#\a` `#\r`
- `symbol` : `'symbol`
- `undefined` : `#u`

### Parametric Typing

Irken has parametric typing, allowing types in functions and type specifications to be expressed as a type-variable. With type inference, type parameters are inferred automatically, though they may also be specified explicitly. Parametrics allow us to write one data-structure, such as `(list 'a)`, and safely use it over any datatype `'a`; they assure the type `(list int)` is not confused with the type `(list string)`; and they allow parametric polymorphism, where we can define functions which operate over parametric datatypes. 

Here are two versions of the commonly used `map` function, one with inferred type parameters, and one with an explicit type signature and the type parameters `'a` and `'b`. 

```scheme
(include "lib/basis.scm")

(define map
  fn () -> '()
  fn (hd . tl) -> (list:cons (fn hd) (map fn tl)))

(define (map2 fn l) : (('a -> 'b) (list 'a) -> (list 'b))
  (match l with
    () -> '()
    (hd . tl) -> (list:cons (fn hd) (map2 fn tl))))
```

### Static Variants

Irken implements [algebraic data types](https://en.wikipedia.org/wiki/Algebraic_data_type), i.e. discriminated unions, using the `datatype` declaration. The following declaration defines Irken's `list` type. `list` is not built into the compiler, but rather declared as part of the prologue in the file "lib/pair.scm".

```scheme
(datatype list
  (:nil)
  (:cons 'a (list 'a))
 )
```

In English, this means that the datatype list consists of two different variants. The first, `:nil`, contains no additional data, and corresponds to an empty list. The second, `:cons`, contains two objects. The first element is of type `'a`, and the second is of type `(list 'a)`, making this a recursively defined datatype. In other words, a cons object has a `CAR` of any type, and a `CDR` of a list of that same type. The type `'a` is a type variable, which means it can take on any type.

When you `match` against a datatype, the type checker will force you to deal with each variant. This is the source of Irken's type safety: it's impossible to accidentally not handle a `nil` case.

Another consequence of static type checking is that in Irken, all lists are monomorphic, i.e. contain elements of all the same type. Lists such as `'(1 2 3)` and `'("a" "b" "c")` are valid, while the expression `'(1 "two" three)` will not pass the type checker. While this may sound restrictive, variants allow you to declare a union `datatype` of these three types and make a list of _those_ objects.

For example, the following declaration defines a type `thing`, which has three variants `:int :str :sym`, each of which carry an immediate value. Then it initializes a list of those elements. 

```scheme
(datatype thing
  (:int int)
  (:str string)
  (:sym symbol)
  )
(LIST (thing:int 1) (thing:str "two") (thing:sym 'three))
```

#### Variant Constructors

A constructor is an automatically generated function that creates an object based on one of the branches/variants of a datatype declaration. The name of a constructor function is formed from the names of the datatype and variant, delimited with a colon: <datatype>:<constructor>.

For example, to create an empty list, you could call `list:nil`, as below:

```scheme
(list:nil)
```

To create a list of one element:

```scheme
(list:cons x (list:nil))
```

This may seem a little tedious, and it can be. Like ML, Irken has some extra support for the list datatype (like the LIST macro used above) to make it a bit more convenient.

In the ML family of languages, constructors are usually globally unique, so the datatype prefix is unnecessary. A single global namespace for constructors means you can't use the same name more than once. This leads to the use of Hungarian notation (e.g, "`TXNil`"); I think it's cleaner to just require the name of the datatype to disambiguate.

### Polymorphic Records

Irken supports records based on [[Row Polymorphism]], a form of compile-time [Structural Typing](https://en.wikipedia.org/wiki/Structural_type_system) which solves the loss of information problem. 

Before we explain what that means, let's cover the basics of Structural Typing. This means that a record is type-compatible with a record type if it contains a matching set of fields, no subtyping relationship is required. These fields can by any datatype, including functions and other records. 

Let's start by defining a record. While you can declare record types, there is no need to. You can simply create records and use them.

```scheme
(define my-record {name="Fred" age=28 alive=#t})
```

The brackets `{` and `}` surround the record literal. Each slot in the record is named with a label. When you run this file through the compiler, you'll see the type assigned to my-record:

```scheme
my-record: {name=string age=int alive=bool}
```

As far as the compiler is concerned, the ordering of these fields is arbitrary. Here's a function that will do something with that record:

```scheme
(define (print-name rec) 
    (printf rec.name))
```

Below we show the type of `print-name` as discovered by the compiler. This function is polymorphic on the field `name`, meaning it accepts any record with the field name. The ellipsis (`...`) means it is an open-record-type, meaning it will match records which also contain additional fields. 

```scheme
print-name: {name=string, ...}
```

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

Rows are a very powerful feature, and one that you won't find in Standard ML or Haskell. Of the mainstream ML's, only OCaml supports them, and uses them as the base for their OO/class features. Google Go interfaces are based on Structural Typing. For the theory behind Row Polymorphism see the [slide set from Neel Krishnaswami at CMU](http://www.cs.cmu.edu/~neelk/rows.pdf). 

### Polymorphic Variants

There's a type-theoretic flip side to polymorphic records: polymorphic variants are the dual of polymorphic records. Mathematically, records are a "product type", and variants are a "sum type". The datatype declaration in Irken declares a boring, statically defined variant/sum type. But in Irken, you can create and use polymorphic variants on the fly:

```scheme
(include "lib/core.scm")

(define v0 (:pair 3 #t))
(define v1 (:thingy 12))
```
The constructor syntax is very similar to the normal datatype constructor; only the name of the datatype is left off:
```scheme
(define fun
  (:pair n _) -> n
  (:thingy n) -> n
  )

(printn v0)
(printn (fun v0))
(printn (fun v1))
```

The type for the function `fun` is:  `Σ{thingy='a pair=('a,'b)}`

This means it'll accept any polymorphic variant of that shape: a variant called `thingy` containing one object (of any type), or a variant named `pair` containing two objects (where the first one matches the type held by the thingy variant)

Polymorphic variants are very handy; their ease of use, without declaration, anywhere, reminds me of a dynamically typed language like Python. They feel very Pythonic, yet have all the type safety you could ask for. In fact, I spent some months trying to get by in Irken with polymorphic variants as the main datatype abstraction. Two issues stopped me: First, they're inappropriate for systems-level programming - i.e., they are underspecified and would never fly in something like an OS Kernel. The second issue had to do with performance of the type solver given huge data structures (like parser tables) built using them.

[OCaml supports polymorphic variants](http://caml.inria.fr/pub/docs/manual-ocaml/manual006.html#toc36), they are introduced with a backquote in OCaml's syntax.

