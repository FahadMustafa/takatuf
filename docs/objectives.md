# Objectives

## What we want

1. **Put idle GPUs to use** among people who know each other.
2. **Never get in the owner's way.** Sharing a machine should cost its owner nothing they notice while they are using it.
3. **Make submitting work easy** for people and for their coding agents, without building a container image first.
4. **Protect the owner's machine and home network** from the jobs that run there.
5. **Let anyone start a private group.** Anyone can create a [cluster](clusters.md) and invite people. Clusters cannot see each other.
6. **Be clear about trust.** Everyone should know what is protected and what is not before they join.

## Who it is for

- **Admins** create a cluster and choose who to invite.
- **Owners** have a laptop, desktop or mini PC with a GPU that is often idle.
- **Submitters** need a GPU for a few minutes or a few hours at a time.
- **Coding agents** submit and follow jobs for a member, using a key that the member controls.

One account can be all of these, in several clusters. Nobody picks a role at sign-up: you become an admin by creating a cluster, and an owner by adding a device.

## Good first uses

| Use | Fit | Why |
|---|---|---|
| Transcribing audio | Very good | Splits into independent pieces that can run anywhere |
| Batch image or text generation, embeddings | Very good | Same reason |
| Trying many settings, small fine-tunes | Good | Each run is separate, and can restart from a checkpoint |
| Exploring interactively over SSH | Good, in reserved hours | Needs a machine that will not be taken away halfway |
| Always-on services | Poor | Machines come and go |
| Training one model across many machines | Poor | Home networks are slow, and one machine leaving can stop the whole run |

## What we will not do

- **No public marketplace.** Anyone can create a cluster, but joining one takes an invitation, and there is no list of clusters to browse.
- **No payments.** Nobody rents out a machine for money.
- **No throttled sharing.** We do not slow a job down so the owner can work beside it. The job leaves.
- **No confidential work.** We cannot stop an owner from reading a job on their own machine, so private or customer data does not belong here.
- **No training split across machines**, at least for now.

## How we will know it works

The first version has done its job when:

- a coding agent can submit a transcription job and get the right text back, with no human help after the member approves its key
- the same job runs on both a Linux and a Windows machine
- an owner can sit down mid-job and have their GPU back within a minute, and the job still finishes elsewhere
- a job that crashes is always reported as failed, and a finished job never runs again by itself
- a new owner can add a device in under 15 minutes
- a member of one cluster cannot find out that another cluster exists
