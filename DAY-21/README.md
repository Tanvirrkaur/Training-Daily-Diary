# Day 21 — Basic Netcat Practice

## Daily objective
Understand Netcat as a simple tool for TCP/UDP connections and basic troubleshooting.

## Background and concepts
Netcat (`nc`) is a networking utility that can create connections and send or receive data over TCP or UDP. It can be used for simple client-server exercises, connectivity troubleshooting and banner observation in an authorized lab.

Netcat is a general-purpose utility. Because it can create listeners and connections, it should be used carefully and only on systems and ports within the lab scope.

## Activities and topics covered
- Studied the client and listening-server roles.
- Practised a simple connection between the two lab VMs.
- Observed how text can be exchanged over a connection.
- Reviewed how a listening port differs from a client connection.
- Discussed the use of Netcat for basic troubleshooting and service observation.

## Commands and practical reference
The general pattern is:

```bash
nc -l <PORT>
```

On the client:

```bash
nc <LAB_IP> <PORT>
```

Exact flags can differ between Netcat variants. Use a high, unused lab port and stop the listener when the exercise is complete. Do not expose the listener to an untrusted network.

## Observations and learning outcome
Netcat illustrates the basic relationship between a listening service and a connecting client. It can help check whether a TCP path is working, but it is not a replacement for a full protocol analyser.

## Daily summary
Record the actual client/server setup, port selected and whether data was exchanged.

