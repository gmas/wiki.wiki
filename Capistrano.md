#### _Run commands on servers:_  
```bash
$ cap <stage> ROLES=app invoke COMMAND="ls -al /"`
```

#### _Pass in params_  
```ruby
#config/deploy.rb:  
set :branch, fetch(:branch, "master")  
```
pass in -S to set variables before loading recipes:  
```bash
$ cap -S branch="<branchname>" <stage> deploy
```

#### _Use values from dotenv:_  
```ruby
#config/deploy.rb:  
require 'dotenv'
Dotenv.load
```
for environment specific env:  
```ruby
#config/deploy.rb:  
set :app_env, fetch(:app_env, "development")

Dotenv.load(
  File.expand_path("../.#{app_env}.env", File.dirname(__FILE__)),
  File.expand_path("../.env", File.dirname(__FILE__))
)

```  

```ruby
#config/deplopy/{RAILS_ENV}.rb:  
role :web, ENV['WEB_HOST']  
```
Usage:  
```bash
#-S sets var before loading recipes
$ be cap -S app_env=<development|test|production> <development|test|production> deploy  
```
