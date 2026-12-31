# Decisions so far

None of these choices is final. Where we know what would change our minds, we've said so, because it tells you which arguments are worth making.

## 1. Build new, and borrow ideas

[open-gpu-mesh](https://github.com/old-stock/open-gpu-mesh) is close to what we want, and it shows the idea can work. We're still starting a new codebase, because our needs would touch most of theirs: a Windows app for owners, separate keys for coding agents, encrypted job files, SSH sessions and Macs. We plan to borrow from its scheduling rules and test cases, with credit under its MIT licence.

If you maintain a project and want to go the same way, that would change our minds.

## 2. Rust for the core

The owner app, the command and the scheduler will all be in Rust. The owner app runs in the background on other people's machines, so it should be small, stable and hard to exploit. It also helps that [iroh](https://www.iroh.computer), which we need for direct connections, is a Rust library.

We looked at two alternatives. C# has the best Windows support but suits Linux and Mac less well, and TypeScript would be quicker to start with but fits a background system app poorly.

What worries us is finding reviewers. Owners need to trust this app, and if too few people can review Rust, we'd think again.

## 3. Cloudflare for the shared service

We'd host the web app, schedulers and device connections on Cloudflare. That leaves us with no server to look after, idle device connections cost little, and Cloudflare has a [ready-made sign-in library for MCP](https://github.com/cloudflare/workers-oauth-provider).

It does tie the service to one provider, so a group couldn't easily host its own copy elsewhere. Strong demand for running everything on your own server would make us reconsider.

## 4. TypeScript for the web app, sign-in and MCP server

Cloudflare wrote its sign-in library for MCP in TypeScript, and writing our own sign-in code would be a mistake. So we'll put a thin TypeScript layer in front of the Rust scheduler.

## 5. Linux jobs on Windows machines

Native Windows containers can't use CUDA. Our answer is a native Windows app that runs jobs in Linux containers through WSL, which lets one job definition cover Linux and Windows machines and lets the app see keyboard and mouse use directly. We'd drop this if it turns out we can't lock WSL containers down enough.

## 6. The whole GPU or none of it

Owners will stop sharing the first time a job makes their machine feel slow. So each GPU runs one job, never slowed down and never shared, and the job leaves when the owner returns. Scheduling and security get simpler too. We do pay for it in wasted capacity whenever a small job sits on a large GPU.

## 7. Interruptible jobs first, SSH second

A batch job can restart elsewhere, but a person in a terminal can't. That's why batch jobs run whenever a machine is free, and SSH sessions run only in hours the owner has set aside.

## 8. No training split across machines

Each job runs on one machine, because splitting it needs fast, stable connections. A [team that trained across 24 idle Mac Studios](https://arxiv.org/pdf/2610.39029) got good results over wired 10-gigabit Ethernet, but losing one machine meant going back to the last checkpoint. Home connections are slower, and our machines leave all the time.

## 9. Open sign-up, private clusters

Starting a group should be as easy as starting a group chat. We'd run one shared service where anyone can create a cluster, and joining one takes an invitation from its admin. People can belong to several groups with one login. Asking every group to host its own service would stop most of them before they begin.

This is the choice that costs us the most. Whoever runs the service becomes responsible for people they don't know, which means keeping clusters apart, paying for hosting, handling misuse and looking after personal data. One mistake could affect every cluster at once.

The alternative is for each group to host its own copy, which is more private and has no central operator but is much harder to set up. We'd go back to that idea if the costs or the misuse got too big for a small project.
