# CSC466 Final Report: P2P vs. Client-Server for Small Video Game Lobbies

Tristan Cornwell and Rafael Edora

V00993072 \- V00971871

Dec 14, 2026

# 

# Abstract

In this project, we compare Peer-to-Peer (P2P) and Client-Server (CS) network architectures when sharing data in online video game lobbies with relatively few concurrent players. We did this by modifying an existing Hollow Knight Silksong mod that allows players to share their character position and audio. Overall, we found P2P to perform measurably and observably better, but suspect that with more synchronization elements and a more sophisticated CS setup, CS would outperform P2P since it could handle higher data rates during stress testing.

# 

# Table of Contents

[**Abstract**](#abstract)

[**Table of Contents**](#table-of-contents)

[**1\. Background and Motivation**](#1-background-and-motivation)

[**2\. Methodology**](#2-methodology)

[2.1 Network Architectures and Setup](#21-network-architectures-and-setup)

[2.2 Code Changes](#22-code-changes)

[2.3 Player Surveys](#23-player-surveys)

[**3\. Findings**](#3-findings)

[3.1 Latency](#31-latency)

[3.2 Throughput](#32-throughput)

[3.3 Packet Loss](#33-packet-loss)

[3.4 Qualitative Surveys](#34-qualitative-surveys)

[**4\. Discussion**](#4-discussion)

[**5\. Limitations**](#5-limitations)

[5.1 Client-server Sophistication](#51-client-server-sophistication)

[5.2 Real-World Stress Testing](#52-real-world-stress-testing)

[**6\. Future Work**](#6-future-work)

[**7\. References**](#7-references)

[**Appendix A: Contributions**](#appendix-a-contributions)

[**Appendix B: Deviation from Planned Deliverables**](#appendix-b-deviation-from-planned-deliverables)

# 

# 1 Background and Motivation

Online video games (OVGs) are a hobby many enjoy for social interactions and competition, among other benefits. Reports suggest that recent annual consumer spending on online multiplayer games is USD \$95-120bn \[5\], \[6\]. One of the main challenges for OVG Quality of Experience (QoE) is network performance, because sending and receiving data takes time, making delay-free online gaming impossible. Studies demonstrate that player performance and perceived QoE decrease as delay increases \[1\]. 

Different networking architectures such as Peer-to-Peer (P2P) and Client-Server (CS) have different strengths and weaknesses for network performance and client synchronization, and therefore have different trade-offs for maximizing OVG QoE for different gaming applications. There have been many studies investigating these architectures for OVGs with hundreds to millions of concurrent players, such as MMORPGs, but there is a clear gap in research for games for 2-to-9-player lobbies, which make up around 55% of the multiplayer gaming market as of November 2026 \[7\]. 

# 

# 2\. Methodology

For this study, we conduct tests using the “SilklessCoop” mod for Hollow Knight Silksong \[3\], which has functionality for CS and P2P architectures. We compare these architectures quantitatively and qualitatively by collecting metrics and conducting user surveys. These experiments involve two peers in the same household in Victoria, BC, and one peer in Thunder Bay, ON. We will examine the performance of each architecture while varying the internal tick rate of the SilklessCoop mod, which allows us to emulate higher player counts by increasing the number of packets sent per second by each peer, which increases throughput and bandwidth demand. 

## 2.1 Network Architectures and Setup

SilklessCoop provides support for P2P connections over Steam P2P, which connects players directly by sharing their public IP addresses \[8\], as well as through a dedicated server. For our server, we set up a locally hosted TCP server, developed by the same person who made SilklessCoop, called “Echoserver” \[9\]. 

Steam P2P required very little configuration, since Hollow Knight Silksong already runs using Steam, so connection via P2P is as simple as enabling multiplayer from the in-game menu (an option which SilklessCoop introduces), then joining your friend’s game using the Steam multiplayer menu. 

Using Echoserver required more setup, since we had to get around local NATs and firewalls. To accomplish this, we set up a LogMeIn Hamachi VPN \[10\], which we all connected to in order to get around our individual NAT firewalls. We then allowed inbound connections in the Windows Defender firewall, which were blocked by default, in order to allow inbound TCP packets.

## 2.2 Code Changes

SilklessCoop does not natively support network measurements, so we created our own fork of the mod and modified the code to allow tracking of latency, throughput, and packet loss. We accomplished this using new \`ForwardPingPacket\` and \`BackwardPingPacket\`, which provide support for latency probing, as well as a \`PlayerPingStats\` class, which tracks stats for each peer to be logged in a new log file.

The new packet classes provide a method for a two-way handshake that allows us to measure RTT for each peer, which we use as our latency measurement. Figures 1-3 outline the handshake process, where player A sends a forward ping to player B, who, upon receipt of a forward ping packet, sends a backwards ping packet in response; player A then calculates the difference in time from when the forward ping packet was sent, to when the corresponding backwards ping was received, and logs the resulting measurement. 

![](./images/image7.png)

**Figure 1:** Player A starts by sending a forward ping packet to player B, and recording the time it was sent in \`\_pingTimes\`.

![](./images/image1.png)

**Figure 2:** When player B receives a forward ping, they send back a backwards ping with a matching \`PingID\`.

![](./image/image2.png)

**Figure 3:** When player A receives a backwards ping, it looks for a matching entry in \`\_pingTimes\`, then logs the corresponding RTT latency, along with other stats being tracked for the corresponding peer.

The \`PlayerPingStats\` class provides functionality for calculating throughput and packet loss using rolling windows that update over a set interval. Each player starts by instantiating their own \`PlayerPingStats\` instance upon joining a multiplayer session, which they then use to track inbound and outbound traffic over a rolling window, and log these stats with the help of helper functions for calculating packet loss and throughput. Figure 4 highlights the data structures used to contain the various statistics, and Figures 5-7 show the helper methods for calculating the desired stats to be logged in a separate log file we create for each player, which facilitates parsing and data collection by separating them from the mod’s other logging messages.

![](./images/image8.png)

**Figure 4:** The \`PlayerPingStats keeps\` global trackers of sent and received data packets, and ping packets over rolling windows.

![](./images/image4.png)

**Figure 5:** The helper method for calculating packet loss over the current window.

![](./images/image13.png)

**Figure 6:** Helper methods for calculating byte-based inbound and outbound throughput over the current window.

![](./images/image3.png)

**Figure 7:** Helper methods for calculating inbound and outbound packet counts over the current window.

## 2.3 Player Surveys

To supplement our quantitative findings, we conducted player surveys with 5 people who had played Silksong in the past. We conducted these using recordings that were captured during testing, which we showed to the participants and asked them which one they thought showed better performance. 

# 

# 3\. Findings 

We sought to determine how using CS vs. P2P affected latency, throughput, packet loss, and visual quality when players were close or far apart, there were two or three players, or updates were sent more frequently.

## 3.1 Latency

We found that CS had a significantly higher latency than P2P regardless of distance (**Figures 8 and 9**). When we increased the update frequency to 120/s up from 40/s, latency did not change, which we expected (**Figure 10**). Similarly, player count did not affect latency either.

![](./images/image9.png)

**Figure 8:** Round-trip latency for P2P vs. CS between players in the same local network. Update frequency \= 40/s.

![](./images/image11.png)

**Figure 9**: Round-trip latency for P2P vs. CS between players in BC and Ontario. Update frequency \= 40/s.

![](./images/image10.png)

**Figure 10**: Round-trip latency for P2P vs. CS between users in the same local network. Update frequency \= 120/s

![](./images/image5.png)

**Figure 11**: Outbound throughput in bytes of P2P vs. CS between players in the same local network. Update frequency \= 120/s.

![](./images/image12.png)

**Figure 12**: Outbound throughput in bytes of P2P vs. CS between players in BC and Ontario. Update frequency \= 120/s.

## 3.2 Throughput 

We found that the P2P throughput requirement was higher than CS at all data rates, regardless of distance (**Figures 11 and 12**). After extensive investigation, we could not find the exact cause, but we hypothesize that for some reason the P2P implementation used by the mod sends packets more frequently.

## 3.3 Packet Loss 

In all our experiments, we observed no packet loss, excluding loss caused by unresponsive hosts due to performance issues. This was expected because both methods have built-in reliable message delivery: P2P via Steam and CS using TCP.

![](./images/image6.png)

**Figure 13**: Packet loss between players in the same local network. Update frequency \= 120/s.

## 3.4 Qualitative Surveys

With each of the 5 people we surveyed, we found the results to be unanimous. We showed each person 4 videos: one of a P2P connection running at a tick rate of 40, one of a P2P connection at a tick rate of 80, and two CS connections with tick rates of 40 and 80, respectively. We asked them which version they felt was running smoother, and they all said that the P2P connection looked better at the lower tick rate, but preferred the CS for higher tick rates, since it seemed less choppy. This was explained by the client server having a lower data rate compared to P2P connections at the same tick rate, which we discuss in sections 4 and 5\.

# 4\. Discussion

The main conclusion we drew was that players preferred P2P due to lower latency and smoother synchronization; the server. Additionally, Steam’s built-in P2P provided a system that was simple to set up; connecting to the server required a VPN because our computers were behind NAT gateways. However, for more players and more data required for state synchronization, we would expect CS to outperform P2P with our current implementation because we observed that P2P required higher throughput. Even without the issue of throughput, we would expect CS to outperform P2P when players increase if we utilize CS benefits.

# 

# 5\. Limitations

We found a couple major limitations in our methodology while conducting our research, namely a lack of server sophistication for our CS architecture, as well as a lack of realism in our stress testing.

## 5.1 Client-server Sophistication 

The main limitation of our P2P vs. CS comparison is how we implemented CS. We don’t leverage the advantages CS offers over P2P; each client sends messages to each other client individually via the server without broadcasting or message bundling. This avoids the usual benefit of CS architectures, which are meant to offload the work from the peer machines. Since we don’t harness any of the positive tradeoffs, the server mostly acts as a middleman that just introduces extra latency, which we found to be, on average, close to 150ms, even when connecting with the same machine as the one hosting the server. 

Our server also has the disadvantage of being locally hosted, which makes latency measurements and observable performance biased towards players who are physically close to the server. Having a more central server would mitigate latency variance across players, which would be more important with higher levels of game synchronization (see section 7\) or more competitive gaming environments.

## 5.2 Real-World Stress Testing

The second limitation in our research was the fact that we only ever had a maximum of 3 players connected. While we were able to raise tick rates to artificially increase throughput demand and perform stress testing, this doesn’t capture all the factors that could be affected by increasing player counts. For instance, adding other players could increase peer memory load by adding entries into global player-tracking data structures, which could cause memory bottlenecks even before we hit a packet throughput ceiling. Without actually adding players, there may also be other important scaling considerations that remain hidden by just synthetically increasing throughput with higher tick rates.

# 6\. Future Work

For future research in this area, we would focus on higher levels of state synchronization within the game. The SilklessCoop mod currently only shares player visual and audio information between players, which favours P2P because it doesn’t require sharing and synchronization of other game elements like enemies, environment, and progression items or quests. These additional elements would increase the throughput and bandwidth pressure on the system, as well as make higher-latency connections more noticeable, since delays in player actions would be noticeable to other players (e.g., if player A kills an enemy, but the state doesn’t share with player B until after the enemy attacks player A, player B might see the enemy move into player A but not damage them). 

Contrary to our findings with the current SilklessCoop mod, we believe this added synchronization would favour the CS architecture, since a centralized server would make state synchronization more consistent and keep latency relatively constant across players. A more sophisticated server would also minimize the effect of high throughput demand, since it would allow for more complex multicasting that would minimize reliance on player machines.

# 

# 7\. References

\[1\]	F. Metzger et al., “An Introduction to Online Video Game QoS and QoE Influencing Factors,” *IEEE Communications Surveys & Tutorials*, vol. 24, no. 3, pp. 1894–1925, 2022, doi: 10.1109/COMST.2022.3177251.

\[2\]	S. Liu, X. Xu, and M. Claypool, “A Survey and Taxonomy of Latency Compensation Techniques for Network Computer Games,” *ACM Comput. Surv.*, vol. 54, no. 11s, Sep. 2022, doi: 10.1145/3519023.

\[3\]	“SilklessCoop,” *Nexus Mods :: Hollow Knight: Silksong*, 2026\. https\://www\.nexusmods.com/hollowknightsilksong/mods/73 (accessed Oct. 09, 2026).

\[4\]	R. C. Borges, M. de G. Malheiros, C. Z. Billa, M. R. Pias, and A. de L. Bicho, “An Open-Source Framework Using WebRTC for Online Multiplayer Gaming,” in *Proceedings of the 22nd Brazilian Symposium on Games and Digital Entertainment*, in SBGames ’23. New York, NY, USA: Association for Computing Machinery, 2024, pp. 143–150. doi: 10.1145/3631085.3631238.

\[5\]	“Online Multiplayer Video Game Market Size, Trends, Growth \| 2033 Report,” *Marketgrowthreports.com*, 2025\. https\://www\.marketgrowthreports.com/market-reports/online-multiplayer-video-game-market-114209 (accessed Oct. 09, 2026).

\[6\]	“Multiplayer Games Market Size, Share and Forecast Report 2025 to 2034,” *Dataintelo.com*, 2026\. https\://dataintelo.com/report/multiplayer-games-market (accessed Oct. 09, 2026).

\[7\] 	“Online Multiplayer Statistics, 2026,” *gameye.com*, 2026\. https\://gameye.com/multiplayer-statistics/ (accessed Dec. 14, 2026\)

\[8\] 	“Peer-to-Peer Networking and Sharing Your IP Address,” *steampowered.com,* 2026\. https\://help.steampowered.com/en/faqs/view/1433-AD20-F11D-B71E (accessed Dec. 14, 2026\)

\[9\]    	“echoserver,” *github.com,* 2025\. https\://github.com/nek5s/echoserver (accessed Dec. 14, 2026\)

\[10\]	“LogMeIn Hamachi,” *wikipedia.org,* 2026\. https\://en.wikipedia.org/wiki/LogMeIn\_Hamachi (accessed Dec. 14, 2026\)

# 

# Appendix A: Contributions

We worked on most of the project synchronously (pair programming most of our code changes and participating in the metric gathering and experimentation). Some of the main contributions are summarized in Table X, below.

| Contributions | Tristan | Rafael |
| :---- | :---- | :---- |
| Background research | Yes | Yes |
| Initial code exploration | Yes | Yes |
| Forward/Backward ping packets and RTT measurements | No | Yes |
| PlayerPingStats and throughput/packet loss calculations | Yes | No |
| Additional log file creation | No | Yes |
| Debugging of all metric gathering  | Yes | Yes |
| Experimentation and data gathering | Yes | Yes |
| Player surveying | Yes | Yes |
| Log parsing and graph creation | Yes | Yes |
| Analysis of results and report drafting | Yes | Yes |

Table X: A summary of each of our contributions to the project. 

# Appendix B: Deviation from Planned Deliverables

We decided to omit development of WebRTC P2P as a Steam P2P alternative, and to optimize the existing mod’s network communication strategies. We originally thought that Steam P2P connections would obfuscate some connection metrics and limit our ability to collect valuable measurements, but this was not the case, so WebRTC was unnecessary. We also did not find any obvious faults in SilklessCoop’s existing source code (at least regarding communication efficiency) and concluded that the main limitation was the lack of server sophistication, so we did not include any major performance improvements to the existing mod.
