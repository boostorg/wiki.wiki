For a general overview of Google Summer of Code (GSoC) and Boost's related activities, please read [GSoC Overview](./Google-Summer-of-Code%3A-Overview) 

This year's GSoC will be housed at [https://github.com/BoostGSoC23](https://github.com/BoostGSoC23).
Students may find examining past GSoC source code and commit histories of use.

# Suggested GSoC project proposals

**To any potential mentors, please add your projects here**

**To any potential students, in addition to the list of project ideas, we encourage original ideas proposed by students. If you have got one, please post your idea to the mailing list and ask mentors for comments.** See [Finding the Right Project](https://google.github.io/gsocguides/student/finding-the-right-project) in the Google Summer of Code Guides.

## [Name of the Boost library](): Idea's title
Potential mentor(s): <name> <surname>

### Requirements
- hands on experience with modern C++ template metaprogramming techniques
- _more skills_
- _even more skills_

### Background

<about the project>, etc...

### [Project 1](): one line ideas
Potential mentor(s): <name> <surname>

Description the project.
You can add code examples, etc...

```cpp
#include <iostream>

int main()
{
  std::cout << "Hello, Boost World!" << std::endl;
}
```

### Competency test

- describe the test required for each contributor to pass
- add some pseudo-code if you need
```
function [Q,R] = qr(A)
  [m, n] = size(A);
  Q = zeros(m,n);
  R = zeros(n,n);
  for k = 1:n
    R(1:k-1,k) = Q(:,1:k-1)' * A(:,k);
    v = A(:,k) - Q(:,1:k-1) * R(1:k-1,k);
    R(k,k) = norm(v);
    Q(:,k) = v / R(k,k);
  end
end
```