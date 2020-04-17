Continuous integration is implemented using Travis-CI.

This ensures that the software is always in a buildable state and that pull requests correctly compile before they
are merged into the `master` branch.

The current status of the software can be seen here:  [![Build Status](https://travis-ci.org/afms135/signl.svg?branch=master)](https://travis-ci.org/afms135/signl)

Travis-CI is configured in the `travis.yml` file in the root of the repository. It is configured to build the software
using the `g++` and `clang++` compilers to benefit from the different code warnings (`-Wall -Wextra -Wpedantic`) from each compiler.