Welcome to the Boost C++ Libraries' home page for Google Summer of Code (GSoC) 2018. This page provides information about suggested student projects, proposal submission templates, advice on writing good proposals, and links to information on getting started writing with Boost.

# Quick summary of policies and processes for this year
After many extremely successful years of GSoC at Boost during which even some of the old timers have been wowed by the C++ code some of the students have brought us, we are minded to keep in place the more rigorous candidate selection process which involves preferentially selecting over all others every GSoC Boost candidate who takes a C++ programming aptitude test or provides links to at least 1,000 lines (excluding comments and whitespace) non-coursework C++ library (not application nor solution) open source code. Note if following the second route, code should have been open sourced at least three months ago, and show a log of commits improving the library over time.
## What students should do now

1. Students should review the [list of ideas from previous GSoC](https://svn.boost.org/trac10/wiki/SoCPrevious) and the archives of the [Boost developer's mailing list](http://www.boost.org/community/groups.html#main) relating to GSoC (tip: try searching boost-dev for subjects tagged [gsoc17] or [gsoc16] etc). ​You may find this [searchable archive of boost-dev useful](http://boost.2283326.n4.nabble.com/Boost-Dev-f2600599.html).

2. If you wish to proceed, you need to join the Boost Developer's mailing list and find a mentor who will be an experienced Boost developer in one of the Boost libraries listed at [http://www.boost.org/doc/libs/](http://www.boost.org/doc/libs/). Read the [Boost Discussion Policy in full](http://www.boost.org/community/policy.html), and once read in full go to ​[http://lists.boost.org/mailman/listinfo.cgi/boost](http://lists.boost.org/mailman/listinfo.cgi/boost) and subscribe.

3. After as an absolute minimum reading all posts tagged **[gsoc18]**, students should write a well researched and intelligent message with **[gsoc18]** at the front of the subject line to that developer's mailing list seeking a mentor, and be as flexible as possible in finding a topic that both they and the mentor is interested in upon which to base a GSoC project proposal text to be submitted to Google.
As a general rule, a well written and researched proposal to extend or improve an existing mature Boost library is likely to be much better received that student originated ideas for new libraries or facilities.

4. Once a potential mentor and project idea is found, the student must write a project proposal which should follow [this submission template](https://svn.boost.org/trac10/wiki/SoCSubmissionTemplate).

Potential mentors may add precanned project ideas with programming competency tests to this page below as GSoC approaches. These may prove useful in starting a discussion with potential mentor(s) whom the student should approach directly.

# Github's for standalone GSoCs past and present
Since 2013 with Boost's transition to git we have kept a single umbrella org on github for those GSoCs which are fairly self standing. Incremental extensions to existing libraries usually enter that library's main git repo as an experimental branch. Here are those orgs:

* [GSoC 2013](https://github.com/BoostGSoC13)
* [GSoC 2014](https://github.com/BoostGSoC14)
* [GSoC 2015](https://github.com/BoostGSoC15)
* In 2016 Boost's GSoC application was rejected by Google, ​so we ran a _Boost Summer of Code_ instead.
* [GSoC 2017](https://github.com/BoostGSoC17)

This year's GSoC will be housed at ​[https://github.com/BoostGSoC18](​https://github.com/BoostGSoC18)
Students may find examining past GSoC source code and commit histories of use.

## Historical GSoC Ideas pages for years 2006 to now
* [2017 Project Ideas](https://svn.boost.org/trac10/wiki/SoC2017)
* [2016 Project Ideas](https://svn.boost.org/trac10/wiki/SoC2016)
* [2015 Project Ideas](https://svn.boost.org/trac10/wiki/SoC2015)
* [2014 Project Ideas](https://svn.boost.org/trac10/wiki/SoC2014)
* [2013 Project Ideas](https://svn.boost.org/trac10/wiki/SoC2013)
* [2012 Project Ideas](https://svn.boost.org/trac10/wiki/SoC2012)
* [2011 Project Ideas](https://svn.boost.org/trac10/wiki/SoC2011)
* [2010 Project Ideas](https://svn.boost.org/trac10/wiki/SoC2010)
* [2009 Project Ideas](https://svn.boost.org/trac10/wiki/soc2009)
* [2008 ​Project Ideas](http://www.crystalclearsoftware.com/cgi-bin/boost_wiki/wiki.pl?Google_Summer_Of_Code_2008)
* [2007 ​Project Ideas](http://www.crystalclearsoftware.com/cgi-bin/boost_wiki/wiki.pl?Google_Summer_Of_Code_2007)
* [2006 ​Project Ideas](http://www.crystalclearsoftware.com/cgi-bin/boost_wiki/wiki.pl?Google_Summer_Of_Code_2006) and [an overview of Boost participation in Google Summer of Code™ 2006.](http://www.boost.org/community/gsoc_2006_boost_overview.html)

# Suggested GSoC project proposals
**To any potential mentors, please add your projects here**

## 1. Boost.uBLAS: linear algebra and matrix computations
Potential mentor: David Bellot

All projects with Boost.uBLAS requires knowledge of C++11/14/17.

### Background
uBLAS is a library for linear algebra and matrix computations. Using recursive templates, it allows the compiler to optimize any complex linear algebra expressions as if it were written by hand by the programmer. Basic classes are matrix and vector. The library has all the basic functionalities and a few standard algorithms. We would like to improve the functionality of this library by adding new algorithms and functionality especially in the field of data analysis and machine learning.

### PROJECT 1 : Add Multicore and GPU computations to uBLAS
The project description is simple: add support of multicore parallel and GPU computations to uBlas ! The realization is not straightforward though. Boost.uBlas is CPU only. If the compilers is able to vectorize, uBlas can take benefit of it. Here we want to extend Boost to the support of parallel architecture and GPU computations to enable it to do big data or deep learning computations.

The student will have to first understand how ublas works and how it generates and optimizes code with the expression template mechanism and then start adding options to enable the use of Boost.Compute. Test will be done on multicore systems and graphics card or computers which support Boost.Compute (through OpenCL for example).

We expect to see the basic matrix operations to be implemented like this. The code will have to be thoroughly documented and a tutorial document provided. We prefer quality of the implementation to exhaustivity.

For exceptionally good and fast students, extensions to support other library will be considered, like nVidia CUDA for example.

In other words it will have to be clean and super fast !

### Programming competency test
Implement a small library in C++ using expression templates and modern C++11/14/17 features like generic lambdas to:

* represent a matrix of numerical types (int, long, float, double, complex,....)
* compute algebraic expressions including + and *, += and *=. Matrix multiplication can be implemented with the most simple algorithm
* fit in one header file
* provides a test program which can measure its speed of execution for each examples provided

