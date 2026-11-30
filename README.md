# Operating System Architecture Simulator

A C++17 University of Tehran project comparing three operating system structures with the same file-copy workload, virtual device layer and application interface.

| Model | Service path |
| --- | --- |
| Monolithic | A system-call dispatcher invokes services within the kernel |
| Strictly layered | Requests pass through the API, filesystem, drivers and hardware layers |
| Modular monolithic | A kernel registry routes requests to interchangeable service modules |

Keeping the workload and API fixed makes it possible to compare service boundaries and to trace how errors propagate. The modular model also exercises device switching, read-only policy enforcement and unloading a module while handles are open.

## Verification

A local GCC 13.2 run returned **127 passed, 0 failed**. On this Windows toolchain, the simulator's local `SYS_OPEN` identifier collided with a system header macro. The rerun used a temporary copy with the simulator constant renamed to `SIM_SYS_OPEN`, preserving the syscall number and test expectations.

The harness checks file-copy behavior, dispatch, error paths, module lifecycle and recovery after a service failure. The project simulates operating system architecture in user space.
