### Notes
* Haskell is a lazy functional language, so what looks like a data structure is really a bunch of functions that provide data on demand.

### learning track: 
  * http://www.seas.upenn.edu/~cis194/lectures/02-ADTs.html
  * http://learnyouahaskell.com/recursion
  * http://learnyouahaskell.com/higher-order-functions
  * general reference:
    * http://acm3.wustl.edu/functional/hs-breads.php
  * types: 
    * http://book.realworldhaskell.org/read/types-and-functions.html

  * videos:
    * http://lambda-the-ultimate.org/node/3642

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

* Pattern matching
  ```
  lucky :: (Integral a) => a -> String  
  lucky 7 = "LUCKY NUMBER SEVEN!"  
  lucky x = "Sorry, you're out of luck, pal!"  
  ```  
  ```
  tell :: (Show a) => [a] -> String  
  tell [] = "The list is empty"  
  tell (x:[]) = "The list has one element: " ++ show x  
  tell (x:y:[]) = "The list has two elements: " ++ show x ++ " and " ++ show y  
  tell (x:y:_) = "This list is long. The first two elements are: " ++ show x ++ " and " ++ show y  
  ```  

* Guards  
  ```
  bmiTell :: (RealFloat a) => a -> String  
  bmiTell bmi  
  | bmi <= 18.5 = "Underweight"  
  | bmi <= 25.0 = "Normal"  
  | bmi <= 30.0 = "Overweight"  
  | otherwise = "Whale"
  ```  
  Define function in infix format:
  ```
  myCompare :: (Ord a) => a -> a -> Ordering  
  a `myCompare` b  
    | a > b     = GT  
    | a == b    = EQ  
    | otherwise = LT  
  ```  

* Using **where**  
  with guards:
  ```
  bmiTell :: (RealFloat a) => a -> a -> String  
  bmiTell weight height  
    | bmi <= 18.5 = "You're underweight, you emo, you!"  
    | bmi <= 25.0 = "You're supposedly normal. Pffft, I bet you're ugly!"  
    | bmi <= 30.0 = "You're fat! Lose some weight, fatty!"  
    | otherwise   = "You're a whale, congratulations!"  
    where bmi = weight / height ^ 2  
  ```
  with function definitions:  
  ```  
  calcBmis :: (RealFloat a) => [(a, a)] -> [a]  
  calcBmis xs = [bmi w h | (w, h) <- xs]  
    where bmi weight height = weight / height ^ 2  
  ```  

* a type is a collection of values

* Currying

* Composition