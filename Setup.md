# Setup

## Installing Racket
The first thing that is required, is to have Racket installed. Information on how to do this, can be found [here](https://download.racket-lang.org/).

## Running The Project

With Racket installed, navigate to the main folder and open __main.rkt__ in the Racket IDE Dr Racket.

### Note
I allocated 5000MB of RAM to racket, to use when running the script. I think 4GBs is probably enough but 5GBs definitely works.

On my laptop, the script only takes about 1 minute to finish executing. I am however using Ubuntu with an i7 CPU, 12GBs of RAM and an SSD. Results may vary.

### Running The Code
Once the file is open, press f5 to start running it. As stated above, it will automatically solve the problem with the target number: 200 and the list of 6 numbers: (100, 25, 10, 2, 2, 1).
Once the solutions are found, a list of all the solutions are printed to the screen followed by a message informing the user how many solutions were found. This is because 6000 or more solutions can be found depending on the target number and list of 6 numbers selected.

Once the first solution is displayed, the user can use the __solvecount__ function to try a different target number and set of 6 numbers. 

The user can achieve this by typing the following:
```
(solvecount 424 (list 1 2 3 4 5 6))
```
The first parameter is the target number, in this example, 424.<br>
The second parameter is the list of 6 numbers, in this case: (list 1 2 3 4 5 6).

## Program output

The solutions that are returned from the program are in Reverse Polish Notation format. Information on Reverse Polish Notation or RPN, can be found [here](https://en.wikipedia.org/wiki/Reverse_Polish_notation).

An example of what one of the Reverse Polish Notation solutions looks like, is as follows:
```Racket
(100 1 2 2 / + *)
```
This solution evaluates to 200. This can be achieved by doing the following:

2 / 2 = 1 <br>
1 + 1 = 2 <br>
100 * 1 = 200

The last solutions to be printed out will be the solutions with the least amount of numbers used to evaluate to the target number.

If there are no solutions because the target number cannot be reached, an empty list is returned and a message saying there are 0 solutions.

An empty list in Racket looks like the following:
```Racket
'()
```