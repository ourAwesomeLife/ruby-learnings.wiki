Using lambdas (short syntax: `-> (arg) { do_something_with_arg }`) to demonstrate that Ruby supports higher-order functions (i.e., "a function that does at least one of the following: takes one or more functions as arguments, returns a function as its result."):
```
# The higher-order function - takes a function as input, returns a function
# as output.
higher_order_function = -> (input_function) do 
  return -> (another_input_function) do 
    another_input_function.call(input_function)
  end
end

testFunction1 = -> { return "jenne" }

# Calls the higher-order function on a function that returns a string. This 
# should produce a new function that takes a function as input and calls it on
# 'testFunction1' (the function that returns a string)
testFunction2 = higher_order_function.call(testFunction1)

# The input function for testFunction2 - takes its own input function, executes 
# the input function and returns a string.
testFunction3 = -> (input_function) do 
  "Hello, #{input_function.call().capitalize}!"
end

# If this works, should print out the string returned by testFunction1...
puts testFunction2.call(testFunction3)
# => "Hello, Jenne!"
```