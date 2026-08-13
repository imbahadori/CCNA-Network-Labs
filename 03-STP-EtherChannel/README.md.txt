# STP & EtherChannel

## Overview

This project demonstrates Layer 2 redundancy using Spanning Tree Protocol (STP) and EtherChannel.

## Network Design

The topology consists of three Cisco switches connected in a triangle.

Each switch-to-switch connection uses two physical links combined into an EtherChannel.

## EtherChannel Links

- SW1 ↔ SW2: GigabitEthernet 0/1-2
- SW1 ↔ SW3: FastEthernet 0/23-24
- SW2 ↔ SW3: FastEthernet 0/21-22

## VLANs

- VLAN 10 – USERS
- VLAN 20 – ADMIN

## Technologies

- VLAN
- Trunking
- STP
- EtherChannel
- LACP
- Layer 2 Redundancy

## Objective

The objective is to prevent Layer 2 loops while maintaining redundant links between switches.

EtherChannel combines multiple physical links into a logical link, while STP prevents switching loops.

## Failure Testing

One physical link in an EtherChannel is disabled to verify link redundancy.

STP behavior is also observed when a redundant path becomes unavailable.

## Verification

Useful commands:

- `show etherchannel summary`
- `show interfaces trunk`
- `show spanning-tree`
- `show vlan brief`

## Tools

- Cisco Packet Tracer

## Files

- `03-STP-EtherChannel.pkt` – Packet Tracer project
- `topology.png` – Network topology
- `configuration.txt` – Switch configuration