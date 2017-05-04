# Datatypes

Compared to Scheme, the biggest change is that all expressions are statically typed. Expressions like '(1 "two" three) will not pass the type checker. All lists must be monomorphic, i.e., a list of ints, or a list of bools, etc... This sounds horribly restrictive, but in practice it is not; indeed the type safety guarantees made by this type system make for a more secure design that can outperform dynamic languages because it needs no runtime type checking.

You may, for example, declare a datatype (i.e., a union) of these three types and make a list of those objects.

Irken implements algebraic data types using the datatype declaration:

```scheme
(include "lib/core.scm")
(include "lib/pair.scm")

(datatype thing
  (:int int)
  (:str string)
  (:sym symbol)
  )
```
Note: int, string, and symbol are builtin base/ground types

Objects of this datatype are created by calling their constructors:

```scheme
(LIST (thing:int 1) (thing:str "two") (thing:sym 'three))
```

The list datatype is declared thus:

```scheme
(datatype list
  (:nil)
  (:cons 'a (list 'a))
 )
```

In English, this means that the datatype list consists of two different variants. The first, nil, contains no additional data, and corresponds to an empty list. The second, cons, contains two objects. The first element is of type 'a, and the second is of type (list 'a), making this a recursively defined datatype. In other words, a cons object has a CAR of any type, and a CDR of a list of that same type. The type 'a is a type variable, which means it can take on any type.

list is not built into the compiler, but rather declared as part of the prologue in the file "lib/pair.scm".

If you want to write a function that deals with lists, the type checker will force you to deal with each branch of the datatype. This is the source of Irken's type safety: it's impossible to accidentally not handle a nil case.

### Constructors

A constructor is an automatically generated function that creates an object based on one of the branches/variants of a datatype declaration. The name of a constructor function is formed from the names of the datatype and variant, delimited with a colon: <datatype>:<constructor>.

For example, to create an empty list, you would call list:nil:

```sche,e
(list:nil)
```

To create a list of one element:

```scheme
(list:cons x (list:nil))
```

This may seem a little tedious, and it can be. Like ML, Irken has some extra support for the list datatype (like the LIST macro used above) to make it a bit more convenient.

In the ML family of languages, constructors are usually globally unique, so the datatype prefix is unnecessary. A single global namespace for constructors means you can't use the same name more than once. This leads to the use of Hungarian notation (e.g, "`TXNil`"); I think it's cleaner to just require the name of the datatype to disambiguate.