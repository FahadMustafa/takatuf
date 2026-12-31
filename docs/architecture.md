# Architecture

Everything on this page is a proposal. [Decisions](decisions.md) gives the reasons behind the main choices.

## Overview

```mermaid
flowchart LR
    subgraph people["Members"]
        web["Web browser"]
        cli["takatuf command"]
        agent["Coding agent"]
    end

    subgraph cf["Takatuf service, on Cloudflare"]
        app["Web app and sign-in"]
        mcp["MCP server"]
        sched["Schedulers and job records,<br/>one per cluster"]
        link["Device links"]
        db[("Accounts, memberships,<br/>devices")]
        files[("Encrypted job files")]
    end

    subgraph machine["Owner's machine"]
        owner["Owner app"]
        box["Sandbox"]
    end

    web --> app
    cli --> app
    agent --> mcp
    app --> db
    mcp --> db
    app --> sched
    mcp --> sched
    sched --- link
    owner -->|"dials out, reports status"| link
    owner -->|"starts and stops"| box
    cli -.->|"encrypted upload"| files
    files -.->|"encrypted download"| owner
```

## The parts

| Part | Where it runs | Built in | What it does |
|---|---|---|---|
| Web app and sign-in | Cloudflare Workers | TypeScript | One login. Create clusters, invite people, add devices, submit and follow jobs |
| MCP server | Cloudflare Workers | TypeScript | Lets coding agents check capacity, submit jobs and read results |
| Schedulers | Cloudflare Durable Objects | Rust | One for each cluster, with that cluster's job records. Matches jobs to free machines and tracks every attempt |
| Device links | Cloudflare Durable Objects | Rust | One for each device. Holds its live connection and accepts one job at a time, whichever cluster it came from |
| Shared records | Cloudflare D1 | | Accounts, clusters, who belongs to which, and devices |
| Job files | Cloudflare R2 | | Inputs, checkpoints and outputs, encrypted before upload |
| Owner app | Owner's machine | Rust | Reports free or busy, runs the sandbox, enforces the owner's rules |
| `takatuf` command | Submitter's machine | Rust | Submit jobs, encrypt files, open SSH sessions |
| Relay | Small server, or a hosted service | [iroh](https://www.iroh.computer) | Carries SSH traffic when two machines can't connect directly |

The scheduler, owner app and command share one Rust library for job definitions, so all three agree on what a valid job is.

## Clusters

The service holds many clusters, and each one is private. A cluster's jobs live with its own scheduler; putting them all in one shared table would mean trusting every query to be right. Before anything else, every request goes through one membership check. [Clusters](clusters.md) has the details.

## Connections

The owner app opens one outgoing connection to the service and keeps it open, so owners never have to open a port on their router. It sends a message only when something changes, such as the machine becoming free. Cloudflare can [hold these connections open while our code sleeps](https://developers.cloudflare.com/durable-objects/best-practices/websockets/), which keeps the cost of an idle device very low.

Job files go through storage. The submitter's machine encrypts them, uploads them, and can then go offline, and later the chosen device downloads and decrypts them. Sending them straight from machine to machine would skip a step, but the submitter's laptop may be closed by the time a GPU is free. [Security](security.md#job-files) covers the encryption.

SSH sessions do go machine to machine, using iroh. It connects directly where it can and otherwise uses a relay, which [can only forward encrypted packets](https://docs.rs/crate/iroh/1.0.3). iroh's free public relays are [meant for development and testing](https://docs.iroh.computer/concepts/relays), so we need our own relay or a hosted one.

## Sandboxes

| Machine | Sandbox | Known limits |
|---|---|---|
| Linux, NVIDIA | Container with [gVisor](https://gvisor.dev/docs/user_guide/gpu) | gVisor supports only certain driver versions |
| Windows, NVIDIA | Linux container started through [WSL containers](https://learn.microsoft.com/windows/wsl/wsl-container) by a normal Windows app | Jobs are Linux jobs. The programming interface is [still marked as a preview](https://wsl.dev/api-reference/cpp/) |
| Mac | macOS virtual machine | Linux containers can't use the Mac GPU. Jobs need MLX or PyTorch's Mac support, because there's no CUDA |

Most AI work needs CUDA, which rules out native Windows containers: they [support GPU acceleration only through DirectX](https://learn.microsoft.com/en-ca/virtualization/windowscontainers/deploy-containers/gpu-acceleration).

## What happens when something fails

| Event | What we do |
|---|---|
| Owner returns, or presses stop | Ask the job to save, wait briefly, stop it, and queue it again |
| Device goes offline | Wait a short time for it to return, then queue the job again |
| Device returns after its job moved on | Stop the old copy and ignore its result |
| Job crashes | Mark it as failed and keep the logs. Don't retry unless the submitter asked for that |
| The service is unavailable | Running jobs carry on. Owner rules still apply, because the owner app enforces them itself |

That last row matters, because an owner's rules and stop button must work without the internet.

## Assumptions we haven't tested

- gVisor works reliably with the GPUs and drivers that members actually have.
- We can lock WSL containers down enough to run a friend's code.
- We can tell, during a job, that the owner has started using the GPU for something else.
- Cloudflare's Rust support is mature enough for the scheduler. If it isn't, that part becomes TypeScript.
- The lowest paid Cloudflare plan covers the first few clusters.
- One small scheduler for each cluster stays simple as the number of clusters grows.
