# Agent Academy Recruit, Mission 08: Adaptive card for device requests (about 45 minutes)

Source: https://microsoft.github.io/agent-academy/recruit/08-add-adaptive-card/
Classic experience, Contoso Helpdesk Agent, same Devices list. Builds on the Available devices topic from mission 07
(it reads the Global.VarDevices variable that topic fills).

Two files to paste from, saved in downloads/:
  downloads/8.1_RequestDevice.json          the placeholder JSON card (step 8.1 part A)
  downloads/8.1_RequestDeviceFormula.txt    the Power Fx version of the same card (step 8.1 part B)

## 8.1 New topic with an Ask with adaptive card node
Topics tab > + Add a topic > From blank.

Name:
Request device

Trigger description:
This topic helps users request a device when they answer yes to the question that asks the user if they would like to request one of these devices.

A. Add the node with the placeholder JSON
1. Add node (+) under the trigger > Ask with adaptive card (it is in the same menu as Send a message and Ask a question).
2. Click the node. The Adaptive Card Node properties pane opens on the right > Edit adaptive card.
3. Optional tour the course suggests: drag a TextBlock and a FactSet onto the card, click Preview to see widths, close
   Preview, click Undo in the designer until both are gone.
4. Click inside the Card payload editor (the JSON box), Cmd+A, Delete, then paste the whole contents of
   downloads/8.1_RequestDevice.json.
   The preview should show "Device selection", a list of five sample devices, a comments box and a Submit Request button.
5. Save > Close (exits the designer) > X on the properties pane.
6. Scroll to the bottom of the node: outputs commentsId and deviceSelectionId appear. Those are the card's input ids.

B. Switch the card from JSON to Formula
1. Click the card inside the node so the properties pane reopens. At the top of the pane there is a "JSON card"
   dropdown (chevron). Open it and pick Formula.
2. Click Expand to enlarge the formula field.
3. Click inside the formula box, Cmd+A, Delete, then paste the whole contents of
   downloads/8.1_RequestDeviceFormula.txt.
   The choices now come from ForAll(Global.VarDevices.value, ...) so the card lists real SharePoint rows (Model as the
   title, ID as the value). The If(IsBlank()) wrappers stop the "Property cannot be null" message in the canvas.
4. Close the formula modal > X on the properties pane > Save (top right).

## 8.2 Instructions: route yes to Request device and no to Goodbye
Overview tab > Instructions > Edit. Directly under the mission 07 line that starts "1. Help find available devices",
add a new line and paste:
2. If the user answers yes to the question of requesting a device, trigger [Request device]. Otherwise if they answer no to the question of requesting a device, trigger [Goodbye].

Then select [Request device] including the brackets, delete it, type /Req and pick the Request device topic.
Select [Goodbye] including the brackets, delete it, type /Goodbye and pick the Goodbye topic.
Both placeholders become chips. Save.

## 8.3 Test
Test > Refresh. Click the Activity map icon in the test pane and turn on "Track between topics".
Send:
I need a laptop
After the list and the "would you like to request one?" question, send:
yes please
Expect the Device selection card with the real laptops as radio choices, a comments box and Submit Request. The activity
map should show Available devices handing off to Request device. Do not submit the card yet; mission 09 wires the submit.
Refresh the test pane when done.

## If the card does not render in the canvas
"Property cannot be null" means Global.VarDevices is empty at design time. That is expected before the Available devices
topic has run in the current test session; the If(IsBlank()) wrappers are there to cover it. Make sure the paste is the
formula file, not the JSON file, and that the dropdown at the top of the pane says Formula.
If the choices come back as "NA", the SharePoint column holding the model name is not called Model. Open the Devices list
settings, find that column's internal name, and replace both occurrences of Model in the formula.
