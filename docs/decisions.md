# Decisions so far

These are current choices, not final ones. Each says what would change our minds, so you know what kind of argument helps.

## 1. Build new, and borrow ideas

**Choice:** start a new codebase rather than extend an existing project.

**Why:** [open-gpu-mesh](https://github.com/old-stock/open-gpu-mesh) is close to what we want, and it shows the idea can work. Our needs differ enough to touch most of it: a Windows app for owners, separate keys for coding agents, encrypted job files, SSH sessions and Macs. We plan to borrow from its scheduling rules and test cases, with credit under its MIT licence.

**What would change our minds:** an existing project whose maintainers want to go the same way.

## 2. Rust for the core

**Choice:** Rust for the owner app, the command and the scheduler.

**Why:** the owner app runs in the background on other people's machines, so it should be small, stable and hard to exploit. [iroh](https://www.iroh.computer), which we need for direct connections, is a Rust library.

**Alternatives:** C# has the best Windows support but suits Linux and Mac less well. TypeScript would be quicker to start with, but fits a background system app poorly.

**What would change our minds:** too few people able to review Rust. Owners need to trust this app, and that takes reviewers.

## 3. Cloudflare for the shared service

**Choice:** host the web app, schedulers and device connections on Cloudflare.

**Why:** there is no server to look after, idle device connections cost little, and it has a [ready-made sign-in library for MCP](https://github.com/cloudflare/workers-oauth-provider).

**The cost:** it ties the service to one provider. A group could not easily host its own copy elsewhere.

**What would change our minds:** strong demand for running everything on your own server.

## 4. TypeScript for the web app, sign-in and MCP server

**Choice:** a thin TypeScript layer in front of the Rust scheduler.

**Why:** Cloudflare's sign-in library for MCP is written in TypeScript, and writing our own sign-in code would be a mistake.

## 5. Linux jobs on Windows machines

**Choice:** a native Windows app that runs jobs in Linux containers through WSL.

**Why:** native Windows containers cannot use CUDA. This way one job definition covers Linux and Windows machines, and the Windows app can see keyboard and mouse use directly.

**What would change our minds:** finding that WSL containers cannot be locked down enough.

## 6. The whole GPU or none of it

**Choice:** one job per GPU, and it leaves when the owner returns. No slowing down and no sharing.

**Why:** owners will stop sharing the first time a job makes their machine feel slow. It also makes scheduling and security simpler.

**The cost:** some capacity is wasted when a small job sits on a large GPU.

## 7. Interruptible jobs first, SSH second

**Choice:** batch jobs run whenever a machine is free. SSH sessions run only in hours the owner has set aside.

**Why:** a batch job can restart elsewhere. A person in a terminal cannot.

## 8. No training split across machines

**Choice:** each job runs on one machine.

**Why:** splitting needs fast, stable connections. A [team that trained across 24 idle Mac Studios](https://arxiv.org/pdf/2610.39029) got good results over wired 10-gigabit Ethernet, but losing one machine meant going back to the last checkpoint. Home connections are slower, and our machines leave all the time.

## 9. Open sign-up, private clusters

**Choice:** one shared service where anyone can create a cluster. Clusters are private, and joining one takes an invitation from its admin.

**Why:** starting a group should be as easy as starting a group chat. Asking every group to host its own service would stop most of them before they begin. People can also belong to several groups with one login.

**The cost:** whoever runs the service becomes responsible for people they do not know. That means keeping clusters apart, paying for hosting, handling misuse, and looking after personal data. A mistake could affect every cluster at once.

**Alternative:** each group hosts its own copy. That is more private and has no central operator, but it is much harder to set up.

**What would change our minds:** costs or misuse that a small project cannot handle.
