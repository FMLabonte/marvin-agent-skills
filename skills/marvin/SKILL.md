---
name: marvin
description: Site knowledge for Marvin, the University of Bonn tier-3 HPC cluster (Slurm, Lustre, A100/A40 GPUs; hosts marvin.hpc.uni-bonn.de and gpu.marvin.hpc.uni-bonn.de). Use whenever work touches Marvin - connecting, choosing partitions and accounts, workspaces under /lustre, Lustre-safe file handling, the Intel/AMD dual software stacks, Miniforge, or anything run over `ssh marvin`. Load together with hpc-agent-conduct and slurm.
---

# Marvin (Uni Bonn)

Source: wiki.hpc.uni-bonn.de and hpc.uni-bonn.de, read 2026-11-25. The wiki was
restored from a backup after a database error on 2026-11-19 and warns that
pages may be outdated. **Treat numbers here as a starting point and confirm
with the live system** (`sinfo`, `ws_list`, `lfs quota`, `module avail`).
Support: marvin-support@hpc.uni-bonn.de.

Partitions, node counts, accounts, workspace filesystems, `lfs quota`, the
dual-stack module paths, Miniforge3 and Apptainer were checked on the live
system on 2026-11-26 (from `login01` and `login03`).

Marvin has had a difficult year for stability. Assume the filesystem and login
nodes are fragile and follow `hpc-agent-conduct` strictly.

## Access

| | |
|---|---|
| Login nodes | `marvin.hpc.uni-bonn.de` (Intel; round-robin over `login01` = 131.220.53.91 and `login02` = 131.220.53.92, hostnames `loginNN.service`) |
| GPU-stack login node | `gpu.marvin.hpc.uni-bonn.de` (`login03`; AMD CPUs, **no GPU**) |
| Network | University network or VPN only |
| User name | given in the welcome mail, usually `<uni-id>_hpc` |
| Auth | SSH key only, uploaded by the user at `freeipa.hpc.uni-bonn.de` |
| ED25519 host key | `SHA256:3rhTMOUpIcLo3tuKTeDsv46m836QlG4G9xu2ojzC8WM` |

- You cannot set up access for the user; key upload is a browser step.
- A newly uploaded key may reach the login nodes at different times (on
  2026-11-26 `login01` accepted it while `login02` still refused). If every
  second login fails with `Permission denied (publickey)`, that is why: wait,
  or pin `HostName` to the IP of the node that works (keep
  `HostKeyAlias marvin.hpc.uni-bonn.de`) and revert later.
- ssh to a compute node works only from a login node and only while the user
  has a job running on that node.
- OS: AlmaLinux 9. No root, no `dnf`/`apt`, no Docker.

## Login-node rules (from the site)

Allowed: compiling, brief debug runs with a few processes to see whether
something starts at all, `screen` sessions, copying files. Not allowed: hours
of computation, many cores, running there because the queue is slow, phantom
processes left after logout. The HPC team kills processes with sustained high
CPU load. Check for leftovers with `top -u $USER` before you finish.

## Jobs

Slurm. **Every job needs `--account=<group account>`**:

```bash
sshare -U                                        # accounts you belong to
sacctmgr show assoc where user=$USER             # the same, in detail
```

Group accounts are named like `ag_<institute>_<group>` (live 2026-11-26).
A user can log in before their group leader has added them, but cannot run
jobs until then. A used-up group contingent lowers priority; it does not block.

Partitions are named `<nodetype>_<queue>` (for example `mlgpu_short`,
`sgpu_long`, `lm_devel`), confirmed with `sinfo -s` on 2026-11-26. The default
partition is `intelsr_devel`. Two extra partitions exist: `jupyter_default`
(2 h, on the `intelsr` nodes, for the JupyterHub) and `arm_short` (8 h, 2 ARM
nodes).

| Node type | Hardware per node | Nodes | Max nodes per job (devel/short/medium/long) |
|---|---|---|---|
| `intelsr` | 2x48-core Sapphire Rapids, 1 TB RAM | 192 | 2 / 32 / 16 / 16 |
| `lm` | same CPUs, 2 TB RAM | 22 (`lmnode[193-214]`) | 1 / 1 / 1 / 1 |
| `vlm` | same CPUs, 4 TB RAM | 5 | 1 / 1 / 1 / 1 |
| `sgpu` | 4x A100 80 GB (NVLink), 2x64-core EPYC Milan, 1 TB RAM | 32 | 2 / 8 / 4 / 4 |
| `mlgpu` | 8x A40 48 GB, 2x64-core EPYC Milan, 512 GB RAM | 24 | 2 / 4 / 2 / 2 |

| Queue | Time limit | Notes |
|---|---|---|
| `devel` | 1 hour | smoke tests go here |
| `short` | 8 hours | |
| `medium` | 1 day | max 128 `intelsr` nodes; max 48 GPUs occupied per user |
| `long` | 7 days | same limits as `medium` |

Shorter queues start sooner. Pick the shortest that fits.

All four queues of a node type run on the **same nodes**; only the time limit
differs. GPU nodes are shared between jobs (`ExclusiveUser=NO`): you request
GPUs, not nodes, and cores and memory follow the GPU count (`DefCpuPerGPU` 32
on `sgpu`, 16 on `mlgpu`). Marvin's own cap of 48 GPUs per user applies only
in `medium` and `long`; `devel` and `short` have none (live 2026-11-26).

### The group's rules for jobs (user, 2026-11-26)

1. **GPU budget: 4 GPUs** in running + pending jobs, counted as GPUs (never
   nodes) of any type, in every queue. It is a ceiling: request the fewest
   GPUs that do the job (see `hpc-agent-conduct`, "Request the minimum"),
   never a whole node by habit. Within it, submit without asking and
   tell the user what you submitted (job ID, partition, GPUs, time, output
   path). Above it, ask every time. Every job carries
   `#SBATCH --comment=claude-agent` so you can cancel your own jobs by ID
   without asking.
2. **Anything that fits in an hour goes to `devel`.**
3. **Nothing goes to `medium` or `long` without a sanity run first**: a
   reduced version of the same job on `devel`/`short`, **with the same
   `--job-name`**, that completed and showed: the job starts and uses its
   GPUs, output and logs land where expected, a checkpoint is written, and a
   resubmitted job **resumes** from it. Then the long job may go in without
   asking. A week-long run that cannot resume is the failure to avoid.
   Check the output yourself; a COMPLETED state alone proves only that the
   script exited 0.
4. **Prefer the GPUs that cost the group less.** Fair-share billing per GPU:
   A40 (`mlgpu`) 32, A100 (`sgpu`) 96 - an A100 costs three times as much.
   Use `mlgpu` unless the job needs an A100: more than 48 GB per GPU, NVLink
   for tensor-parallel work across GPUs, or the user asked for results as
   fast as possible. Say which you chose and why. Two A40s are often a
   better deal than one A100.

The guard hook enforces 1, and for 3 it asks unless `sacct` shows a job with
the same name COMPLETED on a `_devel`/`_short` partition in the last 7 days.
Whether that run really tested checkpoint and resume, and 2 and 4, are your
judgement.

Defaults that surprise people:

- Memory follows cores: asking for half a node's cores gives half its RAM.
- Cores follow GPUs: `--gpus=1` on an `sgpu` node gives 32 of 128 cores (and a
  quarter of the RAM); on `mlgpu`, 16 of 128.
- If you set cores by hand, **cores govern RAM**: `--gpus=1 --ntasks=4` gives
  only 4/128 of the node's memory. Set `--mem` explicitly in that case.
- Mail notifications only reach `@uni-bonn.de` addresses.

## Software and the dual stacks

Lmod modules built with EasyBuild under `/opt/software`. Everything exists
twice:

| Stack | Used on | Module path |
|---|---|---|
| INTEL | regular login nodes, `intelsr`, `lm`, `vlm` | `/opt/software/easybuild-INTEL/modules/all` |
| AMD | `login03`, `sgpu`, `mlgpu` | `/opt/software/easybuild-AMD/modules/all` |

The stack normally switches by node, but the submitting shell's `MODULEPATH`
leaks into jobs. An `Illegal instruction` crash is the typical symptom.

- For GPU work, **submit and install from `gpu.marvin.hpc.uni-bonn.de`**, or
  install inside a job on the target node type. The agent has no terminal
  for interactive jobs: build environments in a short batch job on the
  target node type's `devel` queue instead.
- Use `#SBATCH --export=NONE` followed by `unset SLURM_EXPORT_ENV` in the
  script. Tested 2026-11-26: a variable exported in the submitting shell did
  not reach the job, the job got the stack of the node it ran on, and `module`
  worked inside the batch script.
- Manual switch: `module unuse <one path>; module use <the other path>`.
- `module: command not found` means the shell is not a login shell (`bash -l`).

Python: `module load Miniforge3`, then your own conda env (never `base`), or a
venv on a module Python. **Anaconda, Miniconda and the `defaults` channel are
forbidden**; use conda-forge only. Installers run on a login node pick CPU-only
builds because there is no GPU there. Containers: Apptainer is available;
images cannot be built on Marvin, build elsewhere and copy the `.sif`.

## Storage

| Where | Path | Limit | Lifetime | Use for |
|---|---|---|---|---|
| Home | `/home/<user>` | 100 GB, no quota tool | persistent, **not backed up** | code, job scripts, small configs |
| Workspace (default) | `/lustre/scratch/data/<user>-<name>` | none per user (5 PB shared, HDD) | 90 days, 3 extensions (360 days max) | inputs, outputs, checkpoints |
| Workspace (SSD) | `/lustre/mlnvme/data/<user>-<name>` | 307 TB shared by everyone | same | jobs with heavy read/write |
| Node-local | `/tmp` inside a job (`TMPDIR=/tmp`) | private per job, on the node's NVMe (1.7 TB `xfs` on `intelsr`, shared space with other jobs on the node) | deleted at job end | venv unpacking, caches, tiny-file churn |

Workspaces (hpc-workspaces tools):

```bash
ws_list                                  # yours, with remaining days
ws_allocate <name> 90                    # ALWAYS give the duration; the default is 1 day
ws_allocate -F mlnvme <name> 90          # on the SSD filesystem
ws_extend <name> 90                      # repeat the same -F as at allocation
ws_release <name>                        # data is kept 21 days, then deleted
```

- **Creating, extending and releasing workspaces is the user's decision. Ask.**
- Suggest e-mail reminders (`~/.ws_user.conf` with `mail:` and `reminder:`).
- Nothing on Marvin is long-term storage. Results worth keeping go to the
  university's research data infrastructure (`sftp <uni-id>@fdi-sftp.uni-bonn.de`).
- Group members may share one workspace; never reorganise or delete in it
  without the owner's say.

## Lustre rules

Read `references/lustre.md` before creating many files, deleting a directory
tree, checking usage, or moving data between `scratch` and `mlnvme`. In short:

- Small files on `/lustre/scratch` are stored on the metadata targets (6 TB
  each, shared by all users). Hundreds of thousands of small files are a
  problem; millions are an incident.
- Usage check: `lfs quota -h -u $USER /lustre/` (yours) and `lfs quota -h -g <account> /lustre/` (the group's total; `id -Gn` lists your groups) - never `du` on a workspace. No user or group quota is set (live 2026-11-26: "default quota setting", limits 0); the numbers are for awareness and for spotting file-count growth.
- Deleting many files: `munlink`, not `rm -r`.
- Plain `ls`, not `ls -l`, on big directories.
- Environments and caches are the usual source of small files: pack them or
  unpack them on node-local `/tmp`.
