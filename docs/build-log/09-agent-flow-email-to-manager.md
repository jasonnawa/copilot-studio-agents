# Agent Academy Recruit, Mission 09: Agent flow that emails the manager (about 30 minutes, allow 45)

Source: https://microsoft.github.io/agent-academy/recruit/09-add-an-agent-flow/
Classic experience, Contoso Helpdesk Agent, Request device topic from mission 08. Adds a Power Automate style
"agent flow" that looks up the chosen device in SharePoint, emails you (standing in for the manager), and returns the
model name to the topic. Then two more nodes in the topic and three test runs.

Copying tip (learned 7 Nov): select a paste value by dragging across the text only, or double-click a single word.
Triple-clicking a line also copies its line break, and single-line fields such as an email Subject accept it silently,
which made the Outlook action fail with a "content was not a valid JSON" error.

## 9.1 Create the agent flow (from inside the topic)
1. Topics > Request device. Click Add node (+) under the Ask with adaptive card node > Add a tool > Basic tools tab >
   New Agent flow. The flow designer opens with a trigger "When an agent calls the flow" and an action
   "Respond to the agent".

2. Click the trigger. Add three inputs with + Add an input, type Text each time:
DeviceSharePointId
User
AdditionalComments
   On AdditionalComments: ... > Make the field optional.

3. Add an action (+) under the trigger. Search:
Get item
   Pick Get item from the SharePoint connector (singular, not Get items).
   ... on the action > Rename:
Get Device
   Site Address: Contoso IT. List Name: Devices.
   Id field: click the lightning bolt (dynamic content), search `id`, pick DeviceSharePointId from the trigger, Add.
   Show all > Limit Columns by View > All Items.

4. Add an action (+) under Get Device. Search:
send an email
   Pick Send an email (V2) from Office 365 Outlook. Sign in with your tenant account if it asks.
   Rename:
Send an email to manager
   To: your own address (the tenant admin account stands in for the manager).
   Subject:
Request type: new device
   Body, paste all seven lines first, then insert the dynamic values:
Hi,

New device requested from 

Manufacturer: 
Model: 
Link to item in SharePoint
Additional comments from :

This is an automated email from Contoso Helpdesk Agent

   Dynamic content to insert (lightning bolt each time):
   - after "requested from " : User (trigger)
   - after "Manufacturer: "  : Manufacturer (Get Device)
   - after "Model: "         : Model (Get Device)
   - "Link to item in SharePoint" becomes a hyperlink: click the </> icon to open the HTML editor, put the cursor
     before the text and paste
<a href="
     then insert Link to item (Get Device) via the lightning bolt, then paste
">
     then move the cursor to after "Link to item in SharePoint" and paste
</a>
     Click </> again to leave the HTML editor.
   - after "Additional comments from " and before the colon: User (trigger)
   - after that colon: lightning bolt > Function tab (fx) > type
if(empty()
     put the cursor inside empty( ), Dynamic content tab, search Additional, pick AdditionalComments; then after the
     closing bracket of empty(...) type
, 'None',
     then Dynamic content again, pick AdditionalComments, and close with ) so the shape is
     if(empty(<AdditionalComments>), 'None', <AdditionalComments>)
     where both <AdditionalComments> tokens were inserted by the picker, never typed. Add.
   Make the last line italic.

5. Scroll up to Respond to the agent. Add an output of type Text, name:
ModelValue
   Value: lightning bolt > search model > Model (Get Device) > Add.

6. Save draft. Then Overview tab > Edit:
   Flow name:
Send device request email
   Description:
This flow starts when an agent manually triggers it and provides device and user details. It retrieves device information from a SharePoint list using the provided device ID. After successfully getting the device details, it sends an email to a manager with the request information, and sends a value back to the agent.
   Save. Designer tab > Publish. Wait for the "published" confirmation.

## 9.2 Add the flow to the topic
Agents (left nav) > Contoso Helpdesk Agent > Topics > Request device.
Add node (+) under the Ask with adaptive card node > Add a tool > Basic tools > Send device request email.
Inputs:
   DeviceSharePointId > Choose a variable (...) > deviceSelectionId
   User               > ... > System tab > User.DisplayName
   Advanced inputs (>) > AdditionalComments > ... > Formula tab > Expand > paste > Insert:
If(IsBlank(Topic.commentsId), "", Topic.commentsId)
Save.

## 9.3 Two more nodes
1. Add node (+) under the flow node > Send a message. Build the message in pieces:
   type
Thanks 
   Insert variable > System tab > User.DisplayName
   type
. Your selected device, 
   Insert variable > Custom tab > search Model > ModelValue
   type
, has been submitted and will be reviewed by your manager.
2. Add node (+) under that > Topic management > Go to another topic > End of Conversation.
Save.

## 9.4 Three tests (Test > Refresh each time; ... > Track between topics once)
A. Comment given:
I need a laptop
yes please
   Pick any laptop on the card, comment:
I need 16GB of RAM please
   Submit Request > Allow. Expect "Thanks Jason Osikoya. Your selected device, <model>, has been submitted..." then
   the End of Conversation questions (Yes, a star rating, No). Check your Outlook inbox for the email; the SharePoint
   link should open the item.
B. No comment: same two messages, pick a different laptop, leave the comment blank, Submit. Email shows None.
C. Decline:
I need a laptop
No
   Expect the Goodbye topic.

## If something misfires
- Flow does not appear under Basic tools in 9.2: it was not published, go back to the flow > Designer > Publish.
- "Manufacturer" or "Model" missing in dynamic content: the Devices list column names differ; pick whatever column
  holds those values.
- No email arrives: check Junk, then open the flow > Overview > run history for the failed step.
- Email connector asks for a licence: the Business Basic trial includes Exchange Online, so sign in with the tenant
  account, not a personal Outlook.com address.

## If the dynamic content picker lists only Parameters (seen 7 Nov)
Use the fx button instead and paste the matching expression. Internal keys stay as created even after a rename.
Trigger inputs (created as Text, Text 1, Text 2):
  DeviceSharePointId   triggerBody()?['text']
  User                 triggerBody()?['text_1']
  AdditionalComments   triggerBody()?['text_2']
Get Device outputs (action renamed from Get item; internal name Get_Device):
  Manufacturer         outputs('Get_Device')?['body/Manufacturer']
  Model                outputs('Get_Device')?['body/Model']
  Link to item         outputs('Get_Device')?['body/{Link}']
Comments-or-None expression for the email body:
  if(empty(triggerBody()?['text_2']), 'None', triggerBody()?['text_2'])
Respond to the agent, ModelValue:
  outputs('Get_Device')?['body/Model']
If a Get Device expression returns blank, the column's internal name differs (for example Asset_x0020_type); run
the flow once with Test, open the Get Device step's output, and copy the exact property name from the JSON.
