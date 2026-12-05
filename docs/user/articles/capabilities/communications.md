---
lastUpdated: 2026-12-04T20:22:07Z
title: "Communications"
description: "What AgentZ can do with email templates, communications and notifications in iMIS, and how it checks before anything is sent."
describes: [src/tools/communications/**, src/services/communications/**, skills/communications-management/**]
sidebar:
  order: 6
---

AgentZ creates email templates, shows you who a communication will go to and how it will look, and sends it once you approve the exact audience and content.

## Templates, sends and notifications

AgentZ creates email templates, shows you who will receive a communication and what they will see, and sends it once you approve it.

**What AgentZ does:**

- AgentZ finds, creates and removes email communication templates, including ones that list the results of a query in a table.
- AgentZ shows you who a communication will go to and how it will look, without sending it, and points out merge fields that will not fill in.
- AgentZ sends a communication to up to 500 recipients once you approve the exact audience and content, and checks that iMIS logged each send.
- AgentZ checks each recipient's communication preferences for an email's communication type before it sends the email. If anyone has opted out, has not subscribed, or cannot be checked, AgentZ names them and says why, and sends nothing while they are in the recipient list.
- AgentZ shows a contact's communication preferences and the communications they have received.
- AgentZ sets up notification sets, messages and communication types.
- AgentZ changes a saved email template in place, such as its subject, wording, sender or recipients. Every task that sends the template uses the new version from its next run, and AgentZ names those tasks before you approve.
- AgentZ records a communication on one contact without sending an email. It shows on the contact's **Participation** tab, under **Communications**, with the type **Print**.
- AgentZ gives you an overview of your communications setup, with its email templates, messages and notification sets.
- AgentZ shows your notification sets, messages and communication types and who changed them, and deletes one you no longer need.
- AgentZ finds which notifications a notification set would send to a contact, without sending any.
- AgentZ shows and changes your event and product templates, and shows which messages and notification sets use each one.
- AgentZ sends a single email to one address once you approve it. When you name the contact, it shows you their communication preferences first.

**Needs your approval:**

- Before every email send, AgentZ shows you a preview of the audience and the content and asks you to approve them. If either changes before the send, AgentZ stops and asks you to approve them again.
- Before AgentZ creates, changes or removes a template, notification set, message or communication type, or changes a recipient list or someone's communication preferences, it asks you to approve it.
- Before AgentZ records a communication on a contact without sending an email, it shows you a preview and asks you to approve it.
- Before AgentZ finds which notifications a notification set would send to a contact, it asks you to approve the lookup; the lookup sends nothing.

**What AgentZ does not do:**

- AgentZ cannot tell you that an email reached someone's inbox, or was opened or clicked; it confirms only that iMIS logged the send.
- AgentZ cannot take one opted-out contact out of a send by itself. Remove them from the query on the template's **Recipients** tab, then ask AgentZ to plan the send again.
- AgentZ does not check opt-outs for an email template with no communication type (the **Type** on its **Header** tab), because no opt-out applies to it.
- AgentZ cannot send directly to more than 500 recipients in one go. For a larger mailing, it builds an automation task that is switched off, tells you who it will email, and runs it once when you approve.
- AgentZ cannot rename an email template or move it to another folder; it makes a new template instead.
- AgentZ cannot use the iMIS audience builder or show delivery analytics yet.
- AgentZ cannot record a communication without sending from a template with attachments, a communication type, copies, Advanced Email or more than one recipient, and cannot remove a communication it recorded.
- AgentZ does not stop a single email to one address when the contact has opted out; check the preferences it shows you before you approve.

## Examples

:::example
**Ask:** "Draft a reminder email to members whose membership ends this month, and show me who it would go to and how it looks. Don't send it."

You see the list of recipients and the email as each will see it, with any merge field that will not fill in pointed out. Nothing is sent.
:::

:::example
**Ask:** "Send it."

You see the final audience and content as a preview, and approve it. AgentZ sends the email through iMIS and checks that iMIS logged each send.
:::

:::example
**Ask:** "Send the newsletter template to its recipients."

AgentZ checks each recipient's communication preferences for Newsletter emails. If two of them have opted out, it names them, says they opted out, and sends nothing. Take them out of the query on the template's **Recipients** tab, then ask again.
:::

:::example
**Ask:** "Record on Jane Smith's account that we gave her the welcome pack letter. Don't email her."

AgentZ makes a plain template with Jane as its one recipient, shows you the contact and the subject, and asks you to approve. The letter then shows on her **Participation** tab under **Communications**, with the type **Print**. No email is sent.
:::

:::faq
**Can AgentZ record a communication without sending it?** Yes, for one contact at a time, from a plain template with no attachments. It shows on the contact's **Participation** tab under **Communications** with the type **Print**, and no email is sent. iMIS keeps the record, and AgentZ cannot remove it, so check the contact and the subject before you approve.

**Can AgentZ show me what it has just made or recorded?** Yes. Ask AgentZ to show it to you. For an email template, it opens the folder that holds it in the **Document System** (the same list as **Marketing > Communication templates**) and highlights it. For a communication it recorded on a contact, it opens the contact's **Participation** tab and highlights the row under **Communications**. For a communication type, it opens **Settings > Contacts > Communication preferences** and highlights the row. For an alert set, it opens **RiSE > Process automation**, the **Alert sets** tab, and highlights the row. AgentZ can't yet show a single email it sends straight to an address.

**Can AgentZ send an email without asking?** No. Every send is shown to you first. If the audience or the content changes after you approve it, AgentZ stops and asks again.
:::

:::faq
**Does AgentZ email contacts who have opted out?** No. When an email template has a communication type that contacts can opt out of, AgentZ checks every recipient's preference for that type before it plans the send and again just before it sends. If anyone has opted out, has not subscribed, or cannot be checked, AgentZ sends nothing and tells you who and why. A template with no communication type, or a type such as Billing that contacts cannot opt out of, has no opt-outs to check.
:::
