* \`backticks\` make a function name into an infix operator:
  19 `mod` 3 instead of mod 19 3 

* read "1" :: Int

* GHCI function def with type signature  
 `let fnName :: [Char] => [Char] ; fnName st =`

* Functions that have type variables are called polymorphic functions  
`head :: [a] -> a`

* If a function is comprised only of special characters, it's considered an infix function by default. If we want to examine its type, pass it to another function or call it as a prefix function, we have to surround it in parentheses.  
`*Main> :t (==)`  
`(==) :: Eq a => a -> a -> Bool`

* Guards
  ```
  bmiTell :: (RealFloat a) => a -> String  
  bmiTell bmi  
  | bmi <= 18.5 = "Underweight"  
  | bmi <= 25.0 = "Normal"  
  | bmi <= 30.0 = "Overweight"  
  | otherwise = "Whale"
```
