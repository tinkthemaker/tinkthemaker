# Tink the Maker

I build AI tools that do real work and get tested like any other software. By day I'm an IT technician on a retail service desk, so most of what I build starts with a problem I've watched people fight with.

My background is security (B.S. in Cybersecurity & Information Assurance, CompTIA CySA+ and PenTest+), and it shows in how I build with models: the model can suggest, but a deterministic check decides what's true.

## What I'm building

**ChamberBreaker** · TypeScript · private for now
Security testing for AI apps and agents. It profiles a target, plans a bounded test campaign, confirms a finding only when it reproduces from a clean session, and turns each confirmed finding into a regression test. Humans set the scope and the spend budget, never the model.

**helpdesk-triage-bench** · Python · private for now
How well do keyword rules, embedding search, a small model and a frontier model triage IT helpdesk tickets, and what does each one cost per 1,000 tickets? Every ticket is synthetic. Results are coming once the labeled set is done.

**SnailBrief** · C# / .NET · private work tool
Reads a service desk inbox each morning, matches each email thread to its ticket with a deterministic pre-match plus an LLM pass, and writes a brief of what needs action. It's read-only on purpose: it never sends mail or touches a ticket.

**Daemonbane** · private
A test bed for vision models driving a browser in difficult environments.

**[Shipnote](https://github.com/tinkthemaker/shipnote)** · TypeScript
Self-hosted changelog in one Docker container, with an MCP server so coding agents can draft entries.

**[Screech](https://github.com/tinkthemaker/screech)** · Go
A terminal radio that learns your taste from two keys, skip and love, using a Thompson sampling bandit. No accounts, no cloud.

## How I work

Spec first, with coding agents. I write the spec and the acceptance tests, agents do a lot of the typing, and I review and verify the result. Most of my repos carry an AGENTS.md or CLAUDE.md for that reason.

## Earlier security tools

[SepulchrynScan](https://github.com/tinkthemaker/SepulchrynScan) (network vuln scanning with CVE correlation), [Detectsmith](https://github.com/tinkthemaker/detectsmith) (detection-as-code for Sigma-style rules), [CyberToolbox](https://github.com/tinkthemaker/CyberToolbox) and [Locket](https://github.com/tinkthemaker/locket).

## Elsewhere

[tinksoft.com](https://tinksoft.com) · [Threads](https://threads.net/@tinkthemaker)
