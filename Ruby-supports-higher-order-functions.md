Using lambdas (short syntax: `-> (arg) { do_something_with_arg }`) to demonstrate that Ruby supports higher-order functions (i.e., "a function that does at least one of the following: takes one or more functions as arguments, returns a function as its result."):
```
higher_order_function = -> (input_function) { return -> (another_input_function) { another_input_function.call(input_function) } }
testFunction1 = -> { return "jenne" }
testFunction2 = higher_order_function.call(testFunction1)
testFunction3 = -> (input_function) { "Hello, #{input_function.call().capitalize}!" }
puts testFunction2.call(testFunction3)
# Hello, Jenne!
```