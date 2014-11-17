### run individual migration
```
#up
rake db:migrate:up VERSION=20090408054532

#down
rake db:migrate:down VERSION=20090408054532

#redo
rake db:migrate:redo VERSION=20090408054532
```
OR
```
rails console
require "db/migrate/20090408054532_add_foos.rb"
AddFoos.new.migrate(:up)
```

