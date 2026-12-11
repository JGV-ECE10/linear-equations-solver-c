# Linear Equations Solver in C

A basic C program that solves 2-variable and 3-variable systems of linear equations using Cramer's Rule. In electronics, such systems appear in mesh and nodal analysis, where the unknowns are loop currents or node voltages.

## Features
- Solves 2x2 and 3x3 systems
- Uses determinants (Cramer's Rule)
- Detects unique solution, no solution, and infinitely many solutions

## How to run
gcc linear_equations_solver.c -o solver
./solver

Enter the coefficients separated by commas.

## Sample run (2 variables)
Enter your choice: 1
Enter the values of a1,b1,c1: 8,2,23
Enter the values of a2,b2,c2: 10,4,37
RESULT: x=1.500000 and y=5.500000

## Sample run (3 variables)
Enter your choice: 2
Enter the values of a1,b1,c1,d1: 1,2,1,3
Enter the values of a2,b2,c2,d2: 2,3,2,5
Enter the values of a3,b3,c3,d3: 3,-5,5,2
RESULT: x=-1.000000, y=1.000000 and z=2.000000

## Documentation
Full project report with theory, code and outputs: [PROGRAMMING_IN__C_.pdf](PROGRAMMING_IN__C_.pdf)
