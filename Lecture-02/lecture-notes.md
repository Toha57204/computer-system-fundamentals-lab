# Lecture 02 Notes - Systems Concepts and Systems Architecture

## 1. What Is a System?

Different examples of systems include:

- Plumbing system
- Solar system
- Home network system
- Inventory control system

Although these systems are very different, they all contain multiple components that interact with each other.

---

## 2. Definition of a System

A system is a collection of components that are linked together and organized so that they can be recognized as one unit.

Important parts of a system include:

- Components
- Links
- Interfaces
- Boundary
- Environment

---

## 3. Components

Components are the individual parts that make up a system.

For example, in a home network system, components may include:

- Router
- Modem
- Computers
- Printer
- Network-attached storage

The components communicate through connections or links.

---

## 4. System Boundary

The boundary separates the system from everything outside it.

Anything outside the system boundary is considered part of the environment.

---

## 5. Environment

The environment refers to everything outside the system.

A system can interact with its environment through interfaces.

---

## 6. Interface

An interface is a point where the system communicates or interacts with something else.

Interfaces allow information, resources or services to move into or out of the system.

---

## 7. System Decomposition

System decomposition means dividing a large system into smaller components and linkages.

Components may be:

- Irreducible components
- Smaller subsystems

Decomposition is normally hierarchical.

Example:

```text
Large System
│
├── Subsystem A
│   ├── Component 1
│   └── Component 2
│
└── Subsystem B
    ├── Component 3
    └── Component 4
```

This makes complex systems easier to understand and manage.

---

## 8. System Architecture

System architecture describes:

- Fundamental properties of a system
- Relationships between components
- Connections
- Constraints
- Linkages
- Relationships between the system and its environment

Architecture therefore describes how the different parts of a system are organized and interact.

---

## 9. Abstraction of Systems

An abstraction is a simplified representation of a real system.

Different abstractions can show different aspects of the same system.

For example, a business can be represented using:

- Business organization chart
- Business application architecture

These two diagrams describe the same organization from different perspectives.

---

## 10. Business Organization Chart

A business organization chart represents departments and organizational relationships.

Examples shown in the lecture include:

- Corporate executive management
- Marketing and sales
- IT
- Human resources
- Finance

The IT department can include:

- System planning and development
- System administration
- User support

---

## 11. Business Application Architecture

Business application architecture represents the applications and information systems used by an organization.

Examples include:

- Marketing information system
- Executive information system
- Order entry system
- Accounts receivable
- Order fulfilment
- Financial information system
- Purchasing
- Accounts payable

This abstraction focuses on applications and information flow rather than organizational departments.

---

# 12. IT System Architectures

The lecture introduces several IT system architectures:

- Distributed processing systems
- Client-server computing
- Two-tier architecture
- Three-tier architecture
- N-tier architecture
- Web-based computing
- Peer-to-peer computing

---

# 13. Client-Server Computing

Client-server computing involves two main roles.

## Client

The client requests a service.

## Server

The server provides the requested service.

Basic process:

```text
Client
   ↓
Request
   ↓
Network
   ↓
Server
   ↓
Service Response
   ↓
Client
```

Examples of services include:

- Email services
- File services
- Print services
- Directory services
- Web services
- Database services
- Application services
- Remote access services

---

# 14. Basic Client-Server Architecture

The client sends a request through a communication channel.

The server receives the request, processes it and sends a service response back to the client.

Example:

```text
Client → Request → Server
Client ← Response ← Server
```

---

# 15. Advantages of Client-Server Architecture

Centralizing services provides several advantages.

### Easier Administration

IT professionals can manage services from centralized servers.

### Easier Access

Users can locate and access resources more easily.

### Resource Consistency

Files and data can be managed centrally.

### Hardware Efficiency

Organizations can purchase a smaller number of powerful servers instead of requiring every client to perform all processing.

---

# 16. Servers on a Network

A network may contain multiple specialized servers.

Examples include:

- Web server
- Database server
- File server
- Email server
- Application server
- Print server

Multiple clients can access these servers through the network.

---

# 17. Two-Tier Architecture

Two-tier architecture involves two computers or layers in providing a service.

Example:

```text
Web Browser ↔ Web Server
```

This model is commonly used on intranets and the Internet.

---

# 18. Three-Tier Architecture

Three-tier architecture introduces an additional system or layer.

Example:

```text
Client
   ↓
Web Server
   ↓
Database / Application Server
```

The lecture describes three computers being involved in delivering a service.

---

# 19. N-Tier Architecture

N-tier architecture extends the idea further.

Instead of two or three layers, a system can contain many different layers or services.

This can help separate different responsibilities within a large application.

---

# 20. Cloud Computing

Cloud computing moves many functions traditionally performed inside an organization's data centre to services available over the Internet.

The lecture introduces three major service models:

- SaaS
- PaaS
- IaaS

---

# 21. Software as a Service - SaaS

SaaS provides complete software applications through a server.

The application runs on the service provider's systems and the results are delivered to the user's client device.

Conceptually:

```text
User
 ↓
Software Application
 ↓
Cloud Provider
```

The user primarily uses the application without managing the underlying infrastructure.

---

# 22. Platform as a Service - PaaS

PaaS provides development facilities through the cloud.

These can include:

- Web development tools
- Programming tools
- Web server facilities
- Operating system APIs

PaaS is particularly useful for software developers.

---

# 23. Infrastructure as a Service - IaaS

IaaS provides computing infrastructure through the cloud.

Examples include:

- Virtual machines
- Networking
- Computing hardware resources

Instead of buying physical infrastructure, organizations can use infrastructure hosted by a cloud provider.

---

# 24. SaaS vs PaaS vs IaaS

| Service | Provides |
|---|---|
| SaaS | Complete software applications |
| PaaS | Development platform and tools |
| IaaS | Virtual hardware and infrastructure |

A simple way to remember:

```text
SaaS → Use the software
PaaS → Build software
IaaS → Use virtual infrastructure
```

---

# 25. Peer-to-Peer Computing

In peer-to-peer computing, computers on the network are treated as equals.

Each computer can share resources directly with other computers.

Example:

```text
Computer A ↔ Computer B
     ↕           ↕
Computer C ↔ Computer D
```

There is not necessarily one central server controlling everything.

---

# 26. Advantages of Peer-to-Peer

Examples include:

- Sharing files between personal computers
- Internet file sharing

It can be simple and useful for direct sharing.

---

# 27. Disadvantages of Peer-to-Peer

The lecture identifies several disadvantages:

- Difficult to establish centralized control
- Difficult to locate services
- Difficult to synchronize file or software versions
- Difficult to secure the network
- Greater difficulty protecting against unauthorized access
- Greater difficulty protecting against viruses

---

# 28. Client-Server vs Peer-to-Peer

| Client-Server | Peer-to-Peer |
|---|---|
| Central servers | Computers are equals |
| Easier central control | Less central control |
| Easier administration | Harder administration |
| Central resources | Resources can be distributed |
| Easier consistency | Synchronization can be difficult |

---

# 29. Hybrid Model of Computing

A hybrid system combines client-server and peer-to-peer approaches.

The lecture describes the process as:

1. Client-server technology is used to locate systems or files.
2. Systems then participate directly in peer-to-peer transactions.

Examples provided include:

- Instant messaging
- Skype
- Napster

---

# 30. Google System Architecture

Google is used as an example of a very large system architecture.

Major requirements include:

- Fast Internet search
- Handling millions of simultaneous requests
- Web crawling
- Retrieving and organizing Internet data
- Ranking search results
- High reliability
- Scalability
- Cost effectiveness

---

# 31. Google Search Application Architecture

The lecture diagram shows several components working together.

Examples include:

- Interface to Internet
- Web servers
- Spell checker
- Ad checker
- Index servers
- Web page document servers
- Index databases
- Page databases

This demonstrates that large applications are made up of many specialized components.

---

# 32. Simplified Google Hardware Architecture

The hardware architecture shows:

- Network switches
- Groups of servers
- Internet connection
- Multiple server clusters

A large system distributes processing across many machines rather than relying on one computer.

---

# Quick Reference

| Concept | Meaning |
|---|---|
| System | Connected components forming one unit |
| Component | Individual part of a system |
| Link | Connection between components |
| Interface | Interaction point |
| Boundary | Separates system and environment |
| Environment | Anything outside the system |
| Decomposition | Breaking a system into components |
| Architecture | Structure and relationships of a system |
| Client | Requests a service |
| Server | Provides a service |
| Two-tier | Two systems/layers |
| Three-tier | Three systems/layers |
| N-tier | Multiple layers |
| SaaS | Software as a Service |
| PaaS | Platform as a Service |
| IaaS | Infrastructure as a Service |
| P2P | Computers share as equals |
| Hybrid | Client-server + peer-to-peer |

---

# Key Takeaways

- Systems consist of linked components.
- A system has a boundary and an external environment.
- Decomposition divides complex systems into smaller parts.
- System architecture describes how components are organized and connected.
- Different abstractions can represent different views of the same system.
- Client-server systems separate service requesters and service providers.
- Multi-tier architectures divide services into layers.
- Cloud computing provides software, platforms and infrastructure over the Internet.
- Peer-to-peer systems allow computers to share directly as equals.
- Hybrid computing combines client-server and peer-to-peer approaches.
- Large systems such as Google use distributed architectures with many specialized components.
