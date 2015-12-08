##Ruby is:
* Interpreted
* Object-oriented
- Everything is an object
- Every operation is a method call
* Dynamically typed
- Objects have types
- Variables do not
* Dynamic
- Reflection: ask objects about themselves & have them modify themselves
- Metaprogramming: add, modify code at runtime

##Classes use UpperCamelCase
`class FriendFinder ... end`

##Methods and variables use snake_case
```
def learn_conventions ... end
def faculty_member? ... end
def charge_credit_card! ... end
```

##Constants (scoped) use ALL_CAPS_CAMEL_CASE
`TEST_MODE = true`

##Globals (not scoped) USE $ALL_CAPS_CAMEL_CASE_TOO
`$TEST_MODE = true`

##Symbols are like an immutable string whose value is itself
```
favorite_framework = :rails
:rails.to_s() == "rails"
"rails".to_sym() == :rails
:rails == "rails"  # => false
```

##Variable
No declarations (`Integer x = 3`)
Local variables must be assigned before use
Instance & class variables `==nil` until assigned
```
x = 3
x = 'foo'
```

##Array
```
x = [1, 'two', :three]
x[1] == 'two'
x.length == 3
```

##Hash
```
w = {'a'=>1, :b=>[2, 3]}
w[:b][0] == 2
w.keys == ['a', :b]
```

##Methods
Everything (except `fixnums`) is pass-by reference

```
def foo(x,y)
  return [x,y+1]
end

def foo(x,y=0)  # y is optional, 0 if omitted
  [x,y+1]  # last exp returned as result
end

def foo(x,y=0) ; [x,y+1] ; end
```

Call with `a,b = foo(x,y)` or `a,b = foo(x)` when optional arg used

##Basic Constructs

Statements end with `;` or newline, but can span line if parsing is unambiguous

##Basic Comparisons & Booleans

```
==
!=
<
>
=~
true
false
nil
```

##Control Flow Constructs

`if` (or `unless`) cond
  statements
  [ `elsif` cond
    statements ]
  [ `else`
    statements ]
`end`

`while` (or `until`) cond
  statements
`end`

`1.upto(10) do |i| ... end`
`10.times do ... end`
collection.`each do |elt| ... end`

##Regular Expressions
Regular expressions (regexps, regex, regexes) allow matching a string against a pattern containing possible wildcards.

They appear between slashes and may be followed by one or more letters modifying their behavior.

```
"string"
%Q{string}
'string'
%q{string}
```

###Example
```
"fox@berekely.EDU" =~ /(.*)@(.*)\.edu$/i
/(.*)@(.*)\.edu$/i =~ "fox@berekely.EDU"
```

If no match, value is false
If match, value is non-false, and `$1...$n` capture parenthesized groups (`$1 == 'fox', $2 == 'berkeley'`)

`/(.*)$/i`
or
`%r{(.*)$}i`
or
`Regexp.new('(.*)$', Regexp::IGNORECASE)`

###Regex Quick Reference

* `[abc]` A single character of: a, b, or c
* `[^abc]` Any single character except: a, b, or c
* `[a-z]` Any single character in the range a-z
* `[a-zA-Z]` Any single character in the range a-z or A-Z
* `^` Start of line
* `$` End of line
* `\A` Start of string
* `\z` End of string
* `.` Any single character
* `\s` Any whitespace character
* `\S` Any non-whitespace character
* `\d` Any digit
* `\D` Any non-digit
* `\w` Any word character (letter, number, underscore)
* `\W` Any non-word character
* `\b` Any word boundary
* `(...)` Capture everything enclosed
* `(a|b)` a or b
* `a?` Zero or one of a
* `a*` Zero or more of a
* `a+` One or more of a
* `a{3}` Exactly 3 of a
* `a{3,}` 3 or more of a
* `a{3,6}` Between 3 and 6 of a

Options
* `i` Case insensitive
* `m` Make dot match newlines
* `x` Ignore whitespace in regex
* `o` Perform #{...} substitutions only once

####Go to rubular.com

##Instance Variables & Class Variables

`@x` is an instance variable

`@@x` is a class (static) variable

Instance variables and class variables can only be accessed from within their class unless a getter or setter method is called.

`@spirit_animal` is an instance variable
`spirit_animal` is an instance method that gets the value of `@foo`
`spirit_animal=` is an instance method that sets the value of `@foo`

`attr_accessor :spirit_animal` defines both the getter and setter methods => example of metaprogramming

`attr_reader :spirit_animal` defines only a getter (`spirit_animal`)
`attr_writer :spirit_animal` defines only a setter (`spirit_animal=`)

If a method call cannot be found in the receiver's class (`a.b`, where `a` is the receiver) or any of its ancestor classes, use `method_missing`

##Blocks

A block is just a method without a name, or an anonymous lambda expression. It has arguments and can use local variables.

Example assuming `movies` is an array of `Movie` objects
```
movies.each do |m|
  puts "#{m.title} was released in #{m.year}"
end
```

The instance method `each` is an iterator available in all Ruby classes that are collection-like. It takes one argument, a block, and passes each element of the collection to the block in turn.

Unlike named methods, a block can also access any variable accessible to the scope in which the block appears.

####Example
```
separator = '=>'
movies.each do |m|
  puts "#{m.title} #{separator} #{m.year}"


end
```

####Example That Doesn't Work
```
def print_movies(movie_list)
  movie_list.each do |m|
    puts "#{m.title} #{separator} #{m.year}"  # FAILS!
  end
end
separator = '=>'
print_movies(movies)  # FAILS!
```

A Ruby block is a closure: whenever the block executes, it can "see" the entire lexical scope available at the place where the block appears in the program text.

A closure, unlike a plain function, allows the function to access those capture variables through the closure's reference to them, even when the function is invoked outside their scope.

In other words, all variables visible to the block's code at the place where the block is defined will also be visible whenever the block executes.

The map method returns the result of applying the given block to each element in the array or range.

```
%w[a b c].map { |char| char.upcase }
=> ["A", "B", "C"]
```

Shorthand:
```
%w[a b c].map(&:upcase)
=> ["A", "B", "C"]
```


##Iterators
Iterators let objects manage their own traversal. If you're iterating with an index, you're probably doing it wrong.

```
(1..10).each do |x| ... end
(1..10).each { |x| ... }
1.upto(10) do |x| ... end
```

###Range Traversal
`my_array.each do |elt| ... end`

###Array Traversal
`hsh.each_key do |key| ... end`  
`hsh.each_pair do |key,val| ... end`

###Hash Traversal
`10.times {...}` iterator of arity zero; arity = the number of arguments a function accepts  
`10.times do ... end`

Ruby defines `each` for built-in collection classes like `Array`.

##Yield

`yield` lets you define your own `each` methods that take a block, providing an elegant way to allow collections to manage their own traversal.

A common use of `yield` is implementing iterators like `each` and `every_nth`.

Useful design patterns arise from the desire to separate the things that change from those that stay the same. `yield` provides a better way to encapsulate the common part- the boilerplate around the user content- in its own method.

`yield` is how Rails implements HTML template rendering for views: the common HTML code that goes at the beginning and end of each page is rendered, and then `yield` is used to render the page-specific content in between.

##Hashes & Symbols
Hashes are like arrays, except they aren't limited to integer indices. Hash indices, or keys, can be almost any object. Sometimes hashes are called associative arrays. Unlike arrays, however, hashes don't generally guarantee keeping their elements in a particular order. If order matters, use an array.

Hash literals use `=>`, a hashrocket, to separate keys and values.

`user = { "first_name" => "Jenne, "last_name" => "Nguyen" }`

In Rails, it is much more common to use symbols.

`user = { :first_name => "Jenne, :last_name => "Nguyen" }`

As of Ruby 1.9, new syntax (similar to JavaScript).

`user = { first_name: "Jenne, last_name: "Nguyen" }`

Bottom line? `:name =>` and `name:` are the same ONLY inside literal hashes.

Nested hashes, hashes-of-hashes, are heavily used by Rails.

The `inspect` methods returns a string with a literal representation of the object it's called on.

```
>> puts (1..5).to_a  # put an array as a string
1
2
3
4
5
>> puts (1..5).to_a.inspect  # put a literal array
[1, 2, 3, 4, 5]
>> puts :name, :name.inspect
name
:name
>> puts "It worked!", "It worked!".inspect
It worked!
"It worked!"
```

Using `inspect` to print an object is common enough that there's a shortcut for it, the `p` function.
```
>> p :name  # same output as 'puts :name.inspect'
:name
```

##Collection Methods

Borrowed aspect of functional programming

* `x.map`
* `x.select`
* `x.reject`
* `x.uniq`
* `x.reverse`
* `x.compact`
* `x.flatten`
* `x.partition`
* `x.sort`
* `x.sort_by`
* `x.max`
* `x.min`  

Most methods that appear to modify a collection, such as `reject`, actually return a new copy with the modifications made. Some have destructive versions whose name ends in `!`, as in `reject!`.

`x = 'apple', 'cherry', 'apple', 'banana']`  
`x.sort # => ['apple', 'apple', 'banana', 'cherry']`  
`x.uniq.reverse # => ['banana', 'cherry', 'apple']`  
`x.reverse!` # => doesn't just make a copy, actually modifies x  
```
x.map do |fruit|
  fruit.reverse
end.sort
```  
\# => ['ananab', 'elppa', 'elppa', 'yrrehc']

`x.collect { |f| f.include?("e") }`  
`x.any? { |f| f.length > 5 }`  

##Duck Typing

"If it looks like a duck and quacks like a duck, it might as well be a duck.

If a class has an `each` method, it might as well be a collection, which allows `Enumerable` to provide other methods implemented in terms of `each`.

Ruby emphasizes "What methods do you respond to?" over "What class do you belong to?"

How does this encourage productivity through reuse?

##Modules & Mix-Ins

Collection of methods that aren't a class  
- You can't instantiate it  
- Some modules are namespaces `Math::sin(Math::PI / 2.0` # => WHAT?  

Important use of modules: mix its methods into a class  
`class A ; include MyModule ; end  
- `A.foo` will search `A`, then `MyModule`, then `method_missing`, in `A` & `B`, then `A`'s ancestor  
- `sort` is actually defined in module `Enumerable`, which is mixed into Array by default

A mix-in is a collection of related behaviors that can be added to any class, although in some cases the class may have to fulfill a "contract" in order to use the mix-in.

A module is Ruby's method for packaging together a group of methods as a mix-in.

The collection methods `c.map`, `c.select`, etc. are part of a module called `Enumerable` that is part of Ruby's standard library. Use `include Enumerable` inside the class definition to mix it into your own class.

`Enumerable` requires the class mixing it in to provide an `each` method since its collection methods are implemented in terms of `each`.

###A Mix-In is a Contract

`Enumerable` assumes target object responds to `each`  
  * Provides `all?`, `any?`, `collect`, `find`, `include?`, `inject`, `map`, `partition`  

`Enumerable` also provides `sort`, which requires elements of the colleciton (things returned by `each`) to respond to `<=>` (spaceship operator)  

`Comparable` assumes that target object responds to `<=>(other_thing)`
  * Provides `< <= => > == between?` for free

_The class of objects doesn't matter, only the methods to which they respond!_

####Example: Sorting a File
Sorting a file  
- `File.open` returns an `IO` object  
- `IO` objects respond to `each` by returning each line as a `String`  

So we can say  
`File.open('filename.txt').sort`
- Relies on `IO#each` and `String#<=>`  

Which lines of the file begin with a vowel?  
`File.open('file').select { |s| s =~ /^[aeiou]/i }`

##Random Notes to Self

* The spaceship operator `<=>` returns -1, 0, or 1 depending on whether the first argument is less than, equal to, or greater than its second argument

* `Numeric.method_missing` is the class method
* `Numeric#method_missing` is the instance method

#Arrays & Ranges

* .split or .split(', ')
* .join
* a.first, a.second, a.last == a[-1]
* a.push(6) == a << 6
* Can convert ranges to arrays: (0..9).to_a
* String arrays: a = %w[foo bar baz quux] ==> ["foo", "bar", "baz", "quux"]
* Select every element from the starting point to the end of the array without explicitly having to use the array's length: `a[2..(a.length-1)]` vs. `a[2..-1]` (index-1 trick)

##Constructors

A literal constructor for strings using double quotes:
```
>> s = "foobar"
=> "foobar"
>> s.class
=> String
```

Equivalently, we can use a named constructor, which involves calling the `new` method on the class name. This way is more explicit.
```
>> s = String.new("foobar")
=> "foobar"
>> s.class
=> String
>> s == "foobar"
=> true
```