Some Ruby stuff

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

###Splatting:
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
