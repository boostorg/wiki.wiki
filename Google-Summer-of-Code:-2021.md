For a general overview of Google Summer of Code (GSoC) and Boost's related activities, please read [GSoC Overview](./Google-Summer-of-Code%3A-Overview) 

This year's GSoC will be housed at [https://github.com/BoostGSoC20](https://github.com/BoostGSoC20)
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

This is a challenging project with relatively large visibility.
It will strengthen mathematical and algorithmic programming skills
and is suited for students whose studies and interests include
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

Implement a feasible realization of _double-double_ and _quad-double_
or _libbf_. This project is based on existing, well-researched, modern
user requests such as
[this one for _quad-double_](http://github.com/boostorg/multiprecision/issues/184).
and [this one for _libbf_](http://github.com/boostorg/multiprecision/issues/147).

Tasks include:
* Wrap an existing implementation of [QD](http://www.davidhbailey.com/dhbsoftware).
* Test the performance of this new type compared to some of Boost's existing floating-point backends.
* Get a test system ready for strongly exercising these types in the relevant precision range.
* Make specific math tests for this type and verify numerical correctness and proper C++ behavior.

If time permits:
* Extend _quad-double_ down to _double-double_ or up (in precision) to a generic multiple-quad-double of even higher precision.

### Programming competency test

See (TBD).
