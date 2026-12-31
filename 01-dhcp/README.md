# Lab 1: DHCP troubleshooting
<img width="474" height="290" alt="зображення" src="https://github.com/user-attachments/assets/0e5212e2-c85a-437b-b605-08e303bee094" />

## Topology
2 PCs, 1 switch, 1 server (Cisco Packet Tracer)

<img width="479" height="408" alt="зображення" src="https://github.com/user-attachments/assets/6acdb07d-690b-43ea-8654-5ad8b5da472c" />

## Problem
The PC had a 169.254.x.x address and no valid IP.

## Cause
The DHCP service on the server was disabled.

## Fix
I enabled DHCP and requested a new IP on the PC.

## Result
The PC received 192.168.1.1.

BEFORE

<img width="469" height="286" alt="зображення" src="https://github.com/user-attachments/assets/73c752c3-a087-42fc-a27f-a895929b8a14" />

AFTER

<img width="474" height="290" alt="зображення" src="https://github.com/user-attachments/assets/6d2a8f1f-9b71-422f-bcfc-9769529b3b51" />

## What I learned
A 169.254.x.x address means the PC got no answer from DHCP.
