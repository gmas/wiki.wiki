#### Configure Privoxy
```bash
# /etc/privoxy/config
listen-address  127.0.0.1:8118
accept-intercepted-requests 1
forward-socks4a   /               $TOR_IP:9050 .
forward-socks5   /               $TOR_IP:9050 .
```

#### Forward connections through Privoxy
```bash
#only for user debian-transmission
iptables -t nat -A OUTPUT -p tcp --dport 80 -m owner --uid-owner debian-transmission -j REDIRECT --to-port 8118
```

