Using lambdas (short syntax: `-> (arg) { do_something_with_arg }`) to demonstrate that Ruby supports higher-order functions (i.e., "a function that does at least one of the following: takes one or more functions as arguments, returns a function as its result."):
```
fTest = -> (f1) { return -> (f2) { f2.call(f1) } }
testF1 = -> { "channing" }
testF2 = fTest.call(testF1)
testF3 = -> (s) { "Hello, #{s.call().capitalize}!" }
puts testF2.call(testF3)
```