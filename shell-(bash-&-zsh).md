### for loop over a int range
```bash
for VAR in 1 2 .. N
do
  echo $VAR
done

#or 
for VAR in {1..N}
do
  echo $VAR
done
```

### loop over jpgs in dir
```bash
for VAR in *.jpg
do
  echo $VAR
done
```

### loop dirs recursively. setting dir as a VAR
```bash
 find . -type d | while read dir; do ls $dir;  done
```

### read results of command into list
```shell
IFS=$'\n'
OLD_IMGS=( $(docker images | grep -v latest | grep 'days\|week\|month\|year' | awk '{print $3}') )
unset IFS
echo "found ${#OLD_IMGS[@]} images older than 1 day"

for IMG in "${OLD_IMGS[@]}" ; do
  echo "founf image: $IMG"
done
```

### loop over array with index
```shell
for i in "${!addresses[@]}"
do
  addr=${addresses[$i]}
done
```

### xargs with named params
```shell
find . -maxdepth 1 -iname \*.jpg | xargs -I _FILE mv _FILE done/
```

### find with multiple conditions
```shell
find . -type f \( -name "*.mp3" -o -name "*.flac" \) 
```

### extended globbing
[Extended globbing on LJ](http://www.linuxjournal.com/content/bash-extended-globbing)
```shell
# match bin or share
ls -al /usr/local/(bin|share)
```

### brace expansion
[Brace expansion on LJ](http://www.linuxjournal.com/content/bash-brace-expansion)
```shell
mkdir -p roles/vpn/{files,tasks,handlers}
```
```shell
for i in {a..z}
do
  echo $i
done
```

```shell
# expands to mv .bashrc bashrc
mv {.,}bashrc 
```

### Edit previous command
```shell
echo "work work work" > /tmp/work
^work^play^:G 
# hit TAB
echo "play play play" > /tmp/play
```

```shell
ls -al ~/play
# extract second argument (word)
!!:1 
# extract last argument
!!:$
# modify positional arguments
echo "work work work" > /tmp/work
!!:1:gs/work/play/
#"play play play"
```

### join pdfs
```shell
gs -dBATCH -dNOPAUSE -q -sDEVICE=pdfwrite -sOutputFile=merged.pdf file1.pdf file2.pdf
```

### replace text in multiple files
```shell
# -i.bak to save backup
grep -R -l 'to_replace' ./dir_name/ | xargs sed -i 's/to_replace/replacement/g'
```

### $ shell variables
 * $1, $2, $3, ... are the positional parameters.
 * "$@" is an array-like construct of all positional parameters, {$1, $2, $3 ...}.
 * "$*" is the IFS expansion of all positional parameters, $1 $2 $3 ....
 * $# is the number of positional parameters.
 * $- current options set for the shell.
 * $$ pid of the current shell (not subshell).
 * $_ most recent parameter (or the abs path of the command to start the current shell immediately after startup).
 * $IFS is the (input) field separator.
 * $? is the most recent foreground pipeline exit status.
 * $! is the PID of the most recent background command.
 * $0 is the name of the shell or shell script.

### Substring removal
```
# from the right
filename="file.ext.txt"
ext="txt"
echo ${filename%.$ext} # file.ext
```
```
#from the left
filename="/Users/george/Documents/file.ext.txt"
dir="/Users/george/Documents/"

echo ${filename#$dir*} # file.ext.txt
```

### HEREDOC without variable expansion
```shell
# use single quoted 'EOF' to prevent the variable from expanding
NGINX_PROMETHEUS_CONFIG=$(cat <<-'END'
server {
  listen 9090;
  server_name example.com;
  location / {
    auth_basic "Restricted Content";
    auth_basic_user_file /etc/nginx/prometheus.httpasswd;
    proxy_pass http://prometheus:9090;
    proxy_set_header X-Forwarded-For $remote_addr;
  }
}
END
)
```

### check if variable is set
```shell
if [ -z ${var+x} ]; then echo "var is unset"; else echo "var is set to '$var'"; fi
```

where `${var+x}` is a parameter expansion which evaluates to nothing if var is unset, and substitutes the string `x` otherwise.

### comparing numbers
Inside `[ ]` or `[[ ]]` the operators for arithmetic comparison are `-eq, -ne, -lt, -le, -gt and -ge`.  
Inside `(( ))` the operators for arithmetic comparison are `=, !=, <, <=, >, and >=`. This is not an "Arithmetic expansion" (which start with a $) as $(( )). It is defined as a "Compound Command" in man bash and follows the same rules (internally) of the "Arithmetic expansion" but has no output, only an exit value.

### Substitute ENVs in file
```shell
# https://github.com/prometheus/prometheus/issues/2357#issuecomment-479656283
env |
while IFS='=' read -r name value
do
  # Convert to lowercase: FOO -> foo
  name=$(echo $name | tr '[:upper:]' '[:lower:]')
  # Replace sed seperator character / -> \/
  value=$(echo $value | sed 's;/;\\/;g')
  # Replace occurrences in file.
  sed --in-place=.bak "s/((${name}))/${value}/g" config.yml
```
done