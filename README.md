<div align="center">

# 🪦 The PCAP AI Graveyard

**Every AI packet analysis tool we could find, ranked by how alive it still is.**

Each one was going to replace Wireshark. Wireshark has not noticed.

### [→ Walk the graveyard](https://oripka.github.io/pcap-ai-graveyard/)

</div>

---

Since 2023 a new "AI-powered PCAP analyzer" has appeared roughly every other day. The recipe is stable: a weekend, tshark or Scapy, an API key, a README with a rocket emoji, a post asking for feedback. Then the weekend ends.

This repository keeps the census. A script sweeps GitHub every week, a second one knocks on the websites, and a third carves the stones. Nobody here judges code. The list only reads dates.

## The numbers

<!-- stats:start -->
**582** repositories and **29** hosted or commercial tools, as of **2026-12-07**.

| | Count | Share |
|---|--:|--:|
| 🫀 Alive | 152 | 26% |
| 🤒 Coughing | 223 | 38% |
| 📉 Flatlined | 153 | 26% |
| 🪦 Buried | 53 | 9% |
| 🏺 Embalmed | 1 | 0% |

- **259** (45%) were created and last pushed on the same date.
- **359** (62%) were worked on for a week or less.
- Median time between creation and last push: **1 day**.
- **385** (66%) have no stars at all. The author did not star it either.
- **118** (20%) are MCP servers.
- Born per year: 2023: 3, 2024: 9, 2025: 83, 2026: 487.
<!-- stats:end -->

## Hosted and commercial plots

Tools with a website instead of, or next to, a repository. There are no stars to count, so a site that answers is judged like a repository: by the day its page was last edited (a date the page declares or prints, its `Last-Modified` header, or the newest entry in its sitemap). A site that does not answer is buried.

<!-- hosted:start -->
| Tool | Kind | Status | Last sign of life | Epitaph |
|---|---|---|---|---|
| [Wireshark](https://www.wireshark.org/) | the original | 🫀 Alive | page last edited 2026-12-02 (Last-Modified header) | The one everybody here came to replace. Still standing, still free, and has not asked what a context window is. |
| [PcapAI](https://pcapai.com) | hosted | 🫀 Alive | page last edited 2026-12-01 (newest sitemap entry) | Alive, and charging nine dollars. That is more business model than most of this cemetery ever had. |
| [logcat.ai PCAP Analyzer](https://logcat.ai/pcap-analyzer/) | hosted | 🫀 Alive | page last edited 2026-11-28 (newest sitemap entry) | A log analysis company that noticed packets are also logs, if you squint. |
| [NetNerve](https://netnerve.online) | hosted | 🫀 Alive | page last edited 2026-12-07 (newest sitemap entry) | Outgrew its vercel.app address and moved to a real domain. In this neighbourhood that counts as a dynasty. |
| [PcapAnalyzer](https://pcap-analyzer-seven.vercel.app) | self-hosted | 🫀 Alive | page last edited 2026-12-05 (last push to its repository) | The newborn. Honest about being a beta, honest about only seeing sample captures. We will be back in six months with flowers or a cake. |
| [PacketSafari](https://www.packetsafari.com/analyzer/) | hosted | 🫀 Alive | page last edited 2026-11-20 (newest sitemap entry) | Alive, and the one keeping this register. No stone, only a spade. Judged by the same dates as everyone else. |
| [Selector Packet Copilot](https://packetcopilot.selector.ai/) | hosted | 🤒 Coughing (HTTP 503) | site answered on 2026-12-07, edit date not published | Answered our visit with HTTP 503 and the words 'unconditional drop overload'. Network people will appreciate the root cause being in the banner. |
| [A-Packets](https://apackets.com) | hosted | 🫀 Alive | site answered on 2026-12-07, edit date not published | Was here before the AI tools arrived and will be here after. Listed as the cemetery's groundskeeper. |
| [PacketSnitch](https://packetsnitch.com/ai-pcap-analysis/) | desktop | 🫀 Alive | page last edited 2026-11-21 (printed on the page) | The page says 'Last updated: November 21, 2026'. A site that states its own date of last activity. We could retire. |
| [PCAP Analyser (cloudssfdc)](https://www.producthunt.com/products/pcap-analyser) | hosted | ❔ No site of its own | Product Hunt listing only | Four followers and one review on Product Hunt, three stars. Root cause in sixty seconds, audience still pending. |
| [AuraSniff](https://www.producthunt.com/posts/aurasniff) | cli | ❔ No site of its own | Product Hunt listing only | aurasniff.com is a shop for perfume and body spray. We assume it is unrelated. It is still the best-smelling entry here. |
| [VisualEther](https://www.visualether.com) | desktop | 🫀 Alive | site answered on 2026-12-07, edit date not published | An elder that learned MCP. Not vibe-coded, just adapting to the climate. |
| [Cisco Meraki AI PCAP Analyzer](https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Troubleshooting_and_Support/Troubleshooting/AI_PCAP_Analyzer) | vendor | 🫀 Alive | page last edited 2026-09-16 (declared by the page) | Will not die. Will be renamed. |
| [GNS3 AI packet analysis](https://docs.gns3.com/docs-3.1-en/ai-tools/use-ai-packet-analysis) | vendor | 🫀 Alive | site answered on 2026-12-07, edit date not published | Every product gets an AI tab eventually. This is the lab simulator's. |
| [PacketPilot AI](https://packetpilotai.com) | prompt pack | 🫀 Alive | site answered on 2026-12-07, edit date not published | Skipped building the tool and sells the prompts. Possibly the only one here that read the room. |
| [Fraunhofer NetCapVis](https://netcapvis.igd.fraunhofer.de/) | hosted | 🫀 Alive | site answered on 2026-12-07, edit date not published | Publicly funded, therefore immortal. |
| [ChatTCP](https://chattcp.com/en) | hosted | 🫀 Alive | page last edited 2026-11-28 (newest sitemap entry) | Turns a three-way handshake into a group chat. SYN left on read. |
| [LLM-Shark](https://www.telecomhall.net/t/llm-shark-an-ai-tool-to-analyze-signaling-in-pcap-format/36312) | desktop | ❔ No site of its own | forum announcement, one post | Announced in one forum post, which is also the whole thread. The signalling was one-way. |
| [PCAP-LM](https://blog.apnic.net/2026/11/06/pcap-lm-helping-ai-assistants-read-network-traffic/) | research | 🫀 Alive | page last edited 2026-11-06 (declared by the page) | Research, so it cannot die. It can only stop being cited. |
| [cPacket AI](https://www.cpacket.com) | vendor | 🫀 Alive | page last edited 2026-12-04 (Last-Modified header) | Has hardware, customers and a price list. Wandered in by mistake and is asking the way out. |
| [Riverbed IQ (NPM 360)](https://www.riverbed.com/products/appresponse/) | vendor | 🫀 Alive | page last edited 2026-12-04 (declared by the page) | Causal, predictive, generative and agentic, all in one press release. Too large for a plot; has been offered the mausoleum. |
| [DynamiteLab (formerly PacketTotal)](https://dynamitelab.com/) | hosted | 🪦 Buried | shut down 2026-06-06, by its own announcement | 2017 – June 6, 2026. The only resident with a proper obituary on its own front page. Not vibe-coded, not a weekend project, and still gone. Rest well. |
| [Red Hand Analytics](https://redhand.io/analyzer) | hosted | 🫀 Alive | site answered on 2026-12-07, edit date not published | Caught red-handed being useful. Under observation. |
| [pcapanalyzer.com](https://pcapanalyzer.com/) | hosted | 🫀 Alive | site answered on 2026-12-07, edit date not published | Says 'PCAP' and 'analysis' more often per paragraph than any capture contains SYNs. The search engines have been notified. |
| [CloudShark Enterprise](https://www.cloudshark.io/) | vendor | 🫀 Alive | page last edited 2026-12-04 (newest sitemap entry) | Was sharing captures in a browser before any of this yard was dug. Brings the packets and lets you bring the AI, which is one way to never be buried here. |
| [Anonymize-pcap](https://gitlab.com/ipv6muppen/anonymize-pcap) | gitlab | 🫀 Alive | page last edited 2026-12-07 (newest sitemap entry) | Lives on GitLab, where our weekly sweep does not look. Zero stars, one week old, and solving the problem every upload-your-capture tool here ignores. |
| [Frame Bench (Netomize)](https://netomize.ca/) | desktop | 🫀 Alive | site answered on 2026-12-07, edit date not published | The model drafts, the app builds, and the app shows what it sends before sending it. Here as a visitor: the AI part cannot die before it is born. |
| [CryptoPosture](https://cryptoposture.duckdns.org/) | hosted | 🤒 Coughing | page last edited 2026-09-18 (Last-Modified header) | Checks whether your mail is encrypted in transit. Hosted on a free dynamic DNS name, so we check on it weekly. |
| [Pcaptix (Sevana)](https://sevana.biz/our-products-pcaptix/) | desktop | 🫀 Alive | page last edited 2026-11-18 (declared by the page) | Wireshark tells you a packet was lost; this one says the call sounded bad, and plays it back. Free, offline and no account, which leaves the cemetery very little to bill. |
<!-- hosted:end -->

## The thirty with the strongest pulse

Sorted by [pulse score](#how-this-is-measured). The complete register is in [GRAVEYARD.md](GRAVEYARD.md) and, with search and filters, on [the page](https://oripka.github.io/pcap-ai-graveyard/#register).

<!-- top:start -->
| # | Repository | Status | Pulse | ★ | Born | Last push | Worked on | Epitaph |
|--:|---|---|--:|--:|---|---|--:|---|
| 1 | [bx33661/Wireshark-MCP](https://github.com/bx33661/Wireshark-MCP) | 🫀 Alive | 91 | 434 | 2026-02-07 | 2026-12-02 | 298 d | 'Production-grade', says PyPI. Still pushing, so no flowers yet. |
| 2 | [ProxymanApp/TCPViewer](https://github.com/ProxymanApp/TCPViewer) | 🫀 Alive | 89 | 613 | 2026-04-23 | 2026-12-01 | 222 d | A native Mac app by people who ship native Mac apps for a living. Six hundred stars and a pulse. Came to visit, brought flowers. |
| 3 | [ninedter/pcap-hunter](https://github.com/ninedter/pcap-hunter) | 🫀 Alive | 89 | 178 | 2025-11-22 | 2026-12-01 | 374 d | More than a year of commits. Does not belong here and knows it. |
| 4 | [kspviswa/local-packet-whisperer](https://github.com/kspviswa/local-packet-whisperer) | 🫀 Alive | 89 | 153 | 2024-02-23 | 2026-12-06 | 1017 d | 'A fun project', says the description. Honest advertising deserves a proper stone. |
| 5 | [khuynh22/mcp-wireshark](https://github.com/khuynh22/mcp-wireshark) | 🫀 Alive | 83 | 72 | 2025-11-04 | 2026-11-16 | 377 d | More than a year of commits. Does not belong here and knows it. |
| 6 | [NotYuSheng/TracePcap](https://github.com/NotYuSheng/TracePcap) | 🫀 Alive | 80 | 58 | 2026-01-31 | 2026-12-05 | 308 d | Pulse present. No flowers yet. |
| 7 | [kspviswa/pktai](https://github.com/kspviswa/pktai) | 🫀 Alive | 80 | 30 | 2025-08-09 | 2026-12-06 | 484 d | Still maintained after a year. Visiting, not residing. |
| 8 | [netwho/PacketCircle](https://github.com/netwho/PacketCircle) | 🫀 Alive | 77 | 33 | 2026-02-13 | 2026-12-07 | 297 d | A Wireshark plugin that draws traffic as a circle. No AI in the description, which makes it the most honest entry in the yard. |
| 9 | [mcpcap/mcpcap](https://github.com/mcpcap/mcpcap) | 🤒 Coughing | 76 | 54 | 2025-09-09 | 2026-10-06 | 392 d | Last seen pushing in October 2026. Faint pulse. |
| 10 | [sebaandrada-cell/PcapAnalyzer](https://github.com/sebaandrada-cell/PcapAnalyzer) | 🫀 Alive | 74 | 258 | 2026-10-21 | 2026-12-05 | 45 d | Still breathing. We check again next week. |
| 11 | [Cyphercoda/LLM-Packet-Analyzer](https://github.com/Cyphercoda/LLM-Packet-Analyzer) | 🫀 Alive | 73 | 8 | 2025-04-07 | 2026-12-06 | 608 d | Still maintained after a year. Visiting, not residing. |
| 12 | [NormB/sipnab](https://github.com/NormB/sipnab) | 🫀 Alive | 71 | 42 | 2026-06-13 | 2026-12-06 | 176 d | Pulse present. No flowers yet. |
| 13 | [bhat-shubham/NetNerve_V0_Demo](https://github.com/bhat-shubham/NetNerve_V0_Demo) | 🫀 Alive | 70 | 6 | 2025-05-15 | 2026-11-27 | 561 d | More than a year of commits. Does not belong here and knows it. |
| 14 | [hvaandres/PcapAnalyzer](https://github.com/hvaandres/PcapAnalyzer) | 🤒 Coughing | 68 | 13 | 2023-12-10 | 2026-10-05 | 1030 d | Last seen pushing in October 2026. Faint pulse. |
| 15 | [A-G-U-P-T-A/wireshark-mcp](https://github.com/A-G-U-P-T-A/wireshark-mcp) | 🤒 Coughing | 65 | 26 | 2025-03-31 | 2026-07-29 | 485 d | Last seen pushing in July 2026. Faint pulse. |
| 16 | [MuthoniGathiithi/Network-Security-AI-agent](https://github.com/MuthoniGathiithi/Network-Security-AI-agent) | 🤒 Coughing | 65 | 6 | 2025-01-16 | 2026-10-07 | 629 d | Quiet since October 2026. Could still be a long holiday. |
| 17 | [wgthomas/wireshark-mcp](https://github.com/wgthomas/wireshark-mcp) | 🫀 Alive | 63 | 2 | 2026-02-02 | 2026-12-07 | 308 d | Pulse present. No flowers yet. |
| 18 | [RainbowCloudLabs/omcipcap](https://github.com/RainbowCloudLabs/omcipcap) | 🤒 Coughing | 61 | 10 | 2026-02-24 | 2026-10-17 | 235 d | Quiet since October 2026. Could still be a long holiday. |
| 19 | [MoShouSecurity/Easy_Analyzer](https://github.com/MoShouSecurity/Easy_Analyzer) | 🫀 Alive | 59 | 33 | 2026-09-30 | 2026-11-04 | 35 d | Pulse present. No flowers yet. |
| 20 | [Anthrasaxx/pcap-alert-pipeline](https://github.com/Anthrasaxx/pcap-alert-pipeline) | 🫀 Alive | 58 | 0 | 2025-06-25 | 2026-11-18 | 511 d | More than a year of commits. Does not belong here and knows it. |
| 21 | [Guang84/Network-Analyzer](https://github.com/Guang84/Network-Analyzer) | 🤒 Coughing | 57 | 2 | 2024-05-02 | 2026-09-16 | 867 d | Quiet since September 2026. Could still be a long holiday. |
| 22 | [ClementG91/MCP-FlowSentinel](https://github.com/ClementG91/MCP-FlowSentinel) | 🫀 Alive | 57 | 1 | 2026-04-11 | 2026-12-07 | 240 d | Still breathing. We check again next week. |
| 23 | [zeitgeist-c/NetSonar](https://github.com/zeitgeist-c/NetSonar) | 🫀 Alive | 57 | 1 | 2026-03-28 | 2026-12-03 | 250 d | Pulse present. No flowers yet. |
| 24 | [zombat/sonic](https://github.com/zombat/sonic) | 🫀 Alive | 57 | 1 | 2026-03-04 | 2026-11-26 | 267 d | Pulse present. No flowers yet. |
| 25 | [CyberHorizon-be/sleuthline](https://github.com/CyberHorizon-be/sleuthline) | 🫀 Alive | 56 | 15 | 2026-10-18 | 2026-11-18 | 31 d | Disk, memory and network in one investigation, with an agent that cites its records. Version 1.0 and still pushing. Came to identify the bodies, not to join them. |
| 26 | [RomainRicord/WireMCP-rs](https://github.com/RomainRicord/WireMCP-rs) | 🫀 Alive | 56 | 3 | 2026-03-05 | 2026-10-26 | 235 d | Alive at the time of writing, which is all anyone can say. |
| 27 | [Gurjas2112/Wireshark_PCAP_Anomaly_Detection](https://github.com/Gurjas2112/Wireshark_PCAP_Anomaly_Detection) | 🫀 Alive | 56 | 0 | 2025-05-29 | 2026-10-31 | 520 d | Still maintained after a year. Visiting, not residing. |
| 28 | [FzRsLLaSheR/NetLens](https://github.com/FzRsLLaSheR/NetLens) | 🫀 Alive | 55 | 19 | 2026-11-19 | 2026-11-19 | 0 d | No AI anywhere, and does not pretend. Runs malware behind a fake Internet and shows its working. One of at least thirty repos called NetLens; this is the one that knows what a beacon is. |
| 29 | [SyntheticSovereign/Azure-SOC-AI-Enhanced-Homelab](https://github.com/SyntheticSovereign/Azure-SOC-AI-Enhanced-Homelab) | 🤒 Coughing | 55 | 1 | 2025-12-29 | 2026-10-19 | 294 d | Quiet since October 2026. Could still be a long holiday. |
| 30 | [noor202401938-netizen/packet-chef-mcp](https://github.com/noor202401938-netizen/packet-chef-mcp) | 🫀 Alive | 54 | 18 | 2026-09-28 | 2026-10-27 | 29 d | Pulse present. No flowers yet. |
<!-- top:end -->

## One-day wonders

Created and last pushed on the same date. Sorted by the stars collected on the way down.

<!-- oneday:start -->
| Repository | ★ | The day | What it promised |
|---|--:|---|---|
| [krantikumara/-kranti-sip-pcap-analyzer](https://github.com/krantikumara/-kranti-sip-pcap-analyzer) | 133 | 2026-04-18 | AI-powered SIP PCAP analyzer with call flow, hold/resume detection, and GPT-4o chat |
| [tuliperis/SharkMCP](https://github.com/tuliperis/SharkMCP) | 35 | 2025-06-14 | A tshark MCP server for packet capture and analysis |
| [0xhackerfren/Pcap-Analysis-MCP](https://github.com/0xhackerfren/Pcap-Analysis-MCP) | 9 | 2025-12-04 | MCP implementation of PCAP file analysis tools to bring functionality to SOC and DFIR AI agents. |
| [pkbythebay29/wireshark-local-rag-analyst](https://github.com/pkbythebay29/wireshark-local-rag-analyst) | 7 | 2025-06-01 | A fully local, self-learning Retrieval-Augmented Generation (RAG) pipeline for analyzing Wireshark `.pcap` lo… |
| [shiqingxxs/PCAPdroid-MCP-v2.1-ShiQing](https://github.com/shiqingxxs/PCAPdroid-MCP-v2.1-ShiQing) | 5 | 2026-10-20 | PCAPdroid-MCP-v2.1-ShiQing |
| [tasselx/wireshark-mcp](https://github.com/tasselx/wireshark-mcp) | 4 | 2026-06-15 | A Model Context Protocol (MCP) server that empowers AI agents with Wireshark/tshark capabilities for deep pac… |
| [privatefound/AI-PCAP-Analyzer](https://github.com/privatefound/AI-PCAP-Analyzer) | 3 | 2025-12-12 | AI PCAP Analyzer revolutionizes network forensics by combining a modern, ultra-wide interface with a Local AI… |
| [Amaze-with-AI/PCAP-Analyzer](https://github.com/Amaze-with-AI/PCAP-Analyzer) | 3 | 2025-10-02 | AI-powered PCAP analyzer with MCP: natural-language flow analysis, QUIC/TCP/UDP detection, and threat insight… |
| [elijahmrooney/pcap-chat](https://github.com/elijahmrooney/pcap-chat) | 2 | 2026-06-09 | AI-powered packet capture forensics: ask natural-language questions about a .pcap and a tool-calling LLM agen… |
| [devpal-singh-anand/pcap-analyzer](https://github.com/devpal-singh-anand/pcap-analyzer) | 2 | 2026-05-09 | AI-powered PCAP network traffic analyzer — upload a capture file and get a full forensics dashboard with thre… |
<!-- oneday:end -->

## How this is measured

| | |
|---|---|
| **Who gets in** | Repositories created since 2023 whose name, description or topics mention captures (pcap, Wireshark, tshark, Scapy) *and* AI (LLM, GPT, MCP, agent and friends). Forks are skipped. |
| **Status** | Days since the last push to any branch. Up to 45: 🫀 alive. Up to 180: 🤒 coughing. Up to 365: 📉 flatlined. More: 🪦 buried. Archived by the owner: 🏺 embalmed. |
| **Pulse score** | 0 to 100. 40 points for how recent the last push is, 40 for stars on a log scale (1,000 stars is full marks), 20 for how long the project was worked on, capped at one year. |
| **Worked on** | Days between repository creation and the last push. Zero means it all happened on one date. |
| **Epitaphs** | Generated from the dates. A few are written by hand, in [`data/curated.json`](data/curated.json), where a tool earned it. |

What the numbers cannot tell:

- **"Vibe-coded" is a genre label, not an accusation.** Nobody can see from the outside how a repository was written, and this list does not claim to. Some entries are careful work that simply stopped. Some are finished and need no more commits.
- **A last push is not the last activity.** Issues, releases from another repository or a private rewrite do not show up. A dependabot merge does.
- **Keyword search misses things** and lets strangers in. The first is fixed in [`scripts/queries.txt`](scripts/queries.txt) and [`data/always.txt`](data/always.txt), the second in [`data/ignored.txt`](data/ignored.txt).
- **A website check is a knock, not a visit.** A site that answers 403 or 429 to a robot counts as up. Only a 404, a 410 or no answer at all counts as gone, and a 5xx as coughing.
- **Hosted tools have no public history.** For them the list says what was seen on the day of the check and nothing more.

## Run it yourself

Needs Node 20 or newer and the [GitHub CLI](https://cli.github.com/), logged in. No packages to install.

```bash
node scripts/sweep.mjs        # search GitHub, refresh data/repos.json, print the newcomers (about 4 minutes)
node scripts/check-sites.mjs  # see which websites still answer, refresh data/sites.json
node scripts/build.mjs        # rebuild docs/data.js, GRAVEYARD.md and the tables in this README
```

A [workflow](.github/workflows/sweep.yml) does the same every Monday and commits the result.

| File | What it holds |
|---|---|
| `scripts/queries.txt` | The GitHub search queries, one per line |
| `data/repos.json` | Every repository found, with stars, dates and the day it was first seen |
| `data/curated.json` | Hosted tools and hand-written epitaphs |
| `data/sites.json` | Result of the last website check |
| `data/always.txt` | Repositories listed even when the search misses them |
| `data/ignored.txt` | Repositories the keywords catch that are not packet tools |
| `docs/` | The page, served by GitHub Pages |

## Resurrections, corrections, removals

- **Your tool is alive?** Push a commit. The next sweep moves you up without anyone's help.
- **Your tool is missing?** Add it to `data/always.txt`, or a hosted tool to `data/curated.json`, and open a pull request. New graves are free.
- **Something is wrong?** Open an issue with the correct date or link.
- **You want out?** Open an issue or add the repository to `data/ignored.txt`. Requests from authors are honoured without discussion.

## Disclosure

This list is kept by the maker of [PacketSafari](https://www.packetsafari.com/), which sells AI packet analysis and is therefore a future resident. It is listed above and judged by the same rules. Pull requests to bury it are accepted the day the dates say so.

## Further reading

<!-- reading:start -->
- ipSpace.net, [Worth Exploring: PCAP Analysis with Generative AI (Packet Buddy)](https://blog.ipspace.net/2024/03/worth-reading-chatgpt-packet-buddy/). March 2024. Where most of this started.
- Shubham Bhat (NetNerve), [How I Built an AI-Powered Packet Analyzer, and Why It Wasn't Easy](https://medium.com/@bhatsupshubham/how-i-built-an-ai-powered-packet-analyzer-and-why-it-wasnt-easy-1d2140dc2739). A resident explains the hard parts himself.
- The Last, on Medium, [Automated Network Packet Analysis with Gemini AI and Scapy](https://medium.com/the-last/automated-network-packet-analysis-with-gemini-ai-and-scapy-d049763d40b3). The recipe, written down.
- APNIC Blog, [PCAP-LM: Helping AI assistants read network traffic](https://blog.apnic.net/2026/11/06/pcap-lm-helping-ai-assistants-read-network-traffic/). November 2026. A few megabytes of traffic become nearly 20 million tokens.
- Robin Hayer, [The tool said it wrote 48 packets. Only 44 were there](https://robinhayer.dev/pcapsplitter-file-collision-tcp-session-reuse). Not AI at all: an honest bug hunt in a PCAP splitter, with a merged fix. Included as a reminder of what finished work looks like.
- Y. Rooseleer, [AI-Powered Cisco Packet Tracer with MCP](https://docs.google.com/document/d/e/2PACX-1vR7AoY15txmtDNbr-Mj1GlSVsFMls85LEyIV0ySw7bfMY3pMo6Ad0aFinnyCMGPQwZipozI6k4XlEG7/pub). November 2026. A write-up of pt-mcp-server.
- Chris Greer, [Can AI Analyze Pcaps? The Results Surprised Me!](https://www.youtube.com/@ChrisGreer). October 2025, on his channel.
- PacketSafari (keeper of this register), [Can ChatGPT Analyze PCAP Files?](https://www.packetsafari.com/blog/2026/08/14/can-chatgpt-analyze-pcap-files/). August 2026. The keeper's answer: it can read the evidence, it cannot be the decoder.
- PacketSafari (keeper of this register), [AI Agents for Packet Analysis: PCAP Workflow](https://www.packetsafari.com/blog/2026/08/14/ai-agents-for-packet-analysis/). August 2026. What an agent needs besides a prompt: a decoder, bounded tools and exact frames.
- PacketSafari (keeper of this register), [Can Wireshark Use AI for Packet Analysis?](https://www.packetsafari.com/blog/2026/09/23/can-wireshark-use-ai-for-packet-analysis/). September 2026. tshark exports, plugins and MCP tools, which is to say most of this yard.
- PacketSafari (keeper of this register), [Packet Evidence Verification: A Practical Standard](https://www.packetsafari.com/blog/2026/09/02/packet-evidence-verification/). September 2026. How to check a conclusion against the packets, whoever wrote it.
- PacketSafari (keeper of this register), [PCAP Prompt Compression](https://www.packetsafari.com/blog/2025/prompt-compression-pcap/). 2025. Fitting a capture into a context window, the problem on half the stones here.
- PacketSafari (keeper of this register), [Model Quality Index for Packet Investigation](https://www.packetsafari.com/model-quality-index/). Which language models hold up on packet work, rated.
<!-- reading:end -->

## License

Scripts and page: [MIT](LICENSE). The data is facts from public APIs; do what you like with it.

<sub>No tools were harmed in the making of this list. Most were already like this when we found them.</sub>
