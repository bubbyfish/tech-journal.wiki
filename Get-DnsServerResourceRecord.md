[Get-DnsServerResourceRecord](https://docs.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=win10-ps) is a Powershell command used to pull resource records from a specified DNS zone. 

This command gives the following information about a resource record from a DNS zone:
* HostName
* RecordType
* RecordClass
* TimeToLive
* Timestamp
* RecordData

Some key parameters include:
* ComputerName - specifies a DNS server
* Name - specifies a node name within a selected zone
* RRType - specifies the type of the resource record
* ZoneName - specifies the name of a DNS server zone
* ZoneScope - specifies the name of a zone scope