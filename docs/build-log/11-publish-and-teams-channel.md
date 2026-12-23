# Agent Academy Recruit, Mission 11: Publish your agent (about 30 minutes)

Source: https://microsoft.github.io/agent-academy/recruit/11-publish-your-agent/
Classic experience, Contoso Helpdesk Agent. Nothing to paste in this mission; it is all clicks.
Your header already reads "Published 11/7/2026", so publishing works on your tenant (the course warns that
some trials block it). Everything you built since that publish (trigger, tool, instruction line) is not live
for end users until you publish again.

## 11.1 Publish
1. Overview tab > Publish (top right) > Publish again in the confirmation pop-up.
2. Wait for the "published" notification at the top of the page. You can keep working while it runs.

## 11.2 Add the Teams and Microsoft 365 Copilot channel
1. Channels tab > Teams and Microsoft 365.
2. Add channel. Wait for the success notification in the side panel.
3. See agent in Teams (opens a new tab) > Add > Open. The agent opens as a Teams app; send it
   "I need a laptop" to confirm the published version answers from the Devices list.
   If Teams asks you to sign in, use the tenant admin account, not your Gmail.

## 11.3 Make it available to the whole tenant
1. Close the Teams tab. Back in Copilot Studio the Teams and Microsoft 365 side panel is still open.
2. Edit details: look at the icon, colour, descriptions and Teams settings, then Cancel.
3. Availability options > Show to everyone in my org > Submit for admin approval.
4. You are the admin of this tenant, so approve it yourself:
   https://admin.teams.microsoft.com > Teams apps > Manage apps > search "Contoso Helpdesk Agent" >
   open it > Publish. It can take a few minutes to appear in the list.
5. Back in Copilot Studio, refresh Availability options; it should show the "available in app store" banner.

## Done when
The agent answers in Teams and Availability options shows it as available in the store (or at least
submitted, if the admin centre is slow to list it; the badge does not depend on this step).
