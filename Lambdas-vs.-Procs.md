Procs and lambdas seem pretty similar, but there two main differences.

1. A lambda checks the number of arguments passed to it; a proc does not. This means that a lambda will throw an error if you pass it the wrong number of arguments, whereas a proc will ignore unexpected arguments and assign nil to any that are missing.

2. When a lambda returns, it passes control back to the calling method; when a proc returns, it does so immediately, without going back to the calling method.
```
    #proc
    def batman_ironman_proc
      victor = Proc.new { return "Batman will win!" }
      victor.call
      "Iron Man will win!"
    end

    puts batman_ironman_proc

    #lambda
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