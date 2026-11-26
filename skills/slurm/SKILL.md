---
name: slurm
description: How to use the Slurm scheduler well - writing sbatch scripts, interactive jobs, job arrays, GPU requests, waiting for and inspecting jobs, efficiency checks and troubleshooting. Use for any task that submits, monitors, debugs or cancels jobs on a Slurm cluster (sbatch, srun, squeue, sacct, scancel). Cluster-agnostic; pair it with hpc-agent-conduct and the cluster skill (marvin, bender).
---

# Slurm

Generic mechanics only. Partition names, accounts, limits and paths come from
the cluster skill and from the live system. Follow `hpc-agent-conduct` for
what needs approval and how often to query.

## Discover, do not guess

```bash
sinfo -s                                   # partitions, time limits, node counts
sinfo -p <partition> -o '%P %a %l %D %c %m %G'   # one partition in detail
scontrol show partition <partition>        # limits, defaults
sshare -U                                  # your accounts and fair-share
sacctmgr -nP show assoc where user=$USER format=account,partition,qos
```

## Batch script skeleton

```bash
#!/bin/bash
#SBATCH --job-name=<name>
#SBATCH --partition=<partition>
#SBATCH --account=<account>          # where the site requires it
#SBATCH --time=0-01:00:00            # D-HH:MM:SS; shortest queue that fits
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G                    # omit to take the site default
#SBATCH --gpus=1                     # or --gres=gpu:<type>:<n>
#SBATCH --output=logs/%x-%j.out      # the directory must already exist
#SBATCH --export=NONE                # clean environment, reproducible

set -euo pipefail
unset SLURM_EXPORT_ENV               # needed with --export=NONE so srun steps inherit the job env

module purge
module load <modules>

srun python -u train.py
```

- `--time` is a hard kill. Add a margin (1.5-2x a measured run), but a shorter
  request schedules sooner.
- `--output` paths are not created for you; a missing directory makes the job
  fail silently at start.
- `python -u` (or `PYTHONUNBUFFERED=1`) so logs appear while the job runs.
- Command-line options to `sbatch` override `#SBATCH` lines, which is handy for
  a short test of the same script: `sbatch --time=10 --partition=<devel> job.sh`.

## Interactive work

```bash
srun --partition=<devel> --time=1:00:00 --cpus-per-task=4 --gpus=1 --pty /bin/bash
```

Exit the shell as soon as you are done; an idle interactive job blocks the
resources.

## Many tasks: arrays with a cap

```bash
#SBATCH --array=0-199%10             # 200 tasks, at most 10 running
#SBATCH --output=logs/%x-%A_%a.out
srun python run.py --index "$SLURM_ARRAY_TASK_ID"
```

Tasks shorter than a few minutes should be batched inside one task (loop over a
chunk) rather than each becoming a job. Chain stages with
`sbatch --dependency=afterok:<jobid> next.sh`.

## Waiting and inspecting

Prefer one blocking call or the job's own log over repeated queries.

```bash
sbatch --wait job.sh                 # returns when the job ends, exit code = job's
squeue --me                          # only your jobs; never bare squeue in a loop
squeue --me --start                  # estimated start of pending jobs
scontrol show job <id>               # full detail while pending/running
tail -n 50 logs/<name>-<id>.out      # progress comes from the log, not the scheduler
sacct -j <id> -o JobID,State,ExitCode,Elapsed,MaxRSS,ReqMem,AllocTRES%40
seff <id>                            # CPU and memory efficiency after the job ends
```

Keep `sacct` narrow: always pass `-j <id>` or a short `-S` start time. Wide
`sacct` queries load the accounting database.

Pending reasons (`squeue --me -o '%i %T %r'`): `Priority`/`Resources` mean
wait; `QOSMax*`/`AssocMax*` mean a per-user or per-group limit; `ReqNodeNotAvail`
often means a maintenance window - check `scontrol show reservation`;
`PartitionTimeLimit` means `--time` exceeds the partition limit.

## GPU jobs

- Verify the GPUs are used: `srun --jobid=<id> --overlap nvidia-smi` shortly
  after start, or log `torch.cuda.device_count()` at startup.
- Slurm sets `CUDA_VISIBLE_DEVICES`; do not override it.
- Match CPU request to data-loader workers; the site default per GPU is usually
  sensible.
- Multi-GPU single node: `--nodes=1 --gpus=<n>` with
  `torchrun --nproc_per_node=<n>`; derive the count from
  `$SLURM_GPUS_ON_NODE` rather than hard-coding it.

## Resilience

- Checkpoint periodically and resume from the latest checkpoint at start.
- To get a warning before the time limit: `#SBATCH --signal=B:USR1@300` and
  `trap` the signal in the batch script to write a checkpoint.
- `--requeue` plus resume logic lets a job survive node failure.

## Changing and cancelling (ask first; your own tagged jobs may be cancelled by ID - see hpc-agent-conduct)

```bash
scancel <id>                         # one job
scancel <id>_[5-9]                   # part of an array
scontrol update jobid=<id> TimeLimit=...   # only reductions are allowed for users
scontrol hold <id>; scontrol release <id>
```

Never run `scancel --me` or `scancel -u $USER` without the user confirming that
every job should go.

## Common failures

| Symptom | Usual cause |
|---|---|
| Job ends at once, no output | `--output` directory missing, or script not found from the submit dir |
| `OUT_OF_MEMORY` / `oom_kill` | `--mem` too low; check `MaxRSS` in `sacct` |
| `TIMEOUT` | `--time` too short; resume from checkpoint |
| `Illegal instruction` | binary or module built for a different CPU type than the node |
| `Invalid account or account/partition combination` | wrong `--account`; check `sshare -U` |
| `module: command not found` | not a login shell; start the script with `#!/bin/bash -l` or `source /etc/profile` |
