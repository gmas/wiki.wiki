* talks:
  1. [A tour of GO](http://www.youtube.com/watch?v=ytEkHepK08c) 
  1. [Get Started with GO](https://www.youtube.com/watch?v=2KmHtgtEZ1s) 
  1. [GopherCon 2014 Closing Day Keynote by Andrew Gerrand](https://www.youtube.com/watch?v=dKGmK_Z1Zl0)
  1. http://www.infoq.com/interviews/pike-google-go
  1. "Go at Google" 
  1. "Concurrency is not parallelism"
  1. "Writing Web Apps in GO"
  1. "Go concurrency patterns"
  1. "Advanced GO concurrency patterns"

* screencasts
  1. https://gophercasts.io/
  1. https://www.kajabinext.com/courses/1-essential-go/news

* memory & pointers
  1. http://www.goinggo.net/2013/07/understanding-pointers-and-memory.html

## Gobot: 
   * http://gobot.io/

## runes and strings
> Converting a signed or unsigned integer value to a string type yields a string containing the UTF-8 representation of the integer.
If you just want to convert a single rune to string, use a simple type conversion. rune is alias for int32, and converting integer numbers to string:
r := rune('a')
fmt.Println(r, string(r))
Outputs:

97 a