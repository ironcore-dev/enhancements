---
title: MachineSet

iep-number: NNNN

creation-date: 2026-09-17

status: implementable

authors:

- "@shawnsarwar"

reviewers: []

---

# IEP-NNNN: MachineSet

## Table of Contents

- [Summary](#summary)
- [Motivation](#motivation)
    - [Goals](#goals)
    - [Non-Goals](#non-goals)
- [Proposal](#proposal)
    - [Overview](#overview)
    - [Packaging](#packaging)
    - [MachineSet API](#machineset-api)
    - [Template changes](#template-changes)
    - [Example](#example)
    - [Member identity and naming](#member-identity-and-naming)
    - [Machine health](#machine-health)
    - [Creating Machines](#creating-machines)
    - [Rollout](#rollout)
    - [Scale-down and deletion](#scale-down-and-deletion)
    - [Status](#status)
- [Security Considerations](#security-considerations)
- [Testing Strategy](#testing-strategy)
- [Alternatives](#alternatives)

## Summary

Introduce `MachineSet`, an optional operator that keeps a requested number of VM workloads running from one template, following the Kubernetes StatefulSet pattern.

Each workload in the set, called a member, has a stable identity. It runs on one Machine at a time, which remains replaceable. The member's data disks and network identity survive when its Machine is recreated, and are kept when the set is scaled down or deleted.

When a member's Machine is deleted or evicted, MachineSet recreates it. When the Machine template changes, MachineSet replaces the members' Machines one at a time.

## Motivation

IronCore's `Machine` is a replaceable execution resource. [IEP-21](https://github.com/ironcore-dev/enhancements/blob/main/ieps/21-machine-eviction.md) defines eviction through Machine deletion and leaves recreation to an external owner. Today, direct API consumers have to recreate evicted Machines and reattach their disks and network interfaces themselves.

Several Machine properties, such as the MachineClass, are immutable. Changing them means creating a new Machine. A workload that should outlive a single Machine needs its data disks, its addresses, and its declared configuration to carry over to the new Machine.

[Issue #65](https://github.com/ironcore-dev/enhancements/issues/65) discusses this ownership boundary, and [issue #75](https://github.com/ironcore-dev/enhancements/issues/75) outlines the MachineSet proposed here. The proposal covers a singleton VM as well as a homogeneous group, such as three VMs of a clustered application with the same configuration but independent data disks and addresses. A heterogeneous application uses several MachineSets.

### Goals

- Maintain a requested number of members from one template, each running on one Machine at a time, and recreate a member's Machine when it has been deleted or evicted.
- Give each member a stable identity and its own data Volumes and NetworkInterfaces, which survive the recreation of its Machine.
- Apply Machine template changes by rolling the set, replacing one member's Machine at a time.
- Keep members' data Volumes and network identity when the set is scaled down or deleted.
- Let existing Volumes and NetworkInterfaces be used by a set, so that existing workloads can be brought under a MachineSet.

### Non-Goals

These are out of scope for this version. Deferred features are described under [Alternatives](#alternatives).

- Updating Machines in place, live migration, or CPU and memory hotplug. A Machine's MachineClass is immutable, and IronCore has no API for live migration or hotplug. A recreated Machine is a new object with a new UID.
- Mutating either created or pre-existing Volumes or NetworkInterfaces. Users resize Volumes or rotate their keys through the Volume API directly.
- Health checks beyond a new Machine coming up, and recovering unhealthy VMs. This depends on more detailed Machine health reporting; today a Machine reports only its state (see [Machine health](#machine-health)).
- Per-member configuration or heterogeneous sets.
- Reserving compute capacity.
- Snapshots, backup, and restore.
- Taking over Machines that are managed by other controllers.

## Proposal

### Overview

Introduce a namespaced `MachineSet` resource, reconciled by one controller. The controller works only through IronCore's public APIs; placement, provisioning, attachment, and power remain with the existing controllers, poollets, and providers.

A member is one VM workload of the set. It is identified by its ordinal and has its own Volumes and NetworkInterfaces, created from the set's templates and retained until explicitly deleted. Its Machine is its current execution: it is replaced on rollout and recreated automatically after deletion or eviction.

For a set `my-application` with a Volume template `data` and a NetworkInterface template `primary`, the member with ordinal `2` consists of:

| Object | Name | Created by | Deleted by |
| --- | --- | --- | --- |
| Machine | `my-application-2` | MachineSet | MachineSet on rollout or scale-down; a user; eviction; garbage collection on set deletion |
| Volume from template `data` | `my-application-data-2` | MachineSet | A user |
| NetworkInterface from template `primary` | `my-application-primary-2` | MachineSet | A user |
| Ephemeral Volumes and NetworkInterfaces defined in the Machine template | (per Machine) | IronCore, with the Machine | With their Machine |

MachineSet labels the Machines, Volumes, and NetworkInterfaces it creates with the set's name and the member's ordinal. Machines have a controller owner reference to the MachineSet. Volumes and NetworkInterfaces have none, so garbage collection never deletes them.

### Packaging

MachineSet is an optional operator, installed by deployments that need it. Its API is a CustomResourceDefinition with its own API group, because IronCore's aggregated API server serves `compute.ironcore.dev`. This document writes the group as `<group>`.

### MachineSet API

| Field | Meaning |
| --- | --- |
| `spec.replicas` | Number of members; default `1`. |
| `spec.template.metadata` | Labels and annotations of each Machine. |
| `spec.template.spec` | A Machine spec, passed through to each Machine. |
| `spec.volumeTemplates[]` | Named templates for per-member Volumes: `name`, optional `metadata`, and a Volume `spec`. |
| `spec.networkInterfaceTemplates[]` | Named templates for per-member NetworkInterfaces: `name`, optional `metadata`, and a NetworkInterface `spec`. |

Volumes and NetworkInterfaces created from `spec.volumeTemplates[]` and `spec.networkInterfaceTemplates[]` are appended to `template.spec.volumes` and `template.spec.networkInterfaces` as references, after the inline entries, in template order, and under the template's name. These entries are durable and belong to the member: they are kept across Machine incarnations.

Conversely, inline entries are part of the Machine template, so changing them rolls the set. Each new Machine gets them again: ephemeral volumes, ephemeral interfaces, and local disks are created anew, while referenced Volumes and NetworkInterfaces are reattached. IronCore boots from the first volume, so the root disk is the first inline volume, or the first Volume template if there are no inline volumes.

MachineSet copies the templates to every member and does not check whether a value makes sense for more than one member. A fixed IP, prefix, VirtualIP reference, hostname, or inline reference to an existing Volume or NetworkInterface is copied to every member, which can result in duplicate addresses or members that do not come up. Likewise, an inline entry with the same name as a template makes IronCore reject the Machine. IronCore's controllers handle invalid values as for any Machine, Volume, or NetworkInterface. Making the templates fit the number of members is the user's responsibility.

A member's network identity consists of its NetworkInterfaces created from templates, with their IPs, prefixes, and VirtualIP. Attaching the same NetworkInterfaces to every new Machine keeps this identity. An ephemeral NetworkInterface defined inline gets new addresses with every new Machine.

### Template changes

Once a set is defined, the set definition remains mutable, but the behavior on change depends on the resource and sometimes the specific property. In most cases, instances are not mutated by the MachineSet controller, and changes will be applied either on rollout, or when Volumes, NetworkInterfaces, or Machines are created later.

| Change | Effect |
| --- | --- |
| `template.metadata` | Applied to existing Machines. |
| `template.spec`, except `power` | Rolls the set (see [Rollout](#rollout)). |
| `template.spec.power` | Value only applies on Machine creation. |
| Contents of `volumeTemplates`, `networkInterfaceTemplates` | Applies only to Volumes and NetworkInterfaces created after the change. |
| Adding, removing, or reordering templates | Rolls the set, because it changes each Machine's volumes or network interfaces. |
| `replicas` | Applies at once. |

`power` is excluded from rolling, because a change of power state should not replace Machines. Other fields can be excluded the same way later, for example fields that IronCore can change on a running Machine.

MachineSet never changes existing Volumes or NetworkInterfaces. To add a data disk or network interface to every member, add a template; this rolls the set, and each member's new Machine gets its new resource. Removing a template also rolls the set, removing the reference, but leaving the dangling resources in place.

Only the template is compared. A change to the content behind a reference, such as new ignition data in the same Secret or a new image pushed to the same tag, does not roll the set. Each new Machine uses the content that is current when it is created.

### Example

```yaml
apiVersion: <group>/v1alpha1
kind: MachineSet
metadata:
  name: my-application
spec:
  replicas: 3
  template:
    spec:                                # Machine spec: changes roll the set
      machineClassRef:
        name: my-machine-class
      ignitionRef:
        name: my-ignition
      volumes:
        - name: root                     # inline: recreated with every Machine
          ephemeral:
            volumeTemplate:
              spec:
                volumeClassRef:
                  name: my-volume-class
                resources:
                  storage: 20Gi
                dataSource:
                  osImage:
                    image: registry.example.org/images/my-image:v1
  volumeTemplates:                       # appended as references; changes apply only to new Volumes
    - name: data
      spec:
        volumeClassRef:
          name: my-volume-class
        resources:
          storage: 100Gi
  networkInterfaceTemplates:             # appended as references; changes apply only to new NetworkInterfaces
    - name: primary
      spec:
        networkRef:
          name: my-network
        ipFamilies:
          - IPv4
        ips:
          - ephemeral:
              prefixTemplate:
                spec:
                  ipFamily: IPv4
                  prefixLength: 32
                  parentRef:
                    name: my-prefix
        virtualIP:
          ephemeral:
            virtualIPTemplate:
              spec:
                type: Public
                ipFamily: IPv4
```

Each of the three members gets its own data Volume, private address, and public VirtualIP, which survive the recreation of the member's Machine and the deletion of the set. Changing the image of the inline `root` volume rolls the set, and each new Machine boots from a new root Volume with that image.

### Member identity and naming

Members have ordinals from `0` to `replicas - 1`. A member's objects have fixed names: its Machine is `<set>-<ordinal>`, and its Volumes and NetworkInterfaces created from templates are `<set>-<template>-<ordinal>`.

If a Volume or NetworkInterface with such a name already exists, the member uses it as it is, whoever created it, as StatefulSet does with PersistentVolumeClaims. A set therefore picks up the resources of a deleted set with the same name, and the resources of a member that is scaled down and up again.

An existing Machine with a member's name that the set does not own is not adopted; MachineSet reports `NameConflict` and never deletes a Machine it did not create. To bring an existing VM under a set, give its Volumes and NetworkInterfaces the expected names and delete its Machine; the set then creates its own. Because a Machine name exists only once, a member never has two Machines.

### Machine health

A new Machine has come up once it is `Running` with all its volumes and network interfaces attached. Until then, it holds back the creation and replacement of other members' Machines. Once it has come up, it holds nothing back, even if it is later shut down. MachineSet never restarts, powers on, or replaces a Machine because of its state.

### Creating Machines

MachineSet creates Machines for members that have none, one at a time, in ascending ordinal order, each after the previous one has come up. This covers new members and members whose Machine was deleted, including by eviction. For each member, MachineSet:

1. Waits until the member's previous Machine is gone and has released the member's Volumes and NetworkInterfaces.
2. Creates the member's Volumes and NetworkInterfaces from the current templates if they do not exist yet.
3. Creates the Machine from the current template, with the template entries appended.

As with StatefulSet, MachineSet does not check that the objects the template references exist, such as the MachineClass or the ignition Secret. A Machine with a bad or missing reference does not come up, which halts further progress (see [Machine health](#machine-health)).

A Machine on an unreachable pool cannot finish deleting, so its member waits (see [Interaction with fencing](#interaction-with-fencing)). If a new Machine cannot be placed, the member waits with `WaitingForCapacity` and keeps its resources.

### Rollout

A Machine is outdated when its template differs from the current one: the `spec`, apart from fields excluded from rolling, or the list of Volume and NetworkInterface templates.

A rollout starts only when every requested member has a Machine that has come up, so members without a Machine are created first, in ascending order (see [Creating Machines](#creating-machines)). MachineSet then replaces outdated Machines one at a time, highest ordinal first: it deletes the Machine and creates it again from the latest template.

An outdated Machine that has not come up is the exception: MachineSet replaces it straight away, without waiting for the rest of the set. Such a Machine is not serving, so replacing it disrupts nothing, and changing the template is enough to recover from a bad change. A Machine that has not come up but is not outdated, for example one waiting for capacity, is left as it is.

Each replacement takes that member out of service and recreates its inline ephemeral volumes, ephemeral interfaces, and local disks. A new Machine that never comes up, for example because of a typo in a reference, stops the rollout at that member until the template is changed again.

### Scale-down and deletion

Scale-down deletes Machines one at a time, highest ordinal first. Their Volumes and NetworkInterfaces remain, and are used again with the same ordinal when the set is scaled up again.

Deleting the MachineSet deletes only its Machines. Volumes and NetworkInterfaces remain and count against quotas until users delete them, for example by name or by the set's label.

### Status

| Field | Meaning |
| --- | --- |
| `observedGeneration` | Generation observed by the controller. |
| `replicas` | Existing Machines of the set. |
| `readyReplicas` | Machines that have come up (see [Machine health](#machine-health)). A later shutdown does not change this. |
| `updatedReplicas` | Machines created from the current template and list of templates. |
| `updateRevision` | Identifier of the current template and list of templates, apart from fields excluded from rolling. |
| `conditions` | `Ready` and `Progressing`. The reason and message name the blocking ordinal or object. |

How revisions are computed and stored is left to the implementation; for example, MachineSet may record them as [ControllerRevisions](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#revision-history), as StatefulSet does.

`Ready` is `True` when every requested member has a Machine that has come up. Power state does not affect it. `Progressing` is `True` while MachineSet has work left: creating, replacing, or deleting Machines. It stays `True` while that work is blocked, and the reason names the blocking member or object, for example a Machine that has not come up or is waiting for capacity, or a name conflict. It is `False` only when nothing is left to do. As with StatefulSet, there is no progress deadline; users and tools that need one apply their own timeout.

## Security Considerations

- **Acting for the user.** Permission to create a MachineSet effectively grants creating Machines, Volumes, NetworkInterfaces, and public VirtualIPs in that namespace. Existing quotas apply to everything the controller creates.
- **Retained resources.** Volumes and NetworkInterfaces outlive the set. Their data and public addresses stay allocated until a user deletes them.
- **Resource reuse.** MachineSet uses existing Volumes and NetworkInterfaces by name. A user who can create those resources in the namespace can place one under an expected name; the namespace is the trust boundary, as for StatefulSet PersistentVolumeClaims. IronCore does not attach a resource that another Machine claims.
- **One Machine per member.** The stable Machine name prevents two Machines for the same member, and MachineSet waits until the old Machine is gone before creating a new one. An unreachable pool never leads to a second Machine (see [Interaction with fencing](#interaction-with-fencing)).
- **Template values.** MachineSet copies every template value to each member without checking it, so a value meant for one member, such as a fixed address or a reference to an existing Volume, ends up on all of them.
- **Secrets.** MachineSet has no access to Secrets. It passes the Secret references in the templates to Machines and Volumes, so all members share those Secrets.

## Testing Strategy

- **Unit and envtest:** appending template entries, rollout detection with `power` excluded, adoption by name and `NameConflict` for Machines, and status.
- **End to end** (IronCore e2e suite), on a multi-host environment with network-attached Volumes and IronCore networking: provisioning, a rollout after a Machine template change including the image of an inline root volume, recreation after eviction, scale-down and scale-up, set deletion and recreation, and capacity shortage. After each recreation, check that Volumes, IPs, prefixes, VirtualIPs, and interface order from templates are unchanged and inline ephemeral volumes are new. Check that a rollout replaces one Machine at a time, highest ordinal first; that adding a template rolls the set, while changes to `power` or to the contents of Volume and NetworkInterface templates do not; that a Machine that never comes up stops the rollout and is replaced once the template is fixed, without manual deletion; and that a Machine shut down after coming up does not stop it.

## Alternatives

Alternatives under "Deferred" are excluded from this version but may be added later. Alternatives under "Not chosen" were considered and set aside for this design.

### Deferred

#### Other rollout strategies

StatefulSet also offers `partition` for canaries, `maxUnavailable` for parallel updates, and `OnDelete`, which leaves the timing to the user. This version rolls one Machine at a time.

#### Retention policies

MachineSet could offer policies to delete Volumes and NetworkInterfaces on scale-down or set deletion, as StatefulSet does with `persistentVolumeClaimRetentionPolicy`. This version always retains them and leaves cleanup to the user. A policy can be added with `Retain` as the default.

#### Interaction with fencing

A Machine on a pool that stays unreachable cannot finish deleting, so its member waits and MachineSet does not create a replacement. Replacing it safely needs a platform fencing mechanism, which guarantees that the old Machine can no longer write to its disks before a new Machine starts. MachineSet does not implement its own mechanism; once IronCore provides one, MachineSet will use it to replace Machines on unreachable pools.

### Not chosen

#### Per-member API object

An earlier draft proposed a controller-owned `MachineSetMember` that recorded each member's resources, UIDs, and replacement progress. Stable names and labels make that state derivable from existing objects, so the extra API, its RBAC, and its garbage-collection rules are not needed.

#### Dedicated template type

An earlier draft used a MachineSet-specific subset of the Machine spec with its own root-disk fields. Passing the Machine spec through needs no MachineSet change when the Machine API gains fields, and leaves validation to IronCore's controllers.

#### Applying template changes to existing resources

MachineSet could push Volume size or encryption changes from the templates to existing Volumes. Volumes and NetworkInterfaces are first-class API objects that users can change directly, so MachineSet leaves them alone and applies template changes only to resources it creates later.

#### StatefulSet behavior for stuck rollouts

With its default ordered policy, StatefulSet waits for a Pod that never becomes ready, even after the template is fixed. The user must also delete the stuck Pod, which the Kubernetes documentation describes as a known issue. MachineSet instead replaces an outdated Machine that has not come up straight away (see [Rollout](#rollout)), so fixing the template is enough. This disrupts nothing, because such a Machine is not serving.

#### External orchestration only

Consumers can already recreate Machines and reattach resources themselves, but each would repeat the same IronCore-specific lifecycle and failure handling.
