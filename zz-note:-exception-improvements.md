
* See existing [try macro](https://github.com/samrushing/irken-compiler/blob/e3b5d6b070ab62afd40faa05c82005edd818fc61/lib/core.scm#L435)

#### Basic Improvements:

* finally-clause
* some form of common exception base (record?), with:
  * string description
  * source (file/line/function/module)
  * child (for chained exceptions)
  * ability to get a stack-backtrace
    * can this be done lazily with continuations?

#### Condition Handlers

* i.e. correct and continue

#### Exception Inference, row polymorphic parametric exceptions

Having exceptions undeclared makes an incredibly painful surface area of potential problems. However, Java-style checked exceptions create two substantial problems:

* Java code is polluted with exception declarations
* Java's static checked-exception declarations can not account for lambdas

We'd like to investigate a possible solution to these problems using exception inference and row-polymorphic parametrics

* exceptions throw would be inferred and made an automatic part of the type signature of functions. For functions within a program, this would behave somewhat like un-checked exceptions, as they would never need to be declared. However, because they are inferred, IDE tools could show exceptions emerging from any particular call. An optional compiler flag would decide whether exceptions reaching the root of a program uncaught were warnings or errors.
* At public module boundaries (should they ever exist, as Irken is currently a whole-program compiler only), thrown exceptions would be declared as part of the public type signature of the module. However, functions which accept and use lambdas would be parametric in the type of those lambda exception types. In the case that a lambda throws an exception, then that new exception will be inferred to be thrown as part of the parametric exception specification.





