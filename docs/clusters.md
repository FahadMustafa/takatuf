# Clusters

A cluster is a private group with its own members, devices and jobs. Anyone with an account can create one, which makes them its admin, and the admin decides who to invite. You can belong to several, for example one with old classmates and one with colleagues.

```mermaid
flowchart LR
    subgraph c1["Cluster: old-classmates"]
        a1["Admin and members"]
        s1["Its own scheduler<br/>and job records"]
    end
    subgraph c2["Cluster: photo-club"]
        a2["Admin and members"]
        s2["Its own scheduler<br/>and job records"]
    end
    d1["Device in<br/>one cluster"]
    d2["Device its owner shares<br/>with both clusters"]
    a1 --> s1
    a2 --> s2
    s1 --> d1
    s1 --> d2
    s2 --> d2
```

## You only see your own clusters

Your own clusters are the ones you created and the ones you were invited to. We don't publish a list, and there's no search. If you open the address of a cluster you don't belong to, you get the same "not found" page as for one that doesn't exist, and the command and coding agents get the same answer.

## Who can do what

| | Admin | Member |
|---|---|---|
| See the cluster, its members and its free capacity | Yes | Yes |
| Submit jobs | Yes | Yes |
| Share their own devices | Yes | Yes |
| Invite and remove people | Yes | No |
| Set limits for the cluster, such as GPU hours per member | Yes | No |
| See who ran what, and when | Yes | Their own jobs, and jobs on their own devices |
| Make someone else an admin, or delete the cluster | Yes | No |

Admins have no control over other people's machines. They can't change an owner's rules, use a device its owner hasn't shared, or open someone's job files.

## Invitations

Only admins can invite. Each link works for one person and expires after 7 days, and an admin can cancel it sooner. Before you accept, you see the cluster's name and who invited you.

## Devices belong to their owners

As an owner, you choose which of your clusters a device serves, and the answer can be none. Your rules can differ for each one too: you might allow SSH sessions for one cluster and only batch jobs for another.

A device still runs one job at a time, whichever cluster it came from, and if two clusters want it they take turns. While it works for one, members of the other see it as busy. They don't see why, or for whom.

**New members can run jobs on your device.** When an admin invites someone, that person can use the devices shared with the cluster. We tell owners when someone joins, and they can block any member from their device. Whether owners should approve each new person is an [open question](open-questions.md#11-should-owners-approve-each-new-member).

## Jobs and agent keys belong to one cluster

A job runs only on devices shared with its cluster, and its files are encrypted only for those devices. An agent key works in one cluster as well, so an agent working for one group can't see that you belong to another.

## Leaving

When someone leaves, or an admin removes them, it takes effect straight away:

- their waiting jobs are cancelled and their running jobs stop
- their agent keys for that cluster stop working
- their devices leave that cluster, and stay in any others

The last admin has to hand over to someone else or delete the cluster.

## How we keep clusters apart

Each cluster has its own scheduler and its own store of jobs, so a mistake in one query can't return another cluster's jobs. The web app, the command and coding agents all go through the same membership check on every request. If two clusters share a device, it still has a single connection, and that connection accepts one job at a time.

We'll test this on purpose, with a member of one cluster trying to find, guess and reach things in another.

Accounts are the exception. One login has to work everywhere, so the whole service shares the accounts and the list of who belongs to which cluster, and whoever runs the service can see them. [Security](security.md#what-the-service-can-see) has the full list of what they can see.
