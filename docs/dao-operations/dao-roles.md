---
id: dao-roles
title: DAO Roles and Hats Governance
sidebar_label: DAO Roles (Hats)
---

# DAO Roles and Hats Governance

RaidGuild uses [Hats Protocol](https://app.hatsprotocol.xyz) to delegate operational responsibilities and limited authority without requiring every decision to happen at the full shareholder level. Governance roles should make it clear who is responsible, what authority they hold, how they are accountable, how they are compensated, and how control passes to a successor.

## Current Hats Tree

RaidGuild moved to a new, simplified tree in Q4 2026 through [RIP #236](https://github.com/raid-guild/RIPs/issues/236). The [current tree](https://app.hatsprotocol.xyz/trees/100/1822) is number 1822 on Gnosis and replaces [tree 92](https://app.hatsprotocol.xyz/trees/100/92).

The new tree is flat. The DAO wears the [top hat](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822), and every other hat sits directly beneath it.

| Hat | Responsible for | Budget per quarter |
| --- | --- | ---: |
| [Brand Steward](#brand-steward---unifying-our-shared-aesthetic-and-persona) | Brand direction and the design system | ~$400 |
| [Knowledge Steward](#knowledge-steward---keeping-our-knowledge-maintained) | The handbook and durable Guild knowledge | ~$400 |
| [Infrastructure Steward](#infrastructure-steward---holder-of-the-devops-keys) | Infrastructure, deployments, and SaaS accounts | ~$1,084 |
| [Participation Steward](#participation-steward---tracker-of-member-activeness) | Member participation records and share rewards | ~$400 |
| [Sync Steward](#sync-steward---coordinating-the-synchronous-layer) | Meeting agendas and cadence | ~$1,200 |
| [Accounting Steward](#accounting-steward---keeper-of-the-treasury) | Treasury reporting and steward streams | ~$500 |
| [Hat Tree Steward](#hat-tree-steward---coordinating-steward-accountability) | Steward reports and quarterly tree reviews | ~$400 |
| [Bard Steward](#bard-steward---voice-of-the-guild) | Social media voice, content, and metrics | ~$400 |
| [Mini-admin](#mini-admin---discord-administrators) | Discord roles and channels | Unpaid |

Budgets are the live Superfluid streams from the DAO as of December 2026. Members can see current wearers and streams in the members-only [Accounting app](https://accounting.raidguild.org/hat-stewards).

### Steward Hat Rules

- **Two-hat limit:** no individual may wear more than **2 steward hats** at the same time. The tree does not enforce this onchain, so check a nominee's current hats before proposing them.
- **Assigned by the DAO:** steward hats cannot be self-claimed. Because the DAO wears the top hat, assigning, transferring, or changing a hat takes a [DAO proposal](/docs/dao-operations/#making-a-proposal). A wearer can renounce their own hat at any time.
- **One Safe per steward hat:** each steward hat grants signing authority over its own Safe on Gnosis, which receives that role's budget stream.

## Steward Accountability

The [Hat Tree Steward](#hat-tree-steward---coordinating-steward-accountability) coordinates a recurring review of every steward role:

1. **Monthly reports** — every steward submits a report to the Hat Tree Steward, who makes sure Raida ingests it.
2. **Public summary** — the Hat Tree Steward publishes a monthly summary and flags any steward who did not submit a required report.
3. **Quarterly review** — at the end of each quarter, the Hat Tree Steward identifies hats to add, remove, or update, and wearers who may need to rotate because of persistent inactivity or unmet responsibilities.
4. **RIP and approval** — the Hat Tree Steward prepares a [RIP](/docs/dao-operations/rips) for the resulting changes, and members decide through the normal governance process.

The Hat Tree Steward is a coordinator, not a gatekeeper. Any member can propose a change to the tree independently.

### Working Principles

- Keep a named human accountable for governance roles and sensitive infrastructure access. Agents may assist with research, reporting, reminders, and other workflows, but should not be the ultimate owner of privileged authority.
- Treat compensation as a forcing function. If RaidGuild will not fund a role, examine whether the role needs to exist.
- Prefer recurring accountability and succession planning over rigid term limits.

:::warning Review note · Open governance decisions

RIP #236 did not settle the following points:

- whether hats should have minimum tenure, formal challenge procedures, or both;
- what monthly reports must contain, and what happens after a missed report is flagged;
- how the Hat Tree Steward is reviewed, challenged, and replaced;
- how budgets should map to responsibilities; and
- the exact boundary between agent automation and human-controlled authority.

Do not present these choices as policy until member review and governance approval are complete.

:::

> **Design principle:** Every privileged function should have a named human accountable for it, a visible review cycle, and a documented transition path.

## Steward Roles

The responsibilities and authorities below summarize what is recorded on each hat. If they differ, the hat itself is the current source.

### Brand Steward - Unifying our shared aesthetic and persona

The [_Brand Steward_](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822.1) provides direction for the Guild's brand and design across its digital domains.

**Responsibilities**

- Provide brand direction, incorporating feedback from Archers and the wider Guild
- Develop a playbook that helps Archers apply their own style on top of the RaidGuild brand
- Maintain consistent language across brand copy

**Authorities**

- Direct the Guild's brand and ecosystem presence, including [raidguild.org](https://raidguild.org)
- Manage the Guild's design system and related Figma files
- Iterate on the [design system](https://www.brand.raidguild.org/) and coordinate its implementation in developer tooling

The Brand Steward does not have authority over the language of social media posts. That belongs to the [Bard Steward](#bard-steward---voice-of-the-guild).

See the [RaidGuild design system](/docs/dao-operations/design-system) page and the <span class="channels">[#brand](https://discord.com/channels/684227450204323876/1176281724838232185)</span> and <span class="channels">[#dot-org](https://discord.com/channels/684227450204323876/1176281724838232185)</span> Discord channels.

_It's expected that a majority of the budget is allocated to completing the actual execution/implementation tasks. Roughly, up to a third of the budget should be used for Steward coordination responsibilities and planning._

### Knowledge Steward - Keeping our knowledge maintained

The [_Knowledge Steward_](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822.2), formerly the Handbook Steward, maintains [this handbook](/) and the Guild's other durable knowledge.

**Responsibilities**

- Inspect the handbook regularly for out-of-date content
- Consult experienced members to document complex workflows and processes
- Expand the scope of documented knowledge where needed

The main resources are the [handbook repo](https://github.com/raid-guild/handbook) and the <span class="channels">[#handbook](https://discord.com/channels/684227450204323876/1176281724838232185)</span> Discord channel.

_It's expected that a majority of the budget is allocated to completing the actual execution/implementation tasks. Roughly, up to a third of the budget should be used for Steward coordination responsibilities and planning._

### Infrastructure Steward - Holder of the devops keys

The [_Infrastructure Steward_](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822.3), formerly the Infrastructure Maestro, keeps RaidGuild's infrastructure, deployment pipelines, and SaaS services secure and reliable. If you need to deploy new infrastructure, reach out to them.

**Responsibilities**

- Keep RaidGuild infrastructure accounts secure
- Keep deployment pipelines operational when members push updates
- Maintain the infrastructure and SaaS services required to keep the Guild running
- Manage payments for those services
- Maintain enough account access and documentation for the role to be handed to another wearer

**Authorities**

- Administrative access to RaidGuild infrastructure and SaaS accounts
- Manage the access and permissions needed to keep those services secure and operational
- Signing authority over the [Infrastructure Steward Safe](https://app.safe.global/home?safe=gno:0xa487612252fe2a816d4Bbd00a42DC9DEbAC3c36F), which pays for infrastructure and is funded by an [active stream](https://app.superfluid.org/stream/gnosis/0x181ebdb03cb4b54f4020622f1b0eacd67a8c63ac-0xa487612252fe2a816d4bbd00a42dc9debac3c36f-0x59988e47a3503aafaa0368b9def095c818fdca01-0.0) from the DAO

**Q4 2026 goal:** clean up infrastructure tooling, account access, and payment systems so the hat can be handed to another wearer after the end of the quarter.

Current services:

- [Vercel](https://vercel.com)
- [Netlify](https://www.netlify.com/)
- [Pinata](https://pinata.cloud)
- [The Graph](https://thegraph.com)
- [Railway](https://railway.app)
- [Heroku](https://heroku.com)
- [Google Cloud](https://cloud.google.com/)
- [Google Workspace](https://workspace.google.com/)
- [Guild.xyz](https://guild.xyz/raidguild)
- [DigitalOcean](https://www.digitalocean.com/)
- [x.com](https://www.x.com/)

### Participation Steward - Tracker of Member Activeness

The [_Participation Steward_](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822.4) keeps an organized, public table of all active participants. It includes what they participated in, their member address, and how many shares they will be rewarded with.

See the [original role proposal](https://github.com/raid-guild/RIPs/issues/213) and its [latest amendment](https://github.com/raid-guild/RIPs/issues/227).

_It's expected that a majority of the budget is allocated to completing the actual execution/implementation tasks._

### Sync Steward - Coordinating the synchronous layer

The [_Sync Steward_](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822.5) coordinates the Guild's [synchronous meetings](../discord/meetings) so they are efficient and useful to members and attendees.

**Responsibilities**

- Keep an ear to the ground on topics occurring in the Guild
- Shape each agenda from the topics that surface, and move topics that need more time to a later or separate discussion
- Resurface discussions that petered out, and keep regular tabs on RIPs and upcoming Raids
- Encourage the Guild to revisit its roadmap

**Authorities**

- Drive the agenda for regular gatherings
- Hunt for Moloch sightings in projects, Raids, and adventures

The Sync Steward can ask other members to host or take notes. The Jester and Scribe hats were not carried over to the current tree.

_It's expected that a majority of the budget is allocated to completing the actual execution/implementation tasks. Roughly, up to a third of the budget should be used for Steward coordination responsibilities and planning._

### Accounting Steward - Keeper of the Treasury

The [_Accounting Steward_](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822.6), formerly the Angry Dwarf, looks after the treasury and the Guild's accounting procedures.

**Responsibilities**

- Produce quarterly accounting reports
- Ensure Cleric SOPs are followed
- Recommend sensible portfolio management through proposals, which the Guild is not required to accept
- Keep steward Superfluid streams running at all times so quarterly steward budgets remain funded

**Authorities**

- Write access to accounting reports and the official portfolio management document
- Manage the accounting SOP documents

_It's expected that a majority of the budget is allocated to completing the actual execution/implementation tasks._

### Hat Tree Steward - Coordinating steward accountability

The [_Hat Tree Steward_](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822.7) runs the [accountability cycle](#steward-accountability) and keeps the Hats tree accurate and organized.

**Responsibilities**

- Collect monthly reports from all stewards and ensure Raida ingests them
- Publish a public monthly summary of steward reports
- Flag and report when a steward fails to submit a required report
- Review the tree at the end of each quarter and prepare RIPs for the resulting changes
- Keep the tree accurate as RaidGuild's stewardship structure changes
- Propose and manage an independent RIP for a RaidGuild Hats frontend by the end of Q4 2026

**Authorities**

- Propose changes to the tree through the normal RIP process
- No direct authority over other stewards or their hats

### Bard Steward - Voice of the Guild

The [_Bard Steward_](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822.8) maintains RaidGuild's social media voice and strategy.

**Responsibilities**

- Maintain consistent language and voice across RaidGuild social posts
- Guide contributors on creating appropriate RaidGuild content
- Track and report social media metrics
- Communicate RaidGuild's overall social media strategy
- Maintain visibility into the social content pipeline

**Authorities**

- Access RaidGuild's social media accounts
- Publish from those accounts independently

This hat is separate from the Bard [class role](/docs/membership/skills-roles), which describes a member's skills.

## Other Roles

### Mini-admin - Discord administrators

[_Mini-admins_](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822.9) are high-level administrators for the RaidGuild Discord. They help visitors and members who have trouble getting the right roles, and they manage channels and categories. The hat grants the Mini-admin Discord role through [Guild.xyz](https://guild.xyz/raidguild). Up to 10 people can wear it at once.

:::info Ganggang is on the previous tree

Ganggang was not carried over to the current tree, and its place in the new structure has not been decided. The section below describes the role as it was set up on tree 92.

:::

### Ganggang - Quality assurance delegates

The [_Ganggang_](https://app.hatsprotocol.xyz/trees/100/92?hatId=92.1.5.1.4) role acts as a trusted delegate for the DAO and while they can provide several interim functionalities for interacting with the outside world, the primary function is being the releaser for escrowed [Raid Guild Improvement Proposals (RIPs)](/docs/dao-operations/rips). Currently the process is largely manual, but RIP members should request release of milestones from the <span class="channels">[#Ganggang thread](https://discord.com/channels/684227450204323876/1176281724838232185)</span> or <span class="channels">[#ops channel](https://discord.com/channels/684227450204323876/684880238362099728)</span> in [Discord](/docs/discord/navigation), please tag the `@Ganggang` role also.

The _Ganggang_ safe lives at [`0xCFFF4a6EB44bA088EEa89A84Dd113eCfDEDA9641`](https://app.safe.global/home?safe=gno:0xCFFF4a6EB44bA088EEa89A84Dd113eCfDEDA9641) on several chains, however, only on Gnosis is it a Hat-gated Safe. The others _will_ use a bridge module to be controlled from Gnosis.

- [Gnosis](https://gnosisscan.io/address/0xCFFF4a6EB44bA088EEa89A84Dd113eCfDEDA9641)
- [Optimism](https://optimistic.etherscan.io/address/0xCFFF4a6EB44bA088EEa89A84Dd113eCfDEDA9641)
- [Mainnet](https://etherscan.io/address/0xCFFF4a6EB44bA088EEa89A84Dd113eCfDEDA9641)
- [Base](https://basescan.org/address/0xCFFF4a6EB44bA088EEa89A84Dd113eCfDEDA9641)

The _Ganggang_ role is executing 1-2 transactions per month and is currently an unpaid role. This role is effectively perpetual since the expectations are fairly minimal and members can renounce if they are looking to become inactive.

There are a couple of temporary budgets also being escrowed by _Ganggang_

- [Temporary Cookie Jar](https://discord.com/channels/684227450204323876/1197595224675991562/1197595224675991562)
- [RIP 188: Legal Formation team budget](https://github.com/raid-guild/RIPs/issues/188)

#### Claiming the _Ganggang_ role

The _Ganggang_ role requires holding two other roles in order to claim:

- [_RaidGuild Member_](https://app.hatsprotocol.xyz/trees/100/92?hatId=92.1.1)
- [_Healer (Operations)_](https://app.hatsprotocol.xyz/trees/100/92?hatId=92.1.5.1.2)
- Then claim the [_Ganggang_](https://app.hatsprotocol.xyz/trees/100/92?hatId=92.1.5.1.4) role and associated Safe signing authority

Currently the _Ganggang_ multisig (Safe) authority exists as a 3/7, so up to 7 Guild Members can hold the _Ganggang_ role at one time and it will require 3 to confirm a transaction. If a member needs to be rotated we can raise a proposal to transfer the role from an existing holder(s) to the new appointee(s). A member of _Ganggang_ can also renounce their role (and signing authority) at any time, if needed.

## Proposing a Role

Start with the [RIP process](/docs/dao-operations/rips) so members can discuss the role's responsibilities, authorities, budget, and wearer. Check the [steward hat rules](#steward-hat-rules) before recommending someone.

Once the RIP is ready for a vote, prepare the onchain change from the [RaidGuild Hats Tree](https://app.hatsprotocol.xyz/trees/100/1822):

1. Switch to Edit Mode in the top left corner
2. Find the [top hat](https://app.hatsprotocol.xyz/trees/100/1822?hatId=1822) and click the `+` button to create a new hat beneath it
3. Complete the new role details and return to the roles list
4. Get the necessary data for the proposal
   - Open the Transaction Call data section of the roles list
   - Copy the Hats contract address and use it as the target of the transaction
   - Copy the Hats transaction calldata and use it as the calldata of the transaction
5. [Submit the DAO proposal](/docs/dao-operations/#making-a-proposal). The DAO wears the top hat, so new hats cannot be deployed directly
