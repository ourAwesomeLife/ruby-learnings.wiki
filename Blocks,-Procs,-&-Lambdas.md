##Blocks vs. Procs
Blocks are _not_ objects, one of the few exceptions to the "everything is an object" rule in Ruby. Because they are not objects, they can't be saved to variables.

Procs to the rescue! Procs are "saved" blocks and are great for keeping your code DRY.

```
floats = [1.2, 3.45, 0.91, 7.727, 11.42, 482.911]
round_down = Proc.new { |float| float.floor }

ints = floats.collect!(&round_down)
```
This returns:

`[1, 3, 0, 7, 11, 482]`  

The `&` is used to convert the proc into a block (since `.collect!` normally takes a block). We'll do this any time we pass a proc to a method that expects a block.

##Procs vs. Lambdas

1. A lambda checks the number of arguments passed to it; a proc does not. This means that a lambda will throw an error if you pass it the wrong number of arguments, whereas a proc will ignore unexpected arguments and assign nil to any that are missing.

2. When a lambda returns, it passes control back to the calling method; when a proc returns, it does so immediately, without going back to the calling method.
```
#PROC
def batman_ironman_proc
  victor = Proc.new { return "Batman will win!" }
  victor.call
  "Iron Man will win!"
end

puts batman_ironman_proc

#LAMBDA
def batman_ironman_lambda
  victor = lambda { return "Batman will win!" }
  victor.call
  "Iron Man will win!"
end

puts batman_ironman_lambda
```
This code will return:
```
Batman will win!  
Iron Man will win!  
nil  
```
The proc says "Batman will win!" because it returns immediately, without going back to the `batman_ironman_proc` method.

The lambda goes back into the method after being called, so the method returns the last code it evaluates: "Iron Man will win!"

_Credit: Codecademy_