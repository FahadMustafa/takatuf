# Open questions

These are the places where we are least sure. Each one says what we lean towards, so you have something to argue with. Please reply in the matching issue, or open a new one.

## 1. Is a container with gVisor enough on Linux?

We lean towards yes for people who know each other. A virtual machine would isolate better, but it usually needs the whole GPU handed over to it, which is awkward on a laptop someone uses every day.

*Most helpful: experience running gVisor with consumer NVIDIA cards.*

## 2. Can WSL containers safely run a friend's code on Windows?

They are new, and the programming interface is still marked as a preview. We need to block Windows drives and the home network, and we do not yet know how well that can be enforced. We also have not confirmed whether gVisor works there with a GPU.

*Most helpful: anyone who has tried to lock down WSL.*

## 3. How do we notice the owner is back while a job is running?

Keyboard and mouse use is the easy part. It is harder to tell our job's GPU use apart from the owner's, for example when they start a render remotely.

We lean towards combining input, a list of programs, and per-program GPU use where the driver reports it.

## 4. How long should we wait before starting, and before stopping?

We lean towards 10 minutes of quiet before a job starts, and 30 seconds for a job to save its work when the owner returns.

*Most helpful: as an owner, what would you accept?*

## 5. How should people sign in?

We lean towards GitHub or Google, so we never store passwords. The drawback is that people without either account are left out.

## 6. How much should a cluster admin see and control?

We lean towards admins seeing who ran what and when, but not job files or the content of logs. They are also the first contact if a member misuses a machine.

*Most helpful: is that too much for members, or too little for an admin to deal with misuse?*

## 7. Do we need credits?

We lean towards no at first: whoever has used the least recently goes first, with daily limits. Credits are fairer in theory, but they can make a favour between friends feel like a transaction.

## 8. Should logs be encrypted too?

Job files are encrypted so that the service cannot read them. Logs are not, in the current design, because the web app needs to show them. Encrypting them is possible, but it makes reading logs in a browser and through MCP harder.

## 9. What limits should a new agent key have?

We lean towards low ones: 2 GPU hours a day, one job at a time, 1 hour per job, expiring after 30 days. The member can raise them, up to the cluster's own limits.

## 10. How many people would join with a Mac?

Macs need a different sandbox and different software, so we put them last. If many people have one, we will change the order.

## 11. Should owners approve each new member?

When an admin invites someone, that person can run jobs on every device shared with the cluster. We lean towards telling owners and letting them block people. Asking for approval each time is safer, but it could leave new members with nothing to use.

*Most helpful: as an owner, would you share a device if a friend could invite people you do not know?*

## 12. Who runs the shared service, and who pays for it?

Anyone being able to create a cluster means someone has to run the service, cover its costs, and deal with misuse. We lean towards one service run by the project, with a small number of clusters and firm limits for each account.

The alternative is that each group hosts its own copy. That avoids a central operator, but it is much harder to set up.
