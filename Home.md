Welcome to the pdq-qnm-pkg wiki!

The primary goal for this release is to make PDQ acceptable for uploading to CRAN. This is a non-trivial exercise because there is some legacy C code in the PDQ library that needs to be reorganized while, at the same time, keeping it consistent for programmatically porting to other languages besides R—chiefly Perl (for the book) and Python.

To get there, the following steps have been identified:

High Priority
Migrate from SourceForge to GitHub.
Change the return type for these functions from int to void:
PDQ_CreateOpen()
PDQ_CreateClosed()
PDQ_CreateNode()
PDQ_CreateMultiNode()
Using the returned int as a counter was deprecated in version 6.1.1.
Convert PDQ-R to Rcpp interface.
Clean out the Examples directory and other contributed code directories leaving only Examples that actually use the PDQ C library.
Add unit tests for PDQ C library, Perl, Python, and R.
Get interface accepted on CRAN
In addition, the ability to solve multi-class multi-server queueing nodes will be introduced.

Low Priority
Get interface accepted on CPAN and PyPI.
Convert to build system from makefiles to Cmake.
Stay tuned!