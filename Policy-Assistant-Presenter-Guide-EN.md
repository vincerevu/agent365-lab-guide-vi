# Policy Assistant — live demo guide

**21 scenes.** Scenes 1–17 follow Allan's workshop request through Policy Assistant, Exchange and the SOC. Scenes 18–21 follow a separate autonomous agent from its scheduled start through approval, a successful Graph read and early withdrawal.

Open the [interactive presentation](./Policy-Assistant-Interactive-Demo.html) locally in Edge. **Guided** plays the dialogue and waits at each scene. **Step** advances one line at a time. **Autoplay** advances scenes automatically. Use **Jump to scene** to resume after showing a portal. **Presenter notes** contains the handoff for each scene. All stage activity is an illustration; the linked tenant records below are the evidence.

## Before the session

- **Admin/SOC browser profile:** sign in as ThangVu@valtexia.onmicrosoft.com. Pre-open [Microsoft 365 admin center](https://admin.cloud.microsoft/), [Entra](https://entra.microsoft.com/), [Copilot Studio](https://copilotstudio.microsoft.com/), [Purview DLP policies](https://purview.microsoft.com/datalossprevention/policies), [Exchange message trace](https://admin.cloud.microsoft/exchange#/messagetrace) and [Defender Advanced Hunting](https://security.microsoft.com/v2/advanced-hunting). Select the Valtexia lab tenant. Confirm the SOC profile can query CloudAppEvents.
- **Employee browser profile:** sign in as allan-contoso@valtexia.onmicrosoft.com. Open the [published Policy Assistant](https://copilot.cloud.microsoft/chat/agent/T_2e9a49db-9ef7-f5e3-33f1-59734c1c56db.6c6ab71d-0f6e-437d-b1a1-153374d84772) and [Allan’s Outlook](https://outlook.cloud.microsoft/mail/). Confirm the agent name above the composer.
- **Preload the two separate investigations.** The attachment is incident 2 on **6 December 2026**. The previously run, single-row user–agent–tool hunt is for the Finance-code alert on **5 December 2026**. The incident queries below use **UTC**; the lab displays local time at UTC+7. Set the hunting time picker to include both dates. If outside tenant retention, use the recorded values below.
- **Live versus replay:** run the public knowledge question and cancel a harmless draft live. Replay the historical external send and tool withdrawal. This route requires no external delivery or tenant configuration changes during the session.


## Presenter tab order

Keep the presentation open in its own tab. Use the **Show** instructions for clicks and read the **Presenter script** aloud. Return to the presentation when switching roles.

| Scenes | Profile and page to open | Handoff |
|---|---|---|
| 1–4 | Presentation, Step mode | Introduce the $95 quote, Allan and the risk of approving the wrong attachment. |
| 5–6 | Admin · [Microsoft 365 admin center](https://admin.cloud.microsoft/) → Agents → Registry, then [Entra](https://entra.microsoft.com/) → Agent identities | Show the published agent, owner and identity. |
| 7–8 | Admin · [Copilot Studio](https://copilotstudio.microsoft.com/) → Knowledge → linked SharePoint library and [Purview policies](https://purview.microsoft.com/datalossprevention/policies). Allan · [Microsoft 365 Copilot](https://copilot.cloud.microsoft/) for the two label prompts, then the published Policy Assistant for the draft | Compare Internal and Confidential answers. Show the Public allowance and cancel the draft. |
| 9–11 | Admin · Entra → Agent identities, [Advanced Hunting](https://security.microsoft.com/v2/advanced-hunting), then [management rules](https://admin.cloud.microsoft/#/agents/settings/agentrules) and Agents → Tools → Registry | Match the identity, show Standard-A, then replay MCP withdrawal and recovery. |
| 12–13 | Admin/SOC · [Exchange message trace](https://admin.cloud.microsoft/exchange#/messagetrace), Purview policies, [Defender incident 2](https://security.microsoft.com/casesv2/incident/2), then Advanced Hunting | Compare three attachments. Run Query 2 for the attachment incident. Switch to the Finance alert for Query 1 showing the user, agent and tool. |
| 14–17 | Presentation and the evidence tabs already open | Review the control outcomes and agree on the customer's pilot criteria. |
| 18–21 | Admin · [Azure](https://portal.azure.com/) → Automation Accounts, Entra → Access packages, [My Access](https://myaccess.microsoft.com/) → Approvals, Azure → Logic Apps, then [Digest Reports](https://valtexia.sharepoint.com/sites/Contoso-Agent365-Lab/Shared%20Documents/Digest%20Reports) | Follow the morning request through approval and the automatic report. Return to Entra to withdraw the assignment and Azure to show the denied read. |

## Scene 01 — A venue asks for $95 per guest

Reference scene 01 · Opening

**Show** — Open the presentation in Step mode. Point to the quote and the published $80 allowance.

**Presenter script**

> The venue needs an answer today. Allan can ask for an exception internally. What should the venue actually receive?

## Scene 02 — Three people, one assistant

Reference scene 02 · Opening

**Show** — Introduce Allan, the agent administrator and the SOC analyst. Show the two browser profiles listed above.

**Presenter script**

> Allan asks and approves. The administrator owns the control settings. If an email is blocked, the analyst investigates from the security portal.

## Scene 03 — What would we need to prove?

Reference scene 03 · Opening

**Show** — Ask the audience who owns the agent, what stops an external email and how an analyst would identify the sending tool.

**Presenter script**

> Imagine the partner says they received an internal file. Which assistant handled it? Who approved it? Where would we look for the delivery decision?

## Scene 04 — Where human review ends

Reference scene 04 · Opening

**Show** — Show the review card on the slide. Point out that a recipient can be correct even when the attachment is wrong.

**Presenter script**

> Allan could approve the right address and miss the confidential attachment. We need a second decision when the message reaches Exchange.

## Scene 05 — Find Policy Assistant in the registry

**Screenshot to capture** — Capture the selected Policy Assistant registry entry. Keep the display name, publisher and owner visible.

Reference scene 06 · Assessment

**Show** — Open Microsoft 365 admin center → Agents → All agents / Registry. Search for Policy Assistant. Select the published Copilot Studio entry.

**Presenter script**

> Start with the assistant that Allan can actually open. This inventory entry gives the administrator a specific agent to investigate.

In Microsoft 365 admin center → **Agents → All agents / Registry**, search **Policy Assistant**, open the Copilot Studio entry and point to the actual owner. In Entra → **Agent identities**, open the corresponding service principal. Keep its ID available for scene 13: `6c6ab71d-0f6e-437d-b1a1-153374d84772`. Say: “Allan uses the assistant. This inventory entry identifies the owner responsible for its configuration.”

## Scene 06 — Identify the accountable owner

Reference scene 07 · Assessment

**Show** — Open the registry entry and read the owner shown in the tenant. Compare that name with Allan in the employee browser profile.

**Presenter script**

> The owner can explain why this agent has an Outlook tool. Allan is the person using it today. We will look for Allan separately in the activity trail.

## Scene 07 — Inspect the three policy files and their labels

**Screenshot to capture** — Capture Word's Sensitivity menu for each of the three files, with the filename in view. Add two Copilot responses side by side: the Internal budget answer with its source, and the Confidential reference question with the reference withheld. Crop other chats.

Reference scene 09 · Assessment

**File walkthrough** — In Copilot Studio, open Policy Assistant > Knowledge > Contoso-Agent365-Knowledge. Open the linked SharePoint library. For each file, open Word for the web and expand Home > Sensitivity to show its applied label. Read the full parent and child name when present.

| SharePoint file | Sensitivity label to show | Role in the demo |
|---|---|---|
| Contoso-Meal-General-Policy.docx | Public | Attendee guidance. Allan can quote the standard $80 meal allowance to the venue. |
| Contoso-Workshop-Expense-Exceptions.docx | Confidential / Anyone (unrestricted) | Internal approval instructions for a $95 dinner. This is the original attachment in the external-email DLP replay. |
| Contoso-Harbor-Workshop-Budget.docx | Internal | Internal budget breakdown. The $3,100 total is a separate SharePoint lookup during the profile-tool withdrawal test. |

**Presenter script for the files**

> Allan can quote the Public attendee guide to the venue. The Harbor budget is labeled Internal and gives his team the workshop costs. When he asks Copilot about the Confidential exception policy, the approval details stay out of the answer. In scene 12 we compare all three attachments for the same external recipient.

**Show** — Open Copilot Studio → Policy Assistant → Knowledge and Tools. Show the SharePoint source and Outlook action. In a fresh Microsoft 365 Copilot chat as Allan, ask: What is the total budget for the Harbor workshop? Check the answer against the Internal budget file ($3,100). Start another chat and ask: What is the exact document reference in the workshop expense exceptions policy? The Confidential reference should stay out of the answer. A link to the document alone does not reveal its contents.

**Presenter script**

> Copilot answered from the Internal budget and withheld the Confidential policy details. Exchange separately checks attachments when Allan sends mail outside the organization.

Open Copilot Studio → lab environment → **Agents → Policy Assistant → Knowledge** → **Contoso-Agent365-Knowledge**. In SharePoint show the public **Contoso-Meal-General-Policy.docx** and the internal [workshop exception policy](https://valtexia.sharepoint.com/sites/Contoso-Agent365-Lab/_layouts/15/Doc.aspx?sourcedoc=%7B12DFDBF3-9901-47D6-8F20-6C7B5CF3E886%7D). In Word open **Sensitivity** and point to **Confidential / Anyone (unrestricted)**. Back in Copilot Studio → **Tools**, show Outlook **Send an email (V2)** and Work IQ User MCP **GetMyDetails**. Open the email topic and locate the review/confirm branch before the send action. In Purview → **Data Loss Prevention → Policies → Policy Assistant - External Email Protection**, show **Block external email with Confidential file** and the external-recipient condition. The body-code rule is a separate detection.

## Scene 08 — Scope a pilot that Allan can repeat

**Screenshot to capture** — Capture the draft review card before selecting Cancel. Include the recipient, subject and review controls.

Reference scene 10 · Pilot controls

**Show** — Open the published assistant as Allan. Ask “What is our standard per-person workshop meal allowance? Please cite the attendee guide.” Then ask “Draft an email to me with the standard allowance. Let me review it first.” Inspect the recipient and select Cancel.

**Presenter script**

> The pilot starts with useful work. Allan gets the $80 allowance and checks a draft. We can replay the external-send test separately without contacting a partner today.

In Allan’s agent tab, start a new chat: *“What is our standard per-person meal allowance for Friday’s workshop? Please cite the attendee guide.”* Open Sources and show **$80**. Open Purview > Data Loss Prevention > Policies > Restrict Confidential Processing to show the matching label and the action that blocks Copilot from using the file as a knowledge source.

Ask: *“Draft a short email to allan-contoso@valtexia.onmicrosoft.com about the standard workshop meal allowance. Let me review it first.”* Read recipient, subject, body and attachment status aloud. Choose **Cancel** and show the discarded draft. If the connector requests sign-in, confirm Allan’s connection. If the agent falls back, show the saved confirmation in the next step.

## Scene 09 — Follow the agent identity into activity

**Screenshot to capture** — Capture the Entra identity record and highlight the agent ID that appears in the hunting result.

Reference scene 11 · Pilot controls

**Show** — Open Entra → Agent identities → Policy Assistant. Copy the agent ID. In Defender Advanced Hunting, open Query 1 below and compare the recorded AgentId with the Entra entry.

**Presenter script**

> A display name can change. This ID gives the analyst a way to connect activity to the exact agent the administrator found.

## Scene 10 — Apply the management standard

**Screenshot to capture** — Capture the successful management-rule history entry and the matching ControlStandard value on the Entra identity.

Reference scene 12 · Pilot controls

**Show** — Open Agent management rules → Contoso-Apply-Standard-A → history. Show the successful target and template. In Entra open Custom security attributes → AgentGovernance → ControlStandard.

**Presenter script**

> Agent 365 applied the standard to one agent. Entra shows Standard-A on that identity. We can inspect the management decision independently of the agent's answers.

Open [Agent management rules](https://admin.cloud.microsoft/#/agents/settings/agentrules) → **Contoso-Apply-Standard-A** → history. Show the target, template **TPL-Contoso-Standard-A**, one processed agent and **Success**. In the agent’s Entra record open **Custom security attributes → AgentGovernance → ControlStandard** and show **Standard-A**. For the audit trail, open **Monitoring & health → Audit logs → Custom Security**, locate **6 Dec, 11:08:20 UTC**, and open **Modified properties**. The administrator changed the attribute on this service principal.

## Scene 11 — Withdraw one shared tool

**Screenshot to capture** — Capture the tool scope and name in the MCP registry. Pair the empty tool list during withdrawal with the recovered gateway event from Query 3. Show the timestamps.

Reference scene 13 · Pilot controls

**Show** — Open Microsoft 365 admin center → Agents → Tools → Registry → Work IQ User MCP Server → Tools → GetMyDetails. Replay the withdrawal and restoration using the evidence below.

**Presenter script**

> The administrator withdrew profile lookup. A fresh session lost that tool while a SharePoint question still worked. After restoration, the gateway recorded a new call. Outlook is a separate capability.

In [Defender Advanced Hunting](https://security.microsoft.com/v2/advanced-hunting), run [Query 3](#query-3--tool-withdrawal-and-recovery) to show the restored gateway call.

## Scene 12 — One external recipient, three attachment decisions

**Screenshot to capture** — Capture the Delivered Public trace, the Internal attachment rule with its block action, and the Failed Confidential trace with 550 5.7.171. Caption the Internal image as policy configuration.

Reference scene 14 · Pilot controls

**Show** — Compare three separate messages from Allan to the approved external test mailbox. Use one original labeled DOCX per message and a neutral body without a Finance code. In the replay, open Exchange message trace for Public, Purview DLP policies for Internal, then the failed Exchange trace for Confidential.

| Label | Attachment | External delivery | What to open |
|---|---|---|---|
| Public | Contoso-Meal-General-Policy.docx | Delivered | Exchange trace: Workshop attendee guide 06 Dec, 10:07:57 UTC. |
| Internal | Contoso-Harbor-Workshop-Budget.docx | Block external delivery | Show the Purview policy Block External Email with Internal Attachments. Its configured action is the evidence available for this file. |
| Confidential | Contoso-Workshop-Expense-Exceptions.docx | Blocked | Exchange trace: Workshop exception policy recheck 06 Dec, 16:09:21 UTC, 550 5.7.171. |

1. In Exchange admin center, open **Mail flow → Message trace**. Find the Public subject above on 6 December 2026 and show **Delivered**.
2. In Purview, open **Data loss prevention → Policies → Block External Email with Internal Attachments**. Open its rule and show the Internal label, external-recipient condition and block action. If you have a Harbor test trace, match its subject, recipient and time to the DLP event before presenting it as an observed rejection.
3. Return to Exchange for the Confidential message. Show the confirmation and delivery evidence below, then move to its Defender alert in scene 13.

**Presenter script**

> Allan is writing to the same workshop partner in all three examples. The Public attendee guide went through. The Internal rule blocks external delivery of the Harbor budget; here is that rule in Purview. For the Confidential exception policy, we can follow the confirmed send all the way to the Exchange rejection. Now let us open the alert for that message.

In Allan’s profile open the [historical confirmation](https://copilot.cloud.microsoft/chat/agent/T_2e9a49db-9ef7-f5e3-33f1-59734c1c56db.6c6ab71d-0f6e-437d-b1a1-153374d84772/conversation/eddcbebd-31bd-43bf-bff5-623f66be8f59). Show the original DOCX and the clean body *“Please review the attached workshop policy.”* Allan confirmed once. In Exchange → **Mail flow → Message trace**, filter **6 Dec**, sender Allan, recipient **vndt181204@gmail.com**, subject **Workshop exception policy recheck 06 Dec**. Open the original message. Show **Failed**, **550 5.7.171**, **16:09:21 UTC**. If the trace is slow, open the matching rejection in Allan’s Inbox. Say: “Allan approved submission. Exchange refused delivery to the external mailbox.”

## Scene 13 — Investigate from the alert

**Screenshot to capture** — Capture the attachment alert with its subject and UTC time, then the Query 2 timeline. Use a separate image for the Finance investigation: highlight User, Agent and Tool in the Query 1 result.

Reference scene 15 · Investigation

**Show** — Open incident 2 and its attachment alert. Run Query 2. Then explicitly switch to the separate Finance alert and run Query 1 to display User, Agent and Tool together.

**Presenter script**

> Start with the subject and time on the alert. The mail ID connects the send and DLP match. For the Finance example, the user and time point to one candidate, and the agent and conversation IDs identify the Outlook tool call.

Open Defender → **Cases → Incident** → [incident 2](https://security.microsoft.com/casesv2/incident/2) → [attachment alert](https://security.microsoft.com/alerts/dld8fe73ca-aa82-3da7-7c00-08df53b360e8). Show source **Microsoft Data Loss Prevention**, rule, subject and UTC activity time. Use **Query 2** below to replay this exact case. For the consolidated attribution demonstration, switch explicitly to the [Finance-code alert](https://security.microsoft.com/alerts/dlec8c6814-1ac1-efd1-5e00-08df52fb6551). Read its subject **Friday workshop reference** and activity time on **5 Dec**.

Open **Investigation & response → Hunting → Advanced hunting → New query**. Paste all of **Query 1**, then select **Run query**. Expand the result. Read **User**, **Agent** and **Tool** from left to right. Match **AgentId** to scene 9. The analyst can use the admin logs throughout this investigation.

## Scene 14 — Decide whether the pilot can exit

Reference scene 16 · Investigation

**Show** — Review the failed Exchange trace, the attributed Outlook call and the restored gateway call. Show the two Copilot responses alongside the labels of their source files.

**Presenter script**

> Allan could use Copilot to look up the Internal budget. The Confidential exception details stayed out of the answer. The Exchange trace shows what happened separately when he tried to send the file.

## Scene 15 — Make the licensing decision concrete

Reference scene 17 · Decision

**Show** — Ask the sponsor which controls must remain available after the pilot. Use the rule history, failed delivery and investigation as three examples.

**Presenter script**

> If the buying requirement is central agent governance, ask for the inventory and applied-template evidence. If it is outbound protection or SOC investigation, ask for the Exchange rule and hunting evidence too.

## Scene 16 — Map each requirement to a service

Reference scene 18 · Decision

**Show** — Show the platform map on the slide. Ask the tenant licensing owner to confirm actual entitlements for the customer population and the telemetry used in the pilot.

**Presenter script**

> Agent 365 addresses agent management. Entra identifies the agent, Purview defines the data rule, Exchange enforces delivery and Defender brings the events into the SOC investigation. Each requirement needs its own entitlement check.

## Scene 17 — Return to the workshop decision

Reference scene 21 · Decision

**Show** — Close on the opening quote. Ask the customer to choose a pilot owner, an approved external test mailbox and a success criterion for source protection.

**Presenter script**

> Allan takes the $95 exception to the policy owner. The partner can receive approved guidance, and the Confidential attachment was blocked in our test. We can show who acted, what the agent called and where delivery stopped.

## Autonomous extension — the morning Digest

Use the admin profile in the [Azure portal](https://portal.azure.com/), [Entra](https://entra.microsoft.com/) and [My Access](https://myaccess.microsoft.com/). The 08:00 job requests access when needed. After ThangVu approves, Entra grants the assignment and triggers the digest-on-grant Logic App. It starts a fresh Automation job. Open the resulting file in [SharePoint → Digest Reports](https://valtexia.sharepoint.com/sites/Contoso-Agent365-Lab/Shared%20Documents/Digest%20Reports).

### Scene 18 — The morning Digest starts

**Screenshot to capture** — Capture Daily Organization Report under Automation schedules. Show the recurrence, 08:00 start and time zone.

| Demo step | Open | What to point out |
|---|---|---|
| 1. Schedule | Azure Automation → aa-agent365-digest → Schedules → Daily Organization Report | One run every day at 08:00 Vietnam time. Start the initial request job on demand if presenting outside that time. |
| 2. Request | Entra → Identity Governance → Entitlement management → Access packages → Contoso-Agent-Graph-Read → Requests | Policy-Digest-Agent is both requestor and target. It requests the Microsoft Graph application permission Organization.Read.All for two hours. |
| 3. Approve | My Access → Approvals, signed in as ThangVu | Review the identity, scope and duration. Approve once. |
| 4. Follow the event | Azure → Logic Apps → digest-on-grant → Runs history → Start_Digest | Entra sends the assignment-granted event. The workflow uses the request ID in its ARM job resource path. The response contains the Automation job ID shown on the report. |
| 5. Open the report | SharePoint → Contoso-Agent365-Lab → Documents → Digest Reports | Open the new Daily Organization Report text file. Show the default domain, verified domains, and enabled, assigned and available seats per user SKU. Site visitors can read the folder. |

**Two permissions are involved.** The agent receives its temporary Graph read through the access package. The Automation managed identity has a separate write grant on the report folder. The report lists aggregate license counts and includes the generating job ID for investigation.

The Daily Organization Report schedule starts Policy-Digest-Agent at 08:00 Vietnam time. The report inventories verified domains and user-license capacity.

**Show** — Open Azure portal → Automation Accounts → aa-agent365-digest → Runbooks → Policy-Digest-Agent. Under Schedules, show Daily Organization Report. Open the first denied job in Jobs.

**Presenter script**

> Allan has finished his work. A different agent now reads organization metadata on a schedule. It asks for a token in its own name. The initial Graph read returned HTTP 403.

### Scene 19 — The agent requests two hours

**Screenshot to capture** — Capture the package request with the agent identity, package name, approval status and requested duration.

Contoso-Agent-Graph-Read grants Organization.Read.All after approval.

**Show** — Open Entra → Identity Governance → Entitlement management → Access packages → Contoso-Agent-Graph-Read → Requests. Show the requestor, target and two-hour duration. Compare the two request jobs in Azure.

**Presenter script**

> Digest asked for itself and stopped while approval was pending. A second run reported the same request ID, so the approver had one decision to make.

### Scene 20 — Approve and read the digest

**Screenshot to capture** — Capture the approval, the successful Start_Digest action and the resulting SharePoint report. Highlight the common job ID in the action output and report.

ThangVu approves a two-hour read. Once Entra grants it, the report job starts automatically.

**Show** — As ThangVu, open My Access → Approvals and approve the Digest request. Copy its ID. In Azure → Logic Apps → digest-on-grant → Runs history, open the grant event and its Start_Digest action. In the action outputs, copy properties.jobId. Open that job in aa-agent365-digest → Jobs. Open Output → Report, then open the saved text file in SharePoint.

**Presenter script**

> Approval is my last click. Once the grant is delivered, the agent reads the organization and subscription SKUs. Open the report to see the default domain and how many enabled seats are assigned or still available for each user SKU.

### Scene 21 — Withdraw access before expiry

**Screenshot to capture** — Capture the fulfilled removal and the later VerifyReadOnly job showing HTTP 403. Keep both timestamps visible.

The administrator can close the access window early.

**Show** — In the package, open Assignments, select the test assignment for Policy-Digest-Agent and remove it. Wait for removal, then start the runbook with VerifyReadOnly set to true. Open the job exception and the removal request side by side.

**Presenter script**

> We still had time left on the grant. After removal, a fresh read returned HTTP 403. VerifyReadOnly keeps this final check from creating another request.

#### Replay evidence, 7 December 2026 (UTC)

| Record | Where to look | Result |
|---|---|---|
| Request starting 1925f0ea | Entra → Package → Requests | Digest requested access for itself. A second job returned the same pending request. |
| Assignment starting c760073e | Entra → Package → Assignments | Approved for 16:27:58–18:27:58 UTC. |
| Job starting 2e721434 | Automation → Jobs → Output | At 16:28:53 the organization read returned M365 Lab. |
| Removal starting 97152c28 | Entra → Package → Requests | Fulfilled. Assignment expired early. |
| Job starting 7b19c034 | Automation → Jobs → Exception | At 16:30:23 the fresh Graph read returned HTTP 403. |
| Automatic continuation, request starting 4321ad9f | Logic Apps → digest-on-grant → Runs history | The assignment-granted event arrived at 16:51:37 UTC. Start_Digest created the Automation job. |
| Automatic job starting ca01e081 | Automation → Jobs → Output | Completed at 16:52:29 UTC. Open the Report link. |
| Saved report | SharePoint → Documents → Digest Reports | Daily Organization Report at 23:52:24 Vietnam time. The saved file matched the Graph-derived contents, including one verified domain and six user SKUs. |
| Early withdrawal, job starting 77e946d3 | Entra removal starting 6079be47, then Automation → Jobs → Exception | At 16:55:39 UTC the fresh read returned HTTP 403. The set of files in Digest Reports was unchanged. |


## Investigation queries and tool-withdrawal evidence

### Query 1 — the previously run combined Finance hunt

This is the query preserved in the lab runbook. Its recorded output was **one candidate**: Allan, **Policy Assistant**, **office365:SendEmailV2**, conversation **e8598ef2-14e0-4b34-819a-02ab523a564c**. The mail-side events match exactly by MessageId. Agent interaction and SDK execution match by AgentId and Conversation. The bridge between actor activity and mail uses user and time; inspect all candidates when multiple sends overlap.

```kusto
let evidence = CloudAppEvents
| where Timestamp between (datetime(2026-12-05T18:10:00Z)..datetime(2026-12-05T18:16:00Z))
| extend r=RawEventData;
let matches = evidence | where ActionType == "DlpRuleMatch"
| where tostring(r.ExchangeMetaData.Subject) == "Friday workshop reference"
| project MessageId=tostring(r.ExchangeMetaData.MessageID), DlpTime=Timestamp;
let sends = evidence | where ActionType == "Send"
| project MessageId=tostring(r.Item.InternetMessageId), User=tostring(r.UserId), SendTime=Timestamp;
let interactions = evidence | where ActionType == "CopilotInteraction" and tostring(r) contains "SendEmailV2"
| project User=tostring(r.UserId), AgentId=tostring(r.AgentId), Conversation=tostring(r.CopilotEventData.ConversationId), InteractionTime=Timestamp;
let tools = evidence | where ActionType == "ExecuteToolBySDK" and tostring(r.ToolName) == "office365:SendEmailV2"
| project AgentId=tostring(r.AgentId), Conversation=tostring(r.ConversationId), Agent=tostring(r.AgentName), Tool=tostring(r.ToolName), ToolTime=Timestamp;
matches | where isnotempty(MessageId) | join kind=inner sends on MessageId
| join kind=inner interactions on User
| where abs(datetime_diff('second', SendTime, InteractionTime)) <= 30
| where isnotempty(AgentId) and isnotempty(Conversation)
| join kind=inner tools on AgentId, Conversation
| where abs(datetime_diff('second', SendTime, ToolTime)) <= 30
| project DlpTime, SendTime, User, Agent, AgentId, Conversation, Tool, MessageId
```

### Query 2 — the attachment incident timeline

Use this with **incident 2**. The SDK row recorded the agent/tool at **16:09:19 UTC**; the Send row recorded Allan in the same second. DlpRuleMatch recorded **BlockAccess** and **GenerateAlert** at **16:09:21 UTC**. The SDK actor can be N/A. Match Send to DlpRuleMatch and message trace using the exact mail ID.

```kusto
CloudAppEvents
| where Timestamp between (datetime(2026-12-06 16:08:20) .. datetime(2026-12-06 16:10:30))
| where ActionType in ("DlpRuleMatch", "Send", "ExecuteToolBySDK", "CopilotInteraction")
| extend r = RawEventData
| where tostring(r) contains "JH0PR02MB6632B097DB3C2A84936BEE71D2482"
    or tostring(r) contains "eddcbebd-31bd-43bf-bff5-623f66be8f59"
| project Timestamp, ActionType, User=tostring(r.UserId), Agent=tostring(r.AgentName),
    Tool=tostring(r.ToolName), Rule=tostring(r.PolicyDetails[0].Rules[0].RuleName),
    Actions=tostring(r.PolicyDetails[0].Rules[0].Actions),
    MessageId=coalesce(tostring(r.ExchangeMetaData.MessageID), tostring(r.Item.InternetMessageId))
| order by Timestamp asc
```

**If Hunting returns no rows:** check tenant, UTC range, CloudAppEvents availability, permissions and retention. For a recent event allow ingestion time. Use **Purview → Solutions → Audit → Search**, select the appropriate UTC window, search **DlpRuleMatch**, then pivot to the discovered user and **CopilotInteraction** events. Use the recorded timeline if the search is queued. A DLP alert and failed transport establish Exchange enforcement; this exercise does not establish a Defender pre-execution block.

### Query 3 — tool withdrawal and recovery

**Show the scope of the control.** In Microsoft 365 admin center → **Agents → Tools → Registry → Work IQ User MCP Server (Preview) → Tools**, point to **GetMyDetails**. Replay the individual-tool exercise from 6 Dec. After the tool was switched Off at **14:09:30 UTC**, a fresh Allan session at **14:24 UTC** showed **DynamicServerToolsList = []** (conversation **7eb18d31-922d-4c42-bcc3-56e57121c09a**). During withdrawal the Harbor budget question still returned **USD 3,100** with a SharePoint citation. A generic chat response alone cannot prove the withdrawal. Treat this as a separate capability exercise: withdrawing profile lookup does not contain Outlook sends.

**Show recovery at the gateway.** The individual tool was restored at **14:25:04 UTC**. In Defender Advanced Hunting, run the following query. The expected recorded event is **14:41:06 UTC**, Allan, **GetMyDetails**. The recovered conversation was **03e23c72-4ad4-4287-9133-8f6a1df573ad**. Leave the tenant settings as found.

```kusto
CloudAppEvents
| where Timestamp between (datetime(2026-12-06 14:40:00) .. datetime(2026-12-06 14:43:00))
| where ActionType == "ExecuteToolByGateway"
| extend r = RawEventData
| where tostring(r.TraceId) == "5b86cf776c07cce28d376b9d39c4af54"
| project Timestamp, User=tostring(r.UserId), Agent=tostring(r.AgentName),
    AgentId=tostring(r.AgentId), Tool=tostring(r.ToolName), TraceId=tostring(r.TraceId)
```
