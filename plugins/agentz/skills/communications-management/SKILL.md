---
name: communications-management
description: >-
  Manage communications, campaigns, and outreach in iMIS. This skill should be
  used when the user says "send email", "communications history", "campaign",
  "appeal", "outreach", "notification", "email history", "source code tracking",
  "solicitation", "communication log", "what emails were sent", "create a
  campaign", "set up appeals", "thank you letter", "donor acknowledgment",
  "notification trigger", "automated email", "renewal reminder",
  "log a communication without sending", "record that we sent a letter",
  or when working with marketing campaigns, fundraising appeals, or member
  communications. Compose/send and read communication history here; donor and
  gift records plus campaign giving totals belong to the fundraising skill.
  Campaign/appeal/source CRUD is shared via imis_campaign_management.
argument-hint: "[member-name-or-id] [action: history|send|campaigns|create-campaign|thank-you|notifications]"
---

# Communications & Campaign Management

View communication history, manage campaigns, send communications, and configure notifications in iMIS.

## Key Concepts

- **Communication history**: the emails, letters, and other communications sent to a contact, read with `imis_communication_history_profile action=party`
- **Communication (entity)**: an email template (a COM document), not a sent message; see Find, Read and Create Email Templates below
- **Campaign**: A fundraising or marketing initiative (e.g., "Annual Fund 2025")
- **Appeal**: A sub-segment within a campaign targeting specific audiences (e.g., "Major Donors", "Lapsed Members")
- **SourceCode**: Tracks the marketing channel or origin of a response (e.g., "EMAIL-DEC", "DIRECTMAIL")
- **Solicitation**: An outreach effort within a campaign
- **NotificationSet**: Automated email triggers (renewal reminders, registration confirmations, payment receipts)
- **ContactInteraction**: The modern interaction log — write it via `imis_contact_activity action=log`, classified by an InteractionType (resolve the code via `action=list_types`). Distinct from LegacyActivityType (the Settings>Contacts>Activity types grid).

---

## Actions

### View Communications Setup / Recipient Context
```
imis_communication_operations_profile action=inventory partyId={id}
```
This reads communication setup plus the party's preferences/recipient context — it is NOT the per-party history log.

For one party's communication history rows:
```
imis_communication_history_profile action=party partyId={id}
```

For interaction (activity) history: `imis_contact_activity action=list_interactions partyId={id}` — shows logged emails, calls, meetings, notes.

### Send an Email
Gated two-step send (scaffold, preview, then submit):
```
imis_communication_message_submit action=scaffold_email to={email} subject="Subject" body="<h1>Hello</h1><p>Your message here</p>" isHtml=true
imis_communication_message_submit action=preview_submit to={email} from={sender email} subject="Subject" body=... isHtml=true
imis_communication_message_submit action=submit ... confirmationText="<exact text from preview>"
```
`from` is required: iMIS refuses a message without a sender address. Ask the person which address it is sent from; never invent one. HTML is supported when `isHtml=true`. A successful submit is NOT proof of delivery, open, or click. Log the send afterward with the gated `imis_contact_activity action=preview_log` → `action=log` (use `interactionTypeCode` from `action=list_types`).

### Find, Read and Create Email Templates
Email templates are entity `Communication` (COM documents under `$/Common/Communications/Templates`), keyed by `DocumentId`, which is the `communicationTemplateId` an automation's email action names. Entity `Template` is event and product templates, not email.
```
imis_communication_setup action="list_communication_templates" folderPath="$/Common/Communications/Templates/<folder>"
imis_communication_setup action="communication_template_packet" id={DocumentId}
imis_communication_setup action="scaffold_communication_template" templateDraftObject={ name, folderPath, from: {address, name}, to: ["team@org"], senderContactId, subject, introHtml, listQuery: {queryPath, alias, columns: [{property, label}]} }
imis_communication_setup action="preview_create" entity="Communication" payloadObject={payloadObject from the scaffold}
imis_communication_setup action="create" entity="Communication" payloadObject={same} confirmationText="<exact text from preview>"
```
- `communication_template_packet` (by `id` or exact `templatePath`) says who the template addresses in its `recipientStatement`: `{#party.Email}` in To sends one copy to each contact of the recipient query; a plain address sends to that address. Cc and Bcc are copied onto every copy.
- How many copies go is decided by the template's recipient query, its FIRST data source: iMIS sends one copy per row. A fixed To therefore needs `senderContactId` (the iMIS ID of the staff contact the email is sent as): the scaffold makes that contact the one recipient row (the native `SelectedContact` query, as iMIS's own sample templates do), so the team gets one email per send. The packet's `recipientStatement` says "once per send" or "once for every row of its recipient query".
- A `listQuery` makes the email list the query's rows in a table (`{foreach row in <alias>}`): the way to send a team "a list of <query>". With a fixed To and `senderContactId`, all its rows go into the one email. The aliases `recipient` and `party` are reserved.
- Name each column by the query's display name exactly as the query shows it, spaces included (`"Member type"`). The scaffold writes the merge field iMIS reads: a template reaches that column as `{#row.Membertype}`, and `{#row.Member type}` renders "no such property". When you write `bodyHtml` yourself, drop the spaces from display names the same way. A display name with other characters (brackets, punctuation) cannot be read by a template: rename the alias in the query first.
- iMIS saves a created template Published at once; it sends nothing until a task or a send uses it. Remove a test template with `preview_delete` → `delete` (`entity="Communication"`).

### Edit an Email Template in Place
```
imis_communication_setup action="preview_update_communication_template" id={DocumentId} templateChangesObject={ subject?, bodyHtml?, description?, from?: {address, name?}, to?, cc?, bcc? }
→ imis_communication_setup action="update_communication_template" id={same} templateChangesObject={same} confirmationText="{exact text from preview}"
```
- Use this to change a template's wording, sender or recipients. Never make a new template and repoint the task for a wording change. The template keeps its DocumentId and path, so every task that sends it uses the new version from its next run.
- Tell the person the preview's `changes` (each field before and after), `tasksStatement` (which tasks send it) and `taskRecipientStatements` (who each task's copies go to after the edit: a task with its own recipient query sends one copy per row of it). If `audienceWarning` is present, say that those tasks will email someone else; the confirmation names them.
- A change between a placeholder To (`{#party.Email}`) and fixed addresses while a task sends the template is refused, because it changes how many emails the task makes. Change the task first, or make a new template.
- Renaming or moving a template is not an edit; make a new one. A new body that uses merge fields the task's query does not return stops the email sending: check it with `imis_communication_delivery action=preview_communication`.

### Send an Email Template to Its Recipients
```
imis_communication_delivery action="preview_communication" templatePath="$/Common/Communications/Templates/<name>"
imis_communication_delivery action="plan_send_communication" templatePath={same} maxAudience={expected count}
imis_communication_delivery action="send_communication" templatePath={same} maxAudience={same} confirmationText="{exact text from the plan}"
```
- Tell the person the plan's `optOutCheck.statement` before they approve: the template's communication type, and whether contacts' opt-outs apply to it.
- When the type can be opted out of, the plan checks every recipient's preference for it. If anyone has opted out, has not subscribed, or cannot be checked, the plan answers `audience_has_excluded_recipients_no_plan` with no confirmation. Tell the person each of `optOutCheck.excludedRecipients` (who and `explanation`). To send to the others, change the template's recipient query so it leaves those contacts out (`imis_iqd_query`), then plan again. AgentZ cannot leave one recipient out of a send by itself, and iMIS's own send does not leave opted-out contacts out either, so never send the template another way (a task, a Message or a raw request) to get past the refusal.
- `contact_unidentified` means the recipient query has no `ID` column, so AgentZ cannot tell which contact a row is: add the contact ID column to the query as `ID`.
- `mailbox_unverified` means the email also goes to an address that is not that contact's own (a fixed To, Cc or Bcc), whose preferences AgentZ cannot check: tell the person which address, and remove it from the template if it should not get the email.
- A template with no communication type has no opt-outs to check (`optOutCheck.applies` false). If the email is a newsletter or marketing message, tell the person before they approve.
- If a recipient opts out after the plan, `send_communication` answers `send_aborted_excluded_recipients` and sends nothing.

### Log a Communication on a Contact Without Sending
Use this when the person wants a communication recorded on a contact's **Participation** > **Communications** list but no email sent (for example, a letter handed over or a call already made).
1. Make a plain template whose one recipient is the contact: `imis_communication_setup action="scaffold_communication_template"` with `templateDraftObject` `{name, from, to: [a fixed address], senderContactId: "<contact ID>", subject, bodyHtml}`, then `preview_create` / `create` `entity="Communication"`. The subject is what the Communications list shows.
2. Log it:
```
imis_communication_delivery action="preview_log_communication" templatePath="$/Common/Communications/Templates/<name>"
imis_communication_delivery action="log_communication" templatePath={same} confirmationText="{exact text from the preview}"
```
- Tell the person the contact and subject before they approve: iMIS keeps the logged row, and AgentZ cannot remove it.
- `communication_logged_without_send`: one row, type **Print**, no email address, on that contact. No email was sent.
- `template_not_proven_log_only_no_plan`: the template has attachments, Advanced Email, a communication type, Cc or Bcc, more than one output step, or a query of recipients. Tell the person each of `problems`, and make a plain one-contact template as in step 1.
- `communication_log_row_not_print`: stop. Tell the person exactly what `tellThePerson` says, and do not log or send again.
- Do not use `imis_contact_activity` (an interaction does not show under **Communications**) or write communication log rows another way.

### View Campaigns
```
imis_campaign_management action="inventory"
imis_campaign_management action="list" entity="CampaignSummary"
imis_campaign_management action="list" entity="AppealSummary"
imis_campaign_management action="list" entity="SourceCodeSummary"
imis_campaign_management action="list" entity="SolicitationSummary"
```

### Get Campaign Details
```
imis_campaign_management action="get" entity="CampaignSummary" id={CampaignId}
```

### View Notification Configurations
```
imis_communication_operations_profile action=inventory
imis_communication_setup action=list entity=NotificationSet
```
`imis_communication_delivery` does not list/get notification configs. It has two separate lanes, each planned then executed: the no-send NotificationSet FindNotifications discovery is `plan_find_notifications notificationSetId={id} partyId={id}` (both params required) → `find_notifications` with the returned exact `confirmationText`; the template send lane is `preview_communication` → `plan_send_communication` → `send_communication`; the log-without-sending lane is `preview_log_communication` → `log_communication`.

---

## Campaign Creation Workflow

Set up a new fundraising or marketing campaign with appeals and tracking codes.

1. **Gather details**:
   - Campaign name/code (e.g., "ANNUAL-2025")
   - Description and purpose
   - Start and end dates
   - Goal amount (for fundraising campaigns)

2. **Create the campaign**: gated two-step via `imis_campaign_management`:
   ```
   imis_campaign_management action=preview_create entity=CampaignSummary payloadObject={
     "CampaignCode": "ANNUAL-2025",
     "Name": "Annual Fund 2025",
     "Description": "Annual fundraising campaign",
     "StartDate": "2025-01-01",
     "EndDate": "2025-12-31"
   }
   imis_campaign_management action=create entity=CampaignSummary payloadObject={...} confirmationText="<exact text from preview>"
   ```
   If the purpose-built writer reports the Summary view is read-only, do not bypass it with raw mutation. Emit the iMIS Staff campaign-setup handoff and verify the record afterward with `imis_campaign_management action=get`.

3. **Create appeals** (audience segments): `imis_campaign_management action=preview_create entity=AppealSummary` → `create` with campaign reference

4. **Create source codes** (tracking): `imis_campaign_management action=preview_create entity=SourceCodeSummary` → `create` with channel details (e.g. EMAIL, DIRECTMAIL, EVENT, PHONE)

5. **Verify**: `imis_campaign_management action=get entity=CampaignSummary id={CampaignId}`

6. **Present**: Campaign created with ID, appeals configured, source codes ready for tracking

---

## Donor Thank-You / Acknowledgment Workflow

Send a personalised thank-you after a donation.

1. **Find the donor**: `imis_find_member` with name/email/ID
2. **Get recent gift details**: `imis_donor_360 donorPartyId={id}` — use its donor-scoped recent gifts (or a verified fundraising IQA), not `GiftInformationBatch` filtered by a batch-owner field
3. **Compose the email**:
   - Address the donor by name
   - Acknowledge the specific gift amount and date
   - Mention the fund/campaign it supports
   - Include tax-deductibility language if applicable
   - For UK donors with Gift Aid: mention the 25% uplift
4. **Send through the gated single-message lane**:
   ```
   imis_communication_message_submit action=scaffold_email to={donor_email} subject="Thank you for your generous gift of {amount}" body={composed_html} isHtml=true
   imis_communication_message_submit action=preview_submit ...
   imis_communication_message_submit action=submit ... confirmationText="<exact text from preview>"
   ```
5. **Log**: gated two-step — `imis_contact_activity action=preview_log partyId={id} description="Donation acknowledgment sent — {amount}" interactionTypeCode={code}` then `action=log partyId={id} description="..." interactionTypeCode={code} confirmationText="<exact text from preview>"` (resolve `interactionTypeCode` via `action=list_types`; do not hardcode "Email")

**Best practices**:
- Acknowledge within 48 hours
- Major gifts deserve a personal phone call in addition to email
- Include the donor's cumulative giving total for the year if meaningful
- For tribute gifts, also notify the honoree/family (see fundraising skill)

---

## Notification / Trigger Email Configuration

iMIS notifications automate email sends based on system events.

### View Existing Notifications
```
imis_communication_operations_profile action=inventory
imis_communication_setup action=list entity=NotificationSet
```
Run a no-send FindNotifications discovery via `imis_communication_delivery action=plan_find_notifications notificationSetId={id} partyId={id}` (both params required), then `action=find_notifications` with the returned exact `confirmationText`.

### Common Notification Types
- **Membership renewal reminders**: Sent X days before PaidThrough date
- **Event registration confirmations**: Sent immediately after registration
- **Payment receipt confirmations**: Sent when payment is processed
- **Welcome emails**: Sent to new members
- **Lapse notifications**: Sent when membership expires
- **Order confirmations**: Sent after purchase

### Configuring Notifications
**What the API can do**: `imis_communication_setup` writes `NotificationSet` records (gated `preview_create` → `create`, `preview_update` → `update`, `preview_delete` → `delete`, entity=NotificationSet). The scheduled task/alert that FIRES a notification is Process Automation — AgentZ authors it with `imis_task_automation_design`. Its email action must state `recipients` (`{kind: "fixed", addresses}` for a named team or person, `{kind: "queryRows"}` for each contact the query returns), and its preview's `recipientStatement` says who receives it; see process-automation.

**Building a notification** (AgentZ does each step):
1. Review current notifications: `imis_communication_operations_profile action=inventory`
2. Identify gaps (e.g., missing renewal reminders, no welcome email)
3. Agree the notification with the person:
   - Trigger event (what causes it to fire)
   - Timing (immediately, X days before/after)
   - Template content
   - Recipient(s)
4. Build the email template: `imis_communication_setup action=scaffold_communication_template`, then `action=preview_create entity=Communication` → `action=create` with the exact confirmationText.
5. Build what fires it: `imis_task_automation_design action=preview_create` with a scheduled or dataChange trigger and an email action naming that template and its `recipients`, then `action=create` with the exact confirmationText. The task is created switched off; switch it on only when the person asks (`imis_task_automation_design action=preview_resume` → `resume`). Where the notification is a NotificationSet, write it with `imis_communication_setup action=preview_create entity=NotificationSet` → `action=create`.
6. Rely on each write's readback, then `imis_communication_setup action=list entity=NotificationSet` (or `imis_task_automation_profile`) shows it.

---

## Workflow: Review Member Communications

1. Find the member: `imis_find_member`
2. View communication history: `imis_communication_history_profile action=party partyId={id}`
3. View interaction log: `imis_contact_activity action=list_interactions partyId={id}`
4. Summarise:
   - Total communications sent
   - Types (email, letter, phone, etc.)
   - Most recent communication (date, subject, type)
   - Any gaps (e.g., haven't communicated in 6+ months)

---

## Workflow: Campaign Analysis

1. List campaigns: `imis_campaign_management action=inventory` (or `action=list entity=CampaignSummary`)
2. Get campaign details: `imis_campaign_management action=get entity=CampaignSummary id={CampaignId}`
3. Check associated gifts: prefer `imis_query` with a fundraising IQA over an unverified GiftInformationBatch campaign filter
4. Check appeals: `imis_campaign_management action=list entity=AppealSummary` — which audience segments performed best
5. Check sources: `imis_campaign_management action=list entity=SourceCodeSummary` — which channels drove the most responses
6. Summarise:
   - Total raised vs goal
   - Number of donors
   - Average gift size
   - Breakdown by appeal and source code
   - Comparison to prior campaigns if data available
