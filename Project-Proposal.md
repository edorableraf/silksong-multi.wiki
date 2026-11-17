# CSC466 Project Proposal: P2P vs. Client-Server for Small Lobbies

Tristan Cornwell and Rafael Edora  
V00993072 \- V00971871  
October 9, 2026  
Website: [https\://github.com/edorableraf/silksong-multiplayer-sync-analysis/wiki](https://github.com/edorableraf/silksong-multiplayer-sync-analysis/wiki)

# Motivation

Online video games (OVGs) are a hobby many enjoy for social interactions and competition, among other benefits. Reports suggest that recent annual consumer spending on online multiplayer games is USD \$95-120bn \[5\], \[6\]. One of the main challenges for OVG Quality of Experience (QoE) is network performance, because sending and receiving data takes time, making delay-free online gaming impossible. Studies demonstrate that player performance and perceived QoE decrease as delay increases \[1\]. Different networking architectures such as Peer-to-Peer (P2P) and client-server architectures have different strengths and weaknesses regarding network performance and client synchronization, and in our project we will measure these differences. There have been many studies investigating these architectures for OVGs with hundreds to millions of concurrent players, such as MMORPGs, but there is a clear gap in research for games for 2-12 players per lobby, which is what we will focus on.

# Methodology

We will conduct tests using the “SilklessCoop” mod for Hollow Knight Silksong \[3\], which has functionality for client-server and P2P architectures. We will compare these architectures quantitatively and qualitatively by collecting metrics and conducting double blind user studies. We will collect the following quantitative metrics: jitter, state desynchronization, and packet loss occurrences; network throughput; and delay. To do so, we must first implement tools within the mod. We will collect subjective comparisons by having players play the mod using both architectures and rate them. We will also investigate improvements to these architectures such as WebRTC P2P \[4\] or latency compensation techniques \[2\].

# Expected Deliverables and Time Schedule

| Date | Deliverables |
| :---- | :---- |
| Oct 23 | Read papers, get mod running locally using P2P and C-S, understand SilklessCoop code, contact mod owner for approval |
| Nov 6 | Implement functionality for gathering network metrics, see if any of the code can be improved |
| Nov 20 | Implement WebRTC P2P \[4\] as a Steam P2P alternative *or* implement optimizations to existing mod’s connection architectures and perform additional analysis to verify measurable improvement. |
| Dec 3 | Finalize analysis and develop a summary of important findings |

# References

\[1\]	F. Metzger et al., “An Introduction to Online Video Game QoS and QoE Influencing Factors,” *IEEE Communications Surveys & Tutorials*, vol. 24, no. 3, pp. 1894–1925, 2022, doi: 10.1109/COMST.2022.3177251.  
\[2\]	S. Liu, X. Xu, and M. Claypool, “A Survey and Taxonomy of Latency Compensation Techniques for Network Computer Games,” *ACM Comput. Surv.*, vol. 54, no. 11s, Sep. 2022, doi: 10.1145/3519023.  
\[3\]	“SilklessCoop,” *Nexus Mods :: Hollow Knight: Silksong*, 2026\. https\://www\.nexusmods.com/hollowknightsilksong/mods/73 (accessed Oct. 09, 2026).  
\[4\]	R. C. Borges, M. de G. Malheiros, C. Z. Billa, M. R. Pias, and A. de L. Bicho, “An Open-Source Framework Using WebRTC for Online Multiplayer Gaming,” in *Proceedings of the 22nd Brazilian Symposium on Games and Digital Entertainment*, in SBGames ’23. New York, NY, USA: Association for Computing Machinery, 2024, pp. 143–150. doi: 10.1145/3631085.3631238.  
\[5\]	“Online Multiplayer Video Game Market Size, Trends, Growth \| 2033 Report,” *Marketgrowthreports.com*, 2025\. https\://www\.marketgrowthreports.com/market-reports/online-multiplayer-video-game-market-114209 (accessed Oct. 09, 2026).  
\[6\]	“Multiplayer Games Market Size, Share and Forecast Report 2025 to 2034,” *Dataintelo.com*, 2026\. https\://dataintelo.com/report/multiplayer-games-market (accessed Oct. 09, 2026).