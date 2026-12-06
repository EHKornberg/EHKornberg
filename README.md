# Ethan Kornberg

Product Development & AI Automation Lead at Ascent Consumer Products, the maker of SinuCleanse.

Ascent is an established, multi-million-dollar consumer health company that sells to major retailers and Amazon. I'm leading its transition to an AI-first company while orders keep shipping. I'm not a software engineer and have never written code. I run the business on a team of AI agents built on Grok Bot.

## By the numbers

- Since September the bots have processed 1,000+ purchase orders worth $5M+ across 15 retail and wholesale partners, and built 160+ order workbooks.
- They handle about 62 hours a week of routine work, roughly 1.5 full-time roles, which would cost about $200K a year to hire.
- My daily workload at Ascent went from about 8–9 hours to about 1.
- 11 specialist bots, running on 30+ written playbooks they wrote from my instructions.

## The bot team

- **Chief of Staff** coordinates the other bots, joins live meetings, fact-checks numbers in real time, and pulls me in for decisions.
- **EDI** and **Order Desk** pull retailer purchase orders the day they arrive and turn them into ship-ready workbooks, checking warehouse stock and flagging shortages.
- **Logiview** and the **retailer bots** track inventory, shipments, and expiration dates.
- **Amazon Ops** covers Seller Central, Vendor Central, and Ads through an Amazon connector we built.
- **Work Email** wakes only when new mail arrives and surfaces what needs me.
- **CTO** and **Automator** keep the automations running, build new single-job bots, and keep usage efficient.

## Architecture

File structure over agent sprawl. The know-how lives in a version-controlled knowledge base of plain files: company context, one playbook per process, reference data, and a decision log. The agents are thin layers that read from it and write lessons back to it.

- **Context engineering, not prompt hacking.** Each bot loads only the files it needs for the job.
- **Model-agnostic.** Because the knowledge lives in files, not inside a model, any capable model can run the work.
- **Self-improving.** Corrections become new or updated playbooks, so the system gets better every week.
- **Human-in-the-loop.** The bots run agentic workflows end to end, and I approve anything consequential.

## Guardrails

- Nothing hard to undo happens without my yes: messages to customers or vendors, payments, purchases, account changes, or Amazon listing and price changes. Outgoing mail is drafted for my approval or follows a standing rule I've set.
- One bot per job, each with only the access it needs, read-only where that's enough.
- A shared company knowledge base is the single source of truth. Every change to it is reviewed as it lands, and I'm pulled in when a rule changes or something conflicts.
- No vendor lock-in. Most businesses that adopt AI are one model change away from breaking. We aren't.
- Work and personal data stay separate.
- I tune how often bots run. Switching the inbox bot from constant checking to waking on new mail cut its runs from about 1,500 a week to around 100.

## Where this is going

The goal is a company that runs and improves itself: routine work happens without me, and every correction I make becomes a written rule. Next is a single company database to replace spreadsheets, and a planned data layer between our systems and the AI. Instead of each bot connecting to each system directly, every request would go through one controlled gateway that decides what each bot is allowed to see and do. If a bot makes a mistake or a tool changes, the damage stays contained and any piece can be swapped out without breaking the rest.

Happy to walk through the system live on a call. Find me on X: [@EthanKornb13096](https://x.com/EthanKornb13096)
