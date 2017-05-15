```scheme
;; the base types all have no arguments
;; base types: 'int 'char 'string 'undefined 'bool 'symbol 'sexp

(type:pred <base type> '())

;; arrow type (arg0 arg1 ... -> result)

(type:pred 'arrow 
     (list <result type> <arg0> <arg1> ...))

;; row product types
 
{ RED=int BLUE=string ... }

(type:pred 'rproduct (list 
       (type:pred 'rlabel (list 
             (type:pred 'RED '())                           ;; rlabel arg 0 : field name
             (type:pred 'pre (list (type:pred 'int '()))    ;; rlabel arg 1 : field type or tvar
             (type:pred 'rlabel (list                       ;; rlabel arg 2 : recurse (rlabel or rdefault)
                   (type:pred 'BLUE '())  
                   (type:pred 'pre (list (type:pred 'string '()))
                   



```