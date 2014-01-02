**Run commands on servers:**  
`cap production ROLES=app invoke COMMAND="ls -al /"`

**Pass in ENV params**  
define in deploy.rb:  
`set :branch, fetch(:branch, "master")`  
pass in at runtime:  
`cap -S branch="<branchname>" deploy` 

