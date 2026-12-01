# C++ Recursion and DSA Practice

Small C++ exercises for building recursion, function-call, and problem-solving fundamentals.

## Current contents

- [RecursiveFactorial.cpp](RecursiveFactorial.cpp): factorial practice.
- [Print1Tonaftercall.cc](Print1Tonaftercall.cc), [printoneton.cc](printoneton.cc): recursive printing.
- [ReturnTypesum.cpp](ReturnTypesum.cpp), [sum1ton.cpp](sum1ton.cpp): recursive sums.
- [Time_02](Time_02): duplicate-number exercises and notes.

The repository does not yet contain the broad arrays/trees/graphs directory structure described in the previous README. Each file is an independent learning exercise, not part of one application.

## Compile one exercise

Install a C++ compiler, then:

~~~sh
git clone https://github.com/Anant23452/Cpp-Dsa.git
cd Cpp-Dsa
g++ -std=c++17 RecursiveFactorial.cpp -o recursive-factorial
./recursive-factorial
~~~

On Windows, use the executable name produced by your compiler. Rebuild from source; existing .exe files are not needed to understand or reproduce an exercise.

## Study workflow

Write the base case, trace a small input, explain the recurrence, then test boundary values. Add expected output and time/space complexity beside each completed problem.

There is no automated test harness or guarantee that every scratch file is complete.

## License

This project is open source under the MIT License, preserving the statement in the previous README. A standalone LICENSE text has not yet been included.
