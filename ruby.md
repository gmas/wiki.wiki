Some Ruby stuff

## Procs :& Lambdas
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

##### block local variables in blocks
vars after ; are called _reserved names_,  aren't true "block params"
```
age = 20  
3.times do |i;age|  
  age = 40 # => 40
  puts age 
end
puts age  # => 20
```

##Splatting:  
#####Method definitions
```ruby
def say(what, *people)
  people.each{|person| puts "#{person}: #{what}"}
end
 
say "Hello!", "Alice", "Bob", "Carl"
# Alice: Hello!
# Bob: Hello!
# Carl: Hello!
```
