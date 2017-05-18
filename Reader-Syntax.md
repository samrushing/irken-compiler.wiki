
### Syntax

Irken's syntax is nearly identical to Scheme's. The main differences are:

* postfix array-indexing (e.g., `(+ x[i] y[i]))`
* record literals and field access, e.g. `{field0=10 field1="foo" field2="bar"}`, `a.field1`
* colon (`:`) is a reserved character, it identifies variant constructors.
* pattern-matching expressions and function definitions, which use `->` 
* optional type declarations are valid on functions 

[A few other discrepancies will remain undocumented in the hope that they will someday be fixed]