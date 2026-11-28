
# Day 01 – Introduction to Virtualization and UTM Installation

## Daily Objective
Today, I started setting up my cybersecurity practice environment. The main goal was to understand virtualization, learn how virtual machines work, and install UTM on my MacBook so that I can use it for upcoming practical exercises.

## What I Learned

Before starting with the practical setup, I explored the concept of virtualization and why it is important in cybersecurity.

Virtualization allows us to run multiple operating systems on a single physical computer without having to install them directly on the main system.

A virtual machine (VM) behaves like a separate computer. It has its own virtual RAM, CPU, storage and network configuration.

I also understood the difference between:

- **Host OS:** The main operating system running on my physical computer (macOS).
- **Guest OS:** The operating system installed inside a virtual machine (for example, Kali Linux).
- **Virtualization Software:** The application that helps create and manage virtual machines (UTM).

One important thing I learned is that virtualization is useful for cybersecurity because it allows us to practise different security techniques in an isolated environment without directly affecting our main operating system.

## Practical Work Performed

I started by downloading and installing UTM on my MacBook.

During the setup, I explored the UTM interface and understood how to create a new virtual machine.

The following activities were completed:

1. Studied the basics of virtualization and its applications in cybersecurity.
2. Downloaded UTM for macOS.
3. Installed UTM and opened the application.
4. Explored the available options for creating a new virtual machine.
5. Went through the different VM configuration settings.
6. Understood the purpose of allocating RAM, CPU cores and storage to a virtual machine.
7. Explored the available network configuration options.
8. Learned why snapshots and backups are useful when experimenting with virtual machines.

## Tools and Technologies Used

| Tool | Purpose |
|---|---|
| macOS | Host operating system |
| UTM | Virtual machine management |
| QEMU | Virtualization and machine emulation backend |
| Kali Linux | Planned attacker machine |
| Metasploitable 2 | Planned vulnerable target machine |

## Configuration Details

The following environment is being prepared for the upcoming cybersecurity practical sessions.

- Host Operating System: macOS
- Virtualization Application: UTM
- Planned Virtual Machines: Kali Linux and Metasploitable 2
- Network Setup: To be configured during VM creation

**Note:** Actual RAM, CPU and storage allocations will be added after configuring the virtual machines.

## Commands and Practical Reference

No Linux terminal commands were required on the first day because the work was focused on installing and understanding the virtualization platform.

The main task was to prepare the environment for future practical exercises.

## Challenges and Observations

While exploring UTM, I understood that creating a virtual machine requires proper resource allocation.

Allocating too much memory or storage to a VM can affect the performance of the host system. Therefore, it is important to choose suitable configurations according to the available system resources.

I also learned that network configuration is an important part of cybersecurity labs because virtual machines need to communicate with each other during testing.

## Learning Outcome

By the end of Day 01, I understood the basic concept of virtualization and its importance in cybersecurity.
I successfully installed UTM and became familiar with its interface and virtual machine creation process.
This setup will be used in the upcoming days to create a small virtual cybersecurity lab using Kali Linux and Metasploitable 2.


**What went well:**  
I was able to install UTM and explore its basic features successfully.

**What I need to explore further:**  
I still need to understand VM network configurations and how two virtual machines communicate with each other.

**Next day's plan:**  
Continue setting up the virtual lab and explore Linux operating systems required for cybersecurity practice.

---

*Day 01 completed – Building the foundation for my hands-on cybersecurity training.*
