### Configure resolv.conf to search in multiple domains:
```shell
# /etc/resolv.conf:
# searches each domain until host is found or no more domains
search masgras.us home.masgras.us
nameserver 10.1.2.6
nameserver 208.67.222.222
```

