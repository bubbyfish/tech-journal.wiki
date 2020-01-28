[SNMP](https://www.manageengine.com/network-monitoring/what-is-snmp.html) stands for simple network management protocol. It is an application layer protocol that in part of the TCP/IP protocol suite.

There are four basic components of SNMP:
* SNMP Manager
* Managed Devices
* SNMP Agent
* MIB


***
**SNMP Manager**

This is a separate device that communicates with the SNMP Agent implemented network devices. Important functions include querying agents, getting responses from agents, setting variables in agents, and acknowledging asynchronous events from agents.

**Managed Devices**

This is relatively self-explanatory. It is any device on the network that requires monitoring.

**SNMP Agent**

The SNMP agent is a program that is packaged within the network element. When you enable it, the agent is able to collect the management information database from the device and makes it available to the SNMP manager when queried for. Important functions include collecting management information about the local environment, store and retrieve information as defined in the MIB, signal events to the manager, and act as a proxy for some non-SNMP manageable network node.

**Management Information Database**

See [MIBs](https://github.com/bubbyfish/tech-journal/wiki/MIBs) 