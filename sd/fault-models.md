# Table of contents
- [Table of contents](#table-of-contents)
- [Fault vs. Error vs. Failure](#fault-vs-error-vs-failure)
- [Fault models](#fault-models)

<br>

# Fault vs. Error vs. Failure
`Fault` -> `Error` -> `Failure`:
- a **fault** (aka **defect** or **malfunction**), represents the **physical** or **logical** condition that **may lead** to **error**, which in turn **may lead** to **failure**
  - i.e., a **fault** is the **cause of** an **error** or **failure**;
  - a **fault** *may exist* **without** *being seen*;
  - **faults** are typically caused by **hardware defects**, **software bugs**, or **design flaw**;
  - **faults** are almost **non-avoidable**;
- an **error** is the **manifestation of a fault** that results in incorrect behavior or outputs from the system;
  - **errors** **may lead** to a **failure**;
- a **failure** is an **inability** of a **system** or **component** to **perform** required **functions** according to its specification;
  - a **failure** is the **result of** an activated *fault* and it is **visible** to end user;

<br>

# Fault models
A **fault model** tells you which **type of faults** can occur in a system.<br>

A crash failure is a system fault where a component, such as a process, node, or server, suddenly stops functioning and ceases all operations, typically due to hardware failure, software bugs, or resource exhaustion. 

**Fault models**:
- **crash failures** or just **crashes**:
  - **fail-stop failure** (the simplest failure model):
    - **characteristics**:
      - a component can **suddenly stop** working and **does not recover**;
      - the *failed component* **no longer sends** or **receives** any messages;
      - *other components* can **easily detect** this failure via **timeouts**;
  - **fail-recovery failure**:
    - **characteristics**:
      - a component can **suddenly stop** working, but **can recover** and **resume operations**;
      - *other components* can might mistakenly **continue interacting** with the *failed component*;
      - it is **harder to detect**;
  - **detection**:
    - **health checks**;
    - **retry timeouts**;
  - **mitigation**:
    - **redundancy**;
    - **replication**;
    - **failover**;
- **omission failure**:
  - **characteristics**:
    - a component **fails** to **receive** and/or **send** a message;
    - **messages lost** in transit;
    - the system continues operating, but **messages** are **lost** and **not delivered**;
  - **detection**:
    - **health checks**;
    - **retry timeouts**;
    - **monitoring network health**;
  - **mitigation**:
    - **redundancy**: **additional links/connections**;
    - **failover**;
- **temporal failures**:
  - **characteristics**:
    - a component **send** or **receive** messages **too late** or **too early**
    - this **may lead** to **incorrect ordering** or **duplicates** which in turn **may lead** to *data inconsistency*, *race conditions* or *synchronization issues*;
  - **mitigation**:
    - **vector clocks**;
    - **consensus algorithms** (such as **Paxos** and **Raft**);
- **byzantine failure**:
  - **characteristics**:
    - a component behaves **unpredictably** or **arbitrarily**;
    - a component **intentionally mislead** *other components* by sending **contradictory**, **false**, **malicious** or **incorrect** data to *other components*
    - a component **sabotages the whole system**;
  - **mitigation**:
    - **PBFT algorithm**
      - we need **3k+1** nodes to resist the attacks of **k** *byzantine failures*;
