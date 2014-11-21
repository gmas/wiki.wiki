Some Ruby stuff

## Procs :& Lambdas'
* Lambdas check the number of arguments, while procs do not

### Lambdas:
```ruby
greeter_l = lambda do |name|
  puts "Hello, #{name}"
end
```

#####Stabby lambda:
```ruby
lambda_func = ->(name) {
  puts "Hello, #{name}"
}
lambda_func
```

### Code Blocks
##### block local variables in blocks
vars after ; are called _reserved names_,  aren't true "block params"
```ruby
age = 20  
3.times do |i;age|  
  age = 40 # => 40
  puts age 
end
puts age  # => 20
```

##### { } VS do...end
```ruby
puts [10,20,30].map {|n| n * 10} 
# 100
# 200
# 300
```

```ruby
puts [10,20,30].map do |n| n * 10 end
#<Enumerator:0x007f1f84605180>
```

  
##Splatting:  
##### Splat vars into collection
```ruby
def say(what, *people)
  people.each{|person| puts "#{person}: #{what}"}
end
 
say "Hello!", "Alice", "Bob", "Carl"
# Alice: Hello!
# Bob: Hello!
# Carl: Hello!
```
##### Splat collection into vars
```ruby
arr = ["A", "B", "C"]
def meth(e1, e2, e3)
  puts "e1: #{e1.inspect} \n e2: #{e2.inspect} \n e3: #{e3.inspect}"                                                                 
end
meth *arr
# e1: "A"
# e2: "B"
# e3: "C"
```

##Keyword arguments
#####
```ruby
def foo(str, x: "x", y: "y")                                                                                           
  [str,x,y]
end  

foo("str")
=> ["str", "x", "y"]
foo("str", y: "YY")
=> ["str", "x", "YY"]
```

**in 2.0: can't end with positional argument after keyword argument** (Will work in 2.1 ?)
```ruby
def foo(str, x: "x", y)
SyntaxError: unexpected tIDENTIFIER
def foo(str, x: "x", y)
                      ^
```

Require keyword argument without default value (needed in 2.0)
```ruby
def bar(str: str, x: x)
  puts str, x
end
bar(x: 10)
=> NameError: undefined local variable or method `str' for main:Object
```


## tap
 allows to do something with an object inside of a block, and always have that block return the object itself  
```ruby
foo = Foo.new.tap { |the_obj| obj.param = "param" }
```
## dup and clone
* both return shallow copies (e.g. for collections it only copies the container but reference same objects)
* clone also preserves frozen state of receiver and clones the singleton class(defined singleton receivers)



## multiline comments
```ruby
=begin
  ... comments go here ...  
  ... comments go here ...  
  ... comments go here ...  
=end
```

## Hashes
```ruby
#rename hash key:
h[:foo] = h.delete(:bar)
```

## Memory allocation
* Ruby Objects are always allocated on the heap (even local vars)
* fixed size structure (RVALUE = 40 bytes)
* freed via garbage_collect() and add_freelist()
* ruby code is stored on the heap like any other object
* allows code to be dynamically added and removed at runtime

## Garbage collection
* Old instances only get Garbage collected when new instance is created ?
* Minor GC does not clear old_objects 
* Define object_finalizer to create Proc in class method to avoid the Proc from keeping a reference to that object (the Proc is a clojure)
