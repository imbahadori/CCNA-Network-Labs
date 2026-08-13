# ACL & Network Segmentation

## Overview

This project demonstrates network segmentation and traffic filtering using VLANs, Inter-VLAN Routing, Router-on-a-Stick, and an Extended Access Control List (ACL).

## VLANs

- VLAN 10 – USERS
- VLAN 20 – ADMIN
- VLAN 30 – GUEST

## Security Policy

| Source | Destination | Action |
|---|---|---|
| USERS | ADMIN | ALLOW |
| ADMIN | USERS | ALLOW |
| GUEST | USERS | DENY |
| GUEST | ADMIN | DENY |
| GUEST | GUEST | ALLOW |

## Technologies

- VLAN
- Trunking
- 802.1Q
- Router-on-a-Stick
- Inter-VLAN Routing
- Extended ACL
- Network Segmentation

## Objective

The objective is to isolate the Guest network from internal Users and Admin networks while maintaining normal communication within the Guest VLAN.

## Verification

The configuration is verified using ICMP tests and ACL counters.

Useful commands:

- `show access-lists`
- `show ip interface brief`
- `show interfaces trunk`
- `show vlan brief`
- `show ip route`

## Tools

- Cisco Packet Tracer

## Files

- `04-ACL-Network-Segmentation.pkt` – Packet Tracer project
- `topology.png` – Network topology
- `configuration.txt` – Router and switch configuration