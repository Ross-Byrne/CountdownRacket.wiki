As part of my Fourth Year module, Theory of Algorithms, we were asked to solve the countdown numbers game using the Racket functional programming language. One of the main motivations for this project was to gain experience solving a problem that sounds very straight forward but in reality, is not as straight forward as it first appears. Another learning outcome was learning how to use the functional programming language Racket, which we have never used before. 
# Introduction
For anyone interested in looking through my racket code, you will be happy to know that almost every line of code is commented explaining what is happening. There is also a paragraph at the top of every function outlining what the function is doing.

## About the Countdown Numbers Game
In the Countdown Numbers game contestants are given six random numbers
and a target number. The target number is a randomly generated three digit
integer between 101 and 999 inclusive. The six random numbers are selected
from the following list of numbers: (1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6, 7, 7, 8, 8, 9, 9, 10, 10, 25, 50, 75, 100). <br>

Contestants must use the four basic operations: add, subtract, multiply
and divide, with the six random numbers to calculate the target number
if possible. They don’t have to use all six of the numbers, however each of
the six random numbers can only be used once. If the same number appears
twice in the list of six then it may be used twice.