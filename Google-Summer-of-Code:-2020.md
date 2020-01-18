For a general overview of Google Summer of Code (GSoC) and Boost's related activities, please read [GSoC Overview](./Google-Summer-of-Code%3A-Overview) 

This year's GSoC will be housed at [https://github.com/BoostGSoC20](https://github.com/BoostGSoC20)
Students may find examining past GSoC source code and commit histories of use.

# Suggested GSoC project proposals
**To any potential mentors, please add your projects here**

## [Boost.Multiprecision](https://github.com/boostorg/multiprecision): Multiprecision Big Number Types

Potential mentor: Christopher Kormanyos

Project requires knowledge of modern C++ template metaprogramming techniques.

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
positive integral square root of an unsigned integer having 1024 bits or more.
Print the result to `std::cout` in both decimal as well as hexadecimal
representation.

Use the existing Boost.Multiprecision `cpp_bin_float` type to perform
an extended-precision (say 50 decimal digits of precision)
floating-point calculation of any function you like.
This could be a linear combination of elementary transcendental functions,
a numerical derivative, a numerical integration or similar.
Show your mastery of looping and handling iterative calculations.
In this sense, it would be good to select a computation that
has enough depth to require an iterative loop such as a `for`-loop.
A Taylor series approximation or another kind of asymptotic approximation
of your choice will be a good choice.

## [Boost.GIL](https://github.com/boostorg/gil): Generic Image Library

Potential mentor: Mateusz Loskot

All projects with Boost.GIL require knowledge of C++11 and at least a basic understanding of image processing algorithms.

### PROJECT 1: Image Processing Algorithms

This proposal is continuation of **Image Processing Algorithms** project [submitted](https://github.com/boostorg/gil/wiki/GSoC-2019) and [developed](https://github.com/boostorg/gil/projects/5) by Miral Shah during GSoC 2019.

Boost.GIL provides core features for images and, thanks to Miral Shah's work, a collection of basic image processing algorithms. However, there still is more algorithms to be added to the collection.
 
[**1. Mathematical Morphology**](https://www.cs.auckland.ac.nz/courses/compsci773s1c/lectures/ImageProcessing-html/topic4.htm)
  - Dilation
  - Erosion
  - Blurring / Smoothing
  - Sharpening

[**2. Normalizing Channels**](http://www.aishack.in/tutorials/normalized-rgb/)

[**3. De-Noising**](https://www.ijcaonline.org/volume9/number4/pxc3871846.pdf)
  - Wiener filter
  - Average filter
  - Median filter

[**4. Kernels and Convolutions**](http://www.aishack.in/tutorials/convolutions/)

  - The GSoC 2019 project implemented lots of improvements and new features in the kernels and convolutions, but this area may still benefit from further development, optimisations and documenting.

[**5. Integrating FFT**](https://homepages.inf.ed.ac.uk/rbf/HIPR2/fourier.htm)
  - [GIL numeric exrension](https://github.com/boostorg/gil/tree/develop/include/boost/gil/extension/numeric)

**6. Your favourite image processing algorithms**

**7. Image Processing Documentation**

   - We need a beautifully written and presented documentation of the image processing features in GIL
   - For example, https://github.com/boostorg/gil/issues/396, describes an idea of the docs structure based on the "Principles of Digital Image Processing" book

### Programming competency test

Using latest Boost.GIL, implement a simple convolution filter and show its use in a test application to detect edges in a grayscale input image.

Alternatively, choose a simple algorithm from any topic of image processing, preferably related to your interests regarding the GSoC project, and propose its implementation using latest Boost.GIL.

## Boost.Real
Potential mentor: Damian Vicino

### Background
In 1936, Alan Turing introduced computable real numbers in his foundational paper ‘On Computable Numbers, with an Application to the Entscheidungsproblem’ [1]. He defines: ‘The computable numbers may be described briefly as the real numbers whose expressions as a decimal are calculable by finite means’. Different authors provided several equivalent definitions, for example, an alternative equivalent definition is 'a number is computable if there exists an algorithm to produce each digit of its decimal expansion and for any digit requested it finishes the execution successfully' [2]. 

Around these ideas, a new area of applied mathematics was developed based on the theory of computable real numbers, called Computable Calculus [2]. In Computable Calculus, it is common to represent numbers using algorithms that can generate their digits and, define arithmetic functions that lazily operate them [2].

Using this approach is possible to calculate solutions for arithmetic problems that require accurate results. For example, in the construction of generic Discrete Event Simulation timelines [3].

### PROJECT 1. Bringing Boost.Real  to review-ready state.
During GSoC 2018 and 2019, Real was partially implemented exploring different designs. Now, with a stable design, we want to focus in finishing up the details to start the review process. Some topics being discussed are the integration with Boost.Math, implementation of good examples of usage, improvements to the division and multiplication algorithms. 

Current status is described here: 
- https://medium.com/@laobelloli/boost-real-9e2dfbfbed5b
- https://universenox.github.io/gsoc19_Final_Eval
- https://sagnikdey92.github.io/GSoC

### Programming competency test
- Describe an optimal representation for Real number "digits".
- Explain how could you provide a "Small String Optimization"-like approach for Real numbers representation at compile time.

### References
[1] Alan Mathison Turing. [On computable numbers, with an application to the Entscheidungsproblem](http://l3d.cs.colorado.edu/~ctg/classes/lib/canon/turing-compnum.pdf). J. of Math, 58(345-363):5, 1936.

[2] Oliver Aberth. [Computable Calculus. Academic Press, 2001](https://books.google.ca/books?id=sDp0enu9iEUC&pg=PR4&lpg=PR4&dq=computable+calculus+library&source=bl&ots=I7MBVJZhEw&sig=b3ajmVjm74AATu4XhOEoXRCSbWw&hl=en&sa=X&ved=0ahUKEwix1Mqfg-fYAhWi7YMKHcbzB2QQ6AEIVTAH#v=onepage&q&f=false).

[3] Vicino, Damián, Olivier Dalle, and Gabriel Wainer. [An advanced data type with irrational numbers to implement time in DEVS simulators](http://cell-devs.sce.carleton.ca/publications/2016/VDW16/irrational_time-final.pdf). Proceedings of the Symposium on Theory of Modeling & Simulation. Society for Computer Simulation International, 2016.