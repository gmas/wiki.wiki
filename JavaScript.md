* to invoke a function using its **apply()** method, we pass two parameters to apply():  
  `juggle.apply(ninja1,[1,2,3,4]);`
  * the object to be used as the function context, 
  * an array of values to be used as the invocation arguments. 

* the **call()** method is used in a similar manner, except that the arguments are passed directly in the argument list:  
`juggle.call(ninja2,5,6,7,8);`

#### _this_ context
when invoked:
* as simple function: _this_ == _window_
* as method: _this_ == object owning the method
* as constructor: _this_ == newly allocated object
* via _apply(ctx,[])_ or _call(ctx, a, b,)_: _this_ == _ctx_