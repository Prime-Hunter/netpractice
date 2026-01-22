# NetPractice

*This project has been created as part of the 42 curriculum by lde-guil*

## Description

NetPractice is a training interface designed to master networking concepts through hands-on configuration exercises. The project provides a series of 10 levels that require learners to configure network devices, assign IP addresses, calculate subnet masks, and design network topologies.

The goal of NetPractice is to solidify understanding of:
- IP address allocation and management
- Subnet mask calculation and application
- Network routing and gateway configuration

## Instructions

### Running the Training Interface

1. **Open the training interface:**
   - Locate the `index.html` file in the project root
   - Open it in a web browser
   - Select training or evaluation mode depending on your goal

2. **Navigating through levels:**
   - Complete the network configuration for each level as instructed
   - Verify your solution by checking the interface feedback

3. **Exporting configurations:**
   - After successfully completing each level, the interface provides an option to export your configuration
   - Download the configuration file
   - Save each exported configuration file for submission

### Compilation and Installation

This project requires no compilation. Simply ensure you have:
- A modern web browser
- All project files present in the directory structure

### Submission Requirements

To submit your work:
1. Complete all 10 levels of the NetPractice training interface
2. Place all 10 exported configuration files (one per level: `level1.json` through `level10.json`) at the **root of the repository**

## Resources

### Networking Concepts Covered

This project focuses on the following core networking concepts:

- **TCP/IP Addressing:** Understanding IPv4 address structure (octets, decimal notation)
- **Subnet Mask:** Calculating and applying subnet masks for network segmentation
- **Default Gateway:** Configuring routing between different network segments
- **Routers and Switches:** Understanding device functionality in network topologies
- **IP Routing:** Configuring paths for packets between networks

### References and Documentation

- **RFC 791 - Internet Protocol (IPv4):** https://www.ietf.org/rfc/rfc791.txt
- **RFC 1918 - Private Address Space:** https://www.ietf.org/rfc/rfc1918.txt
- **Cisco Networking Academy - CCNA Routing & Switching:** https://www.netacad.com/
- **Subnet Calculator Resources:** https://www.subnet-calculator.com/
- **IP Subnetting Guide:** https://www.ibm.com/docs/en/i/7.3?topic=concepts-tcp-ip-addressing

### AI Usage

AI assistance was utilized for :

- Identify and compile relevant references for networking concepts
- Generate clear explanations of networking principles and learning objectives
- Grammatical corrections and better layout of the README file

## Project Structure

```
NetPractice/
├── README.md
└── src/
    ├── level1.json
    ├── level2.json
    └── ...
    └── level10.json
```