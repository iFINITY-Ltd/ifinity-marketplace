---
lastUpdated: 2026-12-05T23:27:40Z
title: "Forms"
description: "What AgentZ can do with iMIS forms: building and changing them in Form Builder, putting them on pages, testing them, and checking they are ready to launch."
describes: [src/tools/forms/**, src/services/forms/**, skills/forms/**]
sidebar:
  order: 10
---

AgentZ builds iMIS forms from a description of the fields, choices and rules you want, puts them on pages and tests them as the people who will use them.

## Building, testing and launching forms

AgentZ builds and changes iMIS forms, puts them on pages, tests them as different kinds of visitor, and checks whether they are ready to launch.

**What AgentZ does:**

- AgentZ creates and changes forms in **Form Builder** from a description of the fields, choices and rules you want.
- AgentZ adds plain questions, such as a rating or a comment, with a place to store the answers.
- AgentZ follows one rule for what works and what is safe when a form needs approval, creates an account, touches member type or membership, or runs a step after submission. It tells you which combinations iMIS cannot do, and why in iMIS's own words, and which routes do work. For a membership application it offers you each route: two forms with staff setting the member type, a step that sets the member type when staff approve (not yet proven), or **Join Now** with a separate approval form. A step that changes someone's member type or membership always waits for staff approval: AgentZ will not attach one to a form that saves without approval.
- AgentZ builds a file upload that saves to a record with many rows: set up so that each submission adds a row with its file, such as a qualification with its certificate, or so that it attaches a file to one row that already exists. Whether a test submission lands in the right row is checked separately, as for any form. iMIS does not allow a file upload inside a reusable multi-row layout, so the upload goes on its own form.
- AgentZ puts a form on a page, and finds which pages a form appears on.
- AgentZ tests a form as a signed-out visitor, as a member, or as a staff member acting on someone's behalf, including file uploads, and checks where iMIS saved the answers.
- AgentZ sets up what happens after someone submits a form, such as updating their record.
- AgentZ manages form groups, reusable multi-row layouts, the **Health Check**, and submissions waiting for approval.
- AgentZ moves forms to another iMIS site.
- AgentZ deactivates and deletes draft forms that have no submissions.
- AgentZ tells you whether a form is ready to launch, covering its pages, saved answers, notifications, approvals, security and reporting.
- AgentZ lists your forms with their fields, submissions and open gaps, and records how an existing form works before you change it. It also shows which fields you can report on from form answers.
- AgentZ tells you which form fields and controls your site supports, and compares a form with the changes you want before it edits the form.
- AgentZ shows a form's full design in **Form Builder**, previews a form without changing its design, and shows the form's earlier versions and restores one.
- AgentZ creates, changes and deletes form definitions, the records that hold a form's fields, and shows who changed a form definition.
- AgentZ records a form submission for a contact, and changes or deletes a saved submission, without opening the form on a page.
- AgentZ puts the staff browser back as it was before a staff form test, on the **On Behalf Of** contact it had before or on no contact, and checks it.
- AgentZ checks that a form can be shown on a page, and gives the settings to place it, before it puts the form on a page.
- AgentZ plans and checks the step that runs after a form is submitted, and writes the script for it, without changing the form.

**Needs your approval:**

- Before AgentZ creates, changes, converts, moves or deletes forms, form groups or multi-row layouts, restores an earlier version of a form, or approves, rejects or returns submissions or adds reviewer notes, it asks you to approve it.
- Before AgentZ sets what happens when someone submits a form, or makes test submissions that change data or send emails, it asks you to approve it.
- AgentZ does not ask you to approve putting a form on a page; it checks first that the form can be shown there, then reads the page back.
- Before AgentZ clears the **Health Check** log, it exports the log for you to review and asks you to approve clearing it once the faults are repaired. Clearing the log removes its history; it does not fix any form.
- Before AgentZ records, changes or deletes a saved form submission, it asks you to approve it.
- AgentZ does not ask you to approve clearing the **On Behalf Of** contact after a staff form test.
- Before AgentZ opens a form's preview in **Form Builder**, it asks you to approve it, because the preview can change the date the form shows as last updated.

**What AgentZ does not do:**

- AgentZ cannot solve or get around a CAPTCHA.
- AgentZ cannot delete a form that has submissions or appears on a page.
- AgentZ cannot bring across custom database code from older forms; it rebuilds the steps it supports and tells you which steps need a custom iPart or other work.
- AgentZ cannot recreate form settings or controls that it cannot reproduce exactly, such as inline lists of radio buttons or hidden fields; it tells you the alternatives.

## Examples

:::example
**Ask:** "Build a contact update form for members, with their address, phone and email, that updates their record when they submit it. Put it on the member portal's My details page."

You see a preview of the form and what happens when someone submits it, and approve it. AgentZ builds the form, places it on the page, and tests it as a member, showing you where iMIS saved the answers.
:::

:::example
**Ask:** "Is the volunteer application form ready to launch?"

You see a readiness check covering the form's pages, saved answers, notifications, approvals, security and reporting.
:::

:::faq
**Can AgentZ fill in a form that has a CAPTCHA?** No. AgentZ never solves or gets around a CAPTCHA.

**Can AgentZ show me a form it has just made or changed?** Yes. Ask AgentZ to show it to you. For a form it has made, changed or made inactive, it opens the form in Form Designer and highlights the **Form version** list, which shows whether the form is active. For a form it has just submitted, it opens **RiSE > Form Builder > Form library**, filters the list to the form and highlights the form's row, with its last submission. When it rewords a question in an event's registration questions, it opens the event's **Questions** tab and highlights the question. When it records an answer to an event question, it opens that question's responses and highlights the person's row. AgentZ can't yet show you a draft form.
:::
