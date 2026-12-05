# Ethan Kornberg

Product Development & AI Automation Lead at Ascent Consumer Products, the maker of SinuCleanse.

I'm not a software engineer and have never written code. I run a team of AI agents on Grok Bot that handle real daily work at a multi-million-dollar consumer health company that sells to major retailers and Amazon. Ascent is an established, traditional business, and I'm leading its transition to an AI-first company. This isn't a startup built around AI from day one. It's a real company changing how it works while orders keep shipping.

We measured what that's worth. An audit of the bots' work estimates they handle about 62 hours a week of routine work, roughly 1.5 full-time roles. Hiring people to do those jobs would cost about $200K a year.

## By the numbers

- Since September the bots have processed 1,000+ purchase orders worth $5M+ across 15 retail and wholesale partners, and built 160+ order workbooks.
- My daily workload at Ascent went from about 8–9 hours to about 1.
- 11 specialist bots plus Claude, running on 30+ written playbooks the bots mostly wrote themselves from my instructions.

## What I'm proudest of

- **Several AIs, different permissions.** Grok Bot and Claude can request Amazon changes, which go live only after my yes. ChatGPT stays read-only.
- **AI checking AI.** One bot reviews every change Claude makes to our company knowledge base and flags anything risky.
- **Cutting waste.** I switched my inbox bot from constant checking to waking only when new mail arrives, which cut its runs from about 1,500 a week to around 100.
- **A bot in live meetings.** Chief of Staff joins calls, answers questions in the chat, and fact-checks numbers in real time.

## My bot team

- **Chief of Staff** coordinates the other bots, joins meetings, and pulls me in for decisions.
- **EDI** pulls retailer purchase orders from our EDI system the day they arrive.
- **Order Desk** turns each order into a ready-to-ship workbook, checks warehouse stock, and flags shortages.
- **Logiview** tracks warehouse inventory, shipments, and expiration dates.
- **Amazon Ops** reports Vendor Central and Seller Central sales and inventory, through an Amazon connector our AI tools can query in plain English.
- **Retailer bots** check stock and orders for specific retail partners.
- **Work Email** watches my inbox and surfaces what needs action.
- **CTO** keeps our automations and company knowledge base running.
- **Automator** designs new single-job bots and keeps usage efficient.

## How I build

I describe a job in plain English, the bot interviews me about the process, and then it writes its own skills and schedules. My rules: one bot per job, one shared source of truth, and nothing goes to a customer or vendor without my approval.

## How Ascent runs day to day

The bots do the daily work and hand it to each other. I step in for decisions, exceptions, and anything that leaves the company.

- Purchase orders are pulled the same day they arrive, turned into ship-ready workbooks, checked against warehouse stock, and flagged when we're short.
- Inventory, shipments, and expiration dates are checked during the day. Amazon sales and inventory are pulled too, and those bots check warehouse numbers when they need them.
- An Amazon connector links our AI tools to Seller Central, Vendor Central, and Amazon Ads, so we can ask for live sales and inventory in plain English. Seller Central price, listing text, image, and A+ changes can be requested by Claude or Grok Bot, shown before and after, and made only after I say yes in chat; those change tools are still being finished. ChatGPT stays read-only. Amazon Ads stays read-only until the remaining authorization steps are done.
- My work inbox is triaged as mail comes in. The right bot gets what it owns; I see what needs me.
- Before meetings I get a short brief. Chief of Staff joins the call and brings me in when a decision is needed.
- A shared company knowledge base holds the rules, processes, and decisions. Every bot reads it before a job, and new rules are written back the same day. That knowledge base is the source of truth, not any one bot's memory.

## Guardrails

- I approve anything hard to undo: sending to a customer or vendor, paying, buying, or changing an account. Outgoing mail is drafted first; a discarded draft is a no. Some routine sends run under standing rules I set. The same rule applies to Amazon: no listing or price change goes live until I say yes in chat.
- One bot per job, coordinating through Chief of Staff. Bots get the least access that still lets them do the job, read-only where that's enough.
- Every change to the company knowledge base is reviewed as it lands. I get pulled in when a rule changes, something conflicts, or a change comes from outside the usual path. Process changes are tested and shown to me before they go live, and we keep a decision log.
- Work bots stay on company work. Personal information stays out of the knowledge base and off the work bots.
- We regularly cut wasted runs and tune how often bots check, so usage stays under control.

## Where this is going

The goal is a company that runs and improves itself. Routine work should not need me in the loop. People step in for decisions, commitments, and exceptions. When I correct a bot, that correction becomes a written rule and a skill.

The plan is a single company database for orders, inventory, and sales, instead of passing spreadsheets around. The database is started; data has not been moved onto it yet.

We're also planning to add a data layer called Weave. It would sit between our systems and the AI tools, giving the bots one connection with shared knowledge and clear permissions, instead of talking to each system separately. The database would hold the records; Weave is the planned layer that connects those systems to the bots. Weave is not in place yet. We agreed to pilot it, and setup work is still ahead.

The systems should stay linked but not dependent on each other, so any piece can be swapped or added without breaking the rest.

Find me on X: [@EthanKornb13096](https://x.com/EthanKornb13096)
