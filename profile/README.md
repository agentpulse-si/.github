<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agentpulse-si/.github/main/profile/logo-dark.png">
    <img src="https://raw.githubusercontent.com/agentpulse-si/.github/main/profile/logo-light.png" alt="AgentPulse" width="420">
  </picture>
</p>

<h3 align="center">See the step where your agent failed.</h3>

<p align="center">
  <a href="https://pulseof.si">Website</a> ·
  <a href="https://pulseof.si/how-built/">How it was built and tested</a> ·
  <a href="https://pulseof.si/privacy/">What it records</a> ·
  <a href="https://pulseof.si/security/">Security</a>
</p>

AgentPulse is an observability tool for AI agents. It records every step your agent takes: what ran, how long it took, what it cost and what broke. **It never records your prompts or the answers.**

| Recorded | Never recorded |
|---|---|
| Agent, model and tool names you approved | Prompts and answers |
| Start, length and status of each step | Tool inputs and outputs |
| Token counts, and cost when the price is known | Raw error messages |

It has Python and TypeScript SDKs, built on OpenTelemetry.

### Where things stand

Online accounts are open. Every feature is free for your first 45 days, then you move to the free plan. No card needed. [Create an account](https://pulseof.si/signup/) or [follow the tutorial](https://pulseof.si/tutorial/).

Accounts aren't open yet in Quebec, the European Union, Iceland, Liechtenstein, Norway and the United Kingdom. The code isn't public yet.

- Python: `pip install agentpulse-si`
- TypeScript: `npm install agentpulse-si`

<sub>Made in Toronto by Vishwajitsinh K Mahida.</sub>
