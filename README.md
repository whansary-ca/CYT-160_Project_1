# CYT160 Project 1 — Network Traffic Monitoring

This repository contains the CYT160 virtualization assignment on monitoring virtual-machine network traffic and detecting suspicious activity with Suricata and Kibana.

## Project objective

Build a small virtual lab where two Ubuntu virtual machines exchange normal and simulated suspicious traffic. Suricata monitors the traffic, Filebeat forwards the resulting event logs, Elasticsearch stores and indexes them, and Kibana provides analysis and dashboards.

## Technologies

- Ubuntu virtual machines
- VMware or another hypervisor
- Suricata IDS/IPS
- Filebeat
- Elasticsearch
- Kibana
- Nmap and hping3

## Traffic scenarios

- Normal traffic: ICMP ping and SSH
- Suspicious traffic: port scanning with Nmap and SYN-flood simulation with hping3
- Analysis: Suricata alerts, source and destination IPs, protocols, ports, and traffic volume

## Repository contents

- [CYT160_Project_1.pdf](CYT160_Project_1.pdf) — complete 8-page project assignment and implementation guide

## Security note

The suspicious-traffic exercises described in this project are intended only for an isolated lab environment using systems you own or are explicitly authorized to test.
