# Roadmap

We haven't set any dates yet. Each step has a test that tells us it's done, and we won't start the next one before it passes.

## 0. Feedback on the design (now)

We'll move on once we believe our answers to the [open questions](open-questions.md) about sandboxes and detecting the owner, and nobody has found a flaw that breaks the idea.

## 1. One job, two machines

This is the smallest version that tests the riskiest parts: a coding agent submits one transcription job, and it runs on one Linux and one Windows machine.

It includes the owner app, sandbox, scheduler, encrypted files and a basic MCP server, while the web app can be very plain. There's only one cluster, but every device, job and key already belongs to it, so we don't have to add that later.

It's done when:

- the job gives the same result on both machines, allowing for small differences in the text
- the owner sits down mid-job, gets the GPU back within a minute, and the job finishes on the other machine
- a job that tries to reach the owner's files or home network fails
- we report a job that crashes as failed

## 2. Clusters, for people we know

Two or three clusters of three to five machines each, with accounts that we approve by hand. We'd add creating clusters, invitations, the full web app, owner rules for each cluster, agent keys with limits, and a record of who ran what.

People have to use those clusters for a month, and at the end every owner must still have sharing switched on. One device also has to serve two clusters without either learning about the other.

## 3. Open sign-up

Anyone can create an account and a cluster. Before we open the doors we need limits for each account, a way to report misuse and suspend a cluster, terms of use, and a privacy notice.

To pass, someone from outside the project tries to reach another cluster through the web app, the command and an agent key, and can't even confirm that it exists.

## 4. SSH sessions

Interactive sessions come next, in hours the owner has set aside. A member should be able to work inside one for an evening and reach nothing outside the sandbox.

## 5. Macs

Jobs would run in macOS virtual machines, using MLX or PyTorch's Mac support, and we're done when the transcription job from step 1 also runs on a Mac. If many members have Macs, this moves up.

## Maybe later

- AMD GPUs
- Credits, if simple fairness isn't enough
- Running a job twice to check the result
- A version you can host yourself

## Not planned

We don't plan to add a public marketplace or payments, or to train one model across several machines.
