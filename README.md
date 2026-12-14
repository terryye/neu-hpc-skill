# neu-hpc: a Claude Code skill for Northeastern's Explorer cluster

A skill that teaches Claude Code (or any agent that reads Agent Skills) how to use Northeastern University's Explorer HPC cluster: connecting, Slurm jobs and GPUs, storage, data transfer, the shared PyTorch container, and cluster etiquette. It also covers running a local project or course assignment on the cluster end to end.

It distills the [Research Computing docs](https://rc-docs.northeastern.edu/en/latest/) and adds what was checked on the live cluster (late 2026), where the docs were wrong or silent: partition limits, GPU types, the login node's CPU cap, slow small-file IO on shared storage, and an `sbatch` failure that still creates the job.

## Install

In Claude Code:

```
/plugin marketplace add terryye/neu-hpc-skill
/plugin install neu-hpc@neu-hpc-skill
```

On Claude Code 2.1.275 or later, one line does both: `/plugin install neu-hpc --marketplace terryye/neu-hpc-skill`. Updates come with `/plugin marketplace update neu-hpc-skill`.

Without the plugin system, copy the skill folder instead: into `~/.claude/skills/` for all your projects, or a project's `.claude/skills/` for one.

```bash
git clone https://github.com/terryye/neu-hpc-skill.git
cp -r neu-hpc-skill/skills/neu-hpc ~/.claude/skills/
```

For the Claude app, zip `skills/neu-hpc` and upload it as a custom skill.

Claude then uses it whenever you mention Explorer, NURC, Research Computing or a Northeastern cluster job. To let it run commands on the cluster, set up passwordless SSH to `login.explorer.northeastern.edu` first (the skill explains how).

## Contents

- `.claude-plugin/`: the plugin and marketplace manifests
- `skills/neu-hpc/SKILL.md`: the guide itself
- `skills/neu-hpc/references/doc-index.md`: which RC doc page answers what
- `skills/neu-hpc/references/storage-and-data.md`: storage, quotas and transfers in more depth

Limits and versions change. The skill tells Claude to check the live cluster (`sinfo`, `module avail`) when a value matters.

Not affiliated with or endorsed by Northeastern University Research Computing. For help with the cluster itself, contact RC: https://rc.northeastern.edu/support/gettinghelp/

## License

MIT, see [LICENSE](LICENSE).
