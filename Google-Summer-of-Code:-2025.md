For a general overview of Google Summer of Code (GSoC) and Boost's related activities, please read [GSoC Overview](./Google-Summer-of-Code%3A-Overview) 

This year's GSoC will be housed at (TBD: link for 2025, when available).
Students may find examining past GSoC source code and commit histories of use,
such as [https://github.com/BoostGSoC21](https://github.com/BoostGSoC21).

# Suggested GSoC project proposals

**To any potential mentors, please add your projects here**

**To any potential students, in addition to the list of project ideas, we encourage original ideas proposed by students. If you have got one, please post your idea to the mailing list and ask mentors for comments.**

See also [Finding the Right Project](https://google.github.io/gsocguides/student/finding-the-right-project) in the Google Summer of Code Guides.

## [Boost.Math](https://github.com/boostorg/math) and [Boost.Multiprecision](https://github.com/boostorg/multiprecision): CI/CD quality and improved client acceptance

Potential mentor: Christopher Kormanyos

Project requires knowledge of modern C++ template metaprogramming techniques.

This GSoC project will handle enhancing quality and visibility
of [Boost.Math](http://www.boost.org/libs/math)
and/or [Boost.Multiprecision](http://www.boost.org/libs/multiprecision).

[Boost.Math](http://www.boost.org/libs/math)
and the companion big-number collection
[Boost.Multiprecision](http://www.boost.org/libs/multiprecision)
are large mathematical libraries. They offer high-performance
functions of pure and applied mathematics such as
floating-point utilities, special functions,
statistical functions, iterative equation-solving tools,
integration routines and much more.

Our mathematical libraries are very well-established
projects in the open-source community. They are used by some
very strong clients who, themselves, have huge user communities.

Project goals:
* Improve code coverage.
* Obtain higher efficiency where possible.
* Find code dead-spots or hot spots and treat them properly in the sense of efficiency and reliability.
* Optionally experiment with new fuzzing CI/CD runs and assess their benefits.
* Resolve warnings issued under high warning levels (i.e., `/W4` or `/Wall` in MSVC, `-Wall`, or `-Wextra` in GCC/Clang).

This project has _high_ _result_ _visibilty_ since our coverage
statuses are published on our repo-front-page-docs and updated
in every single CI/CD run.

This challenging project is all about efficiency, quality
and continuous integration and deployment (CI/CD).
Furthermore, this project will strengthen mathematical and algorithmic
programming skills in template-based C++.
It will also expose the student to real-world, practical
quality considerations and the power of modern CI/CD
(all very trending topics).

It is best suited for students whose studies have included
modern, high-performance mathematical programming.
Interest in, and experience in and/or willingness to learn
advanced template and generic programming is certainly helpful,
but not explicitly mandatory.

A strong quality mindset with the goal to improve practical quality
in our extremely diverse user-domain combined with the drive
to strengthen high-profile client acceptance of Boost.Math
is key to success here.

### Programming competency test

Show familiarity with both C++ template programming
and the ability to use Boost.Math.
Select a special function of applied mathematical programming
from Boost.Math and exercise the function for `float`,
`double` and also (if possible for extra credit)
one of our multiprecision types in the companion repository
Boost.Multiprecision. Show your mastery of this kind
of generic programming. Compute something like a
gamma function, a Bessel function, or a Zeta function or a polynomial
or any other available function.
Maybe also do something more practically meaninglful
like showcase a real-world application based on the chosen function.

Describe how you used templates to achieve numerical
scalability to a variety of numerical types.

### Requirements
- hands on experience with modern C++ template metaprogramming techniques
- basic knowledge or interest in in high-performance mathematical computations
- strong interest in CI/CD, high-quality software and mathematics
- general knowledge of Git
