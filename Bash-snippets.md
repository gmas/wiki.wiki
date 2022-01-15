#### Find recent dirs with FLACs in them and rclone them to DO Spaces (S3 compatible)
```shell
find . -type f -daystart -mtime -31 -iname \*.flac -printf "%h\n" | uniq | cut -c3- | while read sidr; do rclone copy -vP "./${sidr}/" "spaces:gmas/Musik/${sidr}/" ;done^
```