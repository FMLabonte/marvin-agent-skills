# HPC agent skills: review copy for the Marvin / HPC team

**Why you are getting this.** People have started to use AI coding agents
for their work on the clusters. An agent that does not know what it should
and should not do on a shared system can cause real problems. In AG Flek
(University of Bonn) we are building tooling around this, to minimise that
risk: written rules for the agent ("skills") and a small program that checks
its commands.

We collected agent guidelines from other HPC sites and used your
documentation and the other resources available to us to build the current
version. **Could you have a look and tell us whether any important security
consideration is clearly missing, and whether any of our settings seem
unreasonable?** Section 7 has a few concrete questions.

This repository contains only what concerns Marvin. Contact: Frederik
Labonté (AG Flek).

> **Disclaimer.** This does not promise safety. It collects best practices
> from your documentation and turns them into instructions and checks for an
> agent, to help keep it from overloading the cluster. The check program is a
> seat belt, not a security boundary. Your rules always take precedence, and
> the user stays responsible for everything run under their account.

## 1. The setup at a glance

The agent runs on the user's workstation and reaches the cluster only through
`ssh`. It is never installed or started on the cluster.

```mermaid
flowchart LR
    U["User<br/>(laptop or workstation)"] -->|instructs| A
    subgraph W["User's workstation"]
        A["AI agent"] --> H["Guard hook<br/>checks every shell command"]
        S["Skills<br/>(written rules)"] -.->|read by| A
    end
    H -->|"ssh, one shared connection"| L["Login nodes<br/>login01-03"]
    L -->|"sbatch"| Q["Slurm"]
    Q --> J["Job on worker nodes"]
```

Two layers do the work:

- **Skills** are written instructions the agent reads before acting. They
  shape its behaviour but cannot force it.
- **The guard hook** is a program that sees every shell command before it
  runs and can **block** it, **ask the user**, or let it pass. This is the
  part that is enforced.

## 2. What happens to every command

```mermaid
flowchart TD
    C["Agent wants to run a shell command"] --> Q1{{"Does it run on the cluster?<br/>(ssh to a cluster host)"}}
    Q1 -- no --> R1["Runs. Hook does nothing."]
    Q1 -- yes --> Q2{{"Matches a blocked pattern?<br/>(table in section 4)"}}
    Q2 -- yes --> D["BLOCKED<br/>agent is told why"]
    Q2 -- no --> Q3{{"Submits, changes or removes jobs,<br/>or is otherwise risky?"}}
    Q3 -- no --> R2["Runs<br/>(queries, ls, git, editing)"]
    Q3 -- yes --> Q4{{"Inside the standing limits?<br/>(section 5)"}}
    Q4 -- yes --> R3["Runs without a prompt.<br/>Agent reports what it did."]
    Q4 -- "no, or limits cannot be checked" --> K["USER MUST APPROVE<br/>prompt shows the reason"]
```

## 3. How a job submission goes on Marvin

Steps marked **HOOK** are enforced by the program. Steps marked **SKILL** are
written rules the agent follows.

```mermaid
flowchart TD
    S["Agent has a job to submit"] --> N{{"SKILL: fewest GPUs that do the job?<br/>A40 (mlgpu) before A100 (sgpu)<br/>unless the job needs the A100"}}
    N --> P{{"SKILL: fits in one hour?"}}
    P -- yes --> P1["Use the devel queue"]
    P -- no --> P2["Shortest queue that fits.<br/>A reduced version runs on<br/>devel or short first"]
    P1 --> L
    P2 --> L{{"HOOK: sbatch inside a shell loop<br/>or xargs?"}}
    L -- yes --> D["BLOCKED"]
    L -- no --> R{{"HOOK: more than 6 submissions<br/>in the last hour?"}}
    R -- yes --> K["USER MUST APPROVE"]
    R -- no --> A{{"HOOK: array above 20 tasks<br/>without a %N cap?"}}
    A -- yes --> K
    A -- no --> Z{{"HOOK: more than 50 jobs queued<br/>after this one?"}}
    Z -- yes --> K
    Z -- no --> G{{"HOOK: GPUs in running + pending jobs<br/>plus this request above 4?"}}
    G -- yes --> K
    G -- no --> M{{"HOOK: partition is _medium or _long?"}}
    M -- no --> X
    M -- yes --> T{{"HOOK: sacct shows a COMPLETED job<br/>with the same name on a _devel or<br/>_short partition in the last 7 days?"}}
    T -- no --> K
    T -- yes --> X["sbatch runs<br/>job tagged --comment=claude-agent"]
    X --> O["Agent reports job ID, partition,<br/>GPUs, time and output path"]
    O --> V["SKILL: wait with sbatch --wait or the job's log<br/>(no polling), then check every<br/>requested GPU is in use"]
```

## 4. What is enforced by the program

Applies to commands sent to Marvin over `ssh`. Source: [`hooks/hpc_guard.py`](hooks/hpc_guard.py);
its 270 test cases are in [`hooks/test_hpc_guard.py`](hooks/test_hpc_guard.py).

| The agent tries to | Result |
|---|---|
| Start compute on a login node: `torchrun`, `mpirun`, `mpiexec`, `vllm`, `ollama`, `jupyter`, `tensorboard`, `deepspeed`, `accelerate launch` | **Blocked** |
| Walk a shared tree: `find`, `du`, `tree`, `ls -R`, `grep -r`, `chmod -R`, `chown -R` on `/lustre`, `/lustre/scratch[/data]`, `/lustre/mlnvme[/data]`, `/home`, `/opt/software` or `/` | **Blocked** |
| Poll the scheduler: `watch squeue`, or a loop around `squeue`/`sacct`/`sinfo` sleeping less than 60 s | **Blocked** |
| Submit from a shell loop or `xargs` | **Blocked** |
| Install Anaconda/Miniconda or use the `defaults` channel | **Blocked** |
| `rm -r` on a Lustre filesystem root | **Blocked** |
| `rm -r` anywhere else under `/lustre` | User must approve; the prompt points to `munlink` |
| Run a Python/R/Julia script, `pytest`, or `make -j` above 8 on a login node | User must approve |
| Submit beyond a limit (see the flow chart above) | User must approve |
| `scontrol hold`, `release`, `requeue`, `suspend`, `resume` | User must approve |
| `scontrol update` of a GPU, node or CPU request | User must approve |
| `scancel` jobs it did not submit, or by filter (`-u`, `--name`, partition) | User must approve |
| `scancel` its own jobs by ID (checked against the job comment) | Allowed |
| Submit inside all limits | Allowed |

The same checks apply on every line of a multi-line command, in scripts
passed to a remote shell by here-document, to job files copied over with
`scp`/`rsync` in the same command, inside `bash -c` / `bash -lc`, behind wrappers such as
`nohup`, `env`, `nice` and `timeout`, and for commands on
`gpu.marvin.hpc.uni-bonn.de`. The hook fails closed: a
submission passes without a prompt only when the hook has read the whole
command and every job file in it. Several submits in one command are added
up, and anything it cannot read or count asks the user, as does a failure to
query Slurm.

**Scheduler queries the hook itself makes:** per submission one
`squeue --me -h -r -t PD,R,S,CF,RQ,RS -O Partition,tres-alloc`; for a
`_medium`/`_long` submission additionally one
`sacct -X -n -P -S now-7days -E now -s CD -o JobName,Partition`; per `scancel`
one `squeue --me -j <ids> -o '%i|%k'`. Nothing runs periodically.

### Known gap (TODO): CPU, memory and node requests are not limited

The hook limits GPUs, the number of submissions and queued jobs, and the
multi-day queues. It does **not** look at `--nodes`, `--ntasks`,
`--cpus-per-task`, `--mem` or `--exclusive`. Checked on 2026-11-27: a job
asking for 32 whole `intelsr` nodes (3,072 cores) for 8 hours, and an array of
20 tasks with 16 nodes each, both passed without a prompt. Sensible behaviour
for CPU-heavy work is not defined yet; until it is, only the written "request
the minimum" rule and Marvin's own per-queue limits apply.

**Not enforced, only written rules** (the agent is told to, nothing checks):
choosing `devel` for short work, A40 before A100, the content of the sanity
run (checkpoint written and resumed), verifying GPU use, never allocating,
extending or releasing a workspace without the user, file-count hygiene on
Lustre, `--export=NONE`, installing on the matching software stack.

## 5. Decisions currently in force

| Topic | Decision |
|---|---|
| Where the agent runs | On the user's workstation only. Commands reach Marvin through `ssh` with one shared connection; nothing is installed or left running on a login node |
| Accounts | Every job carries `--account=<group account>` and `--comment=claude-agent` |
| GPUs without asking | At most **4 in total**, counted as GPUs (not nodes) over running and pending jobs, in every queue. A fifth GPU always needs the user's approval |
| Fewest GPUs | The 4 are a ceiling. The agent starts with one GPU and must state a reason for each further one |
| Which GPUs | A40 (`mlgpu`, billing weight 32) before A100 (`sgpu`, weight 96), unless the job needs more than 48 GB per GPU, NVLink, or the user wants speed |
| Queues | Anything that fits in an hour goes to `devel`. `medium` and `long` only after a completed sanity run of a reduced version on `devel`/`short` under the same job name, which must also show that checkpointing and resuming work |
| Submissions without asking | Inside the limits: 6 per hour, 50 queued, arrays above 20 tasks only with a `%N` cap |
| Removing jobs | The agent may `scancel` its own tagged jobs by ID. Everything else asks |
| Software | Site modules first; Miniforge3 with conda-forge only; environments are built in a short batch job on the target node type, or from `login03` for the AMD/GPU stack; `--export=NONE` plus `unset SLURM_EXPORT_ENV` in every job script |
| Storage | Code and job scripts in home; data in workspaces; many-small-file work on node-local `/tmp`. Workspaces are created, extended and released only by the user. Usage from `lfs quota`, never `du` |
| Deleting | Recursive deletes on Lustre need approval and use `munlink` |
| Waiting for jobs | `sbatch --wait` or the job's own log. No `watch`, no polling loops |

## 6. What is where

| File | Content |
|---|---|
| [`skills/hpc-agent-conduct/SKILL.md`](skills/hpc-agent-conduct/SKILL.md) | Rules for any shared cluster: login nodes, filesystem I/O, file counts, polling, approvals. Loaded first |
| [`skills/slurm/SKILL.md`](skills/slurm/SKILL.md) | Slurm mechanics, not specific to Marvin |
| [`skills/marvin/SKILL.md`](skills/marvin/SKILL.md) | **Marvin facts and rules. This is the file we most want checked** |
| [`skills/marvin/references/lustre.md`](skills/marvin/references/lustre.md) | Lustre do's and don'ts: small files, deleting, usage checks |
| [`hooks/hpc_guard.py`](hooks/hpc_guard.py) | The guard hook (also contains the HTCondor checks used on BAF) |
| [`hooks/test_hpc_guard.py`](hooks/test_hpc_guard.py) | Its tests |

**Sources.** Agent guidelines published by other HPC sites; wiki.hpc.uni-bonn.de and hpc.uni-bonn.de, read 2026-11-25. The
wiki was running from the backup restored after 2026-11-19 and warned that
pages may be outdated, so numbers taken from it are the first thing to check.

**Checked on the live system on 2026-11-26**, read-only plus one 11-second
CPU job on `intelsr_devel`: partition names, time limits and node counts
(`sinfo`), accounts, QOS limits, workspace filesystems, `lfs quota`, the
INTEL/AMD module paths on `login01`/`login03`, Miniforge3 and Apptainer,
`--export=NONE` behaviour, per-job `/tmp` on node-local NVMe.

**Taken from the wiki and not verified:** maximum nodes per job for each
queue, the Lustre small-file behaviour, workspace lifetimes and extensions,
the home quota. We have no account on Bender, so its rules are not included
here.

## 7. Questions for you

1. **Is anything important missing?** Above all security considerations,
   and things you never want an agent to do on Marvin that we have not covered.
   If you have, or plan, guidance for agent use, we would adopt it.
2. **Query load.** One `squeue --me` per submission, one `sacct` over 7 days
   for long-queue submissions, occasional `sinfo`. Is that fine?
3. **Numbers from the restored wiki.** Are the per-queue limits in
   `skills/marvin/SKILL.md` current: maximum nodes per job, the 48-GPU cap in
   `medium`/`long`, and no per-user GPU cap in `devel`/`short`?
4. **GPU ceiling.** Is 4 GPUs without asking sensible for an agent, also in
   `long`? Would you rather see a different rule?
5. **Test runs on `devel`.** We send every job that fits in an hour, and a
   sanity run of every long job, to `devel`. Is that the intended use?
6. **Building environments.** We build Python environments in a short batch
   job on the target node type, or on `login03` for the AMD stack. Which do
   you prefer, and is there anything to avoid?
7. **Lustre.** Are the small-file and `munlink` recommendations in
   `references/lustre.md` still current? Is there a file count per user or
   group at which you would like to be asked first?
8. **Job tagging.** We mark agent-submitted jobs with
   `--comment=claude-agent`. Would another marker be more useful to you, for
   example to spot agent jobs in accounting?
9. **CPU limits.** Nothing in our tooling limits node, core or memory
   requests yet (see the known gap in section 4). What would you consider
   reasonable ceilings for one user's agent, per queue?
10. **Anything wrong or outdated** in `skills/marvin/SKILL.md`, and any of the
    settings in section 5 that seem unreasonable to you.

## 8. Trying it yourself

Install on the machine where the agent runs (the workstation, never the
cluster). Requires Python 3 and Claude Code.

```bash
git clone https://github.com/FMLabonte/marvin-agent-skills.git ~/marvin-agent-skills
mkdir -p ~/.claude/skills
for d in ~/marvin-agent-skills/skills/*/; do ln -sfn "$d" ~/.claude/skills/$(basename "$d"); done
python3 ~/marvin-agent-skills/hooks/test_hpc_guard.py      # expect all tests to pass
```

Then register the hook in `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "python3 ~/marvin-agent-skills/hooks/hpc_guard.py" }] }
    ]
  }
}
```

The hook recognises `ssh` targets named `marvin` or ending in
`.hpc.uni-bonn.de`. Limits and host patterns are environment variables listed
at the top of `hooks/hpc_guard.py`.

---
Licence: MIT, (c) 2026 Frederik Labonté, AG Flek, University of Bonn.
