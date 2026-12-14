---
name: neu-hpc
description: Use Northeastern University's Explorer HPC cluster (Research Computing, rc-docs.northeastern.edu) - connect over SSH or Open OnDemand, write and submit Slurm jobs (srun/sbatch/arrays/dependency chains), request GPUs (H200, A100, V100, multigpu), pick partitions, manage /home /scratch /projects storage, transfer data (xfer.discovery.neu.edu, Globus), set up Python/PyTorch via RC's shared container, load modules, run Apptainer, diagnose slow or timed-out jobs, and follow cluster etiquette (login node rules, IdleBot, scratch purge). Also covers taking a user's local project or course assignment and running it end to end on the cluster. Make sure to use this skill whenever the user mentions Northeastern HPC, NURC, Explorer cluster, Discovery cluster, Research Computing, `login.explorer.northeastern.edu`, or wants to run, debug, or optimize any job, training run, or homework on a Northeastern cluster, even if they never say "HPC".
---

# Northeastern University HPC (Explorer)

Explorer is Northeastern's Research Computing (RC) Slurm cluster. It replaced the older "Discovery" cluster. This skill distills the official docs at https://rc-docs.northeastern.edu/en/latest/ so you can give correct, cluster-specific commands instead of generic Slurm advice.

The docs change (partitions, module versions, GPU types). Treat the values below as a strong default, and when a user's task depends on a precise limit or version, verify on the cluster (`sinfo`, `module avail`, `module show`) or re-fetch the relevant doc page listed in `references/doc-index.md`.

## Mental model

- **Login node**: for editing, submitting jobs, light file ops only. CPU-intensive work here is prohibited and bots flag it. Everything heavy goes through Slurm. Each user is also capped by a cgroup at 0.4 of one CPU core on the login node (`cpu.max = 40000 100000`, verified Oct 2026; there is no `ulimit -t` CPU time limit). Anything heavy there, including large `scp`/`rsync` (SSH encryption costs CPU), is throttled as well as against policy.
- **Compute nodes**: reached via `srun` (interactive) or `sbatch` (batch). They have outbound internet (Hugging Face, PyPI and download.pytorch.org were all reachable), and a large, fast local `/tmp` (~800 GB free on the nodes seen) that is the right place for scratch-heavy small-file work within a job.
- **Transfer node**: `xfer.discovery.neu.edu` is the only place to move data to/from the cluster (the hostname kept the old Discovery name). It uses the same SSH key as the login node, but its host key must be accepted once (`ssh -o StrictHostKeyChecking=accept-new ...`) before non-interactive `rsync` works.
- **Storage**: `/home` (small, fixed quota), `/projects` (group space, performant, quota in TB and inodes), `/scratch/<user>` (temporary, not backed up, purged monthly).

## Connecting

```bash
ssh <username>@login.explorer.northeastern.edu       # Northeastern username and password
ssh -Y <username>@login.explorer.northeastern.edu    # X11 forwarding (macOS needs XQuartz)
```

- Open OnDemand (browser GUI, Jupyter, file explorer, desktop): `ood.explorer.northeastern.edu`. Guide: https://rc.northeastern.edu/ood/
- Passwordless SSH: `ssh-keygen -t rsa` locally, then `ssh-copy-id -i ~/.ssh/id_rsa.pub <user>@login.explorer.northeastern.edu`. For an agent that must run commands non-interactively, this is a prerequisite; ask the user to set it up (docs do not mention VPN or Duo requirements, so if connection fails, check https://rc.northeastern.edu/support/gettinghelp/).
- The user needs an RC account first. Alumni/graduates need a sponsored account (see FAQ in doc index).

## Running jobs

Priority is fair-share: group historical usage, job size (smaller is better), and queue wait time all matter. Requesting less (time, memory, CPUs, GPUs) makes jobs start sooner, so right-size requests.

### Partitions

| Partition | Notes |
|---|---|
| `debug` | max 00:20:00, for quick tests |
| `express` | short quick jobs (limit not stated in docs, check `sinfo`) |
| `short` | max 2 days on the live cluster (docs say 24h); default for most CPU work |
| `gpu-interactive` | 1 GPU, default 1h / max 2h, no approval |
| `gpu-short` | 1 GPU, default 1h / max 2h |
| `gpu` | 1 GPU per job, up to 4 per user, default 4h / max 8h |
| `multigpu` | up to 8 GPUs per job, default 4h / max 24h, **approval required** |

Run `sinfo -p <partition>` for live state. Longer-running partitions may exist beyond this list; check `sinfo -s`.

### Interactive (srun)

```bash
srun -N 1 -n 1 -p short --pty bash
srun --partition=short --nodes=1 --ntasks=1 --cpus-per-task=4 --mem=8G --time=01:00:00 --pty /bin/bash
srun --partition=short --nodes=1 --ntasks=1 --x11 --mem=2G --time=00:30:00 --pty /bin/bash   # X11
srun --partition=gpu-interactive --nodes=1 --ntasks=1 --gres=gpu:1 --mem=4GB --time=01:00:00 --pty /bin/bash
```

Many admin tools (`check-quota`, `project`, `project-storage`) must be run from a short-partition node: `srun -p short --constraint=ib --pty bash`.

Ending an interactive session: `exit` (or Ctrl-D) in the `srun --pty` shell ends the job and frees the resources. Confirm with `squeue -u $USER` (a brief `CG` state is normal) and `scancel` anything left over. The exceptions:
- **`salloc`**: it holds the allocation until you exit the shell `salloc` itself opened.
- **`tmux` / `screen` on the login node**: detaching keeps the job running, and keeps its GPU, until the time limit.
- **Dropped SSH connection**: the session is usually killed, but check `squeue` after reconnecting.

For anything longer than a few minutes, prefer `sbatch`. A batch job survives the SSH connection dropping; an `srun` started over SSH dies with it.

### Batch (sbatch)

```bash
#!/bin/bash
#SBATCH --job-name=myjob
#SBATCH --partition=short
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=04:00:00
#SBATCH --output=%x.%j.out
#SBATCH --error=%x.%j.err
# #SBATCH --mail-user=<you>@northeastern.edu
# #SBATCH --mail-type=ALL

module load <module>/<version>     # load modules here, not in ~/.bashrc
./my_program
```

Submit with `sbatch job.sh`. Only request multiple nodes if the program actually supports it (MPI etc.). Add `--constraint=ib` to land on InfiniBand nodes (faster IO and multi-node).

### Job arrays

```bash
#SBATCH --array=1-600%20          # 600 tasks, 20 at a time
#SBATCH --output=out_%A_%a.out    # %A = array job id, %a = task id
# use $SLURM_ARRAY_TASK_ID in the script
```

Resource directives apply per task, not to the whole array. Max 50 running jobs at once per user account, so use `%N` throttling.

### Monitor and manage

```bash
squeue -u $USER            # my jobs
sinfo -p <partition>       # partition state
sinfo -p <partition> -t idle --Format=gres,nodes   # idle GPUs/nodes
scancel <jobid>            # cancel one
scancel -u $USER           # cancel all mine
```

`sacct -j <id> --format=JobID,State,Elapsed,ReqMem,NodeList` and `seff <id>` are both installed (verified) and are the way to do post-mortems.

- **Slow job, or one that hit `TIMEOUT`?** Compare compute time with storage time: `sacct -j <id> -o JobID,State,Elapsed,TotalCPU,MaxRSS,MaxDiskRead,MaxDiskWrite`. If `TotalCPU` is tiny next to `Elapsed` (for example 1.5 min of CPU in 2 h) while disk read/write is many GB, the job is waiting on storage, not computing. More time or CPUs will not help; move the small-file work to node-local `/tmp` or into a container (see Software).
- **Look inside a running job**: `srun --jobid=<id> --overlap ps -u $USER -o pid,etime,pcpu,args` runs a command on the job's node. It fails once the job is completing.

## GPUs

Syntax: `--gres=gpu:<type>:<count>`. Types seen on the live cluster: `h200` (8 per node), `a100`, `v100-sxm2`, `v100-pcie`, `t4`; older `k40m`/`k80` appear in the docs and many programs do not work on them. List live types with `sinfo -o "%P %l %G" -p gpu`. Current inventory: https://rc.northeastern.edu/compute/

```bash
# Interactive H200
srun --partition=gpu-interactive --nodes=1 --pty --gres=gpu:h200:1 --ntasks=1 --mem=4GB --time=01:00:00 /bin/bash
```

```bash
#!/bin/bash
#SBATCH --partition=gpu
#SBATCH --nodes=1
#SBATCH --gres=gpu:h200:1
#SBATCH --time=01:00:00
#SBATCH --job-name=gpu_run
#SBATCH --mem=4GB
#SBATCH --ntasks=1
#SBATCH --output=myjob.%j.out
#SBATCH --error=myjob.%j.err
```

- Naming a specific GPU type can lengthen the wait; omit the type (`--gres=gpu:1`) if any GPU will do.
- `gpu-interactive` is 1 GPU only and cannot reserve every CPU on a node.
- Check the GPU is visible with `nvidia-smi` on the node.
- Job teardown can take a minute or more after the script exits (state `COMPLETING`); that is normal. If a node keeps jobs stuck in `COMPLETING` or they hit `TIMEOUT` despite the script finishing, avoid it with `--exclude=<node>` and report it to RC.
- **multigpu access**: submit the HPC Partition Request form (Partition Type "Multigpu"). RC grants a test reservation to run on 1, 2, 4, 8 GPUs; scaling efficiency should be generally over 0.5 at the max GPU count. Permanent access follows evaluation.
- **IdleBot**: GPU jobs on public nodes that sit under-utilized get an email at 15 minutes and are cancelled at 60 minutes. Utilization graph is saved to `/scratch/<user>/idle_bot_graphs/<job_id>.png`; `gpu-logs` shows GPU logs for 7 days after the job. Do not leave interactive GPU sessions idle; make sure data loading does not starve the GPU.

## Storage and data

| Location | Use | Notes |
|---|---|---|
| `/home/<user>` | dotfiles, code, small files | fixed quota, cannot be increased: 0.07 TiB (~75 GB) of disk and 1M files soft / 1.5M hard (verified with `check-quota`, Oct 2026). Check: `check-quota /home/<user>` on a short node |
| `/projects/<project>` | long-term group data, conda envs, containers | quota in TB and inodes. Check: `project-storage --project <name>` |
| `/scratch/<user>` | temporary job output | not backed up, monthly purge; move keepers to `/projects` promptly |

**Students often have no personal `/projects` space.** `groups` may show only course groups, and `/projects/courses` is shared. Then `/scratch/$USER` is the working area. Remember it is purged monthly, and copy results off (via the transfer node) once a run is done.

Pip, Hugging Face and Apptainer all cache under `~/.cache` by default, so a single `pip install torch` left 1.1 GB there. In jobs, redirect them: `PIP_CACHE_DIR`, `HF_HOME` and `APPTAINER_CACHEDIR` to `/scratch` or node `/tmp`.

Reduce home usage: keep conda envs in `/projects`, `conda clean --all`, `apptainer cache clean all`, avoid `pip install --user` (fills `~/.local`), find hogs with `du -shc .[^.]* ~/*`.

Project membership (run from a short node; PIs manage):

```bash
project <name> view members
project <name> add members user1,user2
project <name> remove members user1
groups <username>
```

More in `references/storage-and-data.md`.

### Transfers (always via `xfer.discovery.neu.edu`)

```bash
scp file <user>@xfer.discovery.neu.edu:/scratch/<user>
scp -r <user>@xfer.discovery.neu.edu:/scratch/<user>/results .
rsync -av data/ <user>@xfer.discovery.neu.edu:/scratch/<user>/data
rsync -av <user>@xfer.discovery.neu.edu:/scratch/<user>/results .
```

Prefer `rsync` for big or resumable transfers. For very large data use Globus (endpoint "Discovery Cluster"; note `/projects/foo` appears as `/work/foo` in Globus). Transfers cannot be initiated from login or compute nodes.

## Software

```bash
module avail
module load anaconda3/2024.06       # always pin versions
module list / module show <m> / module purge / module swap <a> <b>
```

- Do not put `module load` or conda init in `~/.bashrc`; it breaks apps and OOD. Put environment setup in a script and `source` it inside the job. Back up first: `cp .bashrc .bashrc-default`.
- **Conda** (the docs' recommendation): `conda create --prefix=/projects/<proj>/envs/<name> python=3.11`, then `source activate /projects/<proj>/envs/<name>`. Never auto-initialize conda on shell startup. For PyTorch and other big ML stacks, first check the shared container below. Building large envs on shared storage can be extremely slow.
- **MPI**: modules `OpenMPI/4.1.6`, MPICH 4.3.0b1. Compile with `mpicc`/`mpicxx`, run `mpirun -n 4 ./prog` inside an sbatch with `--ntasks=4`.
- **Compilers/R**: R packages needing C++17 want `module load gcc/11.1.0` plus a `~/.R/Makevars`. MATLAB: `module load matlab/R2024b`.
- **Spack** (user installs): clone into `/projects/<proj>/spack`, source `share/spack/setup-env.sh`, build on a compute node.
- Software built on Discovery must be recompiled for Explorer.

### Containers (Apptainer, interchangeable with `singularity`)

```bash
export APPTAINER_CACHEDIR=/projects/<proj>/apptainer/cache   # keep cache out of /home
export APPTAINER_TMPDIR=/projects/<proj>/apptainer/tmp
apptainer pull image.sif docker://repo/image:tag      # pin tags, avoid "latest"
apptainer exec -B /projects:/projects,/scratch:/scratch image.sif <cmd>
apptainer exec --nv ...                                 # standard Apptainer flag for GPU passthrough
```

Prebuilt images: `/shared/container_repository/explorer/` (AFNI, FSL, FreeSurfer, GATK, STAR, Trinity, RStudio, pytorch, tensorboard, ...). Pull on a compute node: `srun --constraint=ib -p short ...`. `--nv` (GPU passthrough) is verified working on an H200 node.

### Python / PyTorch: prefer the shared container over a venv

`/home` and `/scratch` are both network filesystems. They handle a few big files well but are very slow with many small ones, because every file creation costs network round trips. Both were measured:
- `/scratch`: a `pip install torch` venv spent over 2 hours in IO wait (1.5 min of CPU) and never finished.
- `/home`: installing `diffusers` (about 1,000 files, 167 MB) took about 20 minutes, with 14 seconds of CPU for the whole job.

`/projects` is likely the same, but it has not been measured. Node-local `/tmp` is fast, but it is per node and wiped when the job ends.

Rule for where files go:
- **Small and exactly reproducible** (pip packages pinned to a version): install into node `/tmp` at the start of every job. It takes seconds.
- **Big, slow to fetch, or unique** (model weights, datasets, code, outputs): keep in `/home` or `/scratch`. A multi-GB model is only a handful of files, so it is fine there.

Use RC's PyTorch image rather than building an env; it is one file, so it loads quickly:

- `/shared/container_repository/explorer/pytorch/pytorch_training.sif` (verified Oct 2026): Python 3.12, torch 2.14.1+cu126 (sm_70 to sm_90, so V100 through H200), numpy, datasets, transformers, huggingface_hub, tqdm, matplotlib. Not included: reportlab, pytest. Check the current contents before relying on this list.
- Install any missing small packages per job onto the node's local `/tmp` (hundreds of GB, fast), not shared storage:

```bash
SIF=/shared/container_repository/explorer/pytorch/pytorch_training.sif
EXTRA=/tmp/$USER-$SLURM_JOB_ID/pylib
trap 'rm -rf /tmp/$USER-$SLURM_JOB_ID' EXIT
export APPTAINERENV_PYTHONPATH=$EXTRA                     # APPTAINERENV_X sets X inside the container
export APPTAINERENV_HF_HOME=/scratch/$USER/.hf_cache      # keep HF downloads out of /home
run() { apptainer exec --nv -B /scratch:/scratch -B /tmp:/tmp "$SIF" "$@"; }
run pip install -q --target "$EXTRA" reportlab pytest
run python train.py
```

- Use `pip install --no-deps --target` so pip does not put a second copy of the container's torch, transformers or huggingface_hub ahead of it. With `--no-deps` you must list any missing dependencies yourself. `diffusers` 0.42.1 needed `requests urllib3 idna charset-normalizer certifi` added, and without them it failed at import with `PackageNotFoundError: requests`.
- If you must build an env anyway, do it on a node's local `/tmp` and set `PIP_CACHE_DIR` off `/home` (pip otherwise drops a GB-scale cache in `~/.cache/pip`).

## Running a user's local project on the cluster

This recipe worked end to end: a data pipeline on CPU, then GPU training that depends on its output.

1. **Read the project first**: the README, the entry points, the requirements, and which outputs are generated. Look for code that skips or resumes finished work (for example "finished runs are skipped"). Copying old outputs along with it means the re-run silently does nothing.
2. **Copy code only**, through the transfer node, excluding generated outputs, `.git` and venvs. The user's local results stay untouched:
   `rsync -a --exclude .git --exclude .venv --exclude __pycache__ --exclude '<outputs>' ./ <user>@xfer.discovery.neu.edu:/scratch/<user>/<proj>/`
3. **Environment**: use the shared PyTorch container plus per-job `/tmp` extras (see above). Check that the container's versions satisfy the requirements file.
4. **Smoke test** with the project's small mode in a short `srun` (minutes), using a throwaway output dir.
5. **Submit the real stages as `sbatch` jobs chained with `afterok`**, with logs in one directory (see below).
6. **Verify the outputs against the task's requirements**, not just the exit code. For example, check that the corpus is at least 1 GB after cleaning, that the tests pass, and that the metrics are comparable to a previous run. Report any differences you have not explained.
7. **Tell the user where the results live** (scratch is purged) and what has not been copied back.

If the user asks for a code change while jobs are queued, `scontrol hold` them, make and smoke-test the change, re-sync, then `scontrol release`.

## Multi-step pipelines

- Chain jobs so each starts only if the previous one succeeds: `A=$(sbatch --parsable a.sh); sbatch --dependency=afterok:$A b.sh`. If A fails, B is removed from the queue automatically and must be resubmitted.
- **A failed `sbatch` may still create the job.** `sbatch: error: Batch job submission failed: Unexpected message received` came up repeatedly, and the job sometimes appeared anyway, even minutes later. Retrying naively ran the same batch three times at once. Safe pattern:
  - Give every submission of a batch the same `--job-name` and add `--dependency=singleton`, so copies can never run at the same time.
  - In the job script, exit immediately unless `$SLURM_JOB_ID` is the lowest ID with that name (`sacct -n -X -u $USER --name=$SLURM_JOB_NAME -S now-7days -o JobID | sort -n | head -1`).
  - Make the work resumable (skip outputs that already exist).
- **Track jobs with `sacct`, not `squeue`.** `squeue -j <id>` errors once a job leaves the queue, which made a wait loop spin forever. Poll `sacct -n -X -P -j <id> -o State` until the state is no longer PENDING, RUNNING or COMPLETING. `sacct` only shows jobs from today by default, so add `-S now-7days` when looking up by name.
- `scontrol hold <id>` / `scontrol release <id>` pause and resume pending jobs (useful when the code still needs a fix).
- Run the program's smoke or small mode as a short `srun` first; it surfaces bugs in minutes instead of after a long queue wait.
- Log to a fixed directory with `--output=/scratch/$USER/<proj>/logs/%x.%j.out` (and `--error` to the same file) so every job's log is in one place.

## Etiquette and robustness

- Never run heavy work on login nodes. Use srun/sbatch.
- Release allocations you are not using; bots watch for idle resources.
- **Checkpoint** anything over a few hours (every 10-15 min, validated, named with epoch/date). Patterns: `--array=1-10%1` chained jobs with app restart flags, PyTorch `torch.save` of model plus optimizer, DMTCP for unmodified programs. Partition time limits make this essential.
- Teaching a course on Explorer? See the Courses section in the doc index.

## Getting help

- RC support: https://rc.northeastern.edu/support/gettinghelp/ , `rchelp@northeastern.edu`, ticket form https://bit.ly/NURC-Assistance
- Notable: annual MGHPCC shutdown (announced for June 15-19, 2026).

## Working style when helping a user

1. Identify what they run (CPU, GPU, MPI, array), duration, memory, and data size, then pick the partition and minimal resources.
2. Give copy-pasteable sbatch/srun with the right partition, `--time`, `--mem`, and output paths.
3. Put big data, envs, and containers in `/projects` or `/scratch`, not `/home`.
4. If a limit or version matters and you are unsure, say so and point to the doc page (see `references/doc-index.md`) or the verifying command rather than guessing.
5. Check the live cluster when it matters. The docs were wrong or incomplete on several points: the `short` limit, the GPU types, and whether `sacct`/`seff` are installed.

### Driving the cluster from an agent

- Run remote commands with `ssh -o BatchMode=yes -o ConnectTimeout=15 <user>@login.explorer.northeastern.edu '<cmd>'`. BatchMode fails fast instead of hanging on a password prompt. Use the transfer node for `rsync`/`scp`.
- To wait for a job, poll `sacct` with short SSH calls in a local loop, and tolerate failed calls: the SSH connection dropped several times during long waits. `sacct -n -X -P -j $ID -o State` keeps reporting after the job leaves the queue, while `squeue -j` starts erroring. If the watcher itself is killed, the job is unaffected; check `sacct` again.
- Use `sbatch --parsable` to capture job IDs for dependencies and monitoring.
- Batch jobs are more robust than `srun` over SSH for anything long, such as environment setup, because they do not depend on the SSH session staying up.
