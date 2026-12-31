# Open questions

These are the places where we're least sure. We've said which way we're leaning on most of them, so you have something to argue with. Please reply in the matching issue, or open a new one.

## 1. Is a container with gVisor enough on Linux?

Probably, for people who know each other. A virtual machine would isolate better, but it usually needs the whole GPU handed over to it, which is awkward on a laptop someone uses every day.

If you've run gVisor with consumer NVIDIA cards, we'd love to hear how it went.

[Reply in issue #1](https://github.com/FahadMustafa/takatuf/issues/1)

## 2. Can WSL containers safely run a friend's code on Windows?

We don't know yet. They're new, and Microsoft still marks the programming interface as a preview. We need to block Windows drives and the home network, but we can't say how well that can be enforced, and we haven't confirmed whether gVisor works there with a GPU.

Has anyone here tried to lock down WSL?

[Reply in issue #2](https://github.com/FahadMustafa/takatuf/issues/2)

## 3. How do we notice the owner is back while a job is running?

Keyboard and mouse use is the easy part. It's harder to tell our job's GPU use apart from the owner's, for example when they start a render remotely.

Our current idea is to combine input, a list of programs, and per-program GPU use where the driver reports it.

[Reply in issue #3](https://github.com/FahadMustafa/takatuf/issues/3)

## 4. How long should we wait before starting, and before stopping?

Our starting point is 10 minutes of quiet before a job starts, and 30 seconds for a job to save its work when the owner returns. If it were your machine, what would you accept?

[Reply in issue #4](https://github.com/FahadMustafa/takatuf/issues/4)

## 5. How should people sign in?

With GitHub or Google, we think, so that we never store passwords. That leaves out anyone who has neither account.

[Reply in issue #5](https://github.com/FahadMustafa/takatuf/issues/5)

## 6. How much should a cluster admin see and control?

We'd let admins see who ran what and when, but keep job files and the content of logs away from them. They're also the first contact if a member misuses a machine.

Is that too much for members to accept? Or too little for an admin who has to deal with misuse?

[Reply in issue #6](https://github.com/FahadMustafa/takatuf/issues/6)

## 7. Do we need credits?

Not at first. Whoever has used the least recently goes first, with daily limits on top. Credits are fairer in theory, but they can make a favour between friends feel like a transaction.

[Reply in issue #7](https://github.com/FahadMustafa/takatuf/issues/7)

## 8. Should logs be encrypted too?

We encrypt job files so that the service can't read them. The current design leaves logs unencrypted, because the web app needs to show them. We could encrypt those as well, but reading them in a browser and through MCP would get harder.

[Reply in issue #8](https://github.com/FahadMustafa/takatuf/issues/8)

## 9. What limits should a new agent key have?

Low ones. We're thinking of 2 GPU hours a day, one job at a time and 1 hour per job, with the key expiring after 30 days. The member can raise these, up to the cluster's own limits.

[Reply in issue #9](https://github.com/FahadMustafa/takatuf/issues/9)

## 10. How many people would join with a Mac?

Macs need a different sandbox and different software, so we put them last. If many people have one, we'll change the order, so tell us if you do.

[Reply in issue #10](https://github.com/FahadMustafa/takatuf/issues/10)

## 11. Should owners approve each new member?

When an admin invites someone, that person can run jobs on every device shared with the cluster. Our plan is to tell owners and let them block people. Asking for approval each time is safer, but it could leave new members with nothing to use.

Would you share a device if a friend could invite people you don't know?

[Reply in issue #11](https://github.com/FahadMustafa/takatuf/issues/11)

## 12. Who runs the shared service, and who pays for it?

If anyone can create a cluster, someone has to run the service, cover its costs, and deal with misuse. We're leaning towards one service run by the project, with a small number of clusters and firm limits for each account.

Each group could host its own copy instead. That avoids a central operator, but it's much harder to set up.

[Reply in issue #12](https://github.com/FahadMustafa/takatuf/issues/12)
