# Clusters

A cluster is a private group with its own members, devices and jobs. Anyone with an account can create one and becomes its admin. The admin decides who to invite.

You can belong to several clusters, for example one with old classmates and one with colleagues.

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

You see the clusters you created and the ones you were invited to. Nothing else.

- There is no public list or search.
- If you open the address of a cluster you do not belong to, you get the same "not found" page as for one that does not exist.
- The same applies to the command and to coding agents.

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

Being an admin does not give control over other people's machines. An admin cannot change an owner's rules, use a device its owner has not shared, or open someone's job files.

## Invitations

- Only admins can invite.
- Each link works for one person, expires after 7 days, and can be cancelled.
- Before accepting, you see the cluster's name and who invited you.

## Devices belong to people, not clusters

- An owner chooses which of their clusters a device serves. It can be none, one or several.
- Rules can differ for each cluster. You might allow SSH sessions for one and only batch jobs for another.
- A device still runs one job at a time, whichever cluster it came from. If two clusters want it, they take turns.
- Members of one cluster see the device as busy when it is working for another. They do not see why, or for whom.

**New members can run jobs on your device.** When an admin invites someone, that person can use the devices shared with the cluster. Owners are told when someone joins, and can block any member from their device. Whether owners should approve each new person is an [open question](open-questions.md#11-should-owners-approve-each-new-member).

## Jobs and agent keys belong to one cluster

- A job runs only on devices shared with its cluster, and its files are encrypted only for those devices.
- An agent key works in one cluster. An agent working for one group cannot see that you belong to another.

## Leaving

When someone leaves or is removed, this happens straight away:

- their waiting jobs are cancelled and their running jobs stop
- their agent keys for that cluster stop working
- their devices leave that cluster, and stay in any others

The last admin has to hand over to someone else or delete the cluster.

## How clusters are kept apart

- **Separate records.** Each cluster has its own scheduler and its own store of jobs, so a mistake in one query cannot return another cluster's jobs.
- **One check for everyone.** The web app, the command and coding agents all go through the same membership check on every request.
- **The device decides.** A device shared by two clusters has a single connection, and that connection accepts one job at a time.
- **Tested on purpose.** Our tests will include a member of one cluster trying to find, guess and reach things in another.

Accounts and the list of who belongs to which cluster are shared across the service, because one login has to work everywhere. Whoever runs the service can see them. See [Security](security.md#what-the-service-can-see).
