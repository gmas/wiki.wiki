#### Find recent dirs with FLACs in them and rclone them to DO Spaces (S3 compatible)
```shell
find . -type f -daystart -mtime -31 -iname \*.flac -printf "%h\n" | uniq | cut -c3- | while read sidr; do rclone copy -vP "./${sidr}/" "spaces:gmas/Musik/${sidr}/" ;done^
```

### Read output into array and iterate over it
```bash
process_pids=($(pidof -- "$PROCESS_NAME"))
```
Note the extra parentheses around the process substitution. Your current assignment sets process_pids as a scalar.

By leaving the $(...) unquoted within the array=(...) declaration, we're invoking the split+glob operator (split only with zsh), and assuming $IFS has not been modified, the output of pidof will be split on the newline or space characters that pidof uses to separate pids in its output.

With this, your loop will work correctly, with quotes (as intended with [@]):

```bash
for i in "${process_pids[@]}"; do
```