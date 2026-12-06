---
title: "Latest Plugin Release: December 2026 (0.7.55)"
description: "A member's full picture, changes to a contact's details, new organisations, contacts removed with their notes and photos, and your duplicate rules listed."
sidebar:
  order: 70057360
lastUpdated: 2026-12-06T11:25:18Z
---

This release gives you more of a member's story in one place, and lets AgentZ look after a contact's details from start to finish. Before you add a person, AgentZ checks whether they are already in iMIS. AgentZ can change a contact's details, create organisations and remove a contact. It can also list your duplicate rules.

## A member's full picture

Ask AgentZ for a member's full picture, and it brings together what iMIS holds about that person. Before you add a person, AgentZ checks whether they are already in iMIS.

### Key features

- **Checked before it is added** – before you add a person, AgentZ asks iMIS's own duplicate check and lists the possible matches by name and status. Nothing is changed.
- **Membership** – the member type, each membership item with its balance, and the primary chapter, from iMIS's own membership record.
- **Activity history** – dues, orders, gifts, meetings and other history, newest first.
- **Relationships** – the member's current relationships, with each related contact's name and the relationship.
- **Signing in** – whether the member has a sign-in, whether they can sign in or the account is disabled, expired or locked out, and when they last signed in.
- **Organisations** – ask for an organisation's full picture in the same way: its profile, the contacts who work there, its relationships, billing, groups and possible duplicates.

### Key use cases

- A member calls to ask why they cannot sign in, and you want to see their account and their membership together.
- You want to add a new contact without making a duplicate.

### How it works

Ask, for example, "Show me the full picture for contact 12345". AgentZ says which parts it could not read. See [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) for more information.

## Change a contact's details, add organisations and remove contacts

AgentZ changes a contact's details, creates organisations and removes contacts. It shows you each change first and makes it once you approve.

### Key features

- **A contact's details** – name, title, birth date, gender, status, email addresses, phone numbers, addresses, social profiles, communication preferences and other IDs.
- **New organisations** – AgentZ creates an organisation record.
- **Removing a contact** – AgentZ first lists everything attached to the contact. A contact with no financial or transaction history is removed for good, with their notes and photos. A contact with history, or an organisation that still has people linked to it, is retired: its status is set to **Marked for deletion**.
- **Not yet** – AgentZ cannot remove an address or an alternate ID from a contact yet.

### Key use cases

- A member tells you their new email address and phone number, and you want both changed in one step.
- You want to remove a test contact or a contact who asked to be removed, with their notes and photos.

### How it works

Ask, for example, "Jane Smith, ID 12345, has moved. Her new home address is 4 Mill Lane, York YO1 7AB." You see what AgentZ will set, with everything else on the record left as it is. Once you approve, AgentZ changes the record and reads it back from iMIS to show each change was stored. See [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) for more information.

## Additional enhancements

- AgentZ lists your duplicate rules: their names, what each one matches, and whether it checks people or organisations. Ask, for example, "What duplicate rules do we have?" See [Imports and data quality](/docs/capabilities/imports-and-data-quality/).
- AgentZ tells you plainly that it cannot yet delete a chapter on sites that do not let groups be changed from outside iMIS, or retire a committee position from your committees.
