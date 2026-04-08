# Multi-VM Vagrant Web + DB Setup (Day 36 — DevOps Lab)

## Overview
This project demonstrates the provisioning of a *multi-VM environment* using *Vagrant* and *VirtualBox*. It simulates a basic infrastructure consisting of:

- A *Web Server VM* (web-server)
- A *Database Server VM* (db-server)

Both virtual machines are configured on a *private network, enabling secure and direct communication. This project highlights core **DevOps practices*, including Infrastructure as Code (IaC), environment reproducibility, and system verification.

---

## Key Features

- *Multi-VM Provisioning* using a single Vagrantfile  
- *Custom Hostnames* for clear system identification  
- *Private Network Configuration* with static IP addressing  
- *Secure SSH Access* into each virtual machine  
- *Network Connectivity Verification* using ICMP (ping)  
- *Reproducible Infrastructure Setup*  

---

## Project Structure

Multi-VM-Vagrant/
├── Vagrantfile
├── README.md
└── .vagrant/

---

## Vagrantfile Configuration

The environment is defined using Vagrant as follows:

Vagrant.configure("2") do |config|

  # Web Server VM
  config.vm.define "web" do |web|
    web.vm.box = "ubuntu/focal64"
    web.vm.hostname = "web-server"
    web.vm.network "private_network", ip: "192.168.56.10"
    web.vm.boot_timeout = 600
  end

  # Database Server VM
  config.vm.define "db" do |db|
    db.vm.box = "ubuntu/focal64"
    db.vm.hostname = "db-server"
    db.vm.network "private_network", ip: "192.168.56.11"
    db.vm.boot_timeout = 600
  end

end

### Configuration Highlights
- *Ubuntu 20.04 (focal64)* used as the base image  
- Static private IPs ensure consistent inter-VM communication  
- Extended boot timeout improves reliability during provisioning  

---

## How to Run the Project

1. Navigate to the project directory:
   cd C:\Users\OLAJIDE\DevOps-Lab\Multi-VM-Vagrant

2. Start both virtual machines:
   vagrant up

3. Check VM status:
   vagrant status

4. Access the VMs via SSH:
   vagrant ssh web
   vagrant ssh db

---

## Verification

### Hostname Validation
- Web VM → web-server  
- DB VM → db-server  

### Network Connectivity Test

From Web Server:
   ping -c 4 192.168.56.11

From DB Server:
   ping -c 2 192.168.56.10

Successful responses with *0% packet loss* confirm proper network configuration and communication between both machines.

---

## Key Takeaways

- Demonstrates *Infrastructure as Code (IaC)* using Vagrant  
- Implements a *multi-tier virtual environment* (Web + DB)  
- Validates *network communication between isolated systems*  
- Reinforces *DevOps fundamentals*: automation, consistency, and verification  

---

## Skills Demonstrated

- Vagrant & VirtualBox  
- Multi-VM provisioning  
- Private network configuration  
- Linux system interaction (SSH, hostname, ping)  
- Infrastructure automation and environment setup  

---

## Future Improvements

- Automate provisioning using shell scripts or Ansible  
- Install and configure a real web server (Apache/Nginx)  
- Integrate a database service (MySQL/PostgreSQL)  
- Extend architecture to a full 3-tier application setup