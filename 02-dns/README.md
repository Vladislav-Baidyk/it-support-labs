# Lab 2: DNS troubleshooting

<img width="699" height="702" alt="зображення" src="https://github.com/user-attachments/assets/f9866627-01e6-4098-899f-f786205a85ea" /><img width="978" height="801" alt="зображення" src="https://github.com/user-attachments/assets/d8deafe3-b728-416b-8138-5598714d51e2" />

## Topology
2 PCs, 1 switch, 1 server (Cisco Packet Tracer)

<img width="379" height="385" alt="зображення" src="https://github.com/user-attachments/assets/0dfd7c9b-6b43-48b6-b5b8-b482df4f0ef7" />


## Problem
The website test.local did not load on the PC.

## Cause
The DHCP pool did not provide a DNS server address (0.0.0.0).

## Fix
I set the DNS server to 192.168.1.100 in the DHCP pool and renewed the IP on the PC.

## Result
The website test.local loaded successfully.

BEFORE

<img width="978" height="801" alt="зображення" src="https://github.com/user-attachments/assets/80c2d46e-6b02-4370-b2e3-b7222135d0e8" />

AFTER

<img width="699" height="702" alt="зображення" src="https://github.com/user-attachments/assets/14e76dd7-b41d-4aea-b2c5-ee399788acec" />
<img width="699" height="706" alt="зображення" src="https://github.com/user-attachments/assets/3f4cde5d-32b8-4d9a-8e7c-18e87e850226" />


## Extra test
I turned off the DNS service. The website did not load by name,
but it loaded by IP address (192.168.1.100).

![DNS off](dns-off.png)

## What I learned
DNS resolves a name to an IP address. If a site works by IP
but not by name, I should check DNS.
