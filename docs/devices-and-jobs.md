# Devices and jobs

Names, commands and numbers here are proposals to react to, not a finished interface.

## Adding a device

```mermaid
sequenceDiagram
    actor Owner
    participant Web as Web app
    participant App as Owner app
    Owner->>Web: Add a device, pick its system
    Web-->>Owner: Install steps, or a prompt for a coding agent
    Owner->>App: Install and run "takatuf enroll"
    App-->>Owner: Shows a short code
    Owner->>Web: Approve the code
    Web-->>App: Device is linked to the account
    Owner->>Web: Pick clusters and set the rules
    Web->>App: Run a test job
    App-->>Web: Test passed, device goes live
```

The owner approves the device in a browser where they are already signed in. No password or key passes through the install steps, so they are safe to hand to a coding agent.

### Prompt for a coding agent

```text
Set up this computer as a device on our Takatuf GPU sharing network.

1. Check the system, GPU, driver and free disk space. Stop if there is no supported GPU.
2. Follow the guide at https://YOUR-DOMAIN/install for this system.
   Ask me before any command that needs admin rights.
3. Verify the download's signature as the guide describes. Stop if it fails.
4. Run `takatuf doctor` and fix only what it reports. Ask me before each fix.
5. Run `takatuf enroll` and give me the code. I will approve it in my browser.

Do not turn off security settings, open firewall ports or start sharing.
Finish by listing what you changed and how to undo it.
```

### Owner rules

```yaml
device: workshop-pc
idle_after: 10m                   # no keyboard, mouse or GPU use
only_on_mains_power: true
pause_when_running: [steam, blender]
max_gpu_memory_gb: 20
clusters:                         # none by default
  old-classmates:
    batch_jobs: when-idle
    ssh_sessions: ["23:00-07:00"] # only in these hours
    allow_coding_agents: true
  photo-club:
    batch_jobs: when-idle
    allow_coding_agents: false
    block_members: [someone]
```

A new device serves no cluster until its owner picks one. The rules at the top always apply, whichever cluster a job comes from.

## Is the machine free?

The owner app looks at several signals together:

- keyboard and mouse activity
- GPU load and memory used by anything other than our job
- programs on the owner's list, such as games
- mains power or battery
- temperature
- the owner's hours, and the pause button

GPU load alone is not enough. Someone typing an email is using the machine even though the GPU is quiet.

## Two kinds of job

| | Batch job | SSH session |
|---|---|---|
| Runs when | Any time the machine is free | Only in hours the owner has set aside |
| Can be interrupted | Yes, at any time | Only by the owner's stop button |
| Good for | Transcription, generation, fine-tunes | Exploring, debugging |
| Must do | Save checkpoints if it runs for long | Finish before the reserved hours end |

## Submitting a job

The web page, the command and coding agents all create the same job definition:

```yaml
name: transcribe-interviews
cluster: old-classmates
kind: batch
platform: linux-cuda              # or macos-mlx
source:
  repo: https://github.com/example/transcribe
  commit: 3f2a9c1
environment: pytorch              # a ready-made one, or your own image
run: python transcribe.py --in /work/in --out /work/out
needs:
  gpu_memory_gb: 10
  disk_gb: 20
limits:
  run_time: 2h
  interruptions: 5
files:
  in: ./audio
  out: /work/out
checkpoint: /work/checkpoint
network: [huggingface.co, pypi.org]   # everything else is blocked
```

- **You send a repository and a command**, not a container image. You can bring your own image if you need one.
- **Private code** is packed and uploaded encrypted. We never put your Git credentials on someone else's machine.
- **Network access is off** except for the addresses the job lists.

## Life of a job

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Preparing: a free machine fits
    Preparing --> Running
    Running --> Succeeded: exit code 0 and outputs saved
    Running --> Failed: crash or time limit
    Running --> Interrupted: owner returns or device drops off
    Interrupted --> Queued: continue from checkpoint
    Interrupted --> Failed: interrupted too many times
    Queued --> Cancelled
    Running --> Cancelled
    Succeeded --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

Three rules keep results trustworthy:

1. **Succeeded means it worked.** The exit code was 0 and the outputs were saved. Anything else is not a success.
2. **Failed and interrupted are different.** A crash is the job's problem, so we do not repeat it unless asked. An interruption is not the job's fault, so we do.
3. **A finished job never runs again by itself.**

## Choosing a machine

Only devices shared with the job's cluster are considered. From those, we remove machines that cannot take the job: wrong platform, too little GPU memory or disk, not allowed by the owner's rules, or not enough reserved time for a session.

Then we rank what is left. We prefer machines that:

1. belong to the submitter
2. already have the model or environment downloaded
3. have been reliable
4. have the smallest GPU that fits, which keeps bigger ones free

When several jobs are waiting in a cluster, members who have used the least recently go first. When two clusters want the same device, they take turns. Whether we also need a credit system is an [open question](open-questions.md#7-do-we-need-credits).

## Coding agents

Agents connect through [MCP](https://modelcontextprotocol.io). Proposed tools:

| Tool | What it does |
|---|---|
| `check_capacity` | Which GPUs in the cluster are free now, or likely to be |
| `estimate_job` | Whether a job fits, how long the wait may be, and whether it is within limits |
| `submit_job` | Submit a job. Repeating the same request does not create a second job |
| `get_job` | Status, exit code and the reason for any wait or failure |
| `read_logs` | Read or search the logs |
| `list_outputs` | Files the job produced |
| `cancel_job` | Stop a job |

Long jobs use [MCP Tasks](https://blog.modelcontextprotocol.io/posts/2026-07-28/), so an agent can start a job and return to it later. Files go through the `takatuf` command on the member's machine, which encrypts them first. They never pass through the MCP server.

**Every agent has its own key**, which works in one cluster, with limits set by the member:

- GPU hours per day, and jobs at once
- longest run time
- which devices it may use
- an expiry date

A job above the limit waits for the member to approve it. Any key can be cancelled on its own, without affecting the member or their other agents.
