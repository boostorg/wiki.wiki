For a general overview of Google Summer of Code (GSoC) and Boost's related activities, please read [GSoC Overview](./Google-Summer-of-Code%3A-Overview) 

This year's GSoC will be housed at [https://github.com/BoostGSoC20](https://github.com/BoostGSoC20)
Students may find examining past GSoC source code and commit histories of use.

# Suggested GSoC project proposals
**To any potential mentors, please add your projects here**

## [Boost.Multiprecision](https://github.com/boostorg/multiprecision): Multiprecision Big Number Types

Potential mentors: Christopher Kormanyos

All projects requires knowledge of C++ template metaprogramming techniques.

### Background

Boost.Multiprecision http://www.boost.org/libs/multiprecision
is a mathematical library that offers high-performance multiple precision integer,
rational and floating-point types with precision vastly exceeding those
of built-in float, double and long double.

We are looking for a student to assist with extending and optimizing
Boost.Multiprecision to higher precision of many thousands of bits or more.

This is a challenging project with relatively large visibility.
It will strengthen mathematical and algorithmic programming skills
and is suited for students whose studies and interests include
modern C++, algorithms, mathematical programming, and advanced
template and generic programming. High-precision is essential
in numerous areas, for instance to identify and correct numerical
instability. It is also an important tool used extensively
in climate and oceanic simulations, transportation, navigation,
signal and image processing and in AI research.

### PROJECT 1. 

Extend and optimize Boost.Multiprecision to higher precision of thousands of bits or more.

Tasks include:
* We will begin by getting the test system ready for higher precision.
* Adapt Boost.Multiprecision Arithmetic Tests to higher precision of thousands of bits.
* Adapt Boost.Math.Constants to higher precision of 1,000 to 10,000 decimal digits.
* Adapt some elementary transcendental function tests to higher precision.
* Test an existing Karatsuba multiplication prototype in this environment.
* Optionally optimize Karatsuba multiplication.

If time permits:
* Extend special function calculations for high-precision.
* Implement successive iterative and AGM methods.
* Begin with elementary functions such as log, exp and progress to selected special functions.
* Optionally implement and test the PSQL algorithm to search for mathematical constants.

### Programming competency test

Using latest Boost.Multiprecision, calculate and print the real-valued,
integral square root of an unsigned integer having 1024 bits or more.
Print the result to `std::cout` in both decimal as well as hexadecimal
representation.

Use the existing Boost.Multiprecision documentation to find and extend the example
that prints the extended-precision area of a circle. Extend this floating-point
calculation to any other function you like such as a linear combination
of elementary transcendental functions, a numerical derivative, a numerical integration
or similar. Show your mastery of looping and handling iterative calculations.
In this sense, tt would be good to select a computation that
has enough depth to require an iterative loop such as a for loop. A Taylor series approximation
or another kind of asymptotic approximation of your choice could be selected.
