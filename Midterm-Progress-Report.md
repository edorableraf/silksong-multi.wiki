# Midterm Project Update

Tristan Cornwell and Rafael Edora  
V00993072 \- V00971871  
November 16, 2026  
[https\://github.com/edorableraf/silksong-multi/wiki](https://github.com/edorableraf/silksong-multi/wiki) 

# Changes to Project Proposal

Here are some things we have added to take into account since our original proposal:

- **New github:** we made a new repository to more cleanly show our changes to the mod’s source code: [https\://github.com/edorableraf/silksong-multi/](https://github.com/edorableraf/silksong-multi/)   
- **Measure latency with a far-away peer (in Ontario)**: we found that latency between physically near clients was very low and hard to capture. Measuring with a distant peer will hopefully resolve this.  
- **Investigate sprite doubling in client-server**: we found that when using EchoServer for client-server connections, there was client-side sprite doubling where an afterimage of the player appears. We will try to investigate why this occurs and mitigate it if possible.

# Project Progress

We’ve made the following progress towards our original goals in our project proposal:

- Installed SilklessCoop mod and got it working locally over Steam P2P and client-server using EchoServer  
- Performed code review of existing system that SilklessCoop uses to connect clients and send information  
- Developed logging of connection latency using an RTT handshake

# Next Steps

- Develop network metric logging functionality for packet loss and network throughput.  
- Conduct tests for jitter and state desynchronization between hosts spread over long distances.  
- Investigate sprite doubling with client-server connection and mitigate.  
- After investigating and measuring latency between distant hosts, research and investigate latency compensation techniques.