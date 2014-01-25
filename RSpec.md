### let  
* Use let to define a memoized helper method. The value will be cached
across multiple calls in the same example but not across examples.
* Note that let is lazy-evaluated: it is not evaluated until the first time
the method it defines is invoked. You can use let! to force the method's
invocation before each example.
* Can be used to create objects needed in a context. since the expression gets memoized, it will only execute once  

### Seed DB before tests
```
config.before(:suite) do
  DatabaseCleaner.clean_with(:truncation)
  load "#{Rails.root}/db/seeds.rb"
end
```

### Shared examples
```ruby
shared+examples_for 'a user' do
  it { should respond_to(:name) }
  it { should respond_to(:authenticated?) }
end

describe GuestUser do
  subject { GuestUser.new() }
  it_should_behave_like 'a user'
end

describe User do
  subject { User.new }
  it_should_behave_like 'a user'
end
```
