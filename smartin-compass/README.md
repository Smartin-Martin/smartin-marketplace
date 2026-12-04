# Smartin Compass

Catch your raw ideas as they come. See which ones are worth checking. Get one clean weekly Finding worth forwarding.

Smartin Compass is a free, local-first plugin for Claude Cowork and Claude Code. You drop in half-thoughts, links, and customer quotes as they happen. Compass keeps them, quietly sorts them, and once an idea matures it gently points you to the one thing worth checking next. You never have to know the method or formulate anything precisely. You just talk. Compass adds the structure.

## Install

```
/plugin install smartin-compass --marketplace Smartin-Martin/smartin-marketplace
```

## What it does

- **Catches anything, with zero friction.** A link, a half-sentence, a customer quote, a "what if." No forms, no tagging. Compass just keeps it and shows it understood.
- **Builds a quiet repository.** Everything lands in a folder you control. Local, or a folder you sync. Nothing leaves your machine on its own.
- **Sees which ideas are worth checking.** In the background it maps each fragment against six pillars of a sound business idea. You see "caught, that's a pricing assumption," never a dashboard.
- **Nudges, occasionally.** When an idea has matured enough that one assumption is clearly worth checking, Compass says so in plain language and offers a small, concrete step. One nudge at a time, never mid-flow.
- **Produces one weekly Finding.** A single clean page you would actually forward to a co-founder or your board. One page, plain language, your call whether to send it.

## The 6 pillars

Two blocks. Market: Customer, Problem, Product. Economics: Sales, Price, Return. An idea is ready when all six hold. One unchecked pillar is a weak point.

The pillars run under the hood. You do not have to learn them.

## Commands

- `/compass` shows the state of your ideas. What is caught, what is maturing, what is worth checking next.
- `/finding` produces this week's Finding now.
- `/kompas` generates a full workshop set for one mature idea, ready to verify it properly.
- `/kompas-review` reviews an existing workshop set and flags issues.

You do not need the commands for everyday use. Just talk. Compass catches and sorts on its own.

## Privacy

Local-first by design. Compass works entirely with Claude and the folder you connect. Your ideas stay where you put them. Nothing is sent anywhere unless you connect Smartin yourself and ask for it.

What the plugin does on your machine, in full:

- It reads and writes Markdown and YAML files only in the folder you connect.
- When you share a link, Claude opens that page to note what it is about. Nothing else is fetched.
- `/kompas` creates Word documents and an Excel calculator. Claude asks before writing any file or running any shell command. Only reading is pre-approved.
- It has no hooks, no MCP servers, no scripts, and sends no data to Smartin or anyone else.

## Footer in what Compass writes

Every document `/kompas` generates and every weekly Finding ends with a two-line footer:

```
Kept with Smartin Compass
Work smarter · smartin.work
```

This is the only Smartin branding Compass adds to your documents, and it is there when you forward or publish them. If you do not want it, tell Compass to leave the footer out and it will, for that document or for good.

Compass can also read from sources you have already connected (notes, documents) to catch ideas you did not paste by hand. It asks once before it does, and you can say no.

## When a pillar needs your real numbers

Customer, Problem and Product are checked with people, and Compass guides that on its own. Sales, Price and Return are different: whether an idea pays off is decided by numbers you already have in your CRM and accounting, such as how many deals you win, how long a sale takes and what a customer brings over time.

When an idea reaches that point, Compass says so once, calmly, and tells you that until the numbers are in, the honest answer is "we do not know yet". If you want to go further, Smartin can connect to your CRM and analytics with read-only access and check those pillars against your real data every week. That part is not free. Smartin is in private beta, more at [smartin.work](https://smartin.work).

If you say no, Compass keeps working with interviews and estimates and does not ask again for that idea.

## Setup

No setup, no environment variables. Install, open, start talking. A storage folder is created with a sensible default. You can change it any time.

## Language

Compass responds in your language. Findings and workshop documents are written in Czech or English, following the language you use.

## Examples

- "I keep thinking we could sell our onboarding as a separate package for smaller clients." Compass saves the idea and sorts it under Product and Price.
- `/compass` shows your collected ideas and the one pillar worth checking first.
- `/finding` writes this week's Finding, one page you can forward to a co-founder.
- `/kompas Acme, self-service tier` generates a full workshop set for that idea.

## Troubleshooting

- Commands do not appear: run `/reload-plugins` or restart Claude.
- Compass cannot find your ideas: tell Claude which folder to use. Ideas live in plain Markdown and YAML files there.
- Claude asks before saving a file: this is intended. Compass never writes without your approval.

## Support

Questions, bugs or security concerns: hello@smartin.work, or open an issue at https://github.com/Smartin-Martin/smartin-marketplace/issues.

## About Smartin

Smartin Compass is the free front door of Smartin, a decision system for company leadership. Smartin is in private beta. One piece of evidence from reality is stronger than a hundred opinions from a meeting.

More at [smartin.work](https://smartin.work).
