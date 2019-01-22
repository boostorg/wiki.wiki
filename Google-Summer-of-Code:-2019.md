For a general overview of Google Summer of Code (GSoC) and Boost's related activities, please read [GSoC Overview](./Google-Summer-of-Code%3A-Overview) 

This year's GSoC will be housed at [https://github.com/BoostGSoC19](https://github.com/BoostGSoC19)
Students may find examining past GSoC source code and commit histories of use.

# Suggested GSoC project proposals
**To any potential mentors, please add your projects here**

## 1. Boost.uBLAS: linear algebra and matrix computations
Potential mentor: David Bellot

All projects with Boost.uBLAS requires knowledge of C++11/14/17.

### Background
uBLAS is a library for linear algebra and matrix computations. Using recursive templates, it allows the compiler to optimize any complex linear algebra expressions as if it were written by hand by the programmer. Basic classes are matrix and vector. The library has all the basic functionalities and a few standard algorithms. We would like to improve the functionality of this library by adding new algorithms and functionality especially in the field of data analysis and machine learning.

### Project 1 : 
### Project 2 : 
### Project 3 : 
### Programming competency test
Implement a small library in C++ using expression templates and modern C++11/14/17 features like generic lambdas to:

* represent a matrix of numerical types (int, long, float, double, complex,....)
* compute algebraic expressions including + and *, += and *=. Matrix multiplication can be implemented with the most simple algorithm
* fit in one header file
* provides a test program which can measure its speed of execution for each examples provided