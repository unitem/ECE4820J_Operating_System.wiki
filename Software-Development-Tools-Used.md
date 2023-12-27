# Software development tools

In order to develop professional level software we want to follow Continuous Integration/Continuous Delivery (CI/CD) strategies and enforce a specific coding style. Make sure all tools are properly setup on your computer and you always use them during the development process.

Anybody interested in software engineering **must** be familiar with all the concepts and tools on this page. 

## Development tools 

You are going to know how to build your project that is compatible with JOJ and submit it in this guide.

We are using `llvm/clang` to compile and test your program on JOJ, and we provide two build tools: `GNU make` and `CMake`. You can choose either of them in this project.

### LLVM / Clang


`clang` is now widely used as a substitute of `gcc`. It has GCC compatibility, fast compilation and low memory use, and expressive diagnostics. 

So it is a good choice to install and use `clang` to compile and run your projects locally. In addition, Minix 3 only supports `clang` in default, instead of `gcc`.

The LLVM Project is a collection of modular and reusable compiler and toolchain technologies. Despite its name, LLVM has little to do with traditional virtual machines. The name "LLVM" itself is not an acronym; it is the full name of the project.


The Clang project provides a language front-end and tooling infrastructure for languages in the C language family (C, C++, Objective C/C++, OpenCL, CUDA, and RenderScript) for the LLVM project. 

Find more information on https://llvm.org/.

#### Installation
 
On Windows, you can install and use `clang` for normal C projects, but this project needs some POSIX standard supports, while Windows does not have a full implementation of the standard. So, you are recommended to switch to Linux. 

On most Linux distributions, `clang` can be found in the package manager. For example, for Debian (Ubuntu / Linux Mint), you can install it with

```shell
$ sudo apt install clang
```

On Mac OS X, `clang` is the default compiler installed. The `gcc` and `g++` commands are only aliases of it. On Minix 3, `clang` is also the default compiler, but you need to install it yourselves.

```shell
$ pkgin install binutils
$ pkgin install clang
```

#### Sanitizers

`clang` provides some sanitizers to detect memory leaks, undefined behaviors and etc.

##### AddressSanitizer

AddressSanitizer is a fast memory error detector. It consists of a compiler instrumentation module and a run-time library. The tool can detect the following types of bugs:

- Out-of-bounds accesses to heap, stack and globals
- Use-after-free
- Use-after-return
- Use-after-scope
- Double-free, invalid free
- Memory leaks

Find more information on https://clang.llvm.org/docs/AddressSanitizer.html.
 
##### UndefinedBehaviorSanitizer

UndefinedBehaviorSanitizer (UBSan) is a fast undefined behavior detector. UBSan modifies the program at compile-time to catch various kinds of undefined behavior during program execution, for example:
- Using misaligned or null pointer
- Signed integer overflow
- Conversion to, from, or between floating-point types which would overflow the destination
 
Find more information on https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html.
 
### Build tools

For simplicity, please put all your source files (`.c` files) in the root path of your project directory.

#### GNU Make
 
Here we have a sample `Makefile` for you. Run `make` to build your project.

```Makefile
CC = clang
CFLAGS = -std=gnu11 -O2 -Wall -Wextra -Werror -pedantic -Wno-unused-result -Wconversion
MUMSH_SRC = *.c
MUMSH = mumsh
MUMSHMC = mumsh_memory_check
MUMSHMC_FLAGS = -fsanitize=address -fno-omit-frame-pointer -fsanitize=undefined -fsanitize=integer
.PHONY: clean

all: $(MUMSH) $(MUMSHMC)
	@echo mumsh successfully constructed

$(MUMSH): $(MUMSH_SRC)
	$(CC) $(CFLAGS) -o $(MUMSH) $(MUMSH_SRC)

$(MUMSHMC) : $(MUMSH_SRC)
	$(CC) $(CFLAGS) $(MUMSHMC_FLAGS) -o $(MUMSHMC) $(MUMSH_SRC)

.c.o:
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	$(RM) *.o *.a *~ $(MUMSH) $(MUMSHMC)
```

#### CMake

Here we have a sample `CMakeLists.txt` for you. Make sure you have `cmake` installed on your system (provided on Linux / Mac OS X / Minix 3 by package manager).

```cmake
cmake_minimum_required(VERSION 3.10.2)
project(mumsh)
set(CMAKE_C_EXTENSIONS ON)
set(CMAKE_C_STANDARD gnu17)
set(CMAKE_C_FLAGS "-Wall -Wextra -Werror -pedantic -Wno-unused-result -Wconversion")
file(GLOB SOURCE_FILES "*.c")
add_executable(mumsh ${SOURCE_FILES})
add_executable(mumsh_memory_check ${SOURCE_FILES})
target_compile_options(mumsh_memory_check PUBLIC -fsanitize=address,undefined,integer -fno-omit-frame-pointer)
target_link_libraries(mumsh_memory_check -fsanitize=address,undefined,integer)
```

Then run the following commands to build your project. If you are using `CLion`, it will be automatically configured with `CMakeLists.txt`.

```shell
$ mkdir cmake-build-debug && cd cmake-build-debug
$ cmake -DCMAKE_C_COMPILER=clang ..
$ make
```
## cpplint

cpplint is used to check c/c++ files to ensure them following the c++ style designed by Google, for detailed information, refers to https://github.com/cpplint/cpplint

To install, run

```shell
pip install cpplint
```

in your terminal where pip is installed (wsl, git bash, zsh etc.)

The command we use to check the projects code will be (make sure you run it in your working directory)

```shell
cpplint --linelength=120 --filter=-legal,-readability/casting,-whitespace,-runtime/printf,-runtime/threadsafe_fn,-readability/todo,-build/include_subdir,-build/header_guard *.h *.c
```

If there is no output other than, it means you pass the test

```
Done processing [File Name].c
Done processing [File Name].h
```

## cppcheck

To install cppcheck, clone the source code from https://github.com/danmar/cppcheck

Then compile it with either cmake or make

```shell
#cmake
mkdir build
cd build
cmake ..
cmake --build .
#make
make
```

Then type 

```shell
cppcheck --enable=all *.h *.c
```

If you see

```
5/5 files checked 100% done
```

with no other outputs, it means you pass the cppcheck test.

You should pass both tests for you project final submission otherwise you will receive 10% deductions.

## JOJ submission process

**Only submit a whole JOJ homework when all problems are ready.**

- Submit p1m1 problem 1: `git commit -m"joj. p1m1 1"`
- Submit p1m2-0 problem 1 and 3: `git commit -m"joj. p1m2-0 1 3"`
- Submit a completed project: `git commit -m"joj. p1m2-1"`

More information can be found at https://focs.ji.sjtu.edu.cn/ece482-23fa/course-support/wiki/Doc%3A-JOJ-on-gitea.md


## Drone

In your README, display a badge like this one, ![Build Status](figures/build-status.svg) which shows whether your latest commit on master/dev branch has passed the ci test specified by `.drone.yml`.

While mum has setup drone for you, you will need to set it up by yourself when you start working at
Lemonion. 

### Mumsh drone usage 

Simply push your code and observe the result.

### Lemonion drone usage 

Each team will have a *personal* access to drone.

#### Setup

The following steps are to be followed by only one employee per team. 

0. SSH key setup:
	- Generate a **new** SSH key pair using `ssh-keygen -t ed25519` (either on the server or on your computer)
	- Add the public key to the `authorized_keys` file of your team on the server 
1. Go to your team repository drone page 
2. Click on `Settings` then `Secrets` (under `General`, **not** under `ORGANIZATION`)
3. Click `+ New Secrets`. Set the name to `lemonion`, and copy/paste the content of the **private key** generated at step 0 in the value field. Tick `Allow Pull Requests`. 
4. Repeat step 3 with name `team` and value should be `teamxx` featuring your team number, eg. team05.

#### Usage

By default only `repo-checks` is enabled, but more tests can be written and run. To create more
tests, create a file called `run.sh` in your `test` folder, then 

1. Write a function `check_code` to check your code (eg. compile, cppcheck, cpplint, clang-tidy, etc.)
2. Write a function `test_code` to test your work (eg. run large queries stored in your team home)
3. Write a function `open_issue` to open an issue in your repository

Push your code and observe the result.

Notes:
- Drone uses `$DRONE_WORKSPACE` as `$HOME`
- Files in your "regular" `$HOME` can be accessed using the variable `$ORIG_HOME`
- All above functions are optional

## Other tools of interest

With agile development becoming more and more widespread many tools have been written to help in writting clean code with can be automatically tested through CI/CD platforms such as Drone. In this section we list several options that you can use in your p2. 

- Infer (https://fbinfer.com/) can perform tasks a bit similar to clang-tidy and cppcheck, eg. checks for null
  pointer dereferences, memory leaks, coding conventions. 
- GoogleTest (https://google.github.io/googletest/primer.html) is the unit test library used at Google for
  C/C++ and in many other large companies and projects. It allows programmers to quickly develop
	a whole test suite to ensure the software behaves as expected. 

Test suite are essential to good software as they ensure no regression in introduced when adding new
features, refactoring code, or fixing bugs. From a simlified point of view it can be likened to JOJ
which allows to test the correctness of a program, the main difference being that **you are now in
charge** of thinking thoroughly and writting your own test cases! 
