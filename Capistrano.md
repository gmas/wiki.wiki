**Run commands on servers:**  
`cap <stage> ROLES=app invoke COMMAND="ls -al /"`

**Pass in ENV params**  
define in deploy.rb:  
`set :branch, fetch(:branch, "master")`  
pass in at runtime:  
`cap -s branch="<branchname>" <stage> deploy` 

** Use values from dotenv:**
```ruby
require 'dotenv'
Dotenv.load
```
in config/deplopy/{RAILS_ENV}.rb:  
`role :web, "#{ENV['WEB_HOST']}"`   

