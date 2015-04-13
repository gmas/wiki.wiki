### Replace with backreferences
```
#swaps string1:string2 to string2:string1
s:/\(\w\+\):\(\s\+\)/\2\:\1/g
```


### Copy/Paste multiple buffers
* Copy 
```shell
#yank/copy selection into buffer l
"ly
```  
  
* Paste
```shell
# paste from buffer l
"lp
```

