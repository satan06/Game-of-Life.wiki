# A bunch of Q/A or "Why're we still here"? 

## Why are we using **JavaScript**?

**Conway's Game of Life** is pretty hard to realize on C, it easy to understand, that console app is not a good realization for that project, when with **JavaScript** we can create handsome animations.

## What are we trying to do?

Realization of **Conway's Game of Life** requires following it's rules, it's very important part of our work. Good **Rules** realization requires a good code! Let's jump in it to see our basic vision of this project:

### Matrix! That's right!

The best decision, it seems to us, to work with such a big amount of _'cells'_ is to create a matrix:

    `function matrixArray(rows, columns)`
    `{` 
        `var arr = new Array();`
        `for(var i = 0; i < columns; i++) {`
            `arr[i] = new Array();`
            `for(var j = 0; j < rows; j++) {`
                `arr[i][j] = 0;`
            `}`
        `}`

        `return arr;`
    `}`     
 
Seems pretty easy!

### Interface! I want to see user-friendly interface!

And you'll have it! Just imagine your math workbook inside or just a couple matches from _'BattleShips'_. That's what we are going to create.
Also declared a _'Start'_  button (to start simulation), _'Stop'_ and _'Clear'_ button (to delete everything you've drawn). 

### Basic Rules realization:

Sorry, this insert operation destroy this _'Wiki'_ - thing. So just jump into our source code to see some magic.