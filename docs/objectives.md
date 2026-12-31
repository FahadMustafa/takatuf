# Objectives

## What we want

We want to put idle GPUs to use among people who know each other. For that to last, a few things have to be true:

- Sharing a machine costs its owner nothing they'd notice while they're using it.
- People and their coding agents can submit work easily, without building a container image first.
- We protect the owner's machine and home network from the jobs that run there.
- Anyone can start a private group by creating a [cluster](clusters.md) and inviting people, and clusters can't see each other.
- Everyone knows what's protected, and what isn't, before they join.

## Who it's for

An **owner** has a laptop, desktop or mini PC with a GPU that's often idle. A **submitter** needs a GPU for a few minutes or a few hours at a time, and may leave the submitting to a **coding agent**, which follows the job using a key the member controls. Somebody also has to create the cluster and choose who to invite, and that person is its **admin**.

One account can be all of these, in several clusters. Nobody picks a role at sign-up: creating a cluster makes you an admin, and adding a device makes you an owner.

## Good first uses

| Use | Fit | Why |
|---|---|---|
| Transcribing audio | Very good | Splits into independent pieces that can run anywhere |
| Batch image or text generation, embeddings | Very good | Same reason |
| Trying many settings, small fine-tunes | Good | Each run is separate, and can restart from a checkpoint |
| Exploring interactively over SSH | Good, in reserved hours | Needs a machine that won't be taken away halfway |
| Always-on services | Poor | Machines come and go |
| Training one model across many machines | Poor | Home networks are slow, and one machine leaving can stop the whole run |

## What we won't do

There won't be a public marketplace. Anyone can create a cluster, but joining one takes an invitation, and we don't publish a list of clusters to browse. Payments are out as well, so nobody rents out a machine for money.

We won't slow a job down so that the owner can work beside it. The job leaves.

Confidential work doesn't belong here, and that includes private or customer data, because we can't stop an owner from reading a job on their own machine. We're also leaving out training one model across several machines, at least for now.

## How we'll know it works

The first version has done its job when:

- a coding agent can submit a transcription job and get the right text back, with no human help after the member approves its key
- the same job runs on both a Linux and a Windows machine
- an owner can sit down mid-job and have their GPU back within a minute, and the job still finishes elsewhere
- we always report a crashed job as failed, and a finished job never runs again by itself
- a new owner can add a device in under 15 minutes
- a member of one cluster can't find out that another cluster exists
