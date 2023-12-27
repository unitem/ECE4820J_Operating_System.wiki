# Scheduler Switching

## 1. Possible implementation

We are able to add key bindings in `src/servers/is/dmp.c` and write the corresponding function prototype in `src/servers/is/proto.h` and write the actual function in `src/servers/is/dmp_kernel.c`.

Based on our implementation of lottery scheduling, all the work is done by `pick_proc`, so our idea is to create an global variable that is used to signify the policy to run, and let `pick_proc` run correct pieces of codes according to the policy.
