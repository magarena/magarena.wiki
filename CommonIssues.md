Solution to common issues[](#Solution_to_common_issues)
=======================================================

java.lang.NoSuchMethodError[](#java.lang._NoSuchMethodError)
------------------------------------------------------------

This usually occurs when an API of a class changes and dependent class were not rebuilt.

The solution is to do a clean build, either in your IDE or using "make clean all" on Linux
