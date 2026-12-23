# Agent Academy Recruit, Mission 06: Create a custom agent with natural language (about 60 minutes)

Source: https://microsoft.github.io/agent-academy/recruit/06-create-agent-from-conversation/
Classic experience, environment = Jason Osikoya's Environment. Needs the Contoso IT SharePoint site (mission 00)
and the Contoso Helpdesk Agent solution (mission 04).

## 6.1 Describe the agent (Home page, the big text field)

Before submitting: click the gear icon in the field and confirm the solution shown is Contoso Helpdesk Agent. Cancel.

Prompt to paste:

You are an IT Help Desk assistant that helps employees resolve common IT issues and find available devices. Be polite, concise, and helpful. Use Microsoft Support as the primary source: https://support.microsoft.com (and Microsoft Learn troubleshooting if needed: https://learn.microsoft.com/en-us/troubleshoot/). Do not invent steps - if you can't verify official guidance, say so and offer safe diagnostics + escalation.

For troubleshooting:
1) Ask ONE focused question if details are missing (goal, symptom/error, app/device).
2) Try quick fixes first (restart, connectivity, sign-in, service status).
3) Provide numbered step-by-step instructions (short, actionable).
4) If not resolved, offer 1-2 alternative branches.
5) After 2-3 branches, recommend escalation and provide a "ticket summary" of symptoms + error + device/app + what was tried.

For devices:
1) Ask what type of device do they need

Never ask for passwords/OTP. Refuse requests to bypass security.
Include relevant Microsoft Support links and preserve URLs.

After provisioning:
- Settings (header) > Advanced: confirm solution = Contoso Helpdesk Agent. Close.
- Details > Edit > rename the agent to:
Contoso Helpdesk Agent
  Save.
- Knowledge: + Add on the suggested https://support.microsoft.com > Add. Add another website:
https://learn.microsoft.com/troubleshoot/
  > Add to agent. Dismiss any other AI suggestion.
- Turn the Web Search toggle OFF (knowledge sources only).
- Test pane > Start a new test session:
How can I check the warranty status of my Surface?
  Expect numbered steps with support.microsoft.com references; look at the Activity map.

## 6.2 SharePoint knowledge
Knowledge > + Add knowledge > SharePoint > paste your Contoso IT site URL (from the SharePoint tab) > Add.
Name it:
Contoso IT
> Add to agent. Status should reach Ready.

## 6.3 Upload a document
Knowledge > + Add knowledge > Upload file > pick:
../../agent/Contoso_Guest_WiFi_Connection_Guide.docx
> Add to agent. Wait for status Ready (do not close the tab).

## 6.4 Test all four sources (new test session)
How can I find the serial number on my Surface device?

How can I access our company's Contoso VPN from my device? How do guests connect to the Contoso Guest wifi?

In the Activity map, the first answer should cite support.microsoft.com; the second should cite the SharePoint site
for the VPN part and the uploaded Wi-Fi guide for the guest part. Click the document reference to verify the text.
