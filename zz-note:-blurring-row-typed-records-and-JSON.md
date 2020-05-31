
* optional function arguments - missing creates implicit default value
* optional data elements in hetrogenous maps - present only when relevant, such as in JSON 
* optional nesting - recursive tree optionality (such as null pointers) are one such example
* multi-versions
* type-optionality - where values in parsed external data might not be what we expect, either because the format changed over time



As explained in [[zz-node: heterogeneous lists of maps]], one common dynamic programming idiom is heteromorphic data-structures. Here we will use JSON as our primary example, but it's true of other flexible structures, like XML, and database query results, and all sorts of I/O data. These are cumbersome to represent in static languages, including Irken.

```
JSON  
{  
    "universities":   
    {  
        "university": "South Carolina State University",  
        "students": [  
          {  
            "name": "Stephen Cousins"  
        }, {  
            "name": "Austin A. Newton"  
        }, {  
            "name": "Adam Wilhite"  
        }, {  
            "name": "Enis Kurtay YILMAZ"  
        }]  
    }  
}  
```

Historically JSON is often handled in static languages with a "generic modeling" interface to the design of JSON data. 

> 


This is worse than using JSON from a dynamic language, as the syntax is incredibly wordy and cumbersome without actually providing static analysis benefits. In fact, it eliminates any chance of static analysis of the actual data-shape. Modern Java and C# have admitted this truth, and created a "dynamic" keyword to remove the syntactic pain (and since there is already no effective static analysis, at least it's no worse). 

What we'd like to do, is use Irken's row-typed inference to achieve some level of static analysis over how code uses JSON, without removing 


* incoming data 
* implicit optionality with defaults - where a missing value is treated as having a default value. such as optional function arguments
* expicit optionality - where values may simply be missing if not relevant, and code is expected to explicitly handle it - nested trees and null pointers can be considered examples of this case, though this under-represents
* 

One form of this is optional function arguments. Another form occurs regularly in dynamic lists of hashmaps, such as JSON.

Today these structures are very cumbersome to support in Irken. 