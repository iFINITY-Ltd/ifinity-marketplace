---
lastUpdated: 2026-12-05T23:27:40Z
title: "Contacts and organisations"
description: "What AgentZ can do with contacts, members, donors and organisations in iMIS: finding them, giving you the full picture, and looking after their groups, relationships and notes."
describes: [src/tools/party/**, src/tools/membership/**, src/tools/engagement/**, src/services/party/**, src/services/membership/**, src/services/engagement/**, skills/member-lifecycle/**]
sidebar:
  order: 1
---

Most work in iMIS starts with a person or an organisation. AgentZ finds the right contact, brings together what iMIS holds about them from its different screens, and keeps their groups, relationships and notes up to date.

## Contacts, members and organisations

AgentZ finds contacts and organisations, gives you an overview of a member, donor or organisation, and looks after their groups, relationships, notes and activity.

**What AgentZ does:**

- AgentZ finds a person by their name, even part of a name, or by their email address or iMIS ID. It shows email addresses and phone numbers only for results matched by iMIS ID, a whole email address, an exact name or the beginning of a name.
- AgentZ checks whether a person is already in iMIS before you add them, with iMIS's own duplicate check on their name and email address. It lists the possible matches by name and status, and says for each one whether its email address is the one you gave.
- AgentZ gives you an overview of a member, organisation or donor from the records it can read, covering contact details, membership (member type, membership items and their balances, primary chapter), billing, groups, activity history (dues, orders, gifts, meetings and other history, newest first), current relationships, giving, events, sign-in (including whether the person can sign in, or the account is disabled, expired or locked out, and when they last signed in), automatic payments, certification, possible duplicates and engagement, and tells you which sections it could not read or found incomplete.
- AgentZ creates a contact or an organisation, and warns you first about any existing contacts with the same name or email address. A name prefix, such as Dr, must be one your site lists.
- AgentZ changes a contact's details: their name, title, birth date, gender and status, and their email addresses, phone numbers, addresses, social profiles, communication preferences and other IDs. It checks the name prefix and suffix, status, social network, communication type and address purpose against your site's own lists first, and leaves the rest of the record as it was.
- AgentZ changes a contact's customer type, such as from non-member to member. It does not create dues or an invoice: billing uses the new type from the next billing cycle.
- AgentZ removes a contact who has no financial or transaction history, with their notes and photos. An organisation that still has people linked to it is retired, not removed. A contact who has history is retired the way iMIS does it: its status is set to **Marked for deletion**, and its orders, invoices and other history stay linked to it. AgentZ also retires a contact, and does not remove it, while one of your site's contact panel sources is closed to AgentZ, because it cannot see the contact's data in that source.
- AgentZ adds, changes and removes committee and chapter members, and adds up to 200 members at once.
- AgentZ creates and deletes groups, such as committees, chapters and dynamic groups. Where your iMIS site does not let AgentZ create groups from outside iMIS, AgentZ creates a committee on iMIS's own **Community > Committees** screen in the AgentZ app, with the name, code, **Group** and description you give it, and checks afterwards that iMIS holds it. The committee gets every committee position your site has, all ready to use.
- AgentZ makes someone a **Company Administrator** for an organisation.
- AgentZ adds a note to a contact's record, and shows one contact's notes on their own.
- AgentZ logs contact activity where your site has interaction types set up, and removes a logged activity.
- AgentZ tells you what your **Settings > Membership** and **Settings > Contacts** values are, in the words those pages use, and says when a setting has never been saved so iMIS uses its built-in default.
- AgentZ reads every setting on **Settings > Membership**, including **Billing time** and **Paid thru date update**, and changes them: **Standard billing interval**, **Accounting method**, **Billing time**, **Paid thru date update**, **Prorating**, **Start date control**, **Grace period in months**, early renewal, the two chapter roster settings and single-member renewal posting. Each change is shown in the page's own words before you approve it, then read back on the page and from what iMIS stores.
- AgentZ changes a prorating schedule's description and monthly rates on its own form, and deletes a schedule from **Membership > Prorating schedules** when no billing product uses it.
- AgentZ shows the engagement scores that iMIS calculates.
- AgentZ finds prospects who already spend money with you but have not joined, from their subscriptions, invoices and payments, and ranks them. It checks a limited number of prospects in each search, not every prospect.
- AgentZ changes and deletes a contact's notes, images and salutations, and shows who changed them.
- AgentZ lists your groups, committees, chapters and group classes, and shows who is in each group and who changed a group or its members. It shows, adds, changes and deletes committee minutes, and shows committee positions.
- AgentZ finds committees whose committee positions are not active, and makes those positions active.
- AgentZ shows a contact's relationships and links to organisations, changes a contact's relationships, and lists, changes and deletes relationship types.
- AgentZ shows a contact's activity history and logged activity, and lists, adds, changes and deletes your activity and interaction types.
- AgentZ shows the engagement score models set up in iMIS, and shows a member's recent activity, groups, subscriptions and engagement scores together.

**Needs your approval:**

- Before AgentZ adds, changes or removes group members, creates or deletes groups, repairs committee positions, changes a **Settings > Membership** setting or deletes a prorating schedule, it asks you to approve it.
- Before AgentZ changes relationships, including making someone a **Company Administrator**, it asks you to approve it.
- Before AgentZ creates a contact, changes a contact's details, changes a contact's customer type, changes profile details such as statuses, notes, images and salutations, logs activity, or changes the list of activity and interaction types, it asks you to approve it.
- Before AgentZ removes a contact, it lists everything attached to them and asks you to approve the removal. The removal is permanent.
- Before AgentZ adds, changes or deletes committee minutes, changes or deletes a relationship type, or deletes a logged activity, it asks you to approve it.

**What AgentZ does not do:**

- AgentZ cannot delete a contact who has orders, invoices, payments, gifts, memberships, event registrations or a sign-in account, or an organisation that still has people linked to it; iMIS keeps that history, so mark the contact for deletion, erase their personal data or merge them instead.
- AgentZ cannot remove an address or an alternate ID from a contact yet; it can change them instead.
- AgentZ cannot add members by hand to a dynamic group or a product group, because iMIS fills those groups itself.
- AgentZ cannot create relationship types yet; create them at **Settings > Contacts > Relationship types**.
- AgentZ cannot yet create groups other than committees, such as chapters, on iMIS sites that do not allow groups to be created from outside iMIS. On those sites it also cannot yet give a committee its own positions or create it as **Inactive**.
- AgentZ cannot yet delete a chapter on iMIS sites that do not allow groups to be changed from outside iMIS.
- AgentZ cannot yet retire a committee position from your committees.
- AgentZ does not calculate engagement scores itself; it shows only the scores that iMIS calculates.
- AgentZ cannot change any **Settings > Contacts** value yet.
- AgentZ cannot change **Payment application basis** or **Update paid thru date for complimentary items at payment time** on **Settings > Membership** yet; it reads them on the page.

## Finding and reading any record

AgentZ checks that it is connected to your iMIS site and looks up what kinds of records the site holds, so that it can choose the right way to answer your question.

**What AgentZ does:**

- AgentZ checks that it is connected to your iMIS site, and tells you which versions of AgentZ and iMIS are running when you report a problem. If iMIS stops accepting AgentZ's access part-way through the hour, for example after a settings change, AgentZ tells you and gets new access by itself.
- AgentZ looks up which kinds of records your iMIS site holds, and reads lists of them filtered by simple conditions, such as a name that contains certain letters or a date after a given day.
- AgentZ reads one record in full when you ask about it. Its lists show only summary details, so AgentZ reads each person's details separately. When you ask for one contact's notes, images or salutations, it shows that contact's rows only.
- AgentZ reads more kinds of iMIS records without changing them, such as contact activity history, communication logs, users and their roles, access settings, Gift Aid declarations and claims, fundraising requests and sitemaps. A stored secret, such as a password for a connected service, shows only as set, never its value.
- AgentZ tells you after every task whether it made and checked a change, is still waiting to check one, saved something only in the AgentZ app, refused before sending anything, needs your answer to a question first, or could not reach iMIS. When something fails, it says why in plain words, or what iMIS answered.
- AgentZ keeps any copy it makes of a record before changing it on your computer for 7 days, or 30 days for a form, so that the earlier values can be put back.
- AgentZ shows you in the iMIS browser what it has just changed in iMIS. Ask AgentZ to show you a committee member, a value in a general lookup table, a saved query, a campaign source code, a contact's open invoice or member type, a contact it has just created, a note it has just added to a contact, an activity type it has just added, an event it has just created or changed, an event registration, an event resource type, a committee it has just created, a committee position, a setting it has just changed on Settings > Membership, a page, content folder or page layout it has just made, changed or published, an image or file it has just uploaded, a menu item it has just added or moved, a shortcut, a top-level tag, a tagged list format, a website layout or website template, a theme package, a client iPart package, a site package manifest, or a website it has just made, changed or published, an email template it has just made or changed, a communication it has just recorded on a contact, a communication type or alert set it has just made or changed, a form it has just made, changed or made inactive in Form Builder, a form it has just submitted, an event question it has just reworded, or an answer it has just recorded to an event question, and it opens the screen that holds it, chooses the table, tab or query, opens, filters or searches the folder, list or panel that holds it, checks the item is on the screen and highlights it.
- AgentZ tells you what it can and cannot do in each area of iMIS, what needs your approval, and how it checks its work.
- AgentZ tells you which iMIS modules and kinds of record it can read, which it can change, and which it does not cover.
- AgentZ shows the change history of a record, for the kinds of record where iMIS keeps one.
- AgentZ creates, changes and deletes kinds of iMIS records that have no task of their own, where it supports that kind, and checks each change by reading the record again.
- AgentZ finds earlier AgentZ work and the decisions recorded with it, on this computer and from your team, so that a new conversation can carry on from it.
- AgentZ opens a page of your site in a separate tab of the AgentZ app, as a visitor sees it, or as a signed-in member after a person signs in to that tab. AgentZ never enters the sign-in details itself.

**Needs your approval:**

- Before most changes, and before any deletion, merge, import, payment or email, AgentZ shows you a preview of exactly what it will do and asks you to approve it. Routine page changes, such as creating a page, changing its settings or publishing it on its own, do not need your approval: AgentZ reads the page back afterwards.
- When AgentZ deletes a record directly, the record cannot be recovered from a recycle bin, so AgentZ always asks you to approve the deletion first.

**What AgentZ does not do:**

- AgentZ cannot list some kinds of records without being told which event, contact or item they belong to; for example, it lists registrations one event at a time.
- AgentZ cannot carry out tasks that iMIS offers only on its own screens; it plans them as steps for you in iMIS or for the iMIS browser.
- AgentZ does not change these extra records through general record reading; where AgentZ can change one, such as a user's roles, it does so through the task for that area.

## Examples

:::example
**Ask:** "Give me the full picture for member 12345 before I change anything: membership, open invoices, recent payments, committees, event registrations and recent communications."

You see one summary of the member, each part taken from iMIS, with anything missing or inconsistent pointed out, and nothing changed. Ask AgentZ to show you an open invoice, and it opens the member's record in the iMIS browser with that invoice highlighted.
:::

:::example
**Ask:** "Is Jane Smith, jane.smith@example.org, already in iMIS? I want to add her."

AgentZ asks iMIS's own duplicate check and lists the possible matches by name and status, and says for each one whether its email address is the one you gave. Nothing is changed. Open the one you mean to see her full story, or add her as a new contact if none is her.
:::

:::example
**Ask:** "Jane Smith, ID 12345, has moved. Her new home address is 4 Mill Lane, York YO1 7AB, and her mobile is 07700 900123."

You see the address and phone number AgentZ will set, with everything else on her record left as it is, and approve them. AgentZ changes her record and reads it back from iMIS to show each change was stored.
:::

:::example
**Ask:** "Add Jane Smith, ID 12345, to the Education Committee from today."

You see a preview of the new committee membership and approve it. AgentZ adds her and reads the committee back to show she is on it. Ask AgentZ to show her on the committee, and it opens the committee's member list in the iMIS browser with her row highlighted.
:::

:::example
**Ask:** "Create a task force committee called Digital Strategy, code DIGITAL, for the 2027 website review."

You see the name, code, **Group** and description AgentZ will save, and approve them. AgentZ creates the committee as **Active** and reads it back from iMIS to show it is there with every committee position ready for members.
:::

:::faq
**Can AgentZ remove a contact?** Yes. It first lists everything attached to the contact, and acts once you approve it. A contact with no financial or transaction history is removed for good. A contact with history is retired the way iMIS does it: AgentZ sets its status to **Marked for deletion**. The contact and its orders, invoices and registrations stay in iMIS, but it no longer shows in most searches and lists. Setting the status back to **Active** undoes it. AgentZ also retires the contact, and does not remove it, when a contact panel source on your site has **Available via the REST API** turned off: AgentZ cannot see the contact's data in that source, so it cannot show that removing the contact is safe. To let AgentZ remove such contacts, a system administrator turns on **Available via the REST API** for that panel source (**RiSE > Panel Designer > Panel sources**, **Security** tab).

**Can AgentZ remove an organisation?** Yes, the same way as a contact. An organisation that still has people linked to it is retired: its status is set to **Marked for deletion**, and the people stay linked to it.

**Can AgentZ change a contact's member type?** Yes. Ask, for example, "Make contact 12345 a Member". AgentZ shows you the contact's current customer type and the new one, and changes it once you approve. It then reads the contact back from iMIS to show the new type. Changing the type does not create dues or an invoice: billing uses the new type from the next billing cycle.

**Will I see a note's words before AgentZ deletes it?** Yes. The preview shows the note's subject and its text, so you can see it is the note you mean before you approve.

**Can AgentZ show me a contact or a note it has just added?** Yes. Ask AgentZ to show it to you, and it opens the contact's record in the iMIS browser: for a new contact, the record with the name highlighted; for a note, the **About** tab with the **Notes** panel open and the note highlighted. For an activity type it has just added, it opens **Settings > Contacts > Activity types** with every type listed and the new one highlighted.

**Can AgentZ add a photo to a contact, or a logo to an organisation?** Yes. Give AgentZ the image file on your computer. AgentZ shows you what it will add, and adds it once you approve. It then reads the image back from iMIS and checks that it is exactly the same as your file.

**Can AgentZ show me a committee it has just made or changed?** Yes. Ask AgentZ to show it to you. For a new committee, it opens the committee's page with the committee's name highlighted. For members it has added, it opens the committee's member list with each member highlighted. For committee positions it has made active, it opens **Settings > Contacts > Committee positions** with each position highlighted. For a setting it has changed on **Settings > Membership**, it opens that page with the setting's name highlighted. AgentZ can't yet show committee minutes it has added.

**My iMIS site does not let groups be created from outside iMIS. Can AgentZ still create a committee?** Yes. AgentZ creates it on iMIS's own **Community > Committees** screen in the AgentZ app, so the AgentZ app must be open and signed in to iMIS. The committee is created as **Active** and gets every committee position your site has. A committee code can have up to 15 letters, numbers or underscores, and cannot be changed later.

**What does the full picture of a member include?** The contact's details; their membership from iMIS's own membership record (member type, each membership item with its balance, primary chapter); billing; groups; their activity history (dues, orders, gifts, meetings and other history, newest first); current relationships, with each related contact's name and the relationship; giving; events; whether they have a sign-in, whether they can sign in or the account is disabled, expired or locked out, and when they last signed in; automatic payments; possible duplicates; and engagement. AgentZ says which parts it could not read. For an organisation, ask for the organisation's full picture: AgentZ shows its profile, the contacts who work there, its relationships, billing, groups and possible duplicates.

**Can AgentZ merge duplicate contacts?** Yes. See [Imports and data quality](/docs/capabilities/imports-and-data-quality/).
:::
