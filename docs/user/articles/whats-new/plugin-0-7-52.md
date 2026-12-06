---
title: "Plugin Release: December 2026 (0.7.52)"
description: "Ask AgentZ to show you what it made in iMIS, new records with iMIS's own defaults, member types changed, photos and logos from a file, communications recorded without sending, and tags deleted on the Tags screen."
sidebar:
  order: 70060131
lastUpdated: 2026-12-04T02:37:31Z
---

This release lets you ask AgentZ to show you what it has made or changed: it opens the iMIS screen that holds it in the iMIS browser and points it out. Products, events, pages and sessions that AgentZ creates take more of their defaults from iMIS's own screens. AgentZ can also change a contact's member type, add a photo or a logo from a file on your computer, record a communication on a contact without sending an email, and delete tags.

## See what AgentZ made, in iMIS

Ask AgentZ to show you something it has just made or changed. It opens the iMIS screen that holds it in the :term[iMIS browser], takes the steps to reach it, checks that it is there, and highlights it where the screen allows.

### Key features

- **The right screen and the right row** – AgentZ chooses the tab, table, query or folder, searches the list or opens the panel, so the item is in view.
- **Checked before it is shown** – AgentZ checks that the screen shows the item. If it cannot show it, it tells you why.
- **Contacts and membership** – a contact, a note on a contact, a relationship, an activity type, a contact's open invoice or member type, a committee, its members and positions, and a setting on **Settings > Membership**.
- **Lookups, queries and campaigns** – a value in a general lookup table, a saved query, and a campaign source code.
- **Events** – an event AgentZ created, copied or changed, a registration, and an event resource type.
- **Websites** – a page, a content folder, a page layout, an image or file, a tagged list format, a menu item, a shortcut, a top-level tag, a website layout, a website template, a theme package, a client iPart package, a site package manifest and a website. After it adds or changes an iPart on a page, AgentZ shows the page that holds it. A page or content folder opens in **Manage content**; the others open in the **Document System**, **Manage sitemaps**, **Manage shortcuts** or the **Tags** screen.
- **Communications** – an email template, a communication type, an alert set, and a communication recorded on a contact.
- **Forms** – an active or inactive form in **Form Designer**, an active form it has just submitted in the **Form library**, a question added to or reworded on an event's question form, in a section the event uses, on the event's **Questions** tab, and a recorded answer in the question's responses.
- **Many items at once** – a configuration package install or a website migration batch changes many items, so AgentZ lists each item it changed instead of opening one screen.

### Key use cases

- You want to check a new page, form or committee in iMIS before you tell a colleague it is ready.
- You want to find a record that AgentZ changed without searching for it yourself.

### How it works

After AgentZ makes a change, ask, for example "Show me the page you just made". The AgentZ app must be open and signed in. See [How work is shown and approved](/docs/ai-apps/approvals/) and the page for each kind of work in [What AgentZ can do in iMIS](/docs/capabilities/) for more information.

## New records get iMIS's own defaults

When AgentZ creates a product, an event from scratch, a page or an event session, the values below that you leave out are the ones iMIS's own screens give.

### Key features

- **Products** – a product gets the defaults of its product category, as **Commerce > Add product** does: whether it is taxable, whether it incurs shipping and handling charges, and whether it is an inventory item.
- **Events** – an event created from scratch gets what iMIS's own event editor gives a new event: the message "Registration is closed." once registration closes, no category, and the standard event pages for staff and the public. Without a time zone, the event uses your site's time zone.
- **Pages** – a new page has **Use dynamic page title** on, as in the iMIS content editor, so an event, product, donation or contact profile on the page shows its name in the browser tab.
- **Sessions and registration options** – each session (program item) and registration option AgentZ creates shows on the public event page, as it does when you add one in iMIS.
- **Shown before you approve** – the preview of a product or an event lists these values, and you can ask for any of them to be different.

### Key use cases

- A new gift product must be taxable and charge shipping, as the other products in its category do.
- A new workshop must show on the public event page, or stay for staff only.

### How it works

Ask, for example "Create a product called Conference tote bag in the Gifts category". AgentZ shows the values it will use and waits for your approval. To keep a session for staff only, say so: AgentZ sets **Display to staff users only** on it. You can also ask AgentZ to show or hide an existing session for visitors; it checks the change in iMIS afterwards. See [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) and [Events](/docs/capabilities/events/) for more information.

## Contacts: member types, photos and logos

AgentZ can change a contact's member type, and add a photo to a contact or a logo to an organisation from an image file on your computer.

### Key features

- **Member type** – AgentZ changes a contact's member type (customer type), such as from non-member to member, after you approve it, and shows the new type as iMIS stored it.
- **No charges** – changing the member type creates no dues and no invoice. Billing uses the new type from the next cycle.
- **Photos and logos from a file** – give AgentZ an image file on your computer. AgentZ checks that the image saved in iMIS is exactly the same as the file.

### Key use cases

- A contact joined and must show as a member before their dues are set up.
- A new corporate member sends their logo for the member directory.

### How it works

Ask, for example "Change Jane Smith, ID 12345, from non-member to member" or "Add this logo to Acme Ltd's record". AgentZ shows the change and waits for your approval. See [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) for more information.

## Communications recorded without sending

AgentZ can record a communication on one contact without sending an email, from a plain template with no attachments.

### Key features

- **On the contact's record** – the communication shows on the contact's **Participation** tab under **Communications**, with the type **Print**.
- **Nothing is sent** – no email goes to the contact.
- **Check before you approve** – iMIS keeps the record, and AgentZ cannot remove it, so check the contact and the subject in the preview.
- **The sender's address** – when you ask AgentZ to send a single email and have not given a **From** address, it asks you for one.

### Key use cases

- A letter was posted to a member, and the member's record must show it.

### How it works

Ask, for example "Record on Jane Smith's account that we gave her the welcome pack letter. Don't email her." AgentZ makes a plain template with Jane as its one recipient, shows you the contact and the subject, and waits for your approval. See [Communications](/docs/capabilities/communications/) for more information.

## Tags deleted on the Tags screen

AgentZ deletes tags on the iMIS **Tags** screen (**RiSE > Tagging > Tags**), so it can delete a tag it has just added.

### Key features

- **Checked afterwards** – AgentZ reads the **Tags** screen again to check that the tag is gone.
- **Tags with tags under them stay** – AgentZ does not delete a tag that has tags under it.
- **Tagging pages** – AgentZ can tag a page with a tag it has just added. It finds each tag on the **Tags** screen, and does not add a tag that is not there.

### Key use cases

- A test tag must be removed after a trial of a tagged list.
- A new tag must go on a set of pages so that they appear in a tagged list.

### How it works

Ask, for example "Delete the tag Volunteer Week". AgentZ shows the tag and waits for your approval, then deletes it in the iMIS browser. See [Websites and content](/docs/capabilities/websites-and-content/) for more information.

## Additional enhancements

- When iMIS turns down a change to a subscription and AgentZ confirms that the subscription is unchanged, AgentZ says that iMIS did not accept the change and that the subscription is unchanged. For an update or a renewal, it says that it can set the contact's **Paid Through** date instead.
- When you unapply a payment without giving a date, AgentZ dates it with your iMIS site's own current date and shows that date before you approve. If AgentZ cannot read your site's date, it asks you to give one.
- AgentZ tells you when a **Process Automation** task's name is longer than 50 characters, before it asks for your approval, and creates nothing.
- A Gift Aid claim estimate shows as information AgentZ read, with no offer to submit it. When an approval does not match the preview, AgentZ shows that nothing was sent.
- When AgentZ checks a page as a signed-out visitor, or as a member who is still signed in, and iMIS sends them to its sign-in page, AgentZ says the page needs a sign-in they do not have.
- When AgentZ changes one value in a page's settings, it changes only that value. If the request matches more than one place, or would change more than that one value, AgentZ makes no change and says so.
- AgentZ can change the title of an event resource type, and can change or delete committee minutes.
- AgentZ can reject a form submission that is waiting for approval when the approval page lists no fields to choose, for example a form that saves only activity fields. Approving such a submission, or returning it to the queue, is not available yet.
- When you ask about Forms approvals, each submission's status uses the words of the iMIS approval queue (**Submitted**, **Returned**, **PostError**, **Completed**), with whether it was approved or rejected shown separately. When AgentZ can read the approval queue, it says when the queue does not list a submission.
- AgentZ can save an event's question form when the questions have a type.
- A contact that was just created or changed is not held back from removal when nothing about it has changed since the preview. If it has changed, AgentZ asks you to look at a new preview.
- When a contact panel source has **Available via the REST API** turned off, AgentZ offers to set the contact to **Marked for deletion** instead of removing it, which keeps the contact and its history. It says which panel source stops a full removal.
- Before AgentZ deletes an uploaded file, a site package manifest, a theme package, a theme or a website layout, it checks every item on the site of the kinds it looks in, however many there are. If something uses it, AgentZ tells you what uses it, and whether it is published, a draft or in the Recycle Bin, before anything is deleted. An item in the Recycle Bin counts until it is purged. If AgentZ cannot read every item it checks, it deletes nothing.
- When iMIS cannot find a record, AgentZ keeps iMIS's own answer apart from its own summary, and labels the summary as AgentZ's words.
- The plugin's details in your AI app show AgentZ as proprietary software, and the plugin includes its licence terms.
