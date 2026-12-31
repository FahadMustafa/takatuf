# Roadmap

There are no dates yet. Each step has a test that tells us it is done, and we do not start the next one before that.

## 0. Feedback on the design (now)

**Done when:** the [open questions](open-questions.md) about sandboxes and detecting the owner have answers we believe, and nobody has found a flaw that breaks the idea.

## 1. One job, two machines

The smallest version that tests the riskiest parts: a coding agent submits one transcription job, and it runs on one Linux and one Windows machine.

Includes the owner app, sandbox, scheduler, encrypted files and a basic MCP server. The web app can be very plain. There is only one cluster, but every device, job and key already belongs to it, so we do not have to add that later.

**Done when:**

- the job gives the same result on both machines, allowing for small differences in the text
- the owner sits down mid-job, gets the GPU back within a minute, and the job finishes on the other machine
- a job that tries to reach the owner's files or home network fails
- a job that crashes is reported as failed

## 2. Clusters, for people we know

Two or three clusters of three to five machines each, with accounts that we approve by hand. Adds creating clusters, invitations, the full web app, owner rules for each cluster, agent keys with limits, and a record of who ran what.

**Done when:**

- the clusters have been used for a month, and every owner still has sharing switched on
- one device serves two clusters without either learning about the other

## 3. Open sign-up

Anyone can create an account and a cluster. Adds limits for each account, a way to report misuse and suspend a cluster, terms of use, and a privacy notice.

**Done when:** someone from outside the project has tried to reach another cluster through the web app, the command and an agent key, and could not even confirm that it exists.

## 4. SSH sessions

Interactive sessions in hours the owner has set aside.

**Done when:** a member can work inside a session for an evening, and cannot reach anything outside the sandbox.

## 5. Macs

Jobs in macOS virtual machines, using MLX or PyTorch's Mac support. This moves up if many members have Macs.

**Done when:** the transcription job from step 1 also runs on a Mac.

## Maybe later

- AMD GPUs
- Credits, if simple fairness is not enough
- Running a job twice to check the result
- A version you can host yourself

## Not planned

- A public marketplace, or payments
- Training one model across several machines
