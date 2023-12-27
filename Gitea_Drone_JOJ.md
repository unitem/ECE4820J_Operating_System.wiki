# Gitea, Drone, and JOJ
 
Gitea is a DevOps platform. Coupled with the Continuous Integration platform drone they highly decrease the workload of developers while helping them improve both their efficiency and work quality.

## Code quality

When developing software, code quality is of a major importance. Many tools have been developed to help catch and fix common bad coding behaviors. All the code submitted to gitea is compiled using the flags `-Wvla -Wall -Wextra -Werror -Wpedantic -Wno-unused-result -Wconversion`, then `clang-tidy`, `cppcheck`, and `cpplint` are used to detect more issues.

### Code quality checks

If the code pushed fails to compile with the above flags, then compilation immediately stops. Check drone output to figure out how to fix it. It's however possible to **force** the rest of the process by using the tag `[force]` as part of the commit message, e.g. `joj. p1m2 [force]` or `fix. [force] mem leak`.

The `[force]` tag should only be used **temporarily**. Any code which doesn't compile on the server using the above compilation flags will not be graded. 

Once compilation is passed, further code quality tests are conducted, resulting in a code quality score. The score is computed by assigning a weight to each element of the tests. As a simple rule, higher weights are assigned to problems either easy to solve or likely to cause important issue in term of code maintenance and extensibility. 

*Note:* this score is only informative and more manual checks will be performed at grading time.  

### Hints to fix code

- `codequality-unchecked-malloc-result`: each time memory is allocated, check whether `NULL` is return. Without this check a failure to allocate memory would lead to a segfault; to keep the code clean and simple, a basic approach consists in wrapping the `malloc()` or `calloc()` together with its `NULL` check in a function 
- `codequality-no-global-variable`: as much as possible global variable must be avoided. Two basic startegies cna be applied to avoid this issue:
  - set the variable as `const`, i.e. readonly
  - set the variable as `static` and wrap it in a function; it is then defined as a local variable, i.e. with a restricted scope 

## JOJ on gitea

JOJ can directly be run without directly connecting to it: it suffices to commit an appropriate message to trigger testing.

### Basic usage

JOJ is triggered only when a commit message starts with `joj`. The second "parameter" of the commit message is the homework/task to be tested. If no other parameters are provided then all joj problems for that joj homework are tested. It is possible to test exercises individually by providing their number after the homework.

Examples.
```bash
git commit -m"joj. h1" # test all JOJ problems for h1
git commit -m"feat. h1e2 completed" # no JOJ tests run
git commit -m"joj. h1 2 5" # test h1 problems 2 and 5
```

*Notes.* 
- In case you have no file to commit, run `git commit --allow-empty -m"h1"`.
- Call JOJ on a whole assignment **only if it is complete**, otherwise only run it on the targeted exercises. Results will appear faster, and no resources will be wasted.

### Results

- To follow JOJ submission process connect to https://focs.ji.sjtu.edu.cn:2222 
- Check the issue tab of your repository: once JOJ has completed, an issue containing all the details opens 
  - It displays a link to JOJ website with all the details
  - Information on the passed and failed cases
  - Links to the detail for each test case

### Faster submissions

Add the following to your `.bashrc`
```bash
jojsubmit() {
        git commit --allow-empty -m"joj. $@" ; git push
}
alias joj-submit=jojsubmit
```

Then submit to joj using
```bash
joj-submit "p1m1 1 3" 
```
