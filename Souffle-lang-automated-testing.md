# Testing

## Regression Tests

We use [autotest](https://ftp.gnu.org/old-gnu/Manuals/autoconf-2.57/html_chapter/autoconf_16.html) for executing a testsuite. The test suite is located in [souffle/tests](https://github.com/souffle-lang/souffle/tree/master/tests).

The testscript ```testsuite``` is produced by the makefile file invoking
```
make check
```
either in the main directory of souffle or in the tests directory. 

The testsuite script either runs all tests, individual tests or can list tests. 
More information on how to run tests with testsuite can be found [here](https://www.gnu.org/software/autoconf/manual/autoconf-2.67/html_node/testsuite-Invocation.html#testsuite-Invocation).

For example, knowing the test-number for a given test that runs a test program with a given environment (compiler/interpreter/parallel) can be executed as follows:

```
souffle/tests/testsuite <nr>
```

If something goes wrong with the test, you find the logs in the director ```souffle/tests/testsuite.dir/<nr>```.

To obtain the list of tests with the configuration, use the command
```
souffle/test/testsuite --list
```

### How to write regression tests
TBD. The directory structure of tests. Positive/Negative tests. The directory structure of a single test/naming convention for input/output/error files.

## Unit tests
We have C++ unit tests in ```souffle/src/tests```. 
TBD.

## Github
All pull requests must be reviewed and approved before merging with the main branch. The ideal pull request contains only relevant commits with useful subjects (`Allow use of nested aggregates` vs `changes`).

Pull requests are merged rather than squashed to preserve commit history and to ensure due credit to contributors so it is helpful if the commit subjects are informative. Pull requests are also not rebased as occasionally there are separate branches being merged, so the merge is informative, but more often this is to make clear the extents of the block of new code forming the pull request.

## Travis
All pull requests are automatically tested using [travis-ci](https://travis-ci.org/souffle-lang/souffle/). An initial code style test is performed using clang-format. Next, a set of tests equivalent to running `make check` locally, are run on Ubuntu 16.04 and OSX, with gcc and clang. These tests are further divided into categories to ensure completion within travis timeouts. The choice of OS and compiler version is governed mostly by the limitations of working with Travis CI. An additional test is run with Ubuntu 16.04 using 64bit RamDomains. A final set of tests checks that install (make install), deployment (make package), and documentation (make doxygen) work as intended.

All travis tests can be enabled in forked repositories.

The most frequent maintenance issues with these tests is restarting to handle spurious errors, such as transient setup problems, and updating outdated dependencies.

## Jenkins
A more comprehensive suite of tests is run on soufflé-lang servers covering a wider range of OS and compiler combinations. These tests also run clang-tidy as a linter, and run a code coverage analysis.

The Pull Request Builder plugin is used to run tests on every PR.
 - 'make check' on Centos7 with gcc7 installed
 - 'make check' on Ubuntu LTS
 - 'make check' on the latest Ubuntu development release.
 - 'make check' with '--enable-sanitise-memory' to test for new memory leaks
 - clang-tidy to show common code issues (uninitialised member variables, etc)
 - 'make distcheck' followed by make install then running a small test dl (Note that distcheck runs make check with no parallel options so this build is slower.)
 - 'make check' with coverage enabled, the results of which are uploaded to [Codecov](https://codecov.io/gh/souffle-lang/souffle)

Transient failures, such as due to network problems, can be worked around by rerunning the tests (an admin can comment on the PR with a message containing 'test this please') or by adding new commits to the PR.

Once a PR is successfully merged, a similar set of tests is run with more comprehensive options (OS and compiler) to attempt to identify rarer, or transient, errors. These tests can be manually rerun by admins. The post-merge tests also include coverage, to provide a baseline coverage, and benchmarks to track performance (both memory and CPU use).

## Coverage
Code coverage results from the Jenkins tests are passed to [Codecov](https://codecov.io/gh/souffle-lang/souffle) for further evaluation.

# Deployment
## Github
When a release is made, packages will be built and added to the GitHub [Releases page](https://github.com/souffle-lang/souffle/releases/).
## Bintray
Builds from a successfully merged pull request will be added to the souffle-lang repositories on [BinTray](https://bintray.com/souffle-lang).