# Agent Academy Recruit, Mission 07: Add a topic with a trigger and nodes (about 60 minutes)

Source: https://microsoft.github.io/agent-academy/recruit/07-add-new-topic-with-trigger/
Classic experience, Contoso Helpdesk Agent (the custom agent from mission 06), Devices list on the Contoso IT site.

## 7.1 New topic
Topics tab > + Add a topic > From blank.

Name:
Available devices

Trigger description:
This topic helps users find devices that are available from our SharePoint Devices list. User can ask to see available devices and it will return a list of devices that are available which can include laptops, smartphones, accessories and more.

## 7.2 Inputs and outputs (topic ... menu > Details)
Input tab > Create a new variable
  Leave "How will the agent fill this input?", Variable data type and Display name as they are.
  Variable name (paste):
VarDeviceType
  Identify as:  User's entire response (first option in the picker)
  Description (paste only this line, nothing else):
List of possible values: Laptop, Desktop, Smartphone

Output tab > Create a new variable
  Variable name (paste):
VarAvailableDevices
  Data type:    Table
  Description (paste only this line):
List of available devices by device type
Close the pane.

## 7.3 Nodes
1. Add node (+) under the trigger > Add a tool > Connector tab > search "Get items" > SharePoint Get items > Submit.
   (green tick = your connection; otherwise create one)
2. On the Get items node: ... > Properties.
   Initiation tab > Usage Description:
Retrieves devices from SharePoint list
   Inputs tab > Site Address: Contoso IT; List Name: Devices.
   Filter Query: click ... > Formula tab > Expand > paste > Insert:
Concatenate("Status eq 'Available' and AssetType eq '", Topic.VarDeviceType, "'")
   Limit Columns by View: All items.
   Outputs tab > click the GetItems variable > rename to:
VarDevices
   Usage: Global. Close.
3. Add node (+) > Variable management > Set a variable value.
   Set variable: pick VarAvailableDevices (the topic output).
   To value: ... > Formula tab > Expand > paste > Insert:
Global.VarDevices.value
4. Overview tab > Instructions > Edit. Delete these two lines:
For devices:
1) Ask what type of device do they need
   In their place paste:
1. Help find available devices and give full details using [Available devices]. Always extract the VarDeviceType from the inputs. After giving device details, ask the user if they want to request a device from the list of available devices.
   Then select the text [Available devices] including the brackets, type / and pick the Available devices topic
   from the list, so it becomes a topic chip. Save.
5. Test > Refresh, send:
I need a laptop
   Click Allow on the connection prompt. Expect a bulleted list of laptops whose Status is Available.
6. Optional tour: ... (top right) > Manage Connection > "1 tool" in the Used By column shows the usage description.

## If Get items returns nothing or errors
The filter uses the column INTERNAL names Status and AssetType. Open the Devices list > settings gear > List settings >
click the Asset type column; the end of the browser URL (Field=...) is the internal name. If it reads Asset_x0020_type,
use that in the formula instead of AssetType. Same check for Status. Values must match exactly: Available, Laptop.
