### run individual migration
```
rails console
require "db/migrate/20090408054532_add_foos.rb"
AddFoos.new.migrate(:up)
```

