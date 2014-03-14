Rake

### Task with passed-in parameters
```ruby
task "import_feed", [:xml_file] => :environment do |t, args|
  puts "Importing from XML file: #{args[:xml_file]}"
end
```
```bash
#calling it:
rake import_feed['blah']
```
