---
title: "Plugin Release: December 2026 (0.7.51)"
description: "Website themes kept as a folder of files, email sends that respect communication preferences, paid event places moved with their money, Open Credits applied to invoices, committees created where iMIS has no other route, and removals that check every custom panel."
sidebar:
  order: 70064279
lastUpdated: 2026-12-01T15:24:55Z
---

This release lets AgentZ keep a website theme as a folder of files, so fonts, logos and your own style sheet go into the theme. Email sends respect each recipient's communication preferences. Staff can move a paid event place to another person or another event, and apply an Open Credit to an invoice. AgentZ can create committees on sites where iMIS allows no other route. Removing a contact or an event now checks every custom panel on the site.

## Website themes kept as a folder of files

AgentZ can keep a website theme as a folder of files in your AI app's workspace, and upload the folder as the theme.

### Key features

- **Add your own files** – new fonts, logos and images, and changes to the theme's style sheet, are made in the folder.
- **Your own style sheet stays** – rebuilding the theme from your design set keeps the files you added and your own style sheet.
- **Checked afterwards** – AgentZ checks that iMIS serves every file of the theme as it is in the folder.
- **Approved as it is** – if a file in the folder changes after the preview, AgentZ asks again before it uploads.

### Key use cases

- A member site needs the organisation's own font and logo in its theme.
- A brand's header and footer colours need style rules beyond the design set.

### How it works

Ask, for example "Make a theme from our design set in a folder, then add our logo and font". AgentZ writes the theme into the folder. When you have made your changes there, ask AgentZ to upload it; it shows what it will upload and waits for your approval.

## Email sends respect communication preferences

Before AgentZ sends an email template, it checks each recipient's communication preferences for the template's communication type.

### Key features

- **Checked before sending** – AgentZ reads each recipient's preference for the template's communication type.
- **Names who is left out, and why** – a recipient who has opted out, has not subscribed, or whose preferences cannot be read is named, with the reason.
- **Sends nothing until the list is clean** – if anyone is excluded, AgentZ sends nothing. It does not yet send to the rest and leave one contact out.
- **No opt-out to apply** – a template with no communication type, or a type that contacts cannot opt out of (such as Billing), has no preferences to check, and AgentZ says so.

### Key use cases

- A newsletter goes out, and a member who opted out of newsletters must not receive it.

### How it works

Ask, for example "Send the December newsletter to the members query". AgentZ shows the recipients and anyone it must leave out, and waits for your approval.

## Paid event places move with their money

Staff can ask AgentZ to give a paid event place to someone else, or to move it to another event.

### Key features

- **Every step shown first** – the preview shows the new registration, the cancellation of the old one, and where the money goes.
- **The payment waits on a credit** – AgentZ moves the place and puts the payment on an Open Credit for the person who paid.
- **A second approval pays the new invoice** – after you approve again, AgentZ uses that credit to pay the new invoice in full.
- **No refund, no new charge** – no money is refunded or taken again.
- **Same price only** – the new registration must cost exactly what was paid, in the same currency. A place with a cancellation fee, or a registration whose money also paid something else, is refused before anything changes.

### Key use cases

- A delegate cannot attend and a colleague takes their place.
- A member moves from one session of a course to a later one at the same price.

### How it works

Ask, for example "Give Jane Smith's place at the Annual Conference to Tom Brown". AgentZ shows each step and waits for your approval. When the place has moved, it shows the credit and the new invoice, and waits for your second approval.

## Open Credits applied to invoices

Staff can ask AgentZ to apply an **Open Credit** to an invoice that is owed, for the same contact or another one.

### Key features

- **Shown before it changes** – AgentZ shows the credit, the invoice and the amount before it asks for your approval.
- **Checked afterwards** – AgentZ checks that the invoice is paid and the credit is spent.
- **Whole amounts only** – the credit must pay the whole invoice, and the whole credit is used. Paying part of an invoice, using part of a credit, or using several credits at once is not available yet.
- **Moving a payment** – a payment put on the wrong invoice is moved in two approved steps: unapply it, then apply the credit.

### Key use cases

- A payment was put on the wrong invoice and must be moved to the right one.

### How it works

Ask, for example "Apply Jane Smith's open credit to invoice 10575". AgentZ shows the credit and the invoice, waits for your approval, then applies the credit and checks the result.

## Committees created where iMIS has no other route

On iMIS sites that do not let groups be created from outside iMIS, AgentZ creates a committee on iMIS's own **Community > Committees** screen.

### Key features

- **Approved first** – you approve the name, code, **Group** and description before AgentZ types them.
- **Checked afterwards** – AgentZ checks that iMIS holds the committee as approved.
- **Committees only** – other kinds of group, such as chapters, are not created on such a site yet.

### Key use cases

- A new working group must be set up as a committee.

### How it works

Ask, for example "Create a committee called Events Working Group". AgentZ shows what it will enter and waits for your approval. AgentZ must be open and signed in, because it uses the iMIS screen.

## Additional enhancements

- Process Automation tasks that run daily, weekly or monthly can be given an end date and time. AgentZ sets the **End date and time** on the task's schedule.
- When you approve recycling a content folder, AgentZ first recycles the menu items that open the folder or any page in it, so no menu links to a page that is gone. The preview lists each menu item with the page it opens.
- Removing a contact checks every custom panel on the site. A business object that was deleted no longer stops the removal. The preview says how many contact panels it checked, and names any panel that iMIS lists but cannot describe.
- Removing an event, deleting or retiring a business object, and exporting a configuration package by name prefix see every business object on the site. Lists of business objects show the true total.
- Long AgentZ sessions no longer slow down, or stop answering, as AgentZ renews its sign-in to iMIS many times.
