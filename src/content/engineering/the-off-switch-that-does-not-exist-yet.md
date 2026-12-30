---
title: "The Off Switch That Doesn't Exist Yet"
description: "Federation lets one AI agent reach three clouds with no stored secrets. Switching it off still means separate actions in each cloud, and tokens already handed out can keep working after you revoke. What that gap looks like, where each cloud draws its isolation boundary, and the map and runbook that close most of it."
pubDate: 2026-12-30
tags: ["security", "multi-cloud", "ai-agents", "identity"]
cover: cloud
coverVariant: 3
draft: false
---

## TL;DR

- An agent in one cloud can now use another cloud without anyone storing a key.
  I like that. The trouble starts when you need to take the access away.
- Every cloud that trusts the agent has its own trust rule, sessions and tokens.
  In the example below, cutting one agent off takes three actions, and cleaning
  up takes three more.
- Tokens that were already issued can keep working after you "revoke". AWS can
  cut off live sessions. For Google and Entra, plan on waiting for them to expire.
- Blocking the agent's network is the fastest way to stop the agent itself, but
  only if you set up its network for that beforehand. It won't stop someone who
  has copied a token.
- If you do one thing after reading this, write down every place that trusts
  your agent. Then practice switching it off, at least once a year.

## 01 — How long would it take to stop it?

If an agent you run in production started doing something it shouldn't, how long
would it take to stop it?

For one cloud I'd have a quick answer: stop the runtime, disable the identity,
done. It gets harder once that agent also reads a bucket in a second cloud and
calls an API in a third, and modern identity setups make that easy to build.

This started as one part of a longer guide I wrote about running agents safely
across clouds. I cut the rest, because this was the part I couldn't answer in one
sentence. I also got some of it wrong. An earlier draft said blocking the network
was the only thing that stops a live token, and that a fifteen-minute session
meant a fifteen-minute worst case. Neither is true, and sections 03 and 06 say
why.

The facts here come from the vendors' documentation, checked in December 2026,
and the research linked at the end. There are no timings from a real drill in this post, so read the targets in the
runbook as where I'd start.

If you're still deciding whether to spread across clouds at all, read
[Multi-Cloud, Done Deliberately](/engineering/multi-cloud-terraform-vs-pulumi/)
first. This post assumes you already have.

## 02 — How an agent crosses clouds today

The mechanism is called workload identity federation. The agent's home cloud
gives it a signed token that says who it is. Another cloud has been told to trust
tokens from that issuer, for that exact identity, and swaps the token for its own
short-lived credentials. No password, no access key, nothing to leak from an
environment variable.

```mermaid
flowchart TB
  A["Agent in cloud A<br/>signed identity token"]
  A -->|"token exchange"| B["Cloud B<br/>trust rule for the agent<br/>session: 15 min to 12 h"]
  A -->|"token exchange"| C["Cloud C<br/>trust rule for the agent<br/>token: 60 to 90 min"]
```

Each arrow is its own rule, set up in its own console. Cloud B doesn't know that
cloud C trusts the same agent, and cloud A doesn't know about either of them. If
you ask cloud A "who trusts this identity?", it can't tell you.

Each arrow also hands out something with its own lifetime: an AWS role session,
an Entra access token, a Google credential. They run on separate clocks. So
"we revoked it" can be true in one cloud and not yet true in the next.

## 03 — What "off" means in each cloud

Here is what it takes to cut one cross-cloud agent off, using a Google-hosted
agent trusted by both AWS and Microsoft Entra as the example. Swap the clouds
around and the shape stays the same.

| Cloud | To cut access | To clean up | What still works afterwards |
|---|---|---|---|
| **Google** (home) | Delete the agent, or disable its service account | Remove the IAM grants it left behind | Tokens already issued. Google's own advice after disabling a compromised account is to wait at least 60 minutes |
| **AWS** | Revoke the role's active sessions | **Delete the trust-policy rule** for that issuer and subject | Without the rule removed, the agent can simply assume the role again |
| **Azure / Entra** | Disable the agent identity, or the blueprint it was made from (which stops every agent built on it from signing in) | Remove the federated credential and the agent's registry entry | Access tokens already issued, typically 60 to 90 minutes |

That's three actions to stop it and three more so it stays stopped. Two of these
are easy to get wrong.

**In AWS, revoking sessions leaves the door open.** The "revoke active sessions"
button adds a deny to the role for credentials issued before now. That stops
what's already running. But if the trust policy still names the agent, it asks for
a new session and carries on. A token from the home cloud, issued just before you
disabled the agent there, can also still be exchanged until it expires. So remove
the trust rule as well.

**In Entra, disabling the identity doesn't recall tokens already out there.**
Microsoft has a feature that can, called continuous access evaluation. For a
workload it only covers calls to Microsoft Graph, it doesn't support managed
identities, and the client has to opt in. Opting in also makes those tokens last
up to 24 hours. I'd plan for the full token lifetime.

### Blocking the network

The fastest way to stop the agent itself is to block its outbound network. It
can't use a valid token if it can't reach anything.

There are two catches. The first is that a copied token doesn't care about your
agent's network. It works from anywhere until the cloud that issued it revokes it
or it expires. So block the network first, and still do every revoke.

The second is that you can only block a network you control, and on a managed
runtime that's a choice you make early:

- **AWS AgentCore:** security groups control outbound traffic when the runtime
  runs in your VPC. I found no equivalent control documented for public mode.
- **Microsoft Foundry:** your own virtual network has to be configured when the
  Foundry account is first created. You can't add it later for hosted agents.
- **Google Cloud:** outbound traffic can go through your VPC, through an Agent
  Gateway that denies by default, or be held inside a service perimeter.

Check this one today. Finding out during an incident that there's nothing to
block is a bad way to learn it.

## 04 — The ways it goes wrong quietly

That was the tidy version. Three things make it messier, and I wouldn't count on
an alert for any of them.

**Recreating the agent creates a stranger.** Delete a Google service account,
create one with the same name, and you get a new identity. The old one's grants
hang around for up to 60 days, attached to nothing. Meanwhile the trust rules in
AWS and Entra still name the old identity, so the new agent is locked out.

It's easy to picture what happens next. Something is failing, someone opens the
other cloud's console, and they widen the trust rule to a wildcard to get it
working. Now that rule trusts more than one agent, and the person who fixed it
may not realise.

**Nobody owns the full list.** Microsoft and AWS both have previews that list
agents across all three clouds. Microsoft's can even delete an agent in its home
cloud, if you give it that permission. But they list agents, and what you need
here is the trust rules that let those agents in. Microsoft also says an agent
you delete at the source may stay on its list. I haven't found a cross-cloud
record of who trusts whom, so for now you have to write your own.

**The clouds don't tell each other to stop.** There are finished standards for
sending that signal (OpenID's Shared Signals specs). I couldn't find a cloud that
acts on another cloud's "stop trusting this workload" message. Even when one does,
you'd still have the cleanup to do.

## 05 — Where each cloud draws the wall

So far this has been about access. You also need to stop what the agent is doing
right now, inside its runtime, and that works differently on each platform.

| | AWS AgentCore | Microsoft Foundry | Google Cloud |
|---|---|---|---|
| **What is isolated** | Each **session** in its own microVM | Each **session** in its own VM sandbox | Each **tenant** in its own project |
| **State after a session** | Wiped by default; optional session storage keeps files | Files **stay** until the session is deleted (automatic after 30 idle days) | Per-tenant data stores |
| **Stop it now** | Stop the runtime session by ID | Stop the session; deleting it wipes its files | Delete the agent |

The Google column mixes two things: the isolation comes from Google's reference
design for multi-tenant agents, and the stop action from its agent runtime.

I had "pause the agent" in that column until I went looking for how to do it. I
couldn't find it in the docs. What Google calls the kill switch is deleting the
agent. A deny policy is softer: it blocks the agent's calls and leaves the
container up so you can look inside. Check that your own stop button exists before
you write it into a runbook.

"Isolated" also means three different things here, and they're easy to mix up:

- **Session isolation**: can one session see another's memory and files? The
  platform handles this.
- **User isolation**: whose data may the agent use right now? You handle this,
  through identity and authorisation.
- **Tenant isolation**: can one team's or customer's agents reach another's
  resources? Mostly you, through accounts, projects and network boundaries.

The wall between sessions doesn't protect you from the agent inside one. Upwind's
researchers opened a shell inside an AgentCore session and could reach platform
internals from there. They couldn't get across to another session. I read that as
"isolated from other sessions, not from the agent itself", which is where
[the sandbox section of Who Is Allowed to Do What](/engineering/who-is-allowed-to-do-what/#06--the-boundary-that-holds)
ended up too.

And stopping a session doesn't clean it. If files survive between turns, a
poisoned file survives the incident, so the cleanup has to include whatever the
agent wrote down.

## 06 — The federation map

What I'd want on the day is one list, per agent, of every rule in every cloud
that trusts it. I call it the federation map. It's a table in the agent's README,
and it changes in the same pull request as any trust rule.

| Agent | Issuer | Subject | Receiving cloud | Role or credential | Max session | Rule owner | Where the code lives |
|---|---|---|---|---|---|---|---|
| `invoice-reader-prod` | `<issuer URL>` | `<exact subject>` | AWS account `<id>` | role `invoice-reader-read` | 1 h (agent asks for 15 min) | team-x | `infra-aws/agents/invoice_reader` |
| | | | Entra tenant `<id>` | federated credential on app `<id>` | token lifetime (~60–90 min) | team-x | `infra-azure/agents/invoice_reader` |

These are the five rules I'd hold a team to.

**1. Pin exactly.** Exact issuer, exact subject, exact audience, no wildcards. In
AWS that looks like this:

```json
{
  "Effect": "Allow",
  "Principal": { "Federated": "arn:aws:iam::<account>:oidc-provider/<issuer-host>" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "<issuer-host>:sub": "<exact subject>",
      "<issuer-host>:aud": "<exact audience>"
    }
  }
}
```

For Google-issued service account tokens the principal is just
`accounts.google.com`, because AWS has that provider built in. Also check which
token claim each condition key maps to. AWS checks the `aud` key against the
token's `azp` claim whenever one is present. For a Google service-account token
that is the account's numeric ID, not the audience
the agent asked for, so pin the requested audience with
`accounts.google.com:oaud` as well.

**2. Keep sessions short, and don't trust the short number.** AWS lets the caller
ask for 900 seconds, but the role's maximum can't go below an hour. So set the
role to one hour and have the agent ask for fifteen minutes. This is the one I got
wrong: fifteen minutes is what a well-behaved agent asks for. A hijacked one can
ask for the full hour, and keep asking until the trust rule is gone. If you miss
the revoke step, the worst case is one hour after you remove that rule.

**3. Update in place, never delete and recreate.** If a pipeline has to recreate
the agent, the same change must rewrite every trust rule that names the old
subject and remove the stale grants.

**4. Make replacement fail the build.** Whatever infrastructure tool you use, it
can show you a plan before it applies. Have CI read that plan and fail if it
deletes or replaces an agent identity or a trust rule. Mark those resources as
protected from deletion too.

**5. Use the same four names everywhere.** Give every stack, in every cloud, the
same inputs: `agent_id`, `agent_issuer`, `agent_subject`, `agent_audience`. Then
one search across your repositories finds every rule that trusts a given agent.
You'll want that when the README is out of date, and at some point it will be.

Two habits sit above all five. I start AI tools on read-only access and never
give them admin rights, and an agent in someone else's cloud is no exception.
And if an agent can do its job from one cloud, I'd keep it there. Every extra
cloud is one more rule to write, revoke and clean up.

## 07 — The runbook: contain, cut, clean up

With the map written, switching an agent off is a runbook you can follow. Do the
steps in this order, even under pressure.

**Step 1: stop it acting (target: 15 minutes).** In parallel:

1. Stop every active session on the runtime.
2. Block the agent's outbound network. This stops it using tokens it already
   holds. Copied tokens are what step 2 is for.
3. Remove the route or permission that lets anything invoke it.
4. Flip the kill flag in your own application. If you don't have one, build one.

**Step 2: cut access in every cloud (target: one hour).** Freeze the deploy
pipelines first. A change made by hand in a console gets silently reverted by the
next infrastructure deploy, and you won't notice until the agent is back. Then,
from the map:

- Home cloud: disable the identity. Deleting it works too, but save the evidence
  first.
- Each AWS account: revoke active sessions **and** remove the trust-rule statement.
- Each Entra tenant: disable the identity and remove the federated credential.
- Everywhere: rotate any secret the agent could read. Assume it read them.
- Third parties: revoke OAuth grants held by the tools it used. The
  [confused deputy](/engineering/what-can-go-wrong-with-an-mcp-server/#04--the-confused-deputy)
  risk stays until those are gone.

Keep the network blocked, and watch the audit logs for the agent's identity, until
the longest token lifetime has passed.

**Step 3: investigate, alongside step 2.** Export the agent's traces and cloud
audit logs now, before retention expires. Correlate by agent, session and user.
Find what triggered it: which document, tool output or prompt. If it was
[injection against a service](/engineering/running-it-in-production/#07--injection-against-a-service),
that post covers the pattern. Quarantine persistent state; don't delete it yet.

**Step 4: clean up (target: two working days).** Remove orphaned grants, the
leftover revoke denies, registry entries and poisoned memory. Commit every
emergency change back to your infrastructure code, confirm a clean plan, then
unfreeze the pipelines. Update the map.

**Step 5: rebuild, don't patch.** Fresh identity, fresh trust rules pinned to
the new subject, same pull request for all of it.

> **When it's only a runaway loop.** An agent stuck in a loop and burning budget
> is a more likely problem than a hijacked one. Slow it down before you kill it:
> lower its rate limit, switch off the tool that's looping, stop the runaway
> sessions. Go to the full runbook if suspicious input started the loop.

## 08 — Practice it

Until someone has run the runbook, you're guessing. Run steps 1 and 2 in a
non-production environment, against a real agent with real federation, and time
it. I'd do that twice a year for an agent that can take irreversible actions and
once a year for the rest.

Expect the first drill to find at least one of these: a trust rule that isn't on
the map, an on-call engineer without permission for a step in one of the clouds,
or a pipeline nobody knew how to pause.

Let the person who'd be on call run it, too. AI can help you write the runbook.
During an outage a person still has to steer, and that's hard in a console
they've never opened.

## Common mistakes

- **Stopping at "revoke sessions".** In AWS the agent can ask for a new one.
  Remove the trust rule too.
- **Fixing a broken trust rule with a wildcard** after the agent was recreated.
  Update the subject, and find out why it was recreated.
- **Making emergency changes by hand while the pipelines still run.** The next
  deploy undoes them.
- **Assuming session isolation covers users.** Two users sharing a session share
  its files.
- **Keeping the map in someone's head.** That person will be on holiday.
- **Adding a cloud just for the agent runtime.** Run the agent where its data
  already is.

## References and further reading

- [An Agent's Credentials Cross Clouds. Its Off Switch Doesn't.](https://artificialcuriositylabs.ai/posts/2026-11-18-agent-identity-across-clouds/): Artificial Curiosity Labs, 18 November 2026. The six-action revocation pattern this post builds on, and the best single read on the subject.
- [Use isolated sessions for agents](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html): AWS AgentCore documentation.
- AWS Bedrock AgentCore Runtime Tear Down, [Part I](https://www.upwind.io/blog/aws-bedrock-agentcore-runtime-tear-down-part-i) and [Part III](https://www.upwind.io/blog/whats-behind-the-curtain-aws-bedrock-agentcore-runtime-tear-down-part-iii): Upwind. The shell and the platform internals are in Part I, the test of the wall between sessions in Part III. The research behind "isolated from other sessions, not from the agent itself".
- [AgentCore in your VPC](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-vpc.html): AWS AgentCore documentation.
- [Hosted agents in Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents): Microsoft Learn.
- [Foundry private networking](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/virtual-networks): Microsoft Learn. The rule about choosing the network at creation is here.
- [Foundry hosted agent isolation with Microsoft Agent Framework](https://devblogs.microsoft.com/agent-framework/foundry-hosted-agent-isolation-with-microsoft-agent-framework/): Microsoft, September 2026.
- [Manage deployed agents](https://docs.cloud.google.com/gemini/platform/scale/runtime/manage-deployed-agents): Google Cloud. The kill switch, and what each softer option leaves running.
- [Handle compromised credentials](https://docs.cloud.google.com/docs/security/compromised-credentials): Google Cloud. Where the 60-minute wait comes from.
- [Multi-tenant agentic AI system architecture](https://docs.cloud.google.com/architecture/multi-tenant-agentic-ai-system): Google Cloud Architecture Center.
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/): identity and privilege abuse, and rogue agents, are the two this post is about.

## Final thoughts

I'd still pick federation over stored keys every time. But it moved the thing I
worry about. It used to be a leaked secret. Now it's a trust rule in a console
nobody has opened for a year.

The fix is mostly paperwork: a table in a README, a few rules about how trust is
written, and a drill. It's dull work, and it only helps if it's done before the
day you need it.

So, how long would it take you to stop one? If you've timed it, I'd like to know
the number, and what surprised you.
[Find me on LinkedIn](https://www.linkedin.com/in/riddam/).
