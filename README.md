# Real-Time-Interview-Collaboration-Platform
Built a real-time interview collaboration platform using FastAPI WebSockets, supporting live code synchronization and chat across multiple users with Redis Pub/Sub and JWT authentication.



1: Problem Statement
Current Problems in Technical Interviews

Traditional interviews rely on screen sharing and verbal explanation

No real-time shared coding environment

Code changes are not synchronized instantly

Difficult to track candidate activity and participation

Existing platforms are expensive and closed-source

2: Objective of the Project
Goal

To build a real-time, low-latency interview collaboration platform where:

Interviewer and candidate can code together

Code changes sync instantly

Chat and presence are live

Multiple interview rooms are supported concurrently

Key Focus

Real-time communication

Concurrency handling

Backend scalability

Fault tolerance

3: How Our Project Solves the Problem
Solution Overview

Our system uses WebSockets instead of HTTP polling to enable:

Persistent, bi-directional communication

Instant updates without page refresh

Efficient multi-user collaboration

What Happens in Real Time?

Code edits → broadcast to all users in the room

Chat messages → instant delivery

User join/leave → presence updated live

Network drop → auto reconnection

