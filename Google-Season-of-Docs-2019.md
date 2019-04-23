For a general overview of Google Season of Docs (GSoD) and Boost's related activities, please read [GSoD Overview](https://github.com/boostorg/boost/wiki/Google-Season-of-Docs%3A-Overview) 

# Suggested GSoD project proposals

## Manual at category level

Boost contains dozens of different libraries categorized in many areas of interest. Full list here: https://www.boost.org/doc/libs/1_70_0/?view=categorized
However, each of them is documented in isolation. It will be interesting to document a category comprehensively while still keeping individual libraries documentation available. This will help to easily understand how those libraries follow similar patterns and design ideas so new libraries proposed adhere to them, and to raise concerns for lack of consistency in current implementations. Some examples that can be proposed to be documented. Containers, Iterators, Correctness and Testing. 

## Migration guide for Signals to Signals2

Signals was deprecated and replaced by Signals2, a new library with new interface and similar but not equal set of features. It will be interesting to have a guide clearly stating the differences and steps needed for migrating codebase using old library to codebase in the new one. Both libraries are documented but none of them includes this guide.

## Provide documentation for a library that is planed to be in formal review

In Boost, formal review of new libraries includes peer review of code and documentation. Some projects fully implemented or close to fully implemented struggle to provide proper documentation for the review. A project for GSOD could be documenting one of these libraries to help it be better prepared for review.

## Review and correct structural problems in documentation

Boost documentation tries to follow the structure of the original STL documentation. However, after so many libraries and so many years of contribution. The structure and style of our documentation diverged in different ways. Some libraries may miss a section, some libraries may have different structure, some may have different styles. Aside from style differences, we would like to have consistency in the structure and the content available in eery library documentation so users can easily navigate it.