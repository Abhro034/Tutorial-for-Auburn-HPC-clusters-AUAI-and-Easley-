# AI@AU Cluster Quick-Start Guide

A short guide to the AI@AU GPU cluster at the Auburn University College of Engineering.

> This guide is not official. For help, send an email to **ens@eng.auburn.edu**.

---

## Contents

1. [Overview](#1-overview)
2. [Queue Policy](#2-queue-policy)
3. [Storage](#3-storage)
4. [Hardware](#4-hardware)
5. [Connect to the Cluster](#5-connect-to-the-cluster)
6. [Interactive Jobs](#6-interactive-jobs)
7. [Batch Jobs](#7-batch-jobs)
8. [JupyterHub](#8-jupyterhub)
9. [Training Resources](#9-training-resources)
10. [Mailing List](#10-mailing-list)

---

## 1. Overview

- The AI@AU cluster works like the Easley cluster.
- SLURM controls all job submissions.
- The head node and all compute nodes share these directories:
  - `/linux_apps`
  - `/home`
- Use the head node to log in and to manage jobs.
- Only the compute nodes have GPUs. Run all workloads on the compute nodes.

---

## 2. Queue Policy

| Partition | Time limit | Access | Use |
|---|---|---|---|
| `defq` | 1 hour | Default for new or unregistered users | Quick tests. Minimal resources. |
| `general` | 4 days | Users registered under Dr. Dozier | Normal workloads |
| `topq` | No limit | Restricted. You must request access. | High-priority work |

**Scheduler priority:** SLURM uses `priority/multifactor`. Priority depends on fair-share usage and job age.

---

## 3. Storage

Your home directory is a shared resource. If you exceed your quota, other users can have problems.

Use scratch space for these items:

- Large datasets
- Conda environments
- Temporary work files

| Scratch path |
|---|
| `/aiau001_scratch` |
| `/aiau010_scratch` |
| `/aiau011_scratch` |

- Scratch volumes are NFS mounts on NVMe drives in RAID 1.
- Scratch is **not** for long-term storage.
- Keep a backup of critical data in a different location.

---

## 4. Hardware

| Node | GPUs | CPUs | RAM | Peak FP16 |
|---|---|---|---|---|
| `aiau001` | 8 × NVIDIA A100 SXM4 (80 GB each) | 2 × AMD EPYC 7763 (128 cores, 256 threads) | 2.00 TB | Up to 1.1 PFLOP/s |
| `aiau010` | 8 × NVIDIA A100 SXM4 (80 GB each) | 2 × AMD EPYC 7763 (128 cores, 256 threads) | 2.00 TB | Up to 1.1 PFLOP/s |
| `aiau011` | 8 × NVIDIA H200 SXM5 (141 GB each) | 2 × AMD EPYC 9555 (128 cores, 256 threads) | 2.25 TB | Up to 2.8 PFLOP/s |

---

## 5. Connect to the Cluster

**On campus:**

```bash
ssh <username>@aiau.eng.auburn.edu
```

**Off campus**, or if you cannot reach `aiau` directly, go through the campus gate server:

```bash
ssh -J <username>@gate.eng.auburn.edu <username>@aiau.eng.auburn.edu
```

Replace `<username>` with your Auburn username.

---

## 6. Interactive Jobs

Use `srun` with a pseudo-terminal (`--pty`). You can then see the logs live.

```bash
srun --partition=general --gres=gpu:1 --cpus-per-task=32 --pty bash -l /aiau010_scratch/aiau-mud.sh
```

To end the session, type:

```bash
quit
```

---

## 7. Batch Jobs

This example runs the AI@AU MUD, a multiplayer text game with AI.

### 7.1 Write the job script

Save this file as `aiau-mud.sbatch`:

```bash
#!/bin/bash -l
#SBATCH --job-name=aiau-mud
#SBATCH --partition=general
#SBATCH --time=04:00:00
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=32
#SBATCH --output=aiau-mud_%j.out
#SBATCH --error=aiau-mud_%j.err
#SBATCH --open-mode=append

set -euxo pipefail

/aiau010_scratch/aiau-mud.sh
```

### 7.2 Submit the job

```bash
jobid=$(sbatch --parsable aiau-mud.sbatch)
echo "Submitted job $jobid"
```

### 7.3 Monitor the output

Watch `aiau-mud_<jobid>.out` until a `Connection details` block appears:

```bash
tail -f aiau-mud_${jobid}.out
```

The block looks like this:

```text
[13:40:40] Connection details
    Connect     : telnet aiau001.cm.cluster 4849
    Game dir    : /aiau001_scratch/<username>/aiau-mud/AIAU_MUD
    Logs        : /aiau001_scratch/<username>/aiau-mud/AIAU_MUD/server/logs
    AI endpoint : http://127.0.0.1:4481/
```

### 7.4 Join the game

1. Copy the `Connect` line exactly as it appears in your output.
2. Run it.
3. Enter these commands in the game:

```text
connect Oblio ObliviousGem
chat Answer to the Ultimate Question of Life, the Universe, and Everything
```

### 7.5 Stop the job

```bash
quit
scancel "$jobid"
```

### Useful SLURM commands

| Command | Purpose |
|---|---|
| `squeue -u $USER` | Show your jobs |
| `scancel <jobid>` | Cancel a job |
| `sinfo` | Show partitions and node status |
| `scontrol show job <jobid>` | Show job details |

---

## 8. JupyterHub

- URL: <http://aiau.eng.auburn.edu:8000/>
- Log in with your standard cluster credentials.
- Jupyter kernels follow the same queue policy as batch jobs.
- Kernels use the `defq` partition by default.
- You can create a custom kernel that uses `general` or `topq`. A custom kernel can also request more than one GPU.

---

## 9. Training Resources

Most Easley cluster training also applies to AI@AU. Start here:

- **Cluster Training: Fundamentals** — <https://hpc.auburn.edu/hpc/docs/hpcdocs/build/html/easley/lab.html>

---

## 10. Mailing List

- Post to the list: `aiau-cluster@mailman.eng.auburn.edu`
- List information: <https://mailman.eng.auburn.edu/mailman/listinfo/aiau-cluster>
- To change your options or unsubscribe, send an email with the word `help` to `aiau-cluster-request@mailman.eng.auburn.edu`.
