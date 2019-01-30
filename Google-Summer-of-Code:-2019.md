For a general overview of Google Summer of Code (GSoC) and Boost's related activities, please read [GSoC Overview](./Google-Summer-of-Code%3A-Overview) 

This year's GSoC will be housed at [https://github.com/BoostGSoC19](https://github.com/BoostGSoC19)
Students may find examining past GSoC source code and commit histories of use.

# Suggested GSoC project proposals
**To any potential mentors, please add your projects here**

## [Boost.GIL](http://boostorg.github.io/gil): Generic Image Library
Potential mentor: Stefan Seefeld

All projects with Boost.GIL require knowledge of C++11 and at least a basic understanding of image processing algorithms.

### Project 1 :
Boost.GIL provides core features for images. But at the current point, it does not have a lot of mainstream image processing algorithms which are used regularly. Here I am proposing to implement different image processing algorithms for Boost.GIL by using existing features of the GIL or using its extensions.
More details can be found [here](https://github.com/boostorg/gil/wiki/GSoC-2019#proposal-submitted-by-miral-shah).
### Project 2 :

### Programming competency test

Using latest Boost.GIL, implement a simple convolution filter and show its use in a test application to detect edges in a grayscale input image.

Alternatively, choose a _simple_ algorithm from any topic of _image processing_, preferably related to your interests regarding the GSoC project, and propose its implementation using latest Boost.GIL.

## [Boost.Python](http://boostorg.github.io/python): C++ - Python integration
Potential mentor: Stefan Seefeld

All projects with Boost.Python require knowledge of Python and C++(11).

### Project 1 :
### Project 2 :

### Programming competency test
Implement a C++ interface for Python's `set` type and demonstrate its use in a Boost.Python test.


## [Boost.uBLAS](https://www.boost.org/doc/libs/1_69_0/libs/numeric/ublas/doc/index.html): linear algebra and matrix computations
Potential mentor: David Bellot, Stefan Seefeld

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

## [Boost.Astronomy](https://github.com/BoostGSoC18/astronomy/tree/develop)

Potential mentor: Ruchika Joshi 

### Background
Development of this library started in GSoC 2018. This library target to provide multiple features for astronomy at a place. At his point, it aims to provide support for the astronomical coordinate system and FITS file. At this point, it has the base coordinate system and reading FITS' primary data unit and image extension reading developed.

### Project
Integration of Boost::geometry and Boost::units is not supported and without using units scientific calculations are not error proof. As a result, current coordinate systems can not be used with large projects as there are high possibilities of error. So this year in this project one task will be to implement Boost::unit with Boost::astronomy::coordinate to provide a robust astronomical coordinate system. Also new transformation classes for coordinate system for conversions from one to another.

Apart from this completing the remaining parser for the FITS to read complete file including all types of extensions would be another task in this project. 

In the end, the target of this project would be to Make this library ready for its first release with the fully functional coordinate system and FITS file handling with documentation.
