# Awesome Multi-Agent Science [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of papers on the **science of multi-agent systems**: how LLM agents organize, cooperate and scale, where they are applied, and how they are evaluated.

> Initial version (Dec 2026), seeded with Agensh, the work it builds on and cites, and Anthropic's multi-agent research and engineering posts. Contributions welcome via pull request.

## Contents

- [Multi-Agent Science](#multi-agent-science)
- [Applications](#applications)
- [Benchmarks](#benchmarks)

## Multi-Agent Science

### Scaling and self-organization

| Paper | Venue / Year | Links |
| --- | --- | --- |
| **Agensh: Scaling Organizational Intelligence to 1,024 Agents** (Zhan, Song, Dong, Huang, Lian, Xia, Wei) | arXiv 2026 | [paper](https://arxiv.org/abs/2609.26781) / [code](https://github.com/microsoft/Agensh) / [project](https://aka.ms/Agensh) |
| **Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence** (Song, Zhan, Dong, et al.) | arXiv 2026 | [paper](https://arxiv.org/abs/2612.26966) / [code](https://github.com/microsoft/Agensh) / [project](https://aka.ms/Agensh-v1-5) |
| **Towards a Science of Scaling Agent Systems** (Kim, Gu, Park, et al.) | arXiv 2025 | [paper](https://arxiv.org/abs/2512.08296) |
| **NeuroMAS: Multi-Agent Systems as Neural Networks with Joint Reinforcement Learning** (Lu, Fang, Zhong, Ma) | STAI-X 2026 | [paper](https://arxiv.org/abs/2605.16757) / [code](https://github.com/haoranlustat/NeuroMAS) |

### Decentralized coordination and shared context

| Paper | Venue / Year | Links |
| --- | --- | --- |
| **Decentralized Multi-Agent Systems with Shared Context (DeLM)** (Mao, Mirhoseini) | arXiv 2026 | [paper](https://arxiv.org/abs/2606.10662) |
| **Multi-Agent Collaboration with State Management (STORM)** (Liu, Chen, Xu, Jiang, Dong) | arXiv 2026 | [paper](https://arxiv.org/abs/2605.20563) |
| **AgentNet: Decentralized Evolutionary Coordination for LLM-based Multi-Agent Systems** (Yang, Chai, Shao, et al.) | NeurIPS 2025 | - |
| **Kimi K2.5: Visual Agentic Intelligence** (Agent Swarm, trained orchestrator) (Kimi Team) | arXiv 2026 | [paper](https://arxiv.org/abs/2602.02276) |

### Industry research on multi-agent systems (Anthropic)

| Post | Date | Links |
| --- | --- | --- |
| **How we built our multi-agent research system** (orchestrator-worker; multi-agent Opus 4 + Sonnet 4 beats single-agent Opus 4 by 90.2% on an internal research eval) | Jun 2025 | [blog](https://www.anthropic.com/research/multi-agent-research-system) |
| **Patterns and problems in emerging multiagent systems** (Frontier Red Team; coordination swarms, conformity, collusion, epistemic failures, incompatible goals) | Aug 2026 | [blog](https://www.anthropic.com/research/multiagent-systems) |

### Foundations: single-agent loops

| Paper | Venue / Year | Links |
| --- | --- | --- |
| **ReAct: Synergizing Reasoning and Acting in Language Models** (Yao et al.) | ICLR 2023 | [paper](https://arxiv.org/abs/2210.03629) |
| **Reflexion: Language Agents with Verbal Reinforcement Learning** (Shinn et al.) | NeurIPS 2023 | [paper](https://arxiv.org/abs/2303.11366) |

## Applications

### Large-scale software construction and code translation

| Paper / Post | Venue / Year | Links |
| --- | --- | --- |
| **Building a C compiler with a team of parallel Claudes** (Carlini, Anthropic; 16 agents, no orchestrator, 100K-line Rust C compiler that builds Linux 6.9) | Blog, Feb 2026 | [blog](https://www.anthropic.com/engineering/building-c-compiler) |
| **Rewriting Bun in Rust** (Sumner; Zig-to-Rust port of 535K lines with dynamic workflows, up to 64 parallel agents, adversarial review) | Blog, Jul 2026 | [blog](https://bun.com/blog/bun-in-rust) |

### Collaborative workspaces

| Paper / System | Venue / Year | Links |
| --- | --- | --- |
| **ChatCollab: Exploring Collaboration Between Humans and AI Agents in Software Teams** (Klieger et al.) | arXiv 2024 | [paper](https://arxiv.org/abs/2412.01992) |
| **SlackAgents: Scalable Collaboration of AI Agents in Workspaces** (Liu et al.) | EMNLP 2025 Demo | - |

### Multi-agent harnesses in practice

| System | Provider | Links |
| --- | --- | --- |
| Dynamic workflows in Claude Code (launch) | Anthropic | [blog](https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code) |
| A harness for every task: dynamic workflows in Claude Code (how it works, with diagrams) | Anthropic | [blog](https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/) |
| Claude Code agent teams | Anthropic | [docs](https://code.claude.com/docs/en/agent-teams) |
| Claude Code subagents | Anthropic | [docs](https://code.claude.com/docs/en/sub-agents) |
| Codex subagents | OpenAI | [docs](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| Copilot CLI /fleet | GitHub | [docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/speed-up-task-completion) |

## Benchmarks

| Benchmark | Venue / Year | Links |
| --- | --- | --- |
| **ProgramBench: Can Language Models Rebuild Programs from Scratch?** (Yang, Lieret, et al.) | arXiv 2026 | [paper](https://arxiv.org/abs/2605.03546) / [leaderboard](https://programbench.com/extended/) |
| **DeepSWE: Measuring Frontier Coding Agents on Original, Long-Horizon Engineering Tasks** (Huang, Lee, Tng, Ge) | arXiv 2026 | [paper](https://arxiv.org/abs/2607.07946) |

## Contributing

Please open a pull request with the paper title, authors, venue/year and links, placed under the matching section.
