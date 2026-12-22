# Networks, cybersecurity and AI

*Put together for David, open to anyone. These are suggestions, not an assignment.*

**Your starting point:** Computer science, networks, cybersecurity and machine learning.

Two problems meet here: using machine learning to catch attacks, and stopping people from attacking the AI itself.

## Why now

AI agents now read emails, open files and spend money. A hidden instruction in any of those can hijack them. Even the main test for this [doesn't cover attacks that stay in an agent's memory](https://arxiv.org/pdf/2607.14611) between sessions, which is thesis-size open space.

## Top people to follow

| Who | Where | Why |
| --- | --- | --- |
| Vern Paxson | UC Berkeley | Created the Zeek network monitor |
| Florian Tramèr | ETH Zurich | Leads some of the top work on attacking and defending AI |
| Dawn Song | UC Berkeley | AI security and safe agents |
| Yisroel Mirsky | Ben-Gurion University | Built Kitsune, below |
| Nicholas Carlini | AI security researcher | Known for breaking defenses that others said were safe |

## Schools leading this

UC Berkeley, Carnegie Mellon, ETH Zurich and Stanford. Close to home: USC's Information Sciences Institute and UC Irvine.

## Companies shaping it

- **Security:** Cloudflare, Palo Alto Networks, CrowdStrike, Corelight, Darktrace.
- **AI labs with security teams:** Anthropic, OpenAI, Google DeepMind.
- **Who sets the rules:** NIST, OWASP, CISA.

## Read these first

1. [Outside the Closed World](https://www1.icsi.berkeley.edu/pubs/networking/outsidethe10.pdf): Read this first. Why machine learning keeps failing at catching network attacks in real life.
2. [Kitsune](https://www.arxiv.org/pdf/1802.09089): Catches network attacks without labeled data, on something as small as a Raspberry Pi.
3. [AgentDojo](https://arxiv.org/abs/2406.13352v3): 97 tasks and 629 security tests for AI agents. The code is free.
4. [Bad Memory](https://arxiv.org/pdf/2607.14611): 2026 paper on attacks that hide in an agent's memory.

## What to learn

TCP/IP and the network layers, Wireshark, Zeek, Linux, Python, basic machine learning, and how agents call tools.

**How to stand out:** Most ML people don't understand networks, and most network people don't build models. A thesis in the middle stands out.

## Who to interview

Security analysts, network engineers, detection engineers, AI red teamers, PhD students in security labs.

Ask them:

- What do your alerts get wrong most often?
- What would make you trust an ML-based detector?

See [how to reach out](../outreach/linkedin.md).

## How to spot breakthroughs

The USENIX Security, IEEE S&P and NDSS conferences, arXiv's cryptography and security section, OWASP's AI projects.

## A few ideas to get you thinking

Just examples. Use one, change it, or come up with your own.

| Type | Idea |
| --- | --- |
| Research | Can a small local model spot odd traffic on a small-business network with few enough false alarms to be useful? |
| Project | Run AgentDojo against small models on our own hardware and publish the scores. |
| Business | A simple AI and network safety check for small offices that just started using AI tools. |

**Not sure where to start?** The AgentDojo project. The test already exists, our hardware can run it, and the results could grow into a thesis.

## Other directions to explore

- Deepfakes and voice scams: can people or software catch them?
- How AI agents should prove who they are
- Keeping private data out of AI models
- Using AI to find bugs in code before attackers do
- Designing networks for buildings full of AI devices

None of these fit? Even better. What do you do outside of class, and what would AI change about it?

## An easy first step

Read *Outside the Closed World* and list its three strongest reasons ML fails here.

> **Only test systems you own or have written permission to test.**

---

*Written December 2026 with AI help. People change jobs and startups move fast, so check anything before you quote it. [Back to the main page](../README.md)*
