# The Ultimate Guide to Linux Swap Management for Production Servers

A deep dive into the debate on whether to enable or disable swap space on modern Linux production servers. This guide provides best practices based on official documentation from Red Hat, Elastic, Oracle, and others.

---

## Table of Contents
1. [What is Swap Space?](#what-is-swap-space)
2. [The Core Debate: To Swap or Not to Swap?](#the-core-debate-to-swap-or-not-to-swap)
3. [Approach 1: Keep Swap **ON** for System Stability](#approach-1-keep-swap-on-for-system-stability)
    - [Philosophy](#philosophy-on)
    - [Best For](#best-for-on)
    - [Configuration Guide](#configuration-guide-on)
        - [Recommended Swap Size](#recommended-swap-size)
        - [Tuning `vm.swappiness`](#tuning-vmswappiness)
        - [How-To: Check and Set Swappiness](#how-to-check-and-set-swappiness)
4. [Approach 2: Turn Swap **OFF** for Application Performance](#approach-2-turn-swap-off-for-application-performance)
    - [Philosophy](#philosophy-off)
    - [Best For](#best-for-off)
    - [Official Recommendations](#official-recommendations)
    - [How-To: Disable Swap](#how-to-disable-swap)
5. [Conclusion: Which Approach Is Right for You?](#conclusion-which-approach-is-right-for-you)
6. [References](#references)

---

## What is Swap Space?

Swap space is a portion of a storage drive (HDD or SSD) that the Linux kernel uses as virtual memory. When the system's physical memory (RAM) is fully utilized, the kernel moves inactive memory pages from RAM to the swap space. This frees up RAM for active processes, helping to prevent the system from crashing under heavy memory pressure.

## The Core Debate: To Swap or Not to Swap?

This is a classic debate among system administrators. There is no single correct answer, as the optimal strategy depends entirely on the server's workload.

> **The choice is a trade-off between predictable performance and absolute stability.**

- **Argument for Swap:** It acts as a crucial safety net to prevent the system from crashing by invoking the **OOM (Out-of-Memory) Killer** when RAM is exhausted.
- **Argument Against Swap:** Swapping to disk is orders of magnitude slower than RAM. For latency-sensitive applications, any swapping can cause catastrophic performance degradation.

## Approach 1: Keep Swap ON for System Stability

This is the traditional and most widely recommended approach for general-purpose systems.

### Philosophy (ON)
The primary goal is to ensure system uptime and stability. A small amount of swap space acts as an emergency buffer, giving the system time to recover from unexpected memory spikes instead of abruptly killing processes.

### Best For (ON)
- General-purpose application servers.
- Multi-tenant environments.
- Systems where overall stability is more critical than the consistent, low-latency performance of a single application.

### Configuration Guide (ON)

#### Recommended Swap Size
The old rule of "2x RAM" is obsolete. Modern recommendations, such as those from Red Hat, are more nuanced:

| System RAM          | Recommended Swap Space        |
| ------------------- | ----------------------------- |
| < 2 GB              | 2x the amount of RAM          |
| 2 GB – 8 GB         | Equal to the amount of RAM    |
| 8 GB – 64 GB        | At least 4 GB                 |
| > 64 GB             | At least 4 GB (for stability) |

#### Tuning `vm.swappiness`
This is the most critical parameter. `vm.swappiness` is a value from 0 to 100 that controls how aggressively the kernel uses swap.

| Value | Aggressiveness | Use Case                                                              |
| ----- | -------------- | --------------------------------------------------------------------- |
| `100` | Very Aggressive| Kernel swaps out pages to disk very freely. (Not for servers)         |
| `60`  | Default        | The standard for many distributions. A balance for desktop usage.     |
| `10`  | **Recommended**| Kernel strongly prefers RAM and will only swap when memory is tight.  |
| `1`   | **Recommended**| Kernel will use swap only to avoid an OOM error. The best for servers. |
| `0`   | Avoids Swap    | Kernel will only swap in an absolute emergency OOM scenario.          |

> For most production servers following this approach, **`vm.swappiness=1`** or **`vm.swappiness=10`** is the ideal setting.

#### How-To: Check and Set Swappiness

1.  **Check the current value:**
    ```bash
    cat /proc/sys/vm/swappiness
    ```

2.  **Set the value temporarily (resets on reboot):**
    ```bash
    sudo sysctl vm.swappiness=10
    ```

3.  **Set the value permanently:**
    Edit `/etc/sysctl.conf` (or create a file in `/etc/sysctl.d/`) and add the line:
    ```
    vm.swappiness=10
    ```
    Then, apply the changes without rebooting:
    ```bash
    sudo sysctl -p
    ```

## Approach 2: Turn Swap OFF for Application Performance

For a specific class of high-performance applications, any amount of swapping is unacceptable.

### Philosophy (OFF)
The application's performance and predictable low latency are the top priorities. It's better for an application to **fail fast** (get killed by OOM) than to run in a degraded, slow, and unpredictable state. This philosophy assumes you have provisioned enough RAM to handle peak workloads.

### Best For (OFF)
- **Databases:** Especially NoSQL databases like Elasticsearch, Cassandra, and Oracle NoSQL.
- **In-Memory Caches:** Redis, Memcached.
- **Container Orchestration Nodes:** Kubernetes (Kubelet) and OpenShift nodes, which manage their own resources and require predictable performance.

### Official Recommendations
- **Elasticsearch:** "Swapping is the enemy of performance. It can lead to garbage collection pauses lasting minutes instead of milliseconds... The best option is to disable swap completely."
- **Oracle NoSQL:** "For performance reasons, Oracle NoSQL Database should not have its memory swapped to disk. Therefore, you should turn off swap."
- **OpenShift / Kubernetes:** Swap is not supported on worker nodes to guarantee performance and Quality of Service (QoS).

### How-To: Disable Swap

1.  **Disable all active swap spaces immediately:**
    ```bash
    sudo swapoff -a
    ```

2.  **Verify that swap is off:**
    ```bash
    sudo swapon --show
    # This command should return no output
    ```
    or
    ```bash
    free -h
    # The 'Swap' line should show 0
    ```

3.  **Make the change permanent:**
    Comment out or remove the swap entry from the `/etc/fstab` file. Find the line that contains `swap` and add a `#` at the beginning.
    ```
    # /dev/mapper/centos-swap   swap    swap    defaults    0 0
    ```

## Conclusion: Which Approach Is Right for You?

| Feature                 | Approach 1: Swap ON                               | Approach 2: Swap OFF                               |
| ----------------------- | ------------------------------------------------- | -------------------------------------------------- |
| **Primary Goal**        | System Stability                                  | Application Performance                            |
| **Ideal Workload**      | General-purpose servers, multi-tenant systems     | Dedicated, latency-sensitive apps (DBs, K8s)       |
| **Key Configuration**   | `vm.swappiness=1`                                 | `swapoff -a` and edit `/etc/fstab`                 |
| **Failure Mode**        | Slowdown under extreme memory pressure            | Fast failure (OOM Kill) when RAM is exhausted      |
| **RAM Requirement**     | Flexible, can survive with less RAM               | Strict, requires enough RAM for peak load          |

**The final decision rests on understanding your workload.** Analyze your application's requirements for performance versus your system's need for stability.

---

## References

- **Elasticsearch:** [Setup and Configuration - Memory](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/setup-configuration-memory)
- **Red Hat:** [Storage Administration Guide - Swap Space](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-swapspace)
- **OpenShift:** [Nodes - About Swap](https://docs.redhat.com/en/documentation/openshift_container_platform/4.14/html/nodes/working-with-clusters#nodes-qos-about-swap_nodes-cluster-overcommit)
- **Oracle NoSQL:** [Turn Off Swap](https://docs.oracle.com/en/database/other-databases/nosql-database/25.3/admin/turn-swap.html)
