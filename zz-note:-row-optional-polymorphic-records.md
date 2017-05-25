As explained in [[zz-node: heterogeneous lists of maps]], one common dynamic programming idiom is heteromorphic maps with optional fields. One form of this is optional function arguments. Another form occurs regularly in dynamic lists of hashmaps, such as JSON.

Today these structures are very cumbersome to support in Irken. This note outlines an Irken extension to make them less cumbersome. 

### Row Optional Polymorphic Records

The idea is to specify certain fields as optional, and then allow their types to match records which do or do not contain those fields. Optional fields would merge into any open record specification as optional fields for the type. An optional and non-optional occurrence of a field unify into an optional occurrence of the field. 

```scheme
(list { a=1 b?=2 } { a=1 c?=3 } { a=1 b=1 } ) : (list { a=int b?=int c?=int ... })
```

Accesses to optional fields would have to match some known optional field, and would be an error if the optional field was never a part of the type. Normally, accessing an optional field would produce a maybe type:

```scheme
(match rec.b with 
   (maybe:yes value) -> (handle-b value)
   (maybe:no)        -> (handle-b-missing))
```

Alternatively, pattern matching could be used to directly test for the field presence:

```scheme
(match rec with { a=a ... } -> (handle-a a))
(match rec with { b=b ... } -> (handle-b b))
(match rec with { c=c ... } -> (handle-c c))
```

### Example Use Case : hiccup

One example use case is libraries like [Clojure Hiccup](https://github.com/weavejester/hiccup/wiki/Syntax). This allows the creation of html documents from data-structures, or data-structures from html documents. In Irken such a facility could be type-checked, but to be reasonably expressable Irken needs support for optional record fields. Here are some examples:

```scheme
(html (:a { href="http://www.foo.com" } "Link Text" ))
(html (:a { href="http://www.foo.com" target="_blank"} "Link Text")) 
(html (:div { id="email" class="selected starred"} "Div Content")
```

A full document can be expressed entirely in Hiccup. In Irken, this would look something like:

```scheme
(:html {} 
   (:head {} (list))
   (:body {} (list
     (:text "Some body text")
     (:a { href = "http://www.foo.com" } "Linked Text")
     (:div { class="bar" } "Div Content")
   )
)
```

> It would be nice to be able to allow the user to extend the valid tags and attributes that an html-from-data system accepts, but to do this seems like it would require running code in the compiler. 

### Example Use Case:  JSON Data

JSON maps routinely contain optional fields. These are cumbersome to represent in current Irken. However, with optional fields, they become easy.

```json
[  { "Name" : "David", "Email" : "foo@foo.com" },
   { "Name" : "Fred" } ]
```

The type of this data in Irken would be:

```scheme
(list { Name = string Email? = string })
```
