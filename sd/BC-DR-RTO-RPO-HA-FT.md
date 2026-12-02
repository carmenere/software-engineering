# Table of contents
- [Table of contents](#table-of-contents)
- [Properties of reliabile systems](#properties-of-reliabile-systems)
- [BCRP](#bcrp)
- [HA and FT](#ha-and-ft)
  - [HA](#ha)
  - [FT](#ft)
  - [Redundancy](#redundancy)
  - [Replication](#replication)
  - [Backup](#backup)
  - [Failover and failback](#failover-and-failback)
  - [Scalability](#scalability)
- [DR](#dr)

<br>

# Properties of reliabile systems
Properties of reliabile system:
- **Disaster recovery** (**DR**);
- **Fault tolerance** (**FT**);
- **High availability** (**HA**);

<br>

# BCRP
The terms **business continuity** (**BC**) and **disaster recovery** (**DR**) are often interchanged and sometimes viewed as the same thing. But hey are **differ**: *DR* is a subset of *BC*.<br>

**Business continuity** (**BC**) is the state in which a business can continue operations during failures, outages, or disasters. *Business continuity* requires **proactive** planning, preparation, and the implementation of resilient systems and processes.

**Business continuity planning** is a **process**, not a one-time event. The result of *business continuity planning* is a **business continuity plan** (**BRP**).

Any *BRP* that is created should be **reviewed** and **updated regularly** to ensure that it remains relevant and effective, and that it supports current business needs.

<br>

A **BRP** is based on *risk assessment* and various *approaches to mitigate that risks* and should include the following sequential steps:
- **risk identification**: the **initial phase** in business continuity planning, the result is a **list** of all risk and **impact** of each risk;
- **risk classification**: **likelihood** of each risk, usually all risks are devided into 2 categories: **common risks** (high likelihood) and **uncommon risks** (low likelihood);
- **risk mitigation**: design **mitigation strategies** for each risk;

<br>

**HA**/**FT** deals with **common risks**.<br>
**DR** deals with **uncommon risks**.<br>

<br>

**High availability** (**HA**) and **Fault tolerance** (**FT**) are both about designing a solution to be **resilient to day-to-day issues** and to meet the business needs for availability.<br>
In short, *FT* = **keep running**; *HA* = **recover fast**.<br>
**Disaster recovery** (**DR**) is about planning how to deal with **uncommon risks** and the **catastrophic outage** that can result.<br>

<br>

**HA** and **FT** can be achieved through:
- **redundancy**;
- **replication** (aka **data redundancy**);
- **failover**;
- **backups**;

<br>

# HA and FT
## HA
**High availability** (**HA**) is the ability of a system to provide a **high level** of **availability**.<br>
The **availability** of system is the **probability** that the system operates when needed.<br>

**Availability** is usually expressed as a **percentage** of **uptime per year**: `Availability = uptime / (uptime + downtime) * 100`<br>

An **uptime** an amount of time a system is performing its mission.<br>
A **downtime** an amount of time a system is **not** performing its mission.<br>

**Availability** is frequently measured by the number of **nines**: **99%** availability is called **2 nines**, **99.9%** availability is called **3 nines** and so on.<br>

|Availability %|Downtime per year|
|:-------------|:----------------|
|90% (**one nine**)|36.53 days|
|99% (**two nines**)|3.65 days|
|99.9% (**three nines**)|8.77 hours|
|99.99% (**four nines**)|52.60 minutes|
|99.999% (**five nines**)|**5.26 minutes**|

<br>

## FT
**Fault tolerance** (**FT**) is the ability of a system to **continue operating**, in some defined capacity, in the event of a **failure**.
For example, a web application might be designed to continue operating even if a single web server fails.


## Redundancy
**Redundancy** is the means **duplicating instances** to increase the reliability of the workload, i.e. deploying multiple instances of a component.<br>

<br>

*Types of redundancy* **by role** of nodes:
- **active-passive** means that **some** nodes are **active**, **some** nodes are **inactive** and they **don't process** requests from clients;
- **active-active** means that **all** nodes are **active** and **process** requests from clients;

<br>

*Types of redundancy* **by distance between nodes**:
- **local redundancy**: inside a datacenter;
- **zone redundancy**: between availability zones within a region;
- **geo-redundancy**: across regions;

<br>

## Replication
**Redundancy for data** is called **replication**.<br>
With **replication**, you can maintain multiple **real-time** or **near-real-time** **copies of live data**, called **replicas**. If one replica becomes unavailable, the system might fail over so that another replica takes over its function.<br>

*Types of replication*:
- **synchronous replication** requires updates to take place on multiple replicas before the update is considered complete;
- **asynchronous replication** happens in the background;

<br>

## Backup
**Backup** takes a **copy of your data at a specific point in time**. If there's a problem, you can restore the backup later. However, any changes to your data that happened after the backup was taken won't be in the backup, and might be lost.<br>

<br>

## Failover and failback
**Failover** is switching to a **redundant** or **standby** component of FT system **upon the failure**, i.e. switching traffic **from** unhealthy instances **to** healthy ones.<br>
**Failback** is the process of switching traffic **back to** the **original primary** instance.<br>

<br>

In some situations, it's **not necessary** to fail back at all because each instance is equally capable of acting as the primary. **However**, there are some situations where it's **important to failback**, e.g. backup link through second ISP is more expensive.<br>

The *failover* and *failback* require **multiple instances**. Each of those instances assumes a particular role:
- **primary** (aka **active**, **master**) instances **actively do work**, like serving incoming requests from clients, typically there's **one primary** instance at a time;
- **secondary** (aka **passive**, **standby**, **slave**) instances are **inactive**, but are ready to be switched to become the primary if required, there might be **several** secondary instances;

<br>

## Scalability
**Scalability** is the abilities of a system to **handle increased load** by **adding** and **removing** *resources*.<br>

<br>

# DR
A **disaster** is a **catastrophic event** that has **large negative impact** on **BC**. Examples of *disasters* include:
- **natural disasters**: such as hurricanes, earthquakes, floods, or fires;
- **human errors that result in a major impact**: such as accidentally deleting production data, or a misconfigured firewall that exposes sensitive data;
- **major security incidents**: like denial of service or ransomware attacks that lead to data corruption, data loss, or service outages;

<br>

**Disaster recovery** (**DR**) is an ability of organization or system to **recover from catastrophic events**.<br>
The goal of **DR** is to enable the organization or system to **quickly resume work** as soon as possible **after** a disaster occurs.<br>

**DR** is a **crucial** aspect of **BC**.<br>

A **disaster recovery plan** (**DRP**) is a documented that describes how an organization can quickly resume work after an unplanned incident.<br>
A **DRP** is an essential part of **BCP**.<br>

<br>

A complete **DR plan** (**DRP**) must specify the **RPO** and **RTO**:
- **Recovery Point Objective** (**RPO**) is the **maximum duration of acceptable data loss** in the event of a disaster;
- **Recovery Time Objective** (**RTO**) is the **maximum duration of acceptable downtime** in the event of a disaster;

<br>

**RPO** vs. **RTO**:<br>
![rpo-rto](/img/rpo-rto.png)