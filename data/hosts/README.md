# Host profile

The [host configuration](hosts-16.json) represents the profile identified from the archived one-hour and five-hour experiment traces.

| Hosts | Cores per host | GFLOP/s per core | GFLOP/s per host |
|---|---:|---:|---:|
| Host1–Host8 | 8 | 3.8 | 30.4 |
| Host9–Host16 | 64 | 1.9 | 121.6 |

All hosts have a disk transfer rate of 540 MB/s and a network bandwidth of 1 Gbps. The scheduler computes each host's processing capacity by multiplying the number of cores by the speed per core.

For launchers using `-H hosts/ -T scenario1` with 16 hosts, place this file at `hosts/scenario1/hosts-16.json` relative to the job's working directory.
