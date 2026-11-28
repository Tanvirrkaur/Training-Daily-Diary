# Day 24 — IDS Project Architecture: Kali Linux, Metasploitable 2 and Snort

## Daily objective
Define the components, traffic path and testing workflow for the Snort-based IDS.

## Background and concepts
The project uses Kali Linux as the authorized source of test traffic, Metasploitable 2 as the deliberately vulnerable destination and Snort as the network monitoring component. The important design requirement is that the sensor must observe the packets exchanged by the test machines.

A sensor connected to a virtual network does not necessarily see every unicast packet between other VMs. Depending on the hypervisor, the lab may require the sensor to be placed on the relevant network segment or a supported packet-mirroring arrangement. Packet visibility should be verified independently before evaluating rule performance.

## Activities and topics covered
- Reviewed the responsibilities of all three project components.
- Mapped the traffic path from Kali to Metasploitable.
- Discussed where Snort should be positioned.
- Reviewed the role of `HOME_NET`, rule files and alert output.
- Planned controlled tests such as ICMP traffic, TCP connections and limited port scanning.
- Identified the need to record alert timestamps, source/destination details and rule messages.

## Commands and practical reference
Planned workflow:

1. Confirm the isolated lab topology.
2. Record the actual IP addresses and interface names.
3. Verify that Snort can observe the relevant traffic.
4. Configure Snort for the installed version.
5. Load project-specific rules.
6. Generate authorized test traffic.
7. Compare generated traffic with alerts and logs.

No IP addresses, interface names or alert results should be invented.

## Observations and learning outcome
The project architecture links Linux, networking and reconnaissance skills with defensive detection. Correct sensor visibility is a prerequisite for meaningful testing.

## Daily summary
Completed the project design discussion and outlined the implementation workflow. Add actual configuration and test evidence only after carrying out those steps.

