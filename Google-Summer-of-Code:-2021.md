For a general overview of Google Summer of Code (GSoC) and Boost's related activities, please read [GSoC Overview](./Google-Summer-of-Code%3A-Overview) 

This year's GSoC will be housed at (TBD: link for 2021, when available)
[https://github.com/BoostGSoC20](https://github.com/BoostGSoC20).
Students may find examining past GSoC source code and commit histories of use.

# Suggested GSoC project proposals

**To any potential mentors, please add your projects here**

**To any potential students, in addition to the list of project ideas, we encourage original ideas proposed by students. If you have got one, please post your idea to the mailing list and ask mentors for comments.** See [Finding the Right Project](https://google.github.io/gsocguides/student/finding-the-right-project) in the Google Summer of Code Guides.

## [Boost.Multiprecision](https://github.com/boostorg/multiprecision): New Quad-Double Backend Type

Potential mentor: Christopher Kormanyos

Project requires knowledge of modern C++ template metaprogramming techniques.

### Background

Boost.Multiprecision http://www.boost.org/libs/multiprecision
is a mathematical library that offers high-performance multiple precision integer,
rational and floating-point types with precision vastly exceeding those
of built-in float, double and long double.

We are looking for a student to assist with implementing and
testing a multiprecision backend which is intended to wrap
the so-called _double-double_ library. This GSoC
project will include implementing, testing, banchmarking
and checking compatibility with Boost.Math.

This challenging project with large visibility
will strengthen mathematical and algorithmic programming skills.
It is best suited for students whose studies and interests include
modern C++, high-performance mathematical programming, and advanced
template and generic programming. The implementations of
_double-double_ and _quad-double_ use existing hardware floating-point
processor operations. Compared with traditional extended precision
methods such as those of GMP, this can potentially offer improved
performance in low-to-medium digit ranges of less than 100 decimal
digits. Multiple precision backends such as _libbf_ offer other
modern and tangible advantages in particular fascinating domains
of research and development. The resulting work can be of essential use
for high-performance calculations such as many-body simulations,
lattice calculations and other state-of-the-art areas branching
into physics, climatology, communication, transportation, and others.

### PROJECT 1.

Implement a feasible realization of _quad-double_.
This project is based on an existing, well-researched, modern
[community request for _quad-double_](http://github.com/boostorg/multiprecision/issues/184).

Tasks include:
* Wrap an existing implementation of [QD](http://www.davidhbailey.com/dhbsoftware).
* Test the performance of this new type compared to some of Boost's existing floating-point backends.
* Get a test system ready for strongly exercising these types in the relevant precision range.
* Make specific math tests for this type and verify numerical correctness and proper C++ behavior.

If time permits:
* Extend _quad-double_ down to _double-double_ or up (in precision) to a generic multiple-quad-double of even higher precision.
* Extract the algorithms of _double-double_ and _quad-double_ from the docs of the libs and bring these to portable header-only Boost.Multiprecision.

### Programming competency test

Use the latest Boost.Multiprecision.
Select a type such as
`cpp_bin_float` or `cpp_dec_float` and perform
any non-trivial extended-precision floating point calculation
you like with, say, 50 or 100 decimal digits of precision.
This could be any kind of well-known, exemplary
linear combination of elementary transcendental functions,
a series expansion, a numerical derivative,
a numerical integration or similar.
Use your imagination to create and describe your pretty example.
Show your mastery of looping and handling iterative calculations.
In this sense, it would be good to select a computation that
has enough depth to require an iterative loop such as a `for`-loop.

## [Boost.GIL](https://github.com/boostorg/gil): Generic Image Library

Potential mentor: [Mateusz Loskot](https://github.com/mloskot/), [Pranam Lashkari](https://github.com/lpranam)

All projects with Boost.GIL require knowledge of C++11 and at least a basic understanding of image processing algorithms.

### PROJECT 1: [2D Convolution and Correlation](https://github.com/boostorg/gil/blob/develop/include/boost/gil/extension/numeric/convolve.hpp)

This proposal is a continuation of **Image Processing Algorithms** project [submitted](https://github.com/boostorg/gil/wiki/GSoC-2019) and [developed](https://github.com/boostorg/gil/projects/5) by Miral Shah during GSoC 2019.

Boost.GIL provides core features for images and, thanks to Miral Shah's work, a collection of basic image processing algorithms. However, there still is more algorithms and basic structure to be added to the collection. As many of the algorithms require convolution or correlation to be used in the base, these become necessary algorithms to have.

The GSoC 2019 project implemented lots of improvements and new features in the kernels and convolutions, but this area may still benefit from further development, optimisations and documenting.

This project has 2 main goals:

1. Align the implementation of the 2D convolution/correlation with the original GIL 1D convolution/correlation implementation and provide consistent API

2. Optimise implementation of the 2D convolution (Ideally when you align 2D implementation with 1D it should automatically be optimised)

### PROJECT 2: Image Processing Algorithms

Check GIL's wiki page [Image Processing Algorithms](https://github.com/boostorg/gil/wiki/Image-Processing-Algorithms) with table presenting the algorithms implementation status and the wish-list.

You can take on any algorithms you like from the list or suggest new algorithms which should be implemented and included in the GIL. (Note: we do not expect to implement all the algorithms during GSoC, the table is just for reference)

### Programming competency test

[TBD]

If you get stuck, don't hesitate to submit even a partial solution.
