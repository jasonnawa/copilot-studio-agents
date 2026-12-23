# Agent Academy Recruit, Mission 10: Event trigger for autonomous behaviour (about 45 minutes)

Source: https://microsoft.github.io/agent-academy/recruit/10-add-event-triggers/
Classic experience, Contoso Helpdesk Agent. A new SharePoint ticket fires the agent with no human in the chat; the agent
reads the ticket details and emails the submitter an acknowledgement through a connector tool.

Copying tip: drag across the text only. Triple-clicking a line copies its line break too.

Prerequisite check first: the Contoso IT site was created from the IT help desk template, which ships a Tickets list
next to Devices. Open the site and confirm Tickets exists with Title, Description and Priority columns. If it is
missing, create a blank list named Tickets with Description (multiple lines of text) and Priority (choice: Low, Normal,
High) and carry on.

## 10.1 Generative orchestration on, then the trigger
1. Settings (top right of the agent) > Orchestration > "Use generative AI orchestration" = Yes. Save if it changed.
2. Overview tab > Triggers section > + Add trigger.
3. Search and pick: When an item is created (SharePoint).
   Trigger name:
New Support Ticket Created in SharePoint
   Wait for the connection check, then Next. If the SharePoint connection shows a warning, pick the repaired one.
4. Parameters:
   Site Address: Contoso IT
   List Name: Tickets
   Limit Columns by view: leave as Select an Item
   Additional instructions to the agent (paste all three paragraphs):
New Support Ticket Created in SharePoint: {Body}

Use the 'Acknowledge SharePoint Ticket' tool to generate the email body automatically and respond.

IMPORTANT: Do not wait for any user input. Work completely autonomously.
5. Create trigger (a cloud flow is created for you) > Close.

## 10.2 Edit the trigger flow so the agent gets the ticket fields
1. Overview > Triggers > "..." on New Support Ticket Created in SharePoint > Edit in Power Automate.
2. Make sure the New designer toggle is on.
3. Click the node "Sends a prompt to the specified copilot for processing".
4. In Body/message: delete the Body token, type / and pick Insert Expression. Paste exactly:
concat('Submitted By Name: ', first(triggerOutputs()?['body/value'])?['Author/DisplayName'], '\nSubmitted By Email: ', first(triggerOutputs()?['body/value'])?['Author/Email'], '\nTitle: ', first(triggerOutputs()?['body/value'])?['Title'], '\nIssue Description: ', first(triggerOutputs()?['body/value'])?['Description'], '\nPriority: ', first(triggerOutputs()?['body/value'])?['Priority/Value'],'\nTicket ID : ', first(triggerOutputs()?['body/value'])?['ID'])
5. Save (toolbar, top right). The course says Publish because its editor opened inside Copilot Studio; yours opened in Power Automate as a cloud flow, which has only Save. The green "Your flow is ready to go" banner confirms it. Then return to Copilot Studio.

## 10.3 Connector tool that sends the acknowledgement
1. Tools tab > + Add a tool > Connector > search "Send an email (V2)" > Office 365 Outlook > wait for the connection
   check > Add and configure.
2. Name:
Acknowledge SharePoint ticket
   Description:
This tool sends an email acknowledgement that a ticket has been received.
3. Inputs > Customize:
   To    > Description:
The email address of the person submitting the SharePoint Ticket
         > Identify as: Email
   Body  > Description:
An acknowledgement that the Ticket was received, and we aim to respond within 3 working days.
4. Save.

## 10.4 Test
1. Overview tab > Test trigger next to New Support Ticket Created in SharePoint. The "Test your trigger" panel opens.
2. New browser tab > Contoso IT > Tickets list > + Add new item:
   Title:
Unable to connect to VPN
   Description:
Unable to connect to corporate WIFI network after recent update
   Priority: Normal
   Save.
3. Back in Copilot Studio, click the Refresh icon in the Test your trigger panel until the event appears (can take a
   few minutes) > Start testing.
4. The Activity map runs. Click Allow on "Connect to continue". Confirm the agent received the payload and called
   Acknowledge SharePoint ticket.
5. Check your inbox: you created the ticket, so the acknowledgement comes to the tenant admin account.
6. Activity tab on the agent shows the full trigger and tool run.

## If it misfires
- Trigger event never appears: open the trigger flow in Power Automate > run history. A failed run on the SharePoint
  step means the connection needs Fix connection again (Connections page, same as mission 09).
- Agent runs but no email: the tool's connection is the Outlook one you repaired; open Tools > the tool > check the
  connection, and look at the Activity tab for the tool's error text.
- Subject blank or odd: the agent writes Subject itself from the ticket; that is expected in this mission.
- Generative orchestration must stay on; the trigger path does not work with classic orchestration.

## If the agent asks "Please provide the body content" instead of sending (seen 7 Nov)
The trigger fired and the tool was chosen, but the agent filled only To and Subject, left Body empty and asked
for it. Nothing is sent until Body has text. Two things to do.

Proof now: in the test chat, type a body and send. The agent will call the tool and the email should land:
Hi Jason, we have received your ticket #1 "Unable to connect to VPN" and aim to respond within 3 working days. Contoso IT Helpdesk

Make it autonomous: Tools tab > Acknowledge SharePoint ticket > Inputs > Body > replace the Description with:
Write the complete email body yourself from the ticket details in the trigger message. Start with "Hi <Submitted By Name>,", confirm that ticket <Ticket ID> "<Title>" was received, say we aim to respond within 3 working days, and sign off as Contoso IT Helpdesk. Never ask anyone for this text.
Tool Description, replace with:
This tool sends an email acknowledgement that a ticket has been received. The agent composes the subject and body itself from the trigger payload.
Overview tab > Instructions > Edit > add this line at the end (then type / over [Acknowledge SharePoint ticket] to make it a chip):
When the New Support Ticket Created in SharePoint trigger fires, write the acknowledgement email body yourself from the payload and send it with [Acknowledge SharePoint ticket]. Never ask for the body text; there is no user in that conversation.
Save. Typing the body into the test chat does NOT work: the ask-the-user path answers "Body is not a valid property"
(the V2 connector's Body sits inside a nested emailMessage object and the slot filler cannot address it). The agent
has to fill Body itself, so the fix is the descriptions and instruction above, not the chat.
Then New test session, then Overview > Test trigger: the earlier event should still be listed, pick it and Start testing
(or create one more ticket and Refresh). The Activity map should show Body filled and no question in the chat.
