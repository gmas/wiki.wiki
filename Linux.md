### get PID of process
```bash
pgrep -x ruby
```

### get number of threads per process
```bash
ps -L -p$(pgrep -x ruby)
```

