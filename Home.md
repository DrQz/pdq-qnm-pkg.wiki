# PDQ 7 Development

The primary goal for this release is to make PDQ acceptable for uploading to CRAN. This is a non-trivial exercise because there is some legacy C code in the PDQ library that needs to be reorganized while, at the same time, keeping it consistent for programmatically porting to other languages besides R—chiefly Perl (for [the book](http://www.perfdynamics.com/iBook/ppa_new.html)) and Python.

To get there, the following steps have been identified.

### High Priority
1. ~~Migrate from SourceForge to **GitHub** for development.~~
1. Migrate from SourceForge to **GitHub** for release.
1. ~~Change the return type for the following functions from int to void:
    `PDQ_CreateOpen()`, `PDQ_CreateClosed()`, `PDQ_CreateNode()`, and `PDQ_CreateMultiNode()`. Using the returned int as a counter was deprecated in [version 6.1.1](http://www.perfdynamics.com/Tools/PDQcode.html#tth_sEc2).~~ *Must be coordinated with SWIG config files*.
1. Add **closed** M/M/m/N/N function to PDQ lib. VIP for **cloud models**, like AWS-Tomcat. The separate R code FESC model has been very useful for demonstration purposes but it's far too slow (order of minutes for 100s of requests and servers) and it's not integrated with PDQ workload definitions and solver functions. Only a single closed multi-server with a single class closed workload will be allowed.
   1. ~~Define the new function `CreateClosedMultiserver()`.~~
   1. ~~Change old `CreateMultiNode()` to new `CreateOpenMultiserver()` for consistency.~~
   1. ~~Change old `CreateClosed()` to new `CreateClosedWorkload()` for consistency.~~
   1. ~~Change old `CreateOpen()` to new `CreateOpenWorkload()` for consistency.~~
   1. Update online PDQ manual to this effect.
1. ~~Expose the functions `PDQ_GetNodesCount()` and `PDQ_GetStreamsCount()` (already in `PDQ_Lib.h` since PDQ 5.0) **to other languages** besides C, and update [user manual](http://www.perfdynamics.com/Tools/PDQman.html). Check they work in C. These functions compensate for the `void`-ing of the `PDQ_Create()` functions.~~
1. ~~Convert PDQ-R to **Rcpp** [interface](http://www.rcpp.org).~~
1. ~~Clean out the `examples/` directory and other contributed code directories leaving only examples that actually use the PDQ C library.~~
1. ~~Update all the Help `.Rd` files.~~
1. Rationalize the [R demo](https://github.com/DrQz/pdq-qnm-pkg/tree/master/R/pdq/demo) models.
1. ~~Fix compiler warning: `./PDQ_Lib.h:40:24: warning: conversion from string literal to 'char *' is deprecated `~~
1. ~~Add the ability to solve multi-server queueing nodes servicing an arbitrary number of workloads.~~
1. ~~Halt execution if queueing network definition is incomplete per [PDQ 6.2.0 note](http://www.perfdynamics.com/Tools/PDQcode.html#tth_sEc1.3).~~
1. Add **unit tests** for PDQ C library as well as Perl, Python, and R languages.
1. Get PDQ interface accepted on **CRAN** [repository](https://cran.r-project.org/web/packages/available_packages_by_name.html).


### Low Priority
1. Check for **duplicate names** of PDQ nodes and streams before calling `Solve()`.
1. Get interface accepted on [CPAN](http://www.cpan.org) and [PyPI](https://pypi.python.org/pypi).
1. Convert to build system with **Cmake** rather than makefiles.
1. ~~Allow longer text in `SetComment()`.~~
1. ~~What is the purpose of `GetComment()` in [PDQ_Lib.h](https://github.com/DrQz/pdq-qnm-pkg/blob/master/lib/PDQ_Lib.h)? Either expose it or remove it.~~
1. Rename PDQ functions and update [user manual](http://www.perfdynamics.com/Tools/PDQman.html):
    * `GetThruMax` to `GetThruputMax` 
    * ` GetResponse` to ` GetResponseTime`
    * ` CreateOpen` to ` CreateOpenWork`
    * `CreateClosed` to `CreateClosedWork`
1. Allow `Report()` to accept file pointer as arg and update [user manual](http://www.perfdynamics.com/Tools/PDQman.html).
1. Get rid of `PDQ_xxx_p()` prototypes, which are legacy hangovers for the Solaris SE toolkit.
   * The `_p` refers to `double`s recast as pointers `*double`
   * The procedure body uses those pointers rather than doubles
1. Rename `should_be_class` to `pdq_class`?
1. Add PDQ network **visualization**
    * Parse PDQ code to **adjacency matrix** (extension of duplicate name detection)
    * Render PDQ queueing network dynamically in browser, e.g., [vis.js network](http://visjs.org/network_examples.html)
    * vis.js can import [Graphviz code](http://visjs.org/docs/network/#importDot)
    * Use PNG icons as [vis.js nodes](http://visjs.org/examples/network/nodeStyles/images.html) (?)
1. In Perl 5, `use pdq` means the `pdq::` qualifier is not necessary (unlike `require pdq`). This does not seem to work as advertised in PDQ. It may be a SWIG problem. Possibly the same issue exists with PyDQ.
1. Allow `GetThruMax()` to be used for `TRANS` class (i.e., open QNMs).