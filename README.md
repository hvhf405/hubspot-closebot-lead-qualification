# HubSpot AI lead qualification chatbot: can HubSpot's own agent do it, when do you need CloseBot, and what do the plans actually cost?

HubSpot now has a lead qualification action built into its own customer agent. A Super Admin has to opt the account into the beta, the person configuring it needs the Customer agent editor permission and an assigned seat, and setting the qualification logic up doesn't consume HubSpot credits. Deploying that agent to your live channels does.

If you need more than three qualification statuses and two routing actions, the marketplace route is CloseBot: a free account with no credit card, 7-day trials on Business and Agency, and contact data that stays in HubSpot. Below is the plan table with the per-message costs most write-ups skip, the exact native setup path, where the native agent runs out, and what HubSpot's own SalesBot team says AI still cannot do.

> **Short version:** one portal, one calendar, basic qualify-and-book on live chat, use the native beta first. Multiple channels, calendars split by source or intent, exclusion lists, persona testing or several HubSpot portals, use CloseBot. The free plan covers 100 messages a month and is genuinely free to open.
> 👉 [Open a free CloseBot account (no credit card needed)](https://app.closebot.com/a?fpr=li87)

## CloseBot plans side by side

| Plan | Best for | What you get | Price and billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | A single small site testing the idea, or a one-person business | 100 AI messages a month included, 1 MB knowledge library, 1 seat | **$0**, no credit card. Messages past 100 cost **$0.08 each** | [Create a free account](https://app.closebot.com/a?fpr=li87) |
| **Business** | One business running its own agents | 500 messages a month included, then **$0.01–$0.04** per message; 1, 3, 10 or unlimited agents; no per-message rebilling | **7-day free trial.** CloseBot's published monthly rate has moved from **$64/mo** on its late-2025 plans page to **$97/mo** in its September 2026 pricing, with annual billing around **$81/mo** (roughly $970/year) | [Start the 7-day Business trial](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies building and reselling agents for clients | Unlimited agents, white-label client portal, rebilling at your own markup, **$0.012 per message** | **7-day free trial.** **$397/mo** as last published | [Start the 7-day Agency trial](https://app.closebot.com/a?fpr=li87) |

Two things to know before you read that price column as gospel. CloseBot's own pages have disagreed on the Business entry price within the past year, and its marketplace listing states plainly that displayed pricing is for reference and that the partner should be contacted for current numbers. Treat the checkout screen as the only authority. Second, the subscription is not your whole bill: see the cost section below.

## What HubSpot's built-in lead qualification actually does

You turn it on in **Service > Customer Agent > Train > Actions**, then pick the **Qualify a sales lead** action. The Trigger instructions box takes plain-language guidelines, the kind you'd write for a new hire, such as treating a pricing question like "How much does it cost?" as a buying signal. Below that you can attach property filters (property, operator, value) and stack extra criteria with **+ Add qualification criteria**.

The agent scores every conversation against those criteria and writes one of three values into the **Customer Agent Lead Status** property: *Qualified*, *Partially qualified*, or *Not qualified*. From there you get two routing actions. Send the lead to a **Book a meeting** link, or **update the lifecycle stage** in the CRM.

Reporting sits under **Analyze > Reports > Leads**. The Impact section counts how many contacts landed in each of the three buckets, and the table below it shows channel, contact, conversation and the date the status was set.

Three conditions gate all of this, and they trip people up:

- **Beta opt-in.** A Super Admin has to enable "Customer agent can now qualify leads" for the account.
- **Permission and seat.** Whoever configures the action needs the Customer agent editor permission and an assigned seat.
- **Credits.** HubSpot's own wording is that setting up lead qualification doesn't consume credits, but credits are required to deploy the customer agent to channels. Configure for free, pay when it goes live.

## Where the native agent runs out

The native action is a qualification filter with two exits. Everything past that is workflow, and workflow is where an inbound team actually spends its time.

|  | HubSpot customer agent (native, beta) | CloseBot (HubSpot marketplace app) |
| --- | --- | --- |
| **Qualification output** | Three statuses in Customer Agent Lead Status | Writes whatever contact properties and list memberships you map in the flow, visible in the activity feed |
| **Routing** | One meeting link, or a lifecycle stage change | Different calendars by intent or by source; different lists for referral versus paid traffic |
| **Who it talks to** | Not something the qualification action controls | Excludes contacts on a list such as newsletter subscribers, or limits the agent to one channel like live chat |
| **Pre-launch preview** | Not described in the setup docs | Testing Portal shows the replies and which properties, lists and calendars will change |
| **Multiple portals** | Per-account | One CloseBot login manages agents across several HubSpot instances |
| **Cost model** | No credits to configure, credits to deploy | Subscription plus per-message fees plus your own model tokens |

The Testing Portal is the part worth pausing on. An AI agent that quietly overwrites a deal stage or dumps 400 contacts into the wrong list is a worse outcome than a slow human. Being able to watch a dry run and see the exact field writes before anything touches production is the difference between a trial and a gamble.

## The CloseBot bill nobody itemizes

CloseBot's documentation states that version 2 requires **your own OpenAI or Anthropic API keys** and does not cover your AI provider costs. Budget for tokens separately from the subscription. That line item appears on no comparison table I've seen, and it scales with conversation length, not with seats.

The message economics also reward a little arithmetic. On the Free plan you get 100 messages a month, then pay $0.08 each. Business overage runs $0.01 to $0.04, and Agency is a flat $0.012 that you can rebill. Free is a test bed, not a volume plan: 300 conversations a month on Free costs more per message than the same volume on Business.

Knowledge storage has its own meter. Every plan includes 1 MB, which CloseBot notes is roughly 1,000 pages of text, and extra storage runs $0.10 to $3.00 per MB per month depending on how much you buy. Upload product docs and a help center and you will know within a week whether 1 MB is enough.

👉 [Check the current Business rate and start the 7-day trial](https://app.closebot.com/a?fpr=li87)

## What an AI qualification bot still can't do

HubSpot runs its own SalesBot on its website, and the team has published what went wrong. That account is the most useful benchmark available, because it comes from a company with every incentive to overstate the technology.

SalesBot now handles the majority of HubSpot's inbound chat volume: answering thousands of questions, qualifying leads, booking meetings, and selling Starter-tier plans directly in the conversation. It deflects over 80% of chats across the website using AI and self-service. Qualification runs on a 0–100 propensity score that blends CRM data, conversation content and predicted intent, with the framework being GPCT (Goals, Plans, Challenges, Timeline).

The limits are stated just as plainly. SalesBot cannot build custom quotes, cannot handle complex objections, and cannot replicate empathy in nuanced conversations. Human oversight, in HubSpot's words, will always be essential.

Two more findings worth stealing for your own evaluation:

- **CSAT is not a quality metric here.** Fewer than 1% of chatters complete the survey, and a positive rating doesn't mean the bot ran a good conversation. HubSpot built its own rubric instead (discovery depth, next steps, tone, accuracy) and had 13 evaluators manually review more than 3,000 sales conversations.
- **More data made it worse.** The team exported thousands of chat transcripts, had sales coaches annotate them for tone and phrasing, and fine-tuned on the result. It sounded more natural and accuracy dropped. Structure beat volume: retrieval, live context, and clear instructions on when to call a knowledge source, a tool or the CRM.

Turn those into acceptance criteria for whichever tool you buy:

1. Can a complex objection or a custom quote request hand off to a human mid-conversation, with the transcript attached?
2. Can you preview which CRM fields the agent will write before it goes live?
3. When the agent can't answer something, does the question come back to you, and can the agent deliver the answer to the lead afterward? CloseBot's Smarter FAQ does exactly this.

👉 [Build a first flow on the free plan and preview it in the Testing Portal](https://app.closebot.com/a?fpr=li87)

## Which setup fits your team

**One portal, one calendar, live chat only, straightforward criteria.** Use the native beta. Configuration costs nothing in credits, and the three-status output plus meeting-link routing covers a lot of inbound. Confirm your account has the beta enabled, that you have a seat and the editor permission, and that you have credits to deploy before you promise anyone a launch date.

**Several conversation channels, or calendars split by intent or traffic source.** CloseBot is the fit. It syncs across HubSpot's conversation channels including SMS, email, live chat and Facebook Messenger, routes to different calendars based on intent or source, and adds leads to different lists depending on whether they came from a referral or a paid ad. The native action has no equivalent for any of that.

**You need to exclude people.** Not talking to existing newsletter subscribers, or running only on live chat while email stays human, is a one-line setting in CloseBot and not something the native qualification action handles.

**You run multiple HubSpot portals.** Business or Agency, on the strength of multi-account management alone. Partners manage agents across several HubSpot instances from a single CloseBot login, which is the difference between one dashboard and five browser tabs.

**You're an agency reselling this.** Agency. White-label client portal, your own markup on top of the $0.012 per-message cost, and clients topping up their own wallets. Business explicitly doesn't include the rebilling and white-label setup.

**You just want to see whether it works.** Free. One hundred messages a month, no credit card, and the flow builder and Testing Portal are there to poke at. Don't run real volume on it at $0.08 a message.

## FAQ

**Does configuring lead qualification consume HubSpot credits?**
No. Setting up the qualification action and its criteria is free of credits. Credits are required to deploy the customer agent to your channels, so the cost starts when the agent goes live in front of visitors.

**Where does CloseBot store my contact data?**
In HubSpot. CloseBot receives updates through the app webhook and writes back through the HubSpot API to set fields, reply to messages and book appointments. Contacts, conversations, lists, meetings and owners all stay in your CRM.

**Will the AI write wrong values into my CRM?**
That's what the Testing Portal is for. Before going live you can preview the AI's responses and see which properties, lists and calendars it will update. If a mapping is wrong, you find out in the preview rather than in your pipeline report.

**Is the free plan actually free?**
Yes. CloseBot's listing states it is 100% free to create an account, no credit card required. The Free tier includes 100 messages a month and 1 MB of knowledge storage, with $0.08 per message beyond that.

**Can I use it on SMS and Messenger, not just website chat?**
CloseBot works across HubSpot's conversation channels, with SMS, email, live chat and Facebook Messenger named in its listing. If you need a channel outside that list, confirm it before you build the flow around it.

**Is there a refund if I don't like it?**
Neither the marketplace listing nor CloseBot's plan documentation states a refund policy. The 7-day trials on Business and Agency are the window you can actually count on, so use them on real conversations, not a demo script.

**How long does setup take?**
Connecting to HubSpot is quoted at 30 seconds or less. Building a flow that routes correctly and writes the right fields is a longer job, and the testing step is where that time goes.

## Before you pick a plan

The decision rule is short. If your qualification logic fits in a paragraph and you only need a meeting link at the end, the native beta is free to configure and already inside the CRM. The moment you need a second calendar, an exclusion list, a channel restriction, or a preview of what the agent will write, you're in application territory.

Two things to confirm before you pay for anything. First, on the HubSpot side: whether your portal has the customer agent beta switched on, and whether you have the credits to deploy it to channels, since configuration alone won't get it in front of visitors. Second, on the CloseBot side: the Business rate shown at checkout. Its published price has changed within the past year, so the number you saw in a review may not be the number you're charged, and the 7-day trial is the cheapest way to find out what a month of your actual conversation volume costs once model tokens are included.

👉 [Start with the free CloseBot account and upgrade only when the message cap starts to bite](https://app.closebot.com/a?fpr=li87)
