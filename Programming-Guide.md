# General Coding Standards

TODO: need to read [Why Google Style Guide for C++ is a deal-breaker](https://www.linkedin.com/pulse/20140503193653-3046051-why-google-style-guide-for-c-is-a-deal-breaker)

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

### Namespaces

They are especially important for library code.  Not as important for writing applications.  Try not to go more than one layer of nested namespaces, it gets long and confusing.

### Exceptions

Since we do not have the legacy problems and inconsistency problems that Google faces, we are free to use exceptions.  So please use exceptions to handle most errors.  Rarely, if ever, should you use a return value to represent an error.  Only where it is practical and reasonable can you do so, and only in situations where ignoring the error is safe and common.

The main reason is that exceptions are noisy by default.  Return codes are silent by default.  For many situations, you want the error to be seen, not ignored.  This is the main reason, but certainly not the only reason, for choosing exceptions over error return codes.

### Function and Method names

Google says the functions should start with an upper-case letter.  That should be reserved for types only.  So functions should start with a lower-case letter and be camel-case after that.

* addTableEntry()
* deleteUrl()
* openFileOrDie()

### Enumerator Class

Use enumerator classes where you can.  They are much safer than the old-style enumerator as they do not pollute the namespace.

### Documentation

We will use Doxygen for doing documentation, so use Doxygen-style documentation.  If the name of the function/object/class is self-explanatory and extremely simple, it may be omitted.  But you should document the full contract when it is not obvious.  Example usage is also encouraged.  Feel free to use formatting tags to make the generated Doxygen friendly.

You may document the class variables with Doxygen if you want, but it is not required.  It should be sparingly as the variable names should be mostly self-explanatory.

When documenting code that is not publicly visible from a library, use the @internal tag.

### pimpl Idiom

For libraries, use the Pointer to Implementation (pimpl) idiom.  This is not required for application implementations.  Even within libraries, this is only required for public classes, not for private classes.

References:
* [KDE description of pimpl](https://en.wikibooks.org/wiki/C%2B%2B_Programming/Idioms#Pointer_To_Implementation_.28pImpl.29)
* [How to use the Qt's PIMPL idiom](http://stackoverflow.com/questions/25250171/how-to-use-the-qts-pimpl-idiom#25250172)

### Binary Compatability

For libraries developed and intended for public release, care must be taken to ensure binary compatibility.  Please refer to the [KDE policies](https://community.kde.org/Policies/Binary_Compatibility_Issues_With_C%2B%2B) for maintaining binary compatibility.