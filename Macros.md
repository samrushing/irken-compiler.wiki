Irken includes a simplified version of Scheme's `syntax-rules` macro facility. The main purpose of macros in Irken is for syntax extension, not for inlining of functions (the compiler already inlines aggressively).

The macro facility is of the 'macro by example' variety. The syntax superficially resembles normal pattern matching in Irken, but it's important to remember that you are manipulating source code, before it gets to the compiler.
Here's the definition of the `and` special form (see "`lib/derived.scm`"):

```scheme
(defmacro and
  (and)                 -> #t
  (and test)            -> test
  (and test1 test2 ...) -> (if test1 (and test2 ...) #f)
  )
```

This macro defines three cases of translation. An empty and is converted into the boolean #t. An and with only one case in it simplifies to that case. The normal use of and is converted into an if conditional. Notice that the macro itself is recursive!

Here's another useful macro. Given a datatype for a lisp 'association list'... (see "lib/alist.scm")

```scheme
(datatype alist
  (:nil)
  (:entry 'a 'b (alist 'a 'b))
 )
```

...you might want to create a table. But the constructor syntax is pretty annoying:

```scheme
(define numbers
  (literal
   (alist:entry
    0 'zero
    (alist:entry
     1 'one
     (alist:entry
      2 'two
      (alist:entry
       3 'three
       (alist:entry
	4 'four
	(alist:entry
	 5 'five
	 (alist:entry
	  6 'six
	  (alist:entry
	   7 'seven
	   (alist:entry
	    8 'eight
	    (alist:entry
	     9 'nine
	     (alist:nil)))))))))))))
```

Here's a macro to the rescue:

```scheme
(defmacro alist/make
  (alist/make)                     -> (alist:nil)
  (alist/make (k0 v0) (k1 v1) ...) -> (alist:entry k0 v0 (alist/make (k1 v1) ...))
 )
```
And the much cleaner table definition

```scheme
(define numbers2
  (literal
   (alist/make 
    (0 'zero)
    (1 'one)
    (2 'two)
    (3 'three)
    (4 'four)
    (5 'five)
    (6 'six)
    (7 'seven)
    (8 'eight)
    (9 'nine)
    )))
```

Next: [[Tail Recursion]]