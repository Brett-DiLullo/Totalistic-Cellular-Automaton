# Totalistic-Cellular-Automaton
CS 211 Project
This project simulates a 1-dimensional totalistic cellular automaton using C.


Each "cell" has three possible states (0, 1, or 2), and the next generation is based on:
The sum of left + self + right
A 7-trit rule, representing the new status for each sum 0–6, stored in base-3
The simulation evolves for a user-selected number of generations, printing each world state and keeping a cumulative activity count per cell.

Step 1 — Converting the Rule Number to Base-3 (setValArray)

The user enters a rule number between 0 and 2186.

We convert this number into 7 base-3 digits representing:

localSum = 0 → valArray[0]
localSum = 1 → valArray[1]
...
localSum = 6 → valArray[6]


This determines how each possible local sum evolves.

Example:
Rule = 777
Ternary = [0 1 2 1 0 0 1] (reversed in code)

This step taught me:

Integer-to-ternary conversion

Array indexing

Error checking with loops

Step 2 — Initializing the World

We create an array of 65 cells, each containing:

typedef struct {
    int localSum;
    int status;
    int count;
} cell;


All cells begin at state zero except the middle cell, which is set to 1 or 2 based on user input.

I learned:

Struct usage

Array initialization

Handling special “middle index” values

Step 3 — Computing Local Sums (setSums)

Each cell checks:

Its left neighbor

Itself

Its right neighbor

The world wraps around (cyclic boundary conditions), so index zero checks index 64.

This improved my understanding of:

Boundary wrapping

Modulo indexing

State preparation before evolution

Step 4 — Evolving the World (evolveWorld)

Each generation works as follows:

Use the localSum to look up the new status in the rule value array

Update the cell’s count (accumulated activity)

Compute the total activity for that generation

Print the world using:

+ for status 2

- for status 1

whitespace for status 0

This step emphasized:

Separation of state computation vs. display

How rules drive emergent patterns

Summation across a world array

Step 5 — Displaying Generations

Each generation prints something like:

   +--+-  -+   ---++-   21


At the end, the program prints a row of underscores, followed by a vertical two-line histogram of all 65 cell activity counts.

I learned:

Output formatting

Two-line digit printing (tens above ones)

Representing zero-count cells as blank
