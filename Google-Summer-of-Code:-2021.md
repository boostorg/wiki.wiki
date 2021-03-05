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

## [Boost.Python](https://www.boost.org/doc/libs/1_75_0/libs/python/doc/html/index.html): Write an asyncio event loop implementation using Boost.Asio

Potential mentor: Vinícius dos Santos Oliveira

### Background

Python 3 comes with its own event loop abstractions. Developers that wish to use
Python 3 async IO ecosystem within a Boost.Asio-based applications can benefit
from such implementation.

From Python documentation:

* https://docs.python.org/3/library/asyncio-eventloop.html
* https://docs.python.org/3/library/asyncio-policy.html

### Project

* Implement the [Python `asyncio.AbstractEventLoop`
  interface](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.AbstractEventLoop).
* Implement a [Python event loop policy
  object](https://docs.python.org/3/library/asyncio-policy.html).
* Python event loop should run inside a Boost.Asio strand.

### Programming competency test

The competency test for this project is a two-part project.

* Read [Kohlhoff's Executors and Asynchronous Operations
  paper](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0113r0.html).
* Implement the `MyEventLoop` interface defined below. A Boost.Asio strand must
  be created such that every callback is scheduled through this strand even thou
  `MyEventLoop` consumers have no knowledge of this strand. Send an email to the
  Boost mailing list or to the potential mentors listed for this project if you
  have questions.

```cpp
class MyEventLoop
{
public:
    virtual ~MyEventLoop();

    virtual void call_soon(std::function<void(MyEventLoop&)> f) = 0;
    virtual void call_when_fd_ready(
        int fd, std::function<void(MyEventLoop&)> f) = 0;
};
```

The second part of this project consists of using Boost.Python to call the
function `hello()` from some Python file when the signal `SIGUSR1` is received
by the process. The signal should be watched using Boost.Asio async interfaces.

## Boost.XML

Potential mentor: Vinícius dos Santos Oliveira

Write a new library from the ground-up to parse and generate XML stream. There
is no need for high-level features in this project. Only parse and generating
low-level events should be good enough.

### Background

XML became commonplace enought to dismiss any need for introductions. This
section instead focuses on the project goals:

* Boost lacks a good library for XML handling.
* By the end of the project, a basic XML facility in the likes of
  <https://www.copperspice.com/docs/cs_api/xml-streaming.html> should be
  available. Classes to read and write XML streams. There is no need for DOM or
  any high-level components in this project.

### Programming competency test

Write a pull parser for CSV files. It's not very useful, but it's a simple task
that shouldn't take much of your time. You'll be judged by the decisions to
store the parser state and how flexible it is to wrap this parser in other
scenarios.

## Boost.Lua: zero-overhead Boost binding

Potential mentor: Vinícius dos Santos Oliveira

There are plenty of Lua wrappers for C++ out there. All of them will add some
overhead over plain Lua API calls. Furthermore none of them will reach a point
where API stabilization makes sense making them unsuitable for Boost. We can
however focus on making the Lua API safer to use.

The way to achieve that is to capture not a "wrapper object" but the program
structure that manipulates the Lua VM as whole and them perform the Lua calls
for this program. This can be done using Boost.Hana. Describe the structure
using Boost.Hana data structures and a metaprogram to translate that into Lua
API calls. For instance:

```cpp
int my_lua_callback(lua_State *L)
{
    return boost::lua::program(
        L,
        boost::lua::return_, 1234
    );
}
```

That would translate into:

```c
int my_lua_callback(lua_State *L)
{
    lua_pushinteger(L, 1234);
    return 1;
}
```

This AST-like layout allows to perform some of the traditional compiler
optimizations and also to ensure safety regarding Lua specifics
(e.g. `lua_checkstack()`).

There is no way the whole project could be finished in just one GSoC. Therefore
this first project has humble goals: a hello world with the basic
infrastructure. It'll also be a research project so be ready to explore and
experiment.

### Programming competency test

You should implement some basic metaprogram (you choose the algorithm) to prove
you're very familiar with Boost.Hana. Be prepared to make adjustments as we
judge your solution.
