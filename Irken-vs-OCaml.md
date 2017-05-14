Of all the languages out there, Irken has most in common with OCaml. In fact, Irken could be called a simplified OCaml with a Lisp (Scheme) syntax. Explaining the similarities and differences is a good way to understand Irken.

Before we get into the details, two of the biggest differences between the languages, and which we'd like to call out first, are..

* Ocaml is mature, while Irken still in it's infancy with few programs written in it
* Ocaml has extensive libraries and documentation, while Irken is sparsely documented with few libraries

In other words, Irken is very much still a research project, while OCaml has lots of 'real things' written in it. With that disclaimer aside... 

### Similarities

Both languages:

* Are strong static typed, with Parametrics
* Are Garbage Collected
* Compile to native code
* Have Global Type-Inference using Hindley-Milner extended with Row Polymorphism
* Have Static and Polymorphic Variants
* Have Compile time macro expansion
* Have pattern matching
* Have a functional programming bias, yet support imperative side effects

### Differences

* Irken uses a Scheme inspired prefix syntax, while OCaml is a combination of prefix and infix
* Irken does not allow type specifications in as many places as OCaml does
* Irken has row polymorphic records, while OCaml records are non-polymorphic, and objects are row polymorphic
* OCaml uses currying (int -> int -> int) , while Irken applications have n-arity (int int -> int)
* OCaml has a REPL, while Irken (currently) does not

### Examples

```ocaml
  type basic_color = Black | Red | Green | Yellow | Blue | Magenta | Cyan | White 
  type weight = Regular | Bold
  type color =
  | Basic of basic_color * weight (* basic colors, regular and bold *)
  | RGB   of int * int * int       (* 6x6x6 color cube *)
  | Gray  of int                   (* 24 grayscale levels *)

[RGB (250,70,70); Basic (Green, Regular)]
- : color list = [RGB (250, 70, 70); Basic (Green, Regular)]
```



```scheme
;; Note: a future change will allow variants with zero arguments to omit the surrounding ()s. 
;;
(datatype basic_color (:Black) (:Red) (:Green) (:Yellow) (:Blue) (:Magenta) (:Cyan) (:White))
(datatype weight (:Regular) (:Bold))
(datatype color 
  (:Basic basic_color weight)
  (:RGB int int int)
  (:Gray int))
(list (color:RGB 250 70 70) (color:Basic (basic_color:Green) (weight:Regular))
```