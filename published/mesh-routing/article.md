---
title: Mesh Routing
category: Field Ops
author: hendrik
difficulty: advanced
---

## When to use a mesh

A mesh network keeps its links alive by letting nodes relay traffic for one
another. It suits teams spread over an area where direct links are unreliable
and where running cable is impractical. The trade off is complexity: every
extra hop costs latency and airtime.

## Planning node placement

Place nodes at high points with clear line of sight where possible. Aim for
overlap so that every node can reach at least two others; a single link is a
single point of failure. Walk the site first and mark candidate positions on a
map before carrying any hardware. Keep notes on obstructions and on the
distance between positions.

## Addressing and roles

Agree on a naming scheme before configuring anything. Give each node a stable
name that reflects its position, not the person who installed it. Decide which
nodes may act as relays and which are leaves that only carry their own
traffic. Document the roles so that a replacement node can be dropped in
without a redesign.

## Testing

Bring the mesh up one node at a time. Confirm each new node can reach the
existing network before moving to the next position. Run a simple throughput
and latency test between the two furthest nodes. If performance is poor,
re-check antenna orientation and reduce the number of concurrent relays rather
than adding power.

## Common mistakes

The most common mistake is to add nodes without measuring the existing links.
More nodes can reduce performance when every node relays at maximum power and
the airtime is saturated. Another frequent problem is inconsistent naming,
which makes the topology impossible to reconstruct later. Finally, do not
mount a node permanently during the first survey; leave it accessible until
the whole mesh has been tested end to end.

## Maintenance

Keep a maintenance log with battery changes, firmware versions and any
relocations. A mesh that is understood by only one person is fragile. Rotate
the on-call responsibility and make sure at least two team members can
reconfigure the network from scratch.
