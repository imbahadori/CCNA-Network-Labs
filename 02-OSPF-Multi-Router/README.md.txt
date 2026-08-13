# OSPF Multi-Router Network

## Overview

This project demonstrates dynamic routing between three Cisco routers using OSPF.

## Network Design

The topology consists of three routers connected in a redundant triangle:

R1 — R2 — R3
 \           /
  \---------/

OSPF Area 0 is used for dynamic route exchange.

## Technologies

- OSPF
- Dynamic Routing
- OSPF Neighbor Adjacency
- Routing Table
- Redundant Paths
- IPv4 Addressing

## Objective

The objective is to allow multiple LANs to communicate dynamically using OSPF instead of manually configured routes.

The topology also provides an alternative path between routers in case of a link failure.

## Verification

The following commands are used to verify the configuration:

- `show ip ospf neighbor`
- `show ip route`
- `show ip ospf`
- `traceroute`

## Failure Testing

A router-to-router link is disabled to verify that OSPF can select an alternative path.

## Tools

- Cisco Packet Tracer

## Files

- `02-OSPF-Multi-Router.pkt` – Packet Tracer project
- `topology.png` – Network topology
- `configuration.txt` – Router configuration