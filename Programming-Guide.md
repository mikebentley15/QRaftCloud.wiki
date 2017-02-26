# General Coding Standards

We mostly adhere to the [Google C++ coding standard](https://google.github.io/styleguide/cppguide.html) with the following deviations:

### Filenames

The coding standard says to use .h for header files and .cc for source files.  here we will use .h for header files and .cpp for source files.

### Forward Declarations

You may use forward declarations more freely than the style guide suggests.  This can save compile time and can help better diagnose if a header file has all of the necessary include files to be self-contained (i.e. no hidden includes).  Do not feel like you have to, you can include the header file instead with no worries.  However, do not try to do complicated forward declarations of templated classes and functions, and there is no possible way to forward declare a typedef.

### Names and Order of Includes

Here you should do the opposite order of includes here.  They say their order is to prevent hidden includes, but actually cause it to stay hidden.  Instead, include headers in the following order:

1. dir2/foo2.h.
2. Your project's .h files.
3. Other libraries' .h files.
4. C++ system files.
5. C system files.

If one of your project's .h files (say header.h) required say \<vector\>, and all files that included that header.h included \<vector\> before including header.h.  You would never know that there was a hidden dependency in header.h.  But if you reversed your include order, then you would get a compiler error, which is good.  This would lead you to fix the hidden dependency problem.


# Context Specific Guidelines

Our project is split into libraries and applications.

## Libraries

## Applications