**Run commands on servers:**  
`cap <stage> ROLES=app invoke COMMAND="ls -al /"`

**Pass in ENV params**  
define in deploy.rb:  
`set :branch, fetch(:branch, "master")`  
pass in at runtime:  
`cap -s branch="<branchname>" <stage> deploy` 

