## nice in minix

The nice system call is implemented in two parts.

First, someone (maybe a user process) will call some functions like `setpriority()` or `do_getsetpriority()`.

Then do the following steps.

1. process priority: `int do_getsetpriority()` in `servers/pm/misc.c`

2. `int sched_nice(struct mproc *rmp, int nice)` in `servers/pm/schedule.c`

3. `int nice_to_priority(int nice, unsigned* new_q)` in `servers/pm/utility.c`

```C++
/* Priority limits.  */
#define PRIO_MIN	-20	/* Minimum priority a process can have.  */
#define PRIO_MAX	20	/* Maximum priority a process can have.  */
```
4. `case SCHEDULING_SET_NICE:` in `servers/sched/main.c`

5. `do_nice` in `p3/p3team-02/servers/sched/schedule.c`

6. `static int schedule_process(struct schedproc * rmp, unsigned flags)`

7. Notify the kernel with `SYS_SCHEDULE` and a message containing necessary information in `/lib/libsys/sys_schedule.c`.

In kernel, it will mapped to `do_schedule` to the file `/kernel/system/do_schedule.c`

`int sched_proc(struct proc *p,
			int priority,
			int quantum,
			int cpu)` in `/kernel/system.c`
            