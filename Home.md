# PDQ 7.0.0 Development

The primary goal for this release is to make PDQ acceptable for uploading to CRAN. This is a non-trivial exercise because there is some legacy C code in the PDQ library that needs to be reorganized while, at the same time, keeping it consistent for programmatically porting to other languages besides R—chiefly Perl (for [the book](http://www.perfdynamics.com/iBook/ppa_new.html)) and Python.

To get there, the following steps have been identified.

### High Priority
1. Migrate from SourceForge to GitHub.
1. Change the return type for the following functions from int to void:
    `PDQ_CreateOpen()`, `PDQ_CreateClosed()`, `PDQ_CreateNode()`, and `PDQ_CreateMultiNode()`. Using the returned int as a counter was deprecated in version 6.1.1.
1. Convert PDQ-R to Rcpp interface.
1. Clean out the Examples directory and other contributed code directories leaving only Examples that actually use the PDQ C library.
1. Add unit tests for PDQ C library, Perl, Python, and R.
1. Get interface accepted on CRAN.
1. In addition, the ability to solve multi-class multi-server queueing nodes will be introduced.

### Low Priority
1. Get interface accepted on CPAN and PyPI.
1. Convert to build system with Cmake rather than makefiles.