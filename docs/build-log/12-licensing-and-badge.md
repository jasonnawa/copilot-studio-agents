# Agent Academy Recruit, Mission 12: Understanding licensing (about 15 minutes, reading only)

Source: https://microsoft.github.io/agent-academy/recruit/12-understanding-licensing/
No lab, nothing to click or paste. Read the page once, then check yourself against the list below.
This is the mission most likely to come up in a co-op interview question ("what does it cost to run an agent?").

## What to remember
- Copilot Credits are the meter. Every real interaction outside the embedded test chat consumes them:
  topic runs, tool calls, grounding, flows. (Until Sept 2025 the unit was "messages"; same quantities.)
- Three ways to buy credits:
  1. Pay-as-you-go through an Azure subscription: $0.01 per credit, no commitment, needs a billing policy.
  2. Capacity pack: 25,000 credits for $200 a month, pooled at tenant level, unused credits do not roll over.
     Microsoft recommends pay-as-you-go as a backstop so agents keep running when a pack runs dry.
  3. Pre-purchase plan: one-year prepaid Copilot Credit Commit Units, $1 each = 100 credits, tiered discounts,
     expire at the end of the year, usable across Copilot Studio, Dynamics 365 agents and Copilot Chat.
- Two licences for people: a tenant licence (pack or pay-as-you-go) turns Copilot Studio on; a free
  Copilot Studio User License goes to every maker. Pre-purchase customers use the Copilot Studio Author
  setting with an Entra security group instead.
- Microsoft 365 Copilot ($30 per user per month) covers agent use at no extra charge ONLY when the person
  chatting is licensed, authenticated, and on an internal channel (Teams, SharePoint, Copilot Chat).
  Unlicensed users, external channels (website, app), and autonomous triggers all burn credits.
  Your mission 10 trigger is the autonomous case: it would cost credits in production.
- Rates per feature: classic answer 1, generative answer 2, agent action 5, tenant graph grounding 10,
  agent flow actions 13 per 100, AI tools 1 / 15 / 100 per 10 responses (basic / standard / premium
  reasoning), content processing 8 per page. One prompt can hit several lines (e.g. 10 + 2 = 12).
  Reasoning models bill the feature rate plus the premium AI tools rate.
- Overage: enforced at 125% of prepaid capacity; custom agents are disabled until capacity is added.
  Admin gets an email and a Power Platform admin centre notice.
- Planning: run the Agent Usage Estimator before and after building; disable unused tools (they still
  cost); pack + pay-as-you-go together; monitor in Power Platform admin centre > Billing > Licenses.

## Quick self-check (answer in your head)
1. A licensed colleague asks the Contoso Helpdesk Agent for a laptop in Teams. Credits consumed? (No.)
2. The same agent on a public website answers a visitor with a generative answer. (Yes, 2 credits.)
3. The SharePoint ticket trigger fires at 2 am. (Yes, autonomous, credits for the tool call and answer.)
4. Tenant hits 125% of its pack with no pay-as-you-go. (Agents disabled until capacity is added.)

## Then: the badge (about 5 minutes)
Source: https://microsoft.github.io/agent-academy/recruit/course-completion-badges-recruit/
1. Star the Agent Academy repo on GitHub (github.com/microsoft/agent-academy) while signed in as jasonnawa. Required.
2. Badge validation form: https://aka.ms/agent-academy-recruit/form. It asks questions about the Recruit path
   (mission 12 is fresh, so do it right after reading) and for the email the badge goes to.
   Use the address you want on LinkedIn, not the tenant one.
3. Create or sign in to a Global AI Community account at https://globalai.community/auth/login with the SAME
   email you put on the form. Mismatched emails mean no badge.
4. When the badge email arrives, add it to LinkedIn (Licenses and certifications) and note the date in the plan doc.
