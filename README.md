This project implements a high availability and disaster recovery solution using SQL Server Failover 
Cluster Instance (FCI) on a three-node Windows Server Failover Cluster (WSFC) environment. 
The architecture ensures: 
1. High availability and disaster recovery at instance level  
2. Automatic failover between nodes
3. Centralized shared storage
4. Minimal downtime during failures  

The setup consists of: 
1 Domain Controller (DC)  
3 Cluster Nodes (Node1, Node2, Node3)  
Shared Storage using iSCSI (configured from DC/File Server)  

This solution is ideal for enterprise systems where instance-level protection is required without 
database-level replication. 

Problem Statement 
In enterprise environments: 
Single SQL Server instances create a single point of failure  
Hardware or OS failure leads to complete service downtime  
Business-critical applications require continuous availability  
A robust failover mechanism is required to ensure automatic recovery and uptime. 

Solution 
Implemented: 
Active Directory Domain Services (AD DS)  
Windows Server Failover Clustering (WSFC)  
iSCSI-based Shared Storage  
SQL Server Failover Cluster Instance (FCI) 
