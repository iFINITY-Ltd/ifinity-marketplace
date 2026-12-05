---
title: "Plugin Release: December 2026 (0.7.53)"
description: "Find every task you can ask AgentZ for in one list, members-only queries that show each member their own record, and configuration exports saved in one known folder."
sidebar:
  order: 70059620
lastUpdated: 2026-12-04T21:53:30Z
---

This release adds a list of every task you can ask AgentZ for to the documentation, with what AgentZ asks you to approve and what it cannot do yet. A members-only query can show each signed-in member their own record on a page, and a configuration package export goes to one known folder on your computer.

## Every task in one list

The [What AgentZ can do in iMIS](/docs/capabilities/) page lists every task you can ask AgentZ for. You can search the list, or narrow it to one part of iMIS, one type of task, or the tasks that move money.

### Key features

- **Search** – type what you want to do, for example "refund" or "register", and the list shows the tasks that match.
- **Type** – each task says what it does in iMIS: it reads, creates, updates, deletes, or runs a process such as posting a batch or sending an email.
- **Money** – a task that pays, refunds, bills, adjusts or reverses money in iMIS is marked.
- **In plain words** – each task says what AgentZ does, what it asks you to approve first, and what it cannot do yet.
- **Area** – each task links to the page for its part of iMIS. Some of those pages have new or corrected lines to match the list.

### Key use cases

- You want to know if AgentZ can do a task before you ask for it.
- You must find which tasks can move money, before you give AgentZ to a colleague.

### How it works

Open [What AgentZ can do in iMIS](/docs/capabilities/) and go to **Finding a task**. See [What's new](/docs/whats-new/) for the tasks that each release adds.

## Members-only queries that show each member their own record

When you ask AgentZ for a query that shows each signed-in member their own record, the page shows each member their own row.

### Key features

- **The signed-in member** – AgentZ filters the query on the person who is signed in, as iMIS does, so each member sees only their own record.
- **A contact ID in the page address** – a members or public query that is filtered on the contact ID in the page address can show another person's data, because a member can change that ID. AgentZ asks you to confirm that its personal data can be shown before it saves the query.

### Key use cases

- A "My membership" page must show each member their own renewal date and member type.
- A public page must not show one member's details to another member.

### How it works

Ask, for example "Make a members-only query that shows the signed-in member their member type and paid-through date". AgentZ shows the query and waits for your approval. See [Queries and reports](/docs/capabilities/queries-and-reports/) for more information.

## Configuration exports go to one known folder

A configuration package export goes to the **exports** folder inside the **.ifinity-agentz** folder in your home folder, unless you ask for another folder.

### Key features

- **Always the same folder** – the export goes to the same folder, whatever folder your AI app or the AgentZ app was started in.
- **Clear when a folder cannot be used** – when AgentZ cannot use a folder on your computer, for example because the disk is full or you cannot write to it, it says which folder and why.

### Key use cases

- You export your queries and pages from a test site, and must find the package to install it on your live site.

### How it works

Ask, for example "Export our membership queries as a configuration package". AgentZ tells you the folder where it saved the package. To save it in a different folder, give that folder in your request. See [Websites and content](/docs/capabilities/websites-and-content/) for more information.
