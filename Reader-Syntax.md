
### Syntax

Irken's syntax is nearly identical to Scheme's. The main differences are:

* postfix array-indexing (e.g., `(+ x[i] y[i]))`
* record literals and field access, e.g. `{field0=10 field1="foo" field2="bar"}`, `a.field1`
* colon (`:`) is a reserved character, it identifies variant constructors.
* pattern-matching expressions and function definitions, which use `->` 
* optional type declarations are valid on functions 

[A few other discrepancies will remain undocumented in the hope that they will someday be fixed]

### Immediate Literals

Irken's reader implements a subset of the [Scheme literals](http://sicp.ai.mit.edu/Fall-2003/manuals/scheme-7.5.5/doc/scheme_6.html).

```scheme
#u                      ; undefined

#t                      ; true
#t                      ; false

'hello                  ; symbol

"hello"                 ; string
"\x5e"                  ; string with character hexcode 5e
"\r\n\t\"\\"            ; carriage return; newline; tab; ", \

542                     ; integer
#x5e                    ; hex      0x5e in C
#o12                    ; octal     012 in C

#(1 2 3)                ; vector
'(1 2 3)                ; quoted list

#\a                     ; lowercase character 'a'
#\A                     ; uppercase character 'A'
#\space                
#\newline              
#\return
#\tab
#\nul
#\eof

```

Next: [[Datatypes]]
