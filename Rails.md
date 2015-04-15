### run individual migration
```
#up
rake db:migrate:up VERSION=20090408054532

#down
rake db:migrate:down VERSION=20090408054532

#redo
rake db:migrate:redo VERSION=20090408054532
```
OR from the Rails console
```
bundle exec rails console
require "db/migrate/20090408054532_add_foos.rb"
AddFoos.new.migrate(:up)
```

### run individual feature spec
```
rake spec:features SPEC=spec/features/blahblah_spec.rb
```


