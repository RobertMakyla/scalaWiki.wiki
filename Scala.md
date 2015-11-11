Scala - scalabla language, which grows with people's demands.

+ runs on JVM, works with java code

###Object Oriented programming 

... was so successful and is so popular, because all but some trivial programs need some structure. It was natura to enclose some structure and provide some functionality to it in some containers (objects)

Scala is **Object Oriented in a pure form** 

Unlike in Java, even `1+1` is using `Int.+()` method. Any value is an object and opration is a method/function call.

###Functional Language

The idea of functional language is older than computers. Ther are 2 rules:

####You can treat functions as values, pass them as parameters, store in variables, define function in another function.

- expressiveness - wyrazistość
- legible - czytelność
- concise - zwięzłość

Looking just as String, Java is a functional language. Because Strings are immutable in Java.

(s.replaceAll(";", "") yields new string object, not modifying the old one)

Scala is better - it has many immutable types: lists, tuples, maps, sets
 
####Functions should have no side effects.

- reduces concurrency problem

Scala gives choice:
- Imperative style - mutable data, side effects, 
- Functional style - immutable data, no side effects