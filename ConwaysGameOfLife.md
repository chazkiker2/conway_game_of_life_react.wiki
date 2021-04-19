# About Conway's **Game of Life**

---

> I do not claim to own any of this information.
> It's simply a collection of various information on a range of topics relevant to Conway's **Game of Life**.
> Most of the following material was copied word-for-word from Wikipedia.

---

## Table of Contents

- [About Conway's **Game of Life**](#about-conways-game-of-life)
  - [Table of Contents](#table-of-contents)
  - [Links to External Resources](#links-to-external-resources)
  - [Questions to Consider](#questions-to-consider)
  - [Overview](#overview)
  - [Game of Life — Rules](#game-of-life--rules)
    - [The Life of Cells](#the-life-of-cells)
    - [The Loop of Life](#the-loop-of-life)
  - [Game of Life — Origins](#game-of-life--origins)
  - [Game of Life — Algorithms](#game-of-life--algorithms)
    - [Wikipedia Overview](#wikipedia-overview)
    - [Breakdown of Each](#breakdown-of-each)
      - [Early Iterations](#early-iterations)
  - [Turing Machine](#turing-machine)
  - [Turing Completeness](#turing-completeness)
  - [Cellular automaton](#cellular-automaton)
  - [Discrete mathematics](#discrete-mathematics)
  - [Definitions](#definitions)

## Links to External Resources

- Conway's Game of Life
  - [CGoL - Wikipedia](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life)
- Turing
  - [Turing Machine - Wikipedia](https://en.wikipedia.org/wiki/Turing_machine)
  - [Turing Completeness - Wikipedia](https://en.wikipedia.org/wiki/Turing_completeness)
- Cellular Automata
  - [Cellular Automaton - Wikipedia](https://en.wikipedia.org/wiki/Cellular_automaton)
- Relevant/Supporting
  - [Von Neumann Universal Constructor](https://en.wikipedia.org/wiki/Von_Neumann_universal_constructor)
  - [Discrete Mathematics](https://en.wikipedia.org/wiki/Discrete_mathematics)
- Additional
  - [Hashlife - Wikipedia](https://en.wikipedia.org/wiki/Hashlife)
- Examples & Lambda Resources
  - [CS42 BW 1 Kick Off](https://www.youtube.com/watch?v=ywvzBNGllYw&ab_channel=LambdaSchool)
  - [Example App](https://playgameoflife.com/)

## Questions to Consider

- What are the rules of Conway's **Game of Life**?
- What are cellular automata and how are they useful in real life?
- What composes *Turing Completeness* and how can it be analyzed?
- What is a Turing machine?
- What is a universal constructor?

## Overview

Adapted from Wikipedia:

The *Game of Life*, also known simply as *Life*, is a cellular automaton devised by the John Conway in 1970. It is a zero-player game; its evolution is determined by its initial state, requiring no further input. One interacts with the Game by creating an initial configuration and observing how it evolves.

It is Turing complete and can simulate a universal constructor or any other Turing machine.

## Game of Life — Rules

The universe of the Game of Life is an *infinite*, two-dimensional orthogonal (edges perpendicular) grid of square cells.

### The Life of Cells

Each cell is in one of two possible states:

1. Live (or *populated*)
1. Dead (or *unpopulated*)

Each cell interacts with its eight neighbors (or *neighborhood*)

|       |          |       |
| :---: | :------: | :---: |
|  N1   |    N2    |  N3   |
|  N4   | **CELL** |  N5   |
|  N6   |    N7    |  N8   |

These neighbors could also be depicted as a two-dimensional array:

```python
cell_with_neighbors = [
  [  n1,   n2,   n3  ],
  [  n4,   CELL, n5  ],
  [  n6,   n7,   n8  ],
]
```

At each step in time, the following transitions occur:

1. Live cell with fewer than two neighbors dies, as if by underpopulation
1. Any cell with two or three live neighbors lives on to the next generation
1. Any live cell with more than three live neighbors dies, as if by overpopulation
1. Any dead cell with exactly three live neighbors becomes a live cell, as if by reproduction

These rules, then, can be condensed to the following:

1. Any live cell with two or three live neighbors survives
1. Any dead cell with three live neighbors becomes a live cell
1. All other live cells die in the next generation. Similarly, all other dead cells stay dead.

### The Loop of Life

The initial pattern constitutes the *seed* of the system. The first generation is created by applying the above rules simultaneously to every cell in the seed; births and deaths occur simultaneously, and the discrete moment at which this happens is sometimes called a *tick*. Each generation is a *pure function* of the preceding one. The rules continue to be applied repeatedly to create future generations.

> a pure function is a function that has the following properties:
>
> 1. The function return values are identical for identical arguments.
> 1. The function application has no side effects.

Pythonic Pseudo-code for the flow of life:

```python
seed = ... # some initial pattern to seed the system


def invoke_tick(generation_in):
  # apply three rules to the given generation
  generation_out = ... # apply tick
  # output the result as the next generation
  return generation_out


current_generation = seed

while True:
  next_generation = invoke_tick(current_generation)
  current_generation = next_generation
```

## Game of Life — Origins

In late 1940, Jon von Neumann defined life as a creation (as a *being* or organism) which can:

1. reproduce itself and
1. simulate a Turing machine.

Conway's initial goal was to define an interesting and unpredictable cell automaton. For example, he wanted some configurations to last for a long time before dying and other configurations to go on forever without allowing cycles. It was a significant challenge and an open problem for years before experts on cellular automata managed to prove that, indeed, the Game of Life admitted of a configuration which was alive in the sense of satisfying von Neumann's two general requirements. While the definitions before the Game of Life were proof-oriented, Conway's construction aimed at simplicity without a *priori* providing proof the automaton was alive.

Conway chose his rules carefully to meet these criteria:

1. There should be no explosive growth
1. There should exist small initial patterns with chaotic, unpredictable outcomes.
1. There should be potential for von Neumann universal constructors.
1. The rules should be as simple as possible, whilst adhering to the above constraints

## Game of Life — Algorithms

### Wikipedia Overview

Early patterns with unknown futures, such as the R-pentomino, led computer programmers to write programs to track the evolution of patterns in the Game of Life. Most of the early algorithms were similar: they represented the patterns as two-dimensional arrays in computer memory. Typically, two arrays are used: one to hold the current generation, and one to calculate its successor. Often 0 and 1 represent dead and live cells, respectively. A nested for loop considers each element of the current array in turn, counting the live neighbours of each cell to decide whether the corresponding element of the successor array should be 0 or 1. The successor array is displayed. For the next iteration, the arrays swap roles so that the successor array in the last iteration becomes the current array in the next iteration.

A variety of minor enhancements to this basic scheme are possible, and there are many ways to save unnecessary computation. A cell that did not change at the last time step, and none of whose neighbours changed, is guaranteed not to change at the current time step as well, so a program that keeps track of which areas are active can save time by not updating inactive zones.

Game of Life on the surface of a trefoil knot
The Game of Life on the surface of a trefoil knot
To avoid decisions and branches in the counting loop, the rules can be rearranged from an egocentric approach of the inner field regarding its neighbours to a scientific observer's viewpoint: if the sum of all nine fields in a given neighbourhood is three, the inner field state for the next generation will be life; if the all-field sum is four, the inner field retains its current state; and every other sum sets the inner field to death.

To save memory, the storage can be reduced to one array plus two line buffers. One line buffer is used to calculate the successor state for a line, then the second line buffer is used to calculate the successor state for the next line. The first buffer is then written to its line and freed to hold the successor state for the third line. If a toroidal array is used, a third buffer is needed so that the original state of the first line in the array can be saved until the last line is computed.

Glider gun within a toroidal array. The stream of gliders eventually wraps around and destroys the gun.

Red glider on the square lattice with periodic boundary conditions
In principle, the Game of Life field is infinite, but computers have finite memory. This leads to problems when the active area encroaches on the border of the array. Programmers have used several strategies to address these problems. The simplest strategy is to assume that every cell outside the array is dead. This is easy to program but leads to inaccurate results when the active area crosses the boundary. A more sophisticated trick is to consider the left and right edges of the field to be stitched together, and the top and bottom edges also, yielding a toroidal array. The result is that active areas that move across a field edge reappear at the opposite edge. Inaccuracy can still result if the pattern grows too large, but there are no pathological edge effects. Techniques of dynamic storage allocation may also be used, creating ever-larger arrays to hold growing patterns. The Game of Life on a finite field is sometimes explicitly studied; some implementations, such as Golly, support a choice of the standard infinite field, a field infinite only in one dimension, or a finite field, with a choice of topologies such as a cylinder, a torus, or a Möbius strip.

Alternatively, programmers may abandon the notion of representing the Game of Life field with a two-dimensional array, and use a different data structure, such as a vector of coordinate pairs representing live cells. This allows the pattern to move about the field unhindered, as long as the population does not exceed the size of the live-coordinate array. The drawback is that counting live neighbors becomes a hash-table lookup or search operation, slowing down simulation speed. With more sophisticated data structures this problem can also be largely solved.

For exploring large patterns at great time depths, sophisticated algorithms such as Hashlife may be useful. There is also a method for implementation of the Game of Life and other cellular automata using arbitrary asynchronous updates whilst still exactly emulating the behavior of the synchronous game Source code examples that implement the basic Game of Life scenario in various programming languages, including C, C++, Java and Python can be found at Rosetta Code.

### Breakdown of Each

#### Early Iterations

- Patterns represented as two-dimensional arrays in computer memory.
- Two arrays were used:
  - one to hold the current generation
  - one to calculate its successor
- 0 and 1 represent dead and live cells, respectively
- Nested for-loop considers each element of the current array in turn
  - counting the live neighbors of each to decide whether the corresponding element should be a 0 or a 1
- finally, the successor array is displayed

Some crude python pseudo-code to depict this simplest of approaches:

```python
# x, y representation
# 
# -1, 1     0, 1      1, 1
# -1, 0,    0, 0      1, 0
# -1, -1    0, -1     1, -1
#
# arr[x][y]
# 
# [0][0]    [0][1]    [0][2]
# [1][0]    [1][1]    [1][2]
# [2][0]    [2][1]    [2][2]
#
# arr[i][j]
# 
# [i-1][j-1]    [i-1][j  ]    [i-1][j+1]
# [i  ][j-1]    [i=1][j=1]    [i  ][j+1]
# [i+1][j-1]    [i+1][j  ]    [i+1][j+1]

# for any given cell at (i, j), neighbors can be represented like so:
def get_neighbor_coords(i, j):
  return {
    "up_left"    :   ( i-1 , j-1 ),
    "up"         :   ( i-1 , j   ),
    "up_right"   :   ( i-1 , j+1 ),
    "right"      :   ( i   , j+1 ),
    "down_right" :   ( i+1 , j+1 ),
    "down"       :   ( i+1 , j   ),
    "down_left"  :   ( i+1 , j+1 ),
    "left"       :   ( i   , j-1 ),
  }


def generate_successor(current_gen):  
  # current generation given as argument

  # the successor generation
  # two-dimensional with the same dimensions as `current_gen` array
  # but fill every slot with `None`
  successor_gen = [
    [ None for _ in range(len(current_gen[i])) ]
    for i in range(len(current_gen))
  ]
  
  #  # non-comprehension version of the line above:
  #  successor_gen = [ [None] * len(current_gen[0]) ] * len(current_gen)
  
  for i in len(current_gen):
    for j in len(current_gen[i]):

      cell_coords = (i, j)

      is_alive = current_gen[i][j]

      num_live_neighbors = 0
    
      for direction, neighbor_coords in get_neighbor_coords(i, j).items():
        ni, nj = neighbor_coords
        if current_gen[ni][nj] != 0:
          num_live_neighbors += 1
      
      has_two = num_live_neighbors == 2
      has_three = num_live_neighbors == 3

      # 1. Any live cell with two or three live neighbors survives.
      if is_alive and (has_two or has_three):
        successor_gen[i][j] = 1
      # 2. Any dead cell with three live neighbors becomes a live cell.
      elif (not is_alive) and has_three:
        successor_gen[i][j] = 1
      # 3. All other live cells die in the next generation. Similarly, all other dead cells stay dead.
      else:
        successor_gen[i][j] = 0


if __name__ == "__main__":
  seed = [...]  # some initial pattern to kick off the Game
  
  current_generation = seed

  while True:
    new_generation = generate_successor(current_generation)
    current_generation = new_generation
```

## Turing Machine

A **Turing Machine** is a mathematical model of computation that defines an abstract machine which manipulates symbols on a strip of tape according to the table of rules. Despite the model's simplicity, given any computer algorithm, a Turing machine capable of simulating that algorithm's logic can be constructed.

The machine operates on an infinite memory tape divided into discrete "cells". The machine positions its "head" over a cell and "reads" or "scans" the symbol there. Then, as per the symbol and the machine's own present state in a "finite table" of user-specified instructions, the machine (i) writes a symbol in the cell, then (ii) either moves the tape one cell left or right, (iii) (as determined by the observed symbol and the machine's own state in the table) either proceeds to a subsequent instruction or halts the computation.

## Turing Completeness

Turing completeness is the ability is the ability for a system of instructions to simulate a Turing machine. A programming language that is Turing complete is theoretically capable of expressing all tasks accomplishable by computers; nearly all computer programming languages are Turing complete if the limitations of finite memory are ignored.

## Cellular automaton

A cellular automaton (pl. cellular automata, abbrev. CA) is a discrete model of computation studied in automata theory. Cellular automata are also called *cellular spaces*, *tesselation automata*, *homogeneous structures*, *cellular structures*, *tesselation structures*, and *iterative arrays*. CA have found application in various areas, including physics, theoretical biology, and microstructure modeling.

A cellular automaton consists of a regular grid of cells, each in one of a finite number of states, such as *on* and *off* (in contrast to a [coupled map lattice](https://en.wikipedia.org/wiki/Coupled_map_lattice)). The grid can be in any finite number of dimensions. For each cell, a set of cells called its *neighborhood* is defined relative to the specified cell. An initial state (time *t = 0*) is selected by assigning a state for each cell. A new *generation* is created (advancing *t* by 1), according to some fixed *rule* (generally, a mathematical function) that determines the new state of each cell in terms of the current state of the cell and the states of the cells in its neighborhood. Typically, the rule for updating teh state of cells is the same for each cell and does not change over time, and is applied to the whole grid simultaneously, though exceptions are known, such as the [stochastic cellular automaton](https://en.wikipedia.org/wiki/Stochastic_cellular_automaton) and [asynchronous cellular automaton](https://en.wikipedia.org/wiki/Asynchronous_cellular_automaton).

The primary classifications of cellular automata, as outlined by Wolfram, are numbered one to four. They are, in order:

1. automata in which patterns generally stabilize into homogeneity
1. automata in which patterns evolve into mostly stable or oscillating structures
1. automata in which patterns evolve in a seemingly chaotic fashion
1. automata in which patterns become extremely complex and may last for a long time, with stable local structures.

This last class are thought to be computationally universal, or capable of simulating a Turing machine.

Special types of cellular automata are *reversible*, where only a single configuration leads directly to a subsequent one, and *totalistic*, in which the future value of individual cells only depends on the total value of a group of neighboring cells. Cellular automata can simulate a variety of real-world systems, including biological and chemical ones.

## Discrete mathematics

**Discrete mathematics** is the study of mathematical structures that are fundamentally *discrete* rather than *continuous*. In contrast to real numbers that have the property of varying "smoothly", the objects studied in discrete mathematics — such as integers, graphs, and statements in logic — do not vary smoothly in this way, but have distinct, separated values.

## Definitions

<dl>
  <dt>Abstract Machine</dt>
  <dd>A theoretical computer used for defining a model of computation. [...] usually assumes a discrete time paradigm.</dd>  
</dl>
