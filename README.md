<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/takatuf-logo-dark.svg">
    <img src="assets/takatuf-logo.svg" alt="Takatuf تكاتف" width="380">
  </picture>
</h1>

**Share idle GPUs with people you trust.**

Takatuf (تكاتف) means standing shoulder to shoulder. The idea is simple: people who know each other lend out the GPUs in their laptops, desktops and mini PCs when nobody is using them.

Anyone can create a private **cluster**, invite the people they trust, and share GPUs within it. You only ever see the clusters you created or were invited to.

> **Status: design only.** Nothing is built yet. We are publishing the design first because we want it challenged before we write code. See [How to give feedback](#how-to-give-feedback).

## The problem

Many people own a good GPU that sits idle most of the day. Many of the same people sometimes need more GPU than they have, for an evening of transcription, a fine-tune or a batch of images. Cloud GPUs solve this with money. Public GPU marketplaces solve it with strangers. We want a version that runs on trust between people who know each other.

## How it would work

1. **Create a cluster, or join one by invitation.** Whoever creates it is the admin and chooses who to invite. One account can belong to several clusters.
2. **Share a device.** You install a small app, pick which clusters it serves, and set the rules. It notices when you are using the machine and stays out of your way.
3. **Submit a job.** You, or your coding agent, describe what to run. A scheduler finds a free machine in that cluster.
4. **The job runs in a sandbox.** If the owner comes back, the job stops and continues later on another machine from its last checkpoint.

```mermaid
flowchart LR
    subgraph cluster["One cluster"]
        M["Member or their<br/>coding agent"] -->|submits a job| O["Scheduler<br/>picks a free machine"]
        D["Owner app"] -->|free or busy| O
        O -->|job| D
        D --> S["Sandbox on the<br/>owner's machine"]
    end
```

## What we care about

- **The owner comes first.** A job never competes with the person who owns the machine. It gets the whole GPU or none of it.
- **Clusters are private.** Members of one cluster cannot see another, or even find out that it exists.
- **Coding agents are full users.** Tools like Claude Code should be able to check capacity, submit work and read results, within limits their owner sets.
- **Honest security.** We protect owners from jobs as well as we can. We cannot hide a job from the person whose machine runs it, and we say so. Read the [security model](docs/security.md).
- **Easy to join.** Adding a device should take minutes on Linux or Windows, with Macs to follow.

## The design

| Document | What it covers |
|---|---|
| [Objectives](docs/objectives.md) | What we want, what we will not do, and how we will know it works |
| [Architecture](docs/architecture.md) | The parts, where they run, and how they connect |
| [Clusters](docs/clusters.md) | Private groups, admins, invitations, and how clusters are kept apart |
| [Devices and jobs](docs/devices-and-jobs.md) | Adding a device, submitting a job, scheduling, and how coding agents fit in |
| [Security](docs/security.md) | Who we protect from whom, and what we cannot protect |
| [Decisions](docs/decisions.md) | The main choices so far, why we made them, and what would change our minds |
| [Roadmap](docs/roadmap.md) | What we would build first, and when each step counts as done |
| [Open questions](docs/open-questions.md) | Where we most want your help |

## How to give feedback

Please open an issue. The most useful feedback right now is:

- a way the [security model](docs/security.md) fails that we have missed
- experience with GPU sandboxes on Linux, Windows (WSL) or macOS
- a reason you would, or would not, let a friend's job run on your machine
- an existing project that already does this well

"This won't work because..." is very welcome. We are not looking for code yet. [CONTRIBUTING.md](CONTRIBUTING.md) has the details.

## Related projects

- [open-gpu-mesh](https://github.com/old-stock/open-gpu-mesh) is the closest project we found: a self-hosted way to pool friends' GPUs and run containers on them. Its scheduling rules shaped our thinking.
- [MeshLLM](https://github.com/Mesh-LLM/mesh-llm) pools machines to serve language models.
- [HTCondor](https://htcondor.org) has been running jobs on idle desktops for decades.
- [Helium](https://github.com/HeliumXChain/Helium) and [Kinetic](https://github.com/fsagrahari23/kinetic) also aim at sharing GPUs within a community. We have not studied them closely yet.

## Licence

[Apache 2.0](LICENSE).
