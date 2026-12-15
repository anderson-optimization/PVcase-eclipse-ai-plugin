# PVcase Eclipse for AI assistants

PVcase Eclipse connects AI assistants to PVcase, software for solar project development. You sign in with your PVcase
account, and the assistant then acts as you, with your own PVcase permissions and your company's data.

**Early access (alpha).** Today it tells you which PVcase account and company it acts as, and what works today and what
is planned. It also works with PVcase's component library of solar modules and inverters:

- It explains each module and inverter field: its meaning, the unit PVcase stores it in, and how to convert a datasheet
  value.
- It finds modules and inverters by manufacturer, model and power, in your company's library or in the PVcase catalogue,
  and shows every specification value of one.
- It adds modules and inverters to your company's library, for example from a datasheet, and changes or deletes your
  company's own. Changes and deletions apply to everyone in your company; each change is stored as a new version.
- It makes a PVcase catalogue component usable in your work through your company's own copy.

Site search, yield, financials, design and reporting arrive in later releases.

## Install

| Assistant | Instructions |
| --- | --- |
| Claude (Claude.ai, Claude desktop and mobile apps, Claude Code) | [Install in Claude](install/claude.md) |

More assistants will follow.

## About this repository

This repository is the Claude plugin marketplace for PVcase Eclipse, published automatically from the PVcase Eclipse
source repository on every release: do not edit it here. The server is `https://eclipse.pvcase.com/mcp`.

- Privacy policy: https://pvcase.com/privacy-policy
- Support: https://help.pvcase.com/hc/en-us
