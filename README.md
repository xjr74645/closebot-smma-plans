# AI Appointment Setter for SMMA: What CloseBot Charges Per Message, Whether It Can Run Client Accounts, and Which Plan You Actually Need (Full Plan Table)

CloseBot bills per message, not per seat or per conversation bundle, and you supply your own OpenAI or Anthropic API key. Three costs stack up: the base plan, the per-message rate ($0.08 each above the 100 included on Free, or $0.012 on Agency that you re-bill to clients at your own markup), and the token bill from your AI provider.

Whether that adds up to cheap depends on two things you can check before you pay anything: how many messages your inboxes generate in a month, and whether your Instagram DMs already land in a CRM. CloseBot answers in the channels your connected CRM owns. It does not connect Instagram for you.

> **Most SMMA owners should start on Free**, build one agent against a real client inbox, and watch the message counter for a week. 100 messages a month costs nothing; overage runs $0.08 each. Once you know your real volume, Business folds message costs into the plan price for your own agency inbox, and Agency at $0.012 per message is the one you re-bill.
> 👉 [See CloseBot's current plans and per-message rates](https://closebot.com/plans?fpr=li87)

## CloseBot plans at a glance

| Plan | Best for | What the plan covers | How messages are charged | Get started |
| --- | --- | --- | --- | --- |
| **Free** | Testing one agent, low volume | Build a custom agent with no fee or commitment; 100 messages a month included | $0.08 per message above 100 | [Start on the Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | A business or agency running its own inboxes | Message costs built into the plan price, up to your included limit | No separate per-message charge; wallet-based overage protection if you exceed the limit | [Check Business plan pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies reselling setting as a done-for-you service | White-label client portal, full re-billing of costs, one user included at $5 per extra user | $0.012 per message, wallet-based, re-billable at your markup | [See the Agency plan rate](https://closebot.com/plans?fpr=li87) |

Base fees sit on top of the message math and change with promotions, so confirm the current figure on the plans page before you budget. The message rates above are the ones that scale with your client count, and they're the part you can model today.

## Why SMMA inboxes need a setter at all

Agency owners already believe the pitch. The useful question is what the load actually looks like.

Setor published numbers from its own dashboard covering 48 accounts over 90 days to November 2: 5,078 booked calls. **68.8% of those bookings landed outside 9:00 to 17:00 on weekdays, 31.6% landed on a weekend, and 706 landed between 22:00 and 7:00.** Sunday was the strongest day at 915 calls against 588 on Thursday. A team working office hours is offline for roughly two of every three bookings.

Conversation length matters more than reply speed. In that same dataset, a conversation ending in a booking had a median of 24 messages, 14 of them from the lead, and the median time from first message to booked slot was 4.4 hours. A keyword tree with three buttons doesn't survive 24 messages. This is the gap CloseBot's Agent Node is built for: it reads where the conversation has actually gone and answers that, with individual tools toggled on or off so you control what it's allowed to do mid-thread.

CloseBot's own case study for database reactivation is worth knowing if you sell setting as a service. Eric McAvoy ran a sprint against 200 to 300 dormant TikTok leads and reported roughly $1,000 in added MRR off $1 of ad spend. Reactivation is a line item you can bill for because the audience already knows the client. Cold lists produce more hostile replies, which is why CloseBot recommends adding its Aggression Detected branch for that work.

## The billing unit trap: messages, replies, conversations, leads

Four tools in this category, four different units, and comparing monthly fees across them is close to meaningless.

- **Setterr** charges per conversation: $250 a month for 500, $400 for 1,000, flat, with no per-lead fee.
- **ManySetter** charges per live setter: $119 a month including 1,500 AI replies, with +500 replies at $39 a month.
- **LeadSetter** charges per lead: $39 for 200, $99 for 500, $199 for 2,000, with overage at $0.10, $0.08 and $0.05 respectively.
- **CloseBot** charges per message, plus a base plan, plus your own model tokens.

To compare them you need a conversion rate between units. Setor's median of 24 messages per booked conversation gives you one: 3,000 messages is roughly 125 conversations. Run that through the list prices.

3,000 CloseBot messages on the Agency rate costs **$36 in message fees**. The same 125 conversations sit comfortably inside Setterr's $250 entry plan. On ManySetter, 3,000 AI replies means roughly two live setters' worth of included volume, so about $238. At low volume CloseBot's per-message math wins by a wide margin; at high volume the gap narrows and predictability starts to matter more than the unit price.

Two costs sit outside that arithmetic and neither appears in most comparisons.

**You pay for tokens separately.** CloseBot V2 requires your own API key from Anthropic or OpenAI, and CloseBot doesn't cover any of those provider costs. A chatty agent that reads a long knowledge base on every reply costs more in tokens than a tight one with a short brief. Budget for it before you promise a client a fixed retainer.

**One message isn't always one segment.** CloseBot bills one message as one segment, unless you're using the Agent Node with the unlimited option unlocked (many tools, unlimited instruction size). Then you're billed token costs, and a single message can consume more than one segment.

👉 [Check the current Agency per-message rate before you build a margin model](https://closebot.com/plans?fpr=li87)

## What has to be true before CloseBot answers anything

CloseBot is a text sales agent that works in every text channel your CRM account already supports, which in practice means SMS, email, web chat, Facebook Messenger, Instagram DM and WhatsApp. It has native integrations with HighLevel and HubSpot. It does not connect those channels itself, and there is nothing to re-authorise per channel because the CRM owns the connection.

That single architectural fact decides most buying decisions. If your Instagram DMs already flow into a CRM inbox, CloseBot drops on top and starts working. If they don't, you are buying a CRM first, connecting Instagram there, and then layering CloseBot. Solo operators selling a high-ticket offer straight out of the Instagram app are in the second group, and a DM-native setter is the shorter path for them.

Three more things to know before you commit:

- **No voice.** CloseBot is a text agent. If you need calls handled, run a voice provider alongside it and save transcripts to contact fields for CloseBot to read.
- **Calendar behaviour is conditional.** The agent checks your connected calendar, offers slots conversationally, uses the contact's timezone and creates the event. If the calendar has nothing open or doesn't respond, it tags the contact so you know to look.
- **It works on contacts you already have.** CloseBot answers conversations and follows up on a cadence you set; it is not a cold-DM machine, and the Meta API doesn't permit that kind of outbound anyway. Setterr and ManySetter both state the same inbound-only limit on their own pages.

Beyond the conversation, the agent can qualify against your criteria, work around objections, answer from your knowledge library, follow up, book, cancel and reschedule, update CRM fields, add tags in HighLevel or lists in HubSpot, send an email, and call outside systems through a custom tool. Knowledge library storage is billed on the text size of what you upload, not on file count, so a 1MB document is roughly 1,000 pages of billable text.

## Running client accounts on the Agency plan

The Agency plan is the only one built for re-billing, and the mechanics are worth understanding because they determine your margin.

You pay CloseBot $0.012 per message from a wallet you top up. Each client has their own wallet that they top up, and those payments land in your Stripe account. You set the markup. Whatever sits between $0.012 and what the client pays is your profit, and the client portal can carry your branding. One user is included in the base plan; additional users are $5 each and can be marked up the same way. The plans page also advertises unlimited team seats, unlimited training uploads, up to 100k AI replies and full re-billing of costs.

CloseBot's own marketing cites 1,000+ agencies on the platform and an average billing of $500 per client per month across a 10-client book in its calculator. Treat those as vendor figures, not benchmarks. The range it quotes elsewhere is wide on purpose: some agencies charge $100 a month per client, others report $10k+ a month from a single client. Your number depends on what the setting is worth to that client, not on the software.

One check before you sign: the plans page lists $0.012 per message for agencies, while CloseBot's help documentation still describes a $0.006 rate. Build your margin on whatever rate your own account shows, and don't quote a client a price off a documentation page.

## Who should not buy CloseBot

- **You don't run a CRM.** Without HighLevel, HubSpot or an equivalent holding the channel connections, there's no inbox for the agent to work in.
- **You need comment-to-DM keyword delivery or a lead magnet link.** That's flow-builder work, and one ManyChat flow handles it for less.
- **You want phone calls made.** CloseBot is text-only.
- **Your inbox gets a handful of DMs a month.** Per-message pricing won't punish you, but the setup time, the API key and the base fee aren't worth it for that volume. ManySetter says the same thing about low-volume accounts on its own site.

## Which plan fits your situation

- **One inbox, under roughly 100 messages a month, still testing:** Free. You'll spend more on tokens than on CloseBot.
- **Your own agency inbox, steady inbound, you want the message cost to stop moving:** Business. Message costs are inside the plan price up to your limit, with wallet-based overage protection after that.
- **Three or more client accounts, white-label portal, you're charging for setting:** Agency. $0.012 per message re-billed at your markup is the whole business model.
- **No CRM yet:** sort the CRM and the Instagram connection first. Everything else is premature.

Four things to confirm before you enter a card: the current base fee for the plan you're picking, the per-message rate showing in your account, your last 30 days of DM volume per client, and an OpenAI or Anthropic key with a spend limit set. Pull the message count from the CRM inbox rather than guessing; that single number decides whether CloseBot costs you $36 a month or $360.

👉 [Compare CloseBot plans and start with the Free tier](https://app.closebot.com/a?fpr=li87)
