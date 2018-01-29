## Dice rolling

In the following, `roll` represents this algorithm:

``` ruby
function roll(n) <-
   if n <= 8 then return rnd(n)
   test <- n
   while true
      if test mod 6 == 0 then X,Y <- test/6, 6
      else if test mod 5 == 0 then X,Y <- test/5, 5
      else if test mod 4 == 0 then X,Y <- test/4, 4
      else test <- test + 1
   end while
   do
      value <- throwXdY(X, Y)
   while value > n
   return value
```

## Character generation
```
pc= new Player
(to do)
```