# Linux and Containers Quiz

## Linux Fundamentals

### 1. What is a process, and how do you investigate a high-CPU process?

A process is a running program with its own execution context and resources. Use `top` or `ps` to identify the process and threads, then inspect CPU over time, logs, profiling data, and workload changes.

### 2. What are file descriptors?

They are per-process handles to open files, sockets, pipes, and other I/O resources. Descriptor exhaustion can prevent new connections or files from opening.

### 3. What is the difference between a hard link and a symbolic link?

A hard link is another directory entry for the same inode on a filesystem. A symbolic link stores a path reference and can cross filesystems.

### 4. How do you investigate disk-space alerts when `df` and `du` disagree?

Check filesystem and inode usage, mount points, deleted-but-open files, reserved space, and filesystem-specific behavior. Identify processes holding unlinked files and safely resolve the leak.

### 5. What is a Linux cgroup?

A cgroup organizes processes so the kernel can account for and control CPU, memory, I/O, and other resources. Container runtimes use cgroups to apply resource policies.

## Containers

### 6. How do containers differ from virtual machines?

Containers share the host kernel and isolate processes with kernel features. Virtual machines run guest operating systems on virtualized hardware. Containers are lighter but share-kernel security implications remain important.

### 7. What are namespaces and cgroups used for?

Namespaces isolate views of resources such as process IDs, mounts, and networking. Cgroups account for and limit resource usage. Together with capabilities and seccomp, they improve container isolation.

### 8. What is the difference between an image and a container?

An image is an immutable template composed of filesystem layers and metadata. A container is a runtime instance created from an image with its own writable layer and runtime configuration.

### 9. Why should container images be small and minimal?

Smaller images reduce transfer time and can reduce the number of components requiring patching. They must still include required runtime and diagnostic dependencies.

### 10. Why run containers as non-root?

It limits impact after application compromise and reduces access to host-sensitive operations. Combine it with dropped capabilities, read-only filesystems where possible, seccomp, and correct file ownership.

### 11. What is a multi-stage build?

It uses separate build and runtime stages so compilers and temporary files need not be included in the final image.

### 12. A container exits immediately. What do you inspect?

Check entrypoint and command, exit code, logs, environment, mounts, permissions, and runtime signals. Containers stop when their main process exits.
