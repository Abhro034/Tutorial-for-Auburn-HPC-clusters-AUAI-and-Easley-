# Easley Cluster with PuTTY: Quick Tutorial

This is a short guide to the Auburn University **Easley** HPC cluster from Windows with PuTTY.
Source: [Auburn HPC Documentation](https://hpc.auburn.edu/hpc/docs/hpcdocs/build/html/quickstart/qs.html).

---

## 1. Before you start

You need all of these:

- [ ] An Auburn user ID and password.
- [ ] An approved Easley account. Request one at <https://aub.ie/hpcacct>. Select **Easley** and your sponsor.
- [ ] Duo two-factor authentication. Set it up or test it at <https://duo.auburn.edu/>.
- [ ] The **GlobalProtect VPN**. Connect to it every time, also on campus Wi-Fi (AU_WIFI). See <http://www.auburn.edu/oit/vpn>.
- [ ] PuTTY. Download it from <https://www.putty.org/>.

---

## 2. Connect with PuTTY

1. Connect to the GlobalProtect VPN.
2. Open PuTTY.
3. In **Host Name**, type `easley.auburn.edu`.
4. Keep **Connection type** at `SSH` and **Port** at `22`. These are the PuTTY defaults.
5. Optional: type a name in **Saved Sessions**, for example `easley`. Click **Save**.
6. Click **Open**.
7. At `login as:`, type your Auburn user ID only. Do not add `@easley.auburn.edu`.
8. Type your Auburn password. The screen shows no characters. This is normal.
9. Approve the Duo prompt on your phone.

You are now in your home directory on the **login node**.

> **Tip:** In PuTTY, select text to copy it. Right-click to paste.

### Connection problems

| Error | Fix |
|---|---|
| `Connection timed out` | Connect to the GlobalProtect VPN. |
| `Connection failed` | Check the host name and the user ID. |
| No Duo prompt | Check your Duo device at <https://duo.auburn.edu/>. |

---

## 3. Rules for the login node

- Use the login node to edit files, compile code, and submit jobs.
- Run only short, light tests on it.
- Do not run heavy jobs on it. The system automatically stops processes that are too heavy.
- Use `top` to see the load of your processes. Press `q` to exit.

---

## 4. Storage

| Name | Path | Quota | Notes |
|---|---|---|---|
| Home | `/home/<userid>` | 2 TB | Daily backup. Snapshots are kept for 90 days. |
| Scratch | `/scratch` | see docs | No backup. Files not accessed for **30 days** are deleted. |
| Tools | `/tools` | — | Shared software. |

> The docs give two different scratch quotas (20 TB in the table, 2 PB in the text). Check with hpcadmin@auburn.edu if this is important.

---

## 5. Basic Linux commands

```bash
pwd                 # show the current directory
ls -lh              # list files
cd /scratch         # change directory
mkdir myproject     # make a directory
nano job.sh         # edit a file (Ctrl+O to save, Ctrl+X to exit)
cat file.txt        # show a file
exit                # log out
```

---

## 6. Software modules

```bash
module avail                    # list all software
module load <name>/<version>    # load one package
module list                     # show loaded packages
module purge                    # unload all packages
```

---

## 7. Submit a batch job (Slurm)

Easley uses the **Slurm** scheduler.

### 7.1 Partitions

| Partition | Use | Default memory per core |
|---|---|---|
| `general` | Standard CPU jobs | 3 GB |
| `bigmem2` | More memory | 7 GB |
| `bigmem4` | Most memory | 15 GB |
| `amd` | AMD nodes | 1 GB |
| `gpu2` | Nodes with 2 GPUs | 7 GB |
| `gpu4` | Nodes with 4 GPUs | 15 GB |

If you do not set `--time`, the default run time is 2 days. Run `sinfo -s` to see the current partitions.

### 7.2 CPU job script

Make a file named `job.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=testJob
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --partition=general
#SBATCH --time=01:00:00              # D-HH:MM:SS
#SBATCH --output=test-%j.out         # %j = job ID
#SBATCH --error=test_error-%j.err
#SBATCH --mail-type=ALL
#SBATCH --mail-user=<userid>@auburn.edu

module load <name>/<version>
python my_script.py
```

Submit it:

```bash
sbatch job.sh
```

### 7.3 GPU job script

```bash
#!/bin/bash
#SBATCH --job-name=gpu_test
#SBATCH --partition=gpu2
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --gres=gpu:tesla:1           # number of GPUs
#SBATCH --time=00:15:00
#SBATCH --output=gpu_test-%j.out

module load <cuda-module>
nvidia-smi
python train.py
```

> Type the dashes as two normal hyphens (`--`). The docs show some of them as long dashes.

---

## 8. Interactive jobs

Use `salloc` to get a shell on a compute node. The docs recommend `salloc`.

```bash
# CPU: 1 node, 16 tasks
salloc -N1 -n16

# GPU: 1 node, 1 GPU
salloc -N1 -p gpu2 --gres=gpu:tesla:1
```

Type `exit` to release the node.

The old `srun` method also works, but it is deprecated:

```bash
module load slurm/auhpc
srun -N1 -n16 --pty /bin/bash
```

---

## 9. Monitor and cancel jobs

| Command | Action |
|---|---|
| `squeue -u <userid>` | Show your jobs |
| `squeue -j <jobid>` | Show one job |
| `scontrol show job <jobid>` | Show full job details |
| `scontrol hold <jobid>` | Stop a pending job from starting |
| `scontrol release <jobid>` | Release a held job |
| `scancel <jobid>` | Cancel a job |
| `sinfo -s` | Show partition status |

---

## 10. Move files

PuTTY is for the terminal only. Use one of these tools to move files:

- **WinSCP** (Windows, small files). Host: `easley.auburn.edu`. Log in with your Auburn ID, password, and Duo. Drag and drop the files.
- **scp** (Windows Terminal, PowerShell, Linux, or Mac):

```bash
# Upload: local -> Easley
scp -r C:\path\to\files <userid>@easley.auburn.edu:/home/<userid>/project

# Download: Easley -> local
scp -r <userid>@easley.auburn.edu:/home/<userid>/project C:\path\to\local
```

- **Globus**. Use it for large transfers.

You must connect to the VPN for all of these tools.

---

## 11. Typical workflow

```text
VPN on -> PuTTY login -> upload files (WinSCP) -> module load
      -> write job.sh -> sbatch job.sh -> squeue -u <userid>
      -> read *.out -> download results
```

---

## Help

- Easley User's Guide: <https://hpc.auburn.edu/hpc/docs/hpcdocs/build/html/easley/easley.html>
- HPC admin email: hpcadmin@auburn.edu
