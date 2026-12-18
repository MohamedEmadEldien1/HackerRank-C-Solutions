# HackerRank C solutions

My solutions to the HackerRank C practice problems I worked through while
learning C: input and output, arrays, pointers, strings, recursion, bitwise
operations and loops.

## What is in here

One file per problem, named after the problem.

| File | Problem |
| --- | --- |
| `Hello_World!_in_C.c` | print a line of text |
| `Playing_With_Characters.c` | read a character, a word and a full sentence |
| `Sum_and_Difference_of_Two_Numbers.c` | sum and difference of two integers |
| `Functions_in_C.c` | a function returning the largest of four numbers |
| `For_Loop_in_C.c` | print numbers in a range, with one-digit numbers written as words |
| `Sum_of_Digits_of_a_Five_Digit_Number.c` | sum the digits of a five-digit number |
| `Printing_Pattern_Using_Loops.c` | print a numeric pattern with nested loops |
| `1D_Arrays_in_C.c` | read an array and print it in reverse |
| `Array_Reversal.c` | reverse an array in place |
| `Students_Marks_Sum.c` | sum the marks in an array |
| `Pointers_in_C.c` | update a value through a pointer |
| `Bitwise_Operators.c` | largest AND, OR and XOR of two numbers below a limit |
| `Calculate_the_Nth_term.c` | the nth term of a recursive series |
| `Permutations_of_Strings.c` | next lexicographic permutation of strings |
| `Sorting_Array_of_Strings.c` | sort strings with four different comparators |

The four `.cpp` files are in `cpp/`. HackerRank lists those problems under its
C++ track, so they are C++ and not C: `cpp/A_Very_Big_Sum.cpp`,
`cpp/Simple_Array_Sum.cpp`, `cpp/Solve_Me_First.cpp`, `cpp/Time_Conversion.cpp`.

## Running one

Most files keep the `main()` that came with the problem on HackerRank, so they
build and run on their own:

    gcc For_Loop_in_C.c -o for_loop && ./for_loop
    g++ cpp/Simple_Array_Sum.cpp -o array_sum && ./array_sum

Three files have no `main()` of their own because HackerRank supplies it in the
problem editor: `Permutations_of_Strings.c`, `Sorting_Array_of_Strings.c` and
`Students_Marks_Sum.c`. They hold the function the problem asks for, so running
them needs that wrapper added.
