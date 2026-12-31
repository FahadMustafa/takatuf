<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/takatuf-logo-dark.svg">
    <img src="assets/takatuf-logo.svg" alt="Takatuf تكاتف" width="380">
  </picture>
</h1>

**Share idle GPUs with people you trust.**

Takatuf (تكاتف) is Arabic for standing shoulder to shoulder. People who know each other lend out the GPUs in their laptops, desktops and mini PCs whenever nobody's using them.

Anyone can create a private group, which we call a **cluster**, and invite the people they trust. You'll only ever see the clusters you created or were invited to.

> **Status: design only.** There's no code yet. We're publishing the design first so people can poke holes in it while changing our minds is still cheap. See [How to give feedback](#how-to-give-feedback).

## The problem

A good GPU in a home PC does nothing for most of the day. Then one evening its owner needs more GPU than they have, for a pile of audio to transcribe, a fine-tune or a batch of images. They can pay a cloud provider, or go to a public marketplace and deal with strangers. We'd like a third choice, where the other machine belongs to a friend who might borrow yours next week.

## How it would work

1. Create a cluster, or accept an invitation to one. Whoever creates it is the admin and decides who gets in. One account can belong to several.
2. Share a device by installing a small app, picking which clusters it serves and setting your rules. The app notices when you're using the machine and stays out of your way.
3. Submit a job. You or your coding agent describe what to run, and a scheduler finds a free machine in that cluster.
4. The job runs in a sandbox on that machine. If the owner comes back it stops, then carries on from its last checkpoint somewhere else.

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

The owner comes first. A job gets the whole GPU or it gets nothing, so it never competes with the person who owns the machine, and when they sit back down it leaves.

We'd also rather be blunt about security than reassuring. We'll protect owners from jobs as well as we can, but we can't hide a job from the person whose machine runs it, and we'll keep saying so. Please read the [security model](docs/security.md) before you get excited.

Clusters are private: a member of one can't see another, or even find out that it exists. Coding agents such as Claude Code count as full users, so they can check capacity, submit work and read results within the limits you set for them. And joining has to be quick. We're aiming for under 15 minutes to add a Linux or Windows machine, with Macs to follow.

## The design

| Document | What it covers |
|---|---|
| [Objectives](docs/objectives.md) | What we want, what we won't do, and how we'll know it works |
| [Architecture](docs/architecture.md) | The parts, where they run, and how they connect |
| [Clusters](docs/clusters.md) | Private groups, admins, invitations, and how we keep clusters apart |
| [Devices and jobs](docs/devices-and-jobs.md) | Adding a device, submitting a job, scheduling, and how coding agents fit in |
| [Security](docs/security.md) | Who we protect from whom, and what we can't protect |
| [Decisions](docs/decisions.md) | The main choices so far, why we made them, and what would change our minds |
| [Roadmap](docs/roadmap.md) | What we'd build first, and when each step counts as done |
| [Open questions](docs/open-questions.md) | Where we most want your help |

## How to give feedback

Open an issue, or reply to one of the [open questions](docs/open-questions.md). Right now these would help us most:

- a hole in the [security model](docs/security.md) that we've missed
- experience with GPU sandboxes on Linux, Windows (WSL) or macOS, especially the painful kind
- whether you'd let a friend's job run on your own machine, and what would stop you
- an existing project that already does this well

"This won't work because..." is a great way to start. We're not looking for code yet; [CONTRIBUTING.md](CONTRIBUTING.md) has the details.

## Related projects

- [open-gpu-mesh](https://github.com/old-stock/open-gpu-mesh) is the closest project we found: a self-hosted way to pool friends' GPUs and run containers on them. Its scheduling rules shaped our thinking.
- [MeshLLM](https://github.com/Mesh-LLM/mesh-llm) pools machines to serve language models.
- [HTCondor](https://htcondor.org) has been running jobs on idle desktops for decades.
- [Helium](https://github.com/HeliumXChain/Helium) and [Kinetic](https://github.com/fsagrahari23/kinetic) also aim at sharing GPUs within a community, though we haven't studied either closely yet.

## Licence

[Apache 2.0](LICENSE).
