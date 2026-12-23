# Copilot Studio agents: Contoso Helpdesk Agent

An IT help desk agent built in Microsoft Copilot Studio through the Agent Academy Recruit path

## Status

The agent was built and tested in a Microsoft 365 Business Basic tenant with a Copilot Studio trial. This repository holds the design, the code artifacts and the full build log rather than a solution export. Everything in `docs/build-log/` is enough to rebuild the agent in a fresh environment in about a day.

## What it does

Employees talk to the agent in Copilot Studio's chat or in Teams.

- **Troubleshooting**: answers IT questions from four knowledge sources (support.microsoft.com, learn.microsoft.com/troubleshoot, the Contoso IT SharePoint site, an uploaded Wi-Fi guide) with web search off, so every answer cites a source.
- **Find a device**: the *Available devices* topic reads the SharePoint Devices list with a filter built in Power Fx from the device type the user asked for, and returns the matching rows as a table.
- **Request a device**: the *Request device* topic shows an adaptive card whose choices are generated in Power Fx from those rows, then calls an agent flow that looks the item up in SharePoint, emails the manager with a link to the item, and returns the model name for the confirmation message.
- **Autonomous acknowledgement**: a SharePoint *When an item is created* trigger on the Tickets list starts the agent with no user in the chat; generative orchestration picks the *Acknowledge SharePoint ticket* tool and the agent writes and sends the acknowledgement email itself.

```
Employee (chat or Teams)
   |
   v
Contoso Helpdesk Agent  (generative orchestration)
   |-- knowledge: Microsoft Support, Microsoft Learn, Contoso IT site, Wi-Fi guide
   |-- topic: Available devices  --> SharePoint Get items (Power Fx filter) --> Global.VarDevices
   |-- topic: Request device     --> adaptive card (Power Fx over Global.VarDevices)
   |                                 --> agent flow: Get item, Send an email (V2) to manager, return Model
   '-- trigger: new item in Tickets --> tool: Send an email (V2) acknowledgement to the submitter
```

## Three things I would reuse in a bigger agent

1. **Typed topic variables feeding a Power Fx adaptive card.** The *Available devices* topic declares a `VarDeviceType` input and a `VarAvailableDevices` table output, fills a global `VarDevices` from the connector, and the card in the next topic is a formula over `ForAll(Global.VarDevices.value, ...)` with `If(IsBlank(...))` guards so the designer does not fail before the data exists. This is the general "list, pick, act" pattern, and it works for any SharePoint or Dataverse list. See `agent/request-device-card.powerfx`.
2. **Thin topics, flows with a typed contract.** The side effects (look up the item, send the email, return a value) live in an agent flow with three named text inputs and one named output. The topic only maps variables in and reads `ModelValue` out. When the dynamic content picker failed, the flow still worked from plain expressions such as `triggerBody()?['text_1']` and `outputs('Get_Device')?['body/Model']`, which are written down in the build log so the flow can be rebuilt without the picker.
3. **Tool descriptions are the prompt for autonomous runs.** On the ticket trigger the agent first filled To and Subject and then asked a non-existent user for the body. The fix was not code: the tool's Body input description tells the model to compose the email from the trigger payload, the tool description says the agent writes subject and body itself, and one instruction line says there is no user in that conversation. For any trigger-driven agent, every input the model must fill needs a description that says so.

## Repository layout

- `agent/instructions.md`: the agent's instruction text after mission 10, with the topic and tool references marked.
- `agent/request-device-card.json`: the adaptive card as static JSON (placeholder data).
- `agent/request-device-card.powerfx`: the same card as a Power Fx formula over the live SharePoint rows.
- `docs/build-log/`: one file per mission, 03 to 12, in the order they were built, with the exact names, prompts, formulas and expressions used, plus the problems met and how each was fixed.

## Rebuilding it

Follow `docs/build-log/` in order. You need a Microsoft 365 tenant with Exchange Online (for the Outlook connector), a Copilot Studio licence or trial, and a SharePoint site created from the IT help desk template (it ships the Devices and Tickets lists). 

## Cost notes

In production this agent would consume Copilot Credits for every interaction outside the test chat: classic answers 1, generative answers 2, agent actions 5, autonomous trigger runs charged in full. Licensed Microsoft 365 Copilot users on internal channels are covered by their licence; the ticket trigger is not, because no user is present. Details in `docs/build-log/12-licensing-and-badge.md`.

## Author

Jason Osikoya
