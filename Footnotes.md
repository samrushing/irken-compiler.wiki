### Type Inference

Irken originally used a constraint-based type inference algorithm, based directly on Chapter 10 of "Advanced Topics in Types and Programming Languages". An extended version of the chapter is available online.

It currently uses a simpler, classic Hindley-Milner solver, but the constraint-based algorithm may be brought back, since it is more flexible.

### References

This project is the culmination of about 15 years of work with Scheme, originally inspired by [The Essentials of Programming Languages](https://www.cs.indiana.edu/eip/eopl.html). All three editions are excellent, and very different books. The first edition is the largest and most challenging; but it contains a lot more information about continuation-passing style than the others.

Other critical references:

* Friedman, Wand, & Haynes, "[The Essentials of Programming Languages](http://www.amazon.com/dp/0262062798)". (all three editions)
* Appel, "[Compiling with Continuations](http://www.amazon.com/dp/052103311X)". (also available online)
* Appel, "[Modern Compiler Implementation in ML](http://www.amazon.com/dp/0521607647)".
* Jones & Lins, "[Garbage Collection: Algorithms for Automatic Dynamic Memory Management](http://www.amazon.com/dp/0471941484)".
* Pierce, "[Types and Programming Languages](http://www.amazon.com/dp/0262162091)".
* Pierce, "[Advanced Topics in Types and Programming Languages](http://www.amazon.com/dp/0262162288)".
  * Pottier, Rémy, [Chapter 10: The Essence of ML Type Inference](http://gallium.inria.fr/~fpottier/publis/emlti-final.pdf)
* Okasaki, "[Purely Functional Data Structures](http://www.amazon.com/dp/0521663504)".

The following books have the additional advantage of being available online for free. Many thanks to the authors!

* Peyton-Jones, "[The Implementation of Functional Programming Languages](http://research.microsoft.com/en-us/um/people/simonpj/papers/slpj-book-1987/)".
* Krishnamurthi, "[Programming Languages: Application and Interpretation](http://www.cs.brown.edu/~sk/Publications/Books/ProgLangs/2007-04-26/)"

[XXX: I have a stack of 20 or so papers that should also be listed here]

***

## Future Directions

Research that might one day make it into Irken.

#### Garbage Collection

* Dijkstra, [On-the-fly Garbage Collection](http://lamport.azurewebsites.net/pubs/garbage.pdf), 1978
* [Beltway: Getting Around Garbage Collection Gridlock](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.139.6002&rep=rep1&type=pdf), 2002
* [C4: The Continuously Concurrent Compacting Collector](http://www.azulsystems.com/sites/default/files/images/c4_paper_acm.pdf), 2011

#### Type Inference 

* Smith, [Polymorphic Type Inference for Languages with Overloading and Subtyping](http://users.cis.fiu.edu/~smithg/papers/thesis91.pdf), 1991
  * is this the same as Type Classes? it sounds similar.
* [Coercion as Homomorphism: Type Inference
in a System with Subtyping and Overloading](http://uhra.herts.ac.uk/bitstream/handle/2299/6625/900920.pdf?sequence=1)
* [Coercion and Type Inference](http://dl.acm.org/citation.cfm?id=800529)
* [Type Reconstruction for Variable-Arity Procedures](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.40.3560&rep=rep1&type=pdf)
