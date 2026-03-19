# "Why is the sensor offline again?" — System Design Cases

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[正體中文](README_zh.md)

A collection of system design cases born from years of asking "why is this broken" and "who approved this architecture." Each case comes with the scars to prove it actually ran in production.

No LeetCode. No whiteboard. Just real problems from real buildings where real devices refused to cooperate.

---

## Cases

| # | Case | What Went Wrong (and How We Fixed It) |
|---|------|--------------------------------------|
| 1 | [Multi-Protocol IoT Platform](cases/01-multi-protocol-iot-platform.md) | 28 device types, 6 protocols. Plugin architecture was the only way to stay sane. |
| 2 | [High-Throughput Event Routing](cases/02-event-routing-system.md) | One queue, six hungry consumers. Fan-out saved the day, file watcher did not. |
| 3 | [AI Agent Secure Device Control](cases/03-ai-agent-device-control.md) | Let an AI control a motor. What could possibly go wrong? (A lot, actually.) |
| 4 | [Dual-Deployment IoT Platform](cases/04-dual-deployment-iot-platform.md) | "We don't trust your cloud." OK, here's the same platform in a single binary. |

---

## How to Read

Each case follows a consistent structure:

1. **Problem** — The moment someone said "this should be easy"
2. **Requirements** — What they actually needed (vs what they asked for)
3. **Architecture** — The solution, with Mermaid diagrams you can actually read
4. **Trade-offs** — Every decision has a cost. We document both sides.
5. **Lessons Learned** — The part they don't teach in textbooks. Mostly learned at 2 AM.

---

## Who Is This For

- Engineers preparing for system design interviews who are tired of yet another "Design a URL Shortener" tutorial
- IoT developers who have ever stared at a Modbus register wondering why it returns 65535
- Anyone who believes architecture diagrams should come with war stories
