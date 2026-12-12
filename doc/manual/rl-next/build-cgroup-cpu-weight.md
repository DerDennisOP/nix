---
synopsis: "Set the CPU weight of build cgroups"
---

The daemon can write a weight to `cpu.weight` of each build cgroup with the new setting `build-cgroup-cpu-weight`.
The kernel can give more CPU time to builds with a higher weight during CPU contention.
Clients such as CI servers can pass this setting for each build. An example is `--option build-cgroup-cpu-weight 400`.
The default value of 0 is the same as the kernel default of 100.
