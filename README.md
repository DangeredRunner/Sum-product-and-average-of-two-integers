# Sum-product-and-average-of-two-integers
##Problem
I needed a working program that reads two integers, prints their sum, product, and real average, and includes a comment with one similarity and two differences (including a syntax difference) between the Python and C versions.

##What I built
A C program that reads two integers (a and b), computes their sum and product as integers, computes their average using real division (2.0), and prints all three results.

##How it works
Read two integers a and b using scanf("%d%d", &a, &b).
Print a + b as the sum and a * b as the product.
Divide (a + b) by 2.0 and print the average formatted to two decimal places (%0.2f).

##How I tested it
Tested with 7 and 4, producing sum=11 prod=28 avg=5.50.

##What I learned
Using 2.0 forces floating-point division in C so the average is 5.5 instead of integer-truncated 5.

##Limitations
Does not validate non-integer input or handle potential integer overflow on a * b.

Similarity: Both versions use standard arithmetic operators (+, *, /) and real division to compute the same sum, product, and average.
Difference 1 (syntax): C requires explicit variable types (int), curly braces {}, and semicolons (;), whereas Python uses indentation and dynamic typing.
Difference 2 (I/O): C uses scanf with format specifiers (%d) and printf (%0.2f), whereas Python typically uses input(), int(), and print() or f-strings.
