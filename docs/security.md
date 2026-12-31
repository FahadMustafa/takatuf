# Security and trust

Takatuf runs one person's code on another person's computer. Below you'll find what we plan to protect, how we'd do it, and what we can't protect. If you find a hole, please [tell us](../CONTRIBUTING.md).

## The short version

**Only submit work you'd be happy to share with the owner of the machine.** An owner controls their machine, so they can read any code, model or data that runs on it, and they could also change a result. Submitters aren't protected from owners.

Owners are protected from jobs by a sandbox, a blocked network and an instant stop button, though no sandbox is perfect.

Members of one cluster can't see another. Whoever runs the service can see that both exist.

## Trust covers people, not their agents

You might invite a friend you fully trust. That friend's coding agent might then submit code nobody has read, or be misled by something it found online. So we treat every job as untrusted code, however well members know each other.

Trust also passes through admins. When you share a device with a cluster, you're trusting its admin to invite sensible people. We tell owners when someone joins, and they can block any member from their device.

## Who could harm whom

| Risk | What we plan to do | What remains |
|---|---|---|
| A job attacks the owner's machine | Sandbox on by default, no access to personal files, no admin rights | Sandboxes have bugs. One [2025 flaw in NVIDIA's container tools](https://wiz.io/blog/nvidia-ai-vulnerability-cve-2025-23266-nvidiascape) let a container take over its host |
| A job attacks the home network | Local network blocked, and the internet limited to addresses the job lists | A listed address could still be misused |
| A job misuses the owner's internet connection | Same limits, plus a record of which member ran what | The traffic still comes from the owner's address |
| A job damages or overloads hardware | Temperature and time limits, no overclocking | Normal wear and electricity use |
| An owner reads a job | Nothing can fully prevent this. We say so at sign-up and on every submission | The owner can read everything |
| An owner returns a false result | Optional: run the job on two machines and compare | Not covered by default |
| A stolen account or agent key | Separate keys with limits and expiry, approval above the limit, quick cancelling | Damage up to the limit |
| Someone in one cluster looks into another | Separate job records for each cluster, one membership check on every request, and the same "not found" answer whether or not a cluster exists | A bug in that check would matter a lot, so we test it on purpose |
| Someone signs up to misuse the service | Limits for each account, a way to report misuse, and suspending clusters | A bad cluster can only harm devices its own members share |
| The service is compromised | Files are encrypted before upload. The owner app enforces the owner's rules itself | See [below](#what-the-service-can-see) |
| A bad update to the owner app | Signed releases and public source | You have to trust whoever holds the signing key |

## The sandbox

No single sandbox works everywhere, so each platform gets its own. Linux uses a container with [gVisor](https://gvisor.dev/docs/user_guide/gpu), which puts a layer between the job and the host's NVIDIA driver. On Windows it's a Linux container in WSL, with no Windows drives shared. Macs run each job in a separate macOS virtual machine.

Every sandbox starts clean, and we delete it afterwards. Downloaded models can stay to save time, but in a read-only store that jobs can't change.

If a device can't run the sandbox properly, it can't join. There's no "run without a sandbox" setting.

## Job files

1. The submitter's machine encrypts the files with a new key for each job.
2. That key is locked to the devices in the same cluster that are allowed to run the job. Only those devices can open it.
3. The service stores the encrypted files. It never has the key.
4. After the job, the device deletes its copy and encrypts the outputs for the submitter.

Step 4 depends on the owner's machine behaving. An owner who wants to keep a copy can.

## What the service can see

Whoever runs the service can see:

- every account and cluster, and who belongs to which
- which devices people have, and when each is free
- job names, commands, sizes, timing, and whether each job succeeded
- logs, in the current design. Whether to encrypt them is an [open question](open-questions.md#8-should-logs-be-encrypted-too)

They can't see job files. There's a catch, though: the service tells submitters which device keys to encrypt for, and a dishonest one could slip in a key of its own. We could let members confirm each other's keys directly, as some messaging apps do.

When devices report as free, that also hints at when their owners are away from the desk. Only the scheduler should see this in detail, while other members of the cluster should see totals and nobody's individual schedule.

## SSH sessions

Sessions open inside the sandbox, never on the owner's machine itself. Traffic is encrypted from the submitter's machine to the owner's machine, and access uses short-lived credentials tied to one session. The owner sees that a session is open and can end it at any time.

## Rules for members

- No personal, customer or confidential data.
- Nothing illegal, and nothing that attacks other systems.
- No cryptocurrency mining.
- If a member misuses a machine, go to the cluster's admin first. How much an admin should see is [up for discussion](open-questions.md#6-how-much-should-a-cluster-admin-see-and-control).
