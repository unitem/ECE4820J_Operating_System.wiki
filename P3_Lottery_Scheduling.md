# Lottery Scheduling

## 1. Implementation

Note that the next process to run is picked at `pick_proc` function in `src/kernel/proc.c`, we mainly modified its logic to realize the effect of random select a process according partially to its priority.

Here, we assigned to every process with a priority $q$ as many as $2^{15 - q}$ tickets, where 15 is the maximum priority and 0 is the minimum. To sum up how many tickets are there in total, we iterated through all process in all queues, and get an array `sums` where `sums[q]` is the number of ticketes in all queues of priority less than or equal to `q`. Then, a random number is generated using function `random` from `src/include/stdlib.h` within range `[0, sums[NR_SCHED_QUEUES - 1]]` to be the ticket. Finally, `sums` is went through in search of which priority queue is the process picked in, and the queue is then searched to find the process.

We did not modify the original `SCHED` server, as it does few things when scheduling processes. When a simple scheduler call is sent to it, it will simply pass the priority and quantum out, and finally call the kernel space schedule functions. It will always balance the queues by decrease the priority periodicly, and only when out-of-quantum message is sent, it will increase the priority of the sender. So we think this will not affect our lottery scheduling much and leave it unchanged.

## 2. Possible performance improvement

We had tried to create a global variable that stores the sum of tickets of each priority queue in `src/kernel/cpulocals.h`, and always update this int array when ever `enqueue`, `enqueue_head`, or `dequeue` is called, so that the `pick_proc` function can work faster. However the handling of global variables is subtle and we failed to achieve that.
