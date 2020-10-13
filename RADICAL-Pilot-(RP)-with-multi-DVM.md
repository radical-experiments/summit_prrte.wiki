Distributed Virtual Machine (DVM) is a persistent mode of the PMIx (Process 
Management Interface for Exascale) Reference RunTime Environment (PRRTE). DVM 
uses system-native launch mechanisms to bootstrap an overlay runtime 
environment that can then be used to launch tasks via the PMIx interface [1].

Original approach within RP used one DVM per run. Current experiments 
demonstrated PRRTE capabilities to have more than one DVM (i.e., multi-DVM), 
which increased the number of managed nodes and executed tasks. Despite 
introduced advantages, the new approach has its limitations that should 
(and will) be studied separately, which includes the stability of tasks
execution and possible interference between DVM instances.

_[1] Turilli, M et al. "Characterizing the Performance of Executing Many-tasks 
on Summit", doi:10.1109/IPDRM49579.2019.00007_

# Experiments with simple executable
Test script [hello_rp.sh](https://github.com/radical-cybertools/radical.pilot/blob/master/examples/hello_rp.sh) 
was picked as a base example; it just checks assigned parameters (e.g., CPU, 
GPU, etc.) and can have a time delay (sleep time), which can be interpreted as 
a task duration.

NOTE: Some RP components (e.g., `AgentExecutingComponent`) might be handled by a
sub-agent, that requires a dedicated node and which is not counted in the 
provided results.

| num_nodes | num_tasks | num_dvm | nodes/tasks_per_dvm | num_done | num_done_partially | num_failed | num_unknown |
|:---------:|:---------:|:-------:|:-------------------:|:--------:|:------------------:|:----------:|:-----------:|
|     50    |    100    |    5    |       10 / 20       |    100   |          0         |      0     |      0      |
|    400    |    800    |    8    |       50 / 100      |    800   |          0         |      0     |      0      |
|    1600   |    9600   |    32   |       50 / 300      |   9186   |         414        |      0     |      0      |
|    1536   |    9216   |    16   |       96 / 576      |   3592   |          0         |      0     |    5624     |
|    1008   |    6048   |    16   |       63 / 378      |   4640   |          0         |      6     |    1402     |
|    1024   |    6144   |    32   |       32 / 192      |   6142   |          2         |      0     |      0      |

# Experiments with a real workload

| num_nodes | num_tasks | num_dvm | nodes/tasks_per_dvm | num_done | num_done_partially | num_failed | num_unknown |
|:---------:|:---------:|:-------:|:-------------------:|:--------:|:------------------:|:----------:|:-----------:|
|    1000   |    6000   |    32   |       32 / 192      |   6000   |          0         |      0     |      0      |
|    2000   |   12000   |    64   |       32 / 192      |   11802  |          0         |     12     |     186     |
