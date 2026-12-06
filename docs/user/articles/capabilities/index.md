---
lastUpdated: 2026-12-05T23:27:40Z
title: "What AgentZ can do in iMIS"
description: "What AgentZ can and cannot do yet in each part of iMIS, and what it asks you to approve, from contacts and events to websites, reporting and configuration."
sidebar:
  label: "Overview"
  order: 0
sectionPages: false
---

Each page in this section covers one part of iMIS: what you can ask AgentZ to do there, what it asks you to approve first, and what it cannot do yet. The lists on each page come from the AgentZ plugin itself, so they always describe the newest release, {{fact:plugin-version}}.

:::access
AgentZ works as you, with your own iMIS permissions. To change something with AgentZ, you need the same permission in iMIS that you would need to change it yourself.
:::

## How to read each page

- **What AgentZ does** lists the work you can ask AgentZ for in that part of iMIS.
- **Needs your approval** lists the changes that AgentZ shows you as a preview first, and makes only once you approve them in your AI app. See [How work is shown and approved](/docs/ai-apps/approvals/).
- **What AgentZ does not do** lists what AgentZ cannot do yet, and what it never does, such as handling card details itself.

When a piece of work can only be done in iMIS's own screens, AgentZ either does it there, in the :term[iMIS browser] where you can watch, or gives you the steps to do it yourself.

## The parts of iMIS

- **[Contacts and organisations](/docs/capabilities/contacts-and-organisations/)**: AgentZ finds contacts and organisations, gives you an overview of a member, donor or organisation, and looks after their groups, relationships, notes and activity. AgentZ checks that it is connected to your iMIS site and looks up what kinds of records the site holds, so that it can choose the right way to answer your question.
- **[Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/)**: AgentZ sets up membership dues and products, looks after invoices, payments, subscriptions and automatic payments, and reads your finance settings.
- **[Events](/docs/capabilities/events/)**: AgentZ creates and changes events, registers and cancels attendees, records attendance, and tells you who is coming.
- **[Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/)**: AgentZ records gifts and pledges, issues receipts, manages campaigns and appeals, and estimates Gift Aid claims for you to review.
- **[Certification and CPD](/docs/capabilities/certification-and-cpd/)**: AgentZ sets up certification programmes, enrols members in them, and reads a member's certification progress.
- **[Communications](/docs/capabilities/communications/)**: AgentZ creates email templates, shows you who will receive a communication and what they will see, and sends it once you approve it.
- **[Websites and content](/docs/capabilities/websites-and-content/)**: AgentZ creates and looks after your RiSE content: pages and folders, uploaded files and images, page layouts, website themes and custom iParts. AgentZ plans and builds whole sections of a website at once, such as member portals, microsites, dashboards, campaign pages and checkout pages. It also creates test websites, moves work between iMIS sites and installs BuildHub apps. AgentZ adds, changes and removes iParts on your content pages, from text and query lists to charts, reports, forms and panels. AgentZ looks after your website navigation, shortcuts and redirects. AgentZ publishes pages, folders and navigation through iMIS's own publish step in the iMIS browser, and checks the result. AgentZ builds dashboard pages for staff, members or the public from your queries, charts and lists, and checks that they display. AgentZ looks after your content tags and tagged list formats, and tags pages so that they appear in tagged lists. AgentZ looks after the user-defined fields on content records and fills in their values. **AgentZ Design** keeps your organisation's brand as a design set, with its colours, fonts, logo and writing style, and AgentZ applies it to the pages, themes and other visual content it creates.
- **[Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/)**: AgentZ moves an existing public website into iMIS RiSE. It reads the old site, plans where each page goes, and creates the pages, images and navigation once you approve each batch.
- **[Queries and reports](/docs/capabilities/queries-and-reports/)**: AgentZ finds and runs your saved IQA queries, and builds or changes queries for you from a plain description of the list or report you want. AgentZ creates formatted Reporting Services reports from a query or from several sets of data, puts them on a page, and checks that they display and export.
- **[Forms](/docs/capabilities/forms/)**: AgentZ builds and changes iMIS forms, puts them on pages, tests them as different kinds of visitor, and checks whether they are ready to launch.
- **[Imports and data quality](/docs/capabilities/imports-and-data-quality/)**: AgentZ adds up to 50 contacts without a file, posts and rolls back import batches, and checks what an import did. AgentZ finds possible duplicate contacts and organisations, and merges them once you review them.
- **[Custom data](/docs/capabilities/custom-data/)**: AgentZ creates custom business objects, the tables behind custom panels, with their fields, drop-down lists and access settings. AgentZ lays out panels in **Panel Designer** over your business objects. AgentZ reads and changes the records stored in your custom panels. AgentZ reads and changes the values in the general lookup tables of iMIS.
- **[Automation and workflows](/docs/capabilities/automation-and-workflows/)**: AgentZ creates **Process Automation** tasks, runs them, and reads their logs to explain what happened. AgentZ shows you the tasks and work items waiting in the older workflow queue of iMIS.
- **[System setup and security](/docs/capabilities/system-setup-and-security/)**: AgentZ reads and changes some of the core settings of iMIS, such as customer types, cultures, translated phrases and **Settings > RiSE > Recent history**. AgentZ shows you a user's sign-in and security details, looks after sign-in accounts, and adds or removes a user's roles.
- **[Advertising](/docs/capabilities/advertising/)**: AgentZ sets up advertising, manages media orders and creative files, and posts orders to billing.

:::example
**Ask:** "What can AgentZ do with events in iMIS, and what can't it do yet?"

Your AI app answers from the same lists as these pages, for the version of AgentZ you have.
:::

## Finding a task

This list has every task you can ask AgentZ for, {{fact:plugin-task-count}} in all. Search it for what you want to do, or narrow it to one part of iMIS, one type of task, or the tasks that move money.

- **Type** says what the task does in iMIS: **Read** only looks, **Create** adds a record, **Update** changes one, **Delete** removes one, and **Run** starts a process, such as posting a batch or sending an email.
- **Money** marks a task that pays, refunds, bills, adjusts or reverses money in iMIS.
- **Area** links to the page for that part of iMIS, which says what AgentZ asks you to approve there and what it cannot do yet.

:::task-finder
| Task | Area | Type | Money |
| --- | --- | --- | --- |
| Find a contact by name, email address or iMIS ID | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Check whether a person is already in iMIS before you add them | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See the full picture of a member before you change anything | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See the full picture of an organisation and its contacts | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See a donor's giving, pledges and Gift Aid declarations | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See a contact's subscriptions, invoices, payments and balance | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Find prospects who already spend money with you but have not joined | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Create a contact | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Create |  |
| Change a contact's details | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| Remove a contact, or retire a contact who has history | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Delete |  |
| Change a contact's customer type, such as from non-member to member | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| See a contact's notes, images and salutations | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See who changed a contact's notes, images or salutations | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Add a note, image or salutation to a contact | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Create |  |
| Change a contact's note, image or salutation | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| Delete a contact's note, image or salutation | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Delete |  |
| See your **Settings > Contacts** values | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| List groups, committees, chapters and group classes | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See committee minutes and committee positions | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See who is in a group, committee or chapter | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See who changed a group or a group member | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Add a member to a committee or chapter | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Create |  |
| Add up to 200 members to a group at once | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Create |  |
| Change a group member's position or term | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| Remove a member from a group | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Delete |  |
| Create a committee, chapter or other group | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Create |  |
| Add committee minutes | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Create |  |
| Change committee minutes | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| Delete a group | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Delete |  |
| Delete committee minutes | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Delete |  |
| Check committees for committee positions that are not active | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Make a committee's inactive positions active | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| See your **Settings > Membership** values | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Change your **Settings > Membership** values | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| See who may manage chapter memberships | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Change who may manage chapter memberships | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| See a contact's relationships and organisation links | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| List relationship types | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Change a relationship type | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| Delete a relationship type | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Delete |  |
| Make someone a Company Administrator for an organisation | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| Change a contact's relationships | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| See a contact's activity and interactions | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| List activity and interaction types | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Log an activity, such as a call, for a contact | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Create |  |
| Delete a logged activity | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Delete |  |
| Add an activity or interaction type | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Create |  |
| Change an activity or interaction type | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| Delete an activity or interaction type | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Delete |  |
| See the engagement score models set up in iMIS | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See a member's engagement scores | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See a member's recent activity, groups, subscriptions and scores together | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Check AgentZ is connected, and which AgentZ and iMIS versions run | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Ask what AgentZ can and cannot do in an area of iMIS | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See which iMIS modules and kinds of record AgentZ covers | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See which kinds of record your iMIS site holds, and their fields | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| List records of a kind AgentZ supports, by the conditions that kind allows | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Read a record of a kind AgentZ supports in full, by its type and ID | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See the change history of a record, where iMIS keeps one for its kind | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Create a kind of iMIS record that has no task of its own | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Create |  |
| Change a kind of iMIS record that has no task of its own | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Update |  |
| Delete a kind of iMIS record that has no task of its own | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Delete |  |
| Show what AgentZ just changed on its iMIS screen | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Find and carry on earlier AgentZ work and its decisions | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| See a page of your site as a visitor or a signed-in member | [Contacts and organisations](/docs/capabilities/contacts-and-organisations/) | Read |  |
| Pay an open invoice by cash or cheque | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| Pay an open invoice by card through Pay Central | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| Pay a pledge instalment by cash or cheque | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| Set up a pledge that is paid in instalments | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| Take a one-off card donation through Pay Central | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| Check your recurring donation page is ready to take donations | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Check that a donor's recurring donation sign-up went through | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Find a payment and see who changed it | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Change a payment's details | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update | Yes |
| Delete a payment | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete | Yes |
| Reverse a payment | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update | Yes |
| Unapply a payment that was put on the wrong invoice | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update | Yes |
| Pay an owed invoice in full from an **Open Credit** | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update | Yes |
| Move a payment to the right invoice or contact | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update | Yes |
| Return a paid order | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update | Yes |
| Refund the payment for a returned order | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| Refund a cancelled paid event registration | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| Create a bill-me order for one or more products | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| See invoices, billing logs and prorating schedules | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See who changed a billing log, prorating schedule or scheduled payment | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Look up an order by its order number | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Create a prorating schedule or a scheduled payment | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Change a prorating schedule's monthly rates, or a scheduled payment | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Delete a prorating schedule or a scheduled payment | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| List scheduled payments for pledges, subscriptions and instalments | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See orders and order stage notification logs | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Add an order stage notification log | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Change an order stage notification log | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Delete an order stage notification log | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| Create an order for a contact | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| Work out the prices on an order before you place it | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Run |  |
| Send an order confirmation, event confirmation or tribute notification | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Run |  |
| Add a subscription to a contact | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Add a subscription and bill it on a new or existing invoice | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create | Yes |
| Renew a contact's subscription | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update | Yes |
| Change a subscription's dates or **Paid Through** date | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Cancel a contact's subscription | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Reinstate a cancelled subscription | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Move a subscription to another contact | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Delete a subscription | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete | Yes |
| See a contact's automatic payments and collection messages | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Check a contact's UK Direct Debit set-up | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See automatic payment accounts and instructions | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Set up an automatic payment for a contact | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Change a contact's automatic payment | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Cancel a contact's automatic payment | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Delete an automatic payment account or instruction | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| Send due membership renewals for automatic payment | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Run | Yes |
| Bill and collect recurring donations that are due | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Run | Yes |
| Collect the results of processed automatic payments | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Run | Yes |
| Send an automatic payment batch for collection | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Run | Yes |
| See automatic payment batch logs | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Add an automatic payment batch log | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Change an automatic payment batch log | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Delete an automatic payment batch log | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| See whether recurring donations and auto-renewing memberships are allowed | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Allow or turn off recurring donations and auto-renewing memberships | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| See which payment gateways your site uses | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Check your site is ready for Pay Central card payments on a web page | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Check a payment method works with its payment gateway | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Run |  |
| List payment methods and payment method sets | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See your **Settings > Finance > General** values | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See GL accounts, VAT rules, tax schedules, price sheets and payment terms | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See who changed a GL account, tax schedule or payment method | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Add a GL account, VAT rule, tax schedule, price sheet or payment method | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Change a GL account, VAT rule, tax schedule, price sheet or payment terms | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Delete a GL account, VAT rule, tax schedule, price sheet or payment method | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| Start a GL export | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Run |  |
| See products, prices and billing cycles in the item catalogue | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See what a contact would pay for a product | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See who changed a product, price or billing cycle | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Add a product, price or billing cycle | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Change a product, price or billing cycle, and see every linked price | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Delete a product, item class or billing cycle | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| Set up a membership dues structure | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Remove a membership dues structure that nothing uses | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| Set up a one-off joining fee for new members | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| See delivery methods, freight rates, order types and promotions | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See who changed a delivery method, freight rate or promotion | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Add a delivery method, freight rate, order type or promotion | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Change a delivery method, freight rate, order type or promotion | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Delete a delivery method, freight rate, order type or promotion | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| Find a contact's shopping cart and see what is in it | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| See who changed a shopping cart | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Read |  |
| Create a shopping cart for a contact | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Create |  |
| Change what is in a contact's shopping cart | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Update |  |
| Remove one item from a contact's shopping cart | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| Delete a contact's shopping cart | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Delete |  |
| Check out a contact's shopping cart | [Billing, payments and orders](/docs/capabilities/billing-payments-and-orders/) | Run | Yes |
| List upcoming events with places left | [Events](/docs/capabilities/events/) | Read |  |
| See an event's details, sessions, prices and cancellation fee | [Events](/docs/capabilities/events/) | Read |  |
| See the answers registrants gave to an event's questions | [Events](/docs/capabilities/events/) | Read |  |
| See your **Settings > Events > General** values | [Events](/docs/capabilities/events/) | Read |  |
| Create an event with its options, sessions and prices | [Events](/docs/capabilities/events/) | Create |  |
| Copy an existing event to a new event code | [Events](/docs/capabilities/events/) | Create |  |
| Change an event's details, dates, capacity, prices or cancellation fee | [Events](/docs/capabilities/events/) | Update |  |
| Add registration options or sessions to an existing event | [Events](/docs/capabilities/events/) | Create |  |
| Ask an event's registrants questions, such as dietary needs | [Events](/docs/capabilities/events/) | Update |  |
| Choose which page staff and the public see for an event | [Events](/docs/capabilities/events/) | Update |  |
| Show or hide an event's sessions and options on your website | [Events](/docs/capabilities/events/) | Update |  |
| Cancel or remove an event | [Events](/docs/capabilities/events/) | Delete | Yes |
| See an event's rooms, equipment and staff resources | [Events](/docs/capabilities/events/) | Read |  |
| Add a resource type, such as a room, equipment or staff role | [Events](/docs/capabilities/events/) | Create |  |
| Change an event resource type | [Events](/docs/capabilities/events/) | Update |  |
| Delete an event resource type | [Events](/docs/capabilities/events/) | Delete |  |
| Assign a room, equipment or staff to an event session | [Events](/docs/capabilities/events/) | Create |  |
| Change a resource assigned to an event session | [Events](/docs/capabilities/events/) | Update |  |
| Take a resource off an event session | [Events](/docs/capabilities/events/) | Delete |  |
| List who is registered for an event | [Events](/docs/capabilities/events/) | Read |  |
| See a contact's event registration and the invoice to quote | [Events](/docs/capabilities/events/) | Read |  |
| Reconcile an event's registrations, invoices and balances | [Events](/docs/capabilities/events/) | Read |  |
| Register a contact for an event | [Events](/docs/capabilities/events/) | Create | Yes |
| Ask iMIS to put a contact on an event's waiting list | [Events](/docs/capabilities/events/) | Create | Yes |
| Book optional sessions for someone already registered | [Events](/docs/capabilities/events/) | Create | Yes |
| Cancel an event registration | [Events](/docs/capabilities/events/) | Update | Yes |
| Record attendance and credits for an event session | [Events](/docs/capabilities/events/) | Update |  |
| Hand a registration to another person or move it to another event | [Events](/docs/capabilities/events/) | Update | Yes |
| Record and post a cash gift, with a soft credit or tribute | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Create | Yes |
| Issue a receipt for a gift, or send it by email | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Create |  |
| See a gift receipt | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Read |  |
| Check whether iMIS sent an emailed gift receipt | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Read |  |
| Void a gift receipt, and reissue it | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Update |  |
| Change the date of a receipted gift | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Update | Yes |
| Delete a gift receipt record | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Delete |  |
| Check whether a donor has a Gift Aid declaration | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Read |  |
| Estimate a tax year's Gift Aid claim and list its gifts | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Read |  |
| List campaigns, appeals, source codes and solicitations | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Read |  |
| See who changed a campaign, appeal, source code or solicitation | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Read |  |
| Create a campaign, appeal, source code or solicitation | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Create |  |
| Change a campaign, appeal, source code or solicitation | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Update |  |
| Delete a campaign, appeal, source code or solicitation | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Delete |  |
| See premiums, premium sets, tribute types and the gift adjustment log | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Read |  |
| See who changed premium or tribute type setup | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Read |  |
| Set up a premium, premium set, premium rule or tribute type | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Create |  |
| Change a premium, premium set, premium rule or tribute type | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Update |  |
| Delete a premium, premium set, premium rule or tribute type | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Delete |  |
| Look up which premiums and premium rules apply to a gift | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Run |  |
| See your **Settings > Fundraising > General** values | [Fundraising and Gift Aid](/docs/capabilities/fundraising-and-gift-aid/) | Read |  |
| List and search your certification programmes | [Certification and CPD](/docs/capabilities/certification-and-cpd/) | Read |  |
| See certification components, groups, locations and unit types | [Certification and CPD](/docs/capabilities/certification-and-cpd/) | Read |  |
| See who changed certification setup | [Certification and CPD](/docs/capabilities/certification-and-cpd/) | Read |  |
| Create a certification programme, component, group, location or unit type | [Certification and CPD](/docs/capabilities/certification-and-cpd/) | Create |  |
| Change a certification programme, component, group, location or unit type | [Certification and CPD](/docs/capabilities/certification-and-cpd/) | Update |  |
| Remove a certification programme, component, group, location or unit type | [Certification and CPD](/docs/capabilities/certification-and-cpd/) | Delete |  |
| See your certification settings, such as grace periods | [Certification and CPD](/docs/capabilities/certification-and-cpd/) | Read |  |
| Enrol a member in a certification programme | [Certification and CPD](/docs/capabilities/certification-and-cpd/) | Create |  |
| See a member's certification record and progress | [Certification and CPD](/docs/capabilities/certification-and-cpd/) | Read |  |
| Find an email template and see who it sends to | [Communications](/docs/capabilities/communications/) | Read |  |
| Create an email template, including one that lists query results | [Communications](/docs/capabilities/communications/) | Create |  |
| Change an email template's subject, wording, sender or recipients | [Communications](/docs/capabilities/communications/) | Update |  |
| Delete an email template | [Communications](/docs/capabilities/communications/) | Delete |  |
| See your communications setup: templates, messages and notification sets | [Communications](/docs/capabilities/communications/) | Read |  |
| See notification sets, messages and communication types | [Communications](/docs/capabilities/communications/) | Read |  |
| See who changed a notification set, message or communication type | [Communications](/docs/capabilities/communications/) | Read |  |
| Set up a notification set, message or communication type | [Communications](/docs/capabilities/communications/) | Create |  |
| Change a notification set, message or communication type | [Communications](/docs/capabilities/communications/) | Update |  |
| Delete a notification set, message or communication type | [Communications](/docs/capabilities/communications/) | Delete |  |
| Check which notifications a notification set finds for a contact | [Communications](/docs/capabilities/communications/) | Read |  |
| See an event or product template | [Communications](/docs/capabilities/communications/) | Read |  |
| Change an event or product template | [Communications](/docs/capabilities/communications/) | Update |  |
| Preview who a communication goes to and how it looks | [Communications](/docs/capabilities/communications/) | Read |  |
| Send an email template to up to 500 recipients | [Communications](/docs/capabilities/communications/) | Run |  |
| Send one email message to one email address | [Communications](/docs/capabilities/communications/) | Run |  |
| Record a communication on a contact without sending an email | [Communications](/docs/capabilities/communications/) | Create |  |
| See a contact's communication preferences and communications received | [Communications](/docs/capabilities/communications/) | Read |  |
| Browse your content folders and pages | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See the stored content of one iPart on a page | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Create a content page or content folder | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Change a page's name, description, layout or page settings | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Restore a page from the backup AgentZ took before changing it | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Change who can open a page: staff, signed-in users, everyone or one group | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Move a page or folder to the **Recycle Bin** | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Bring in a single page exported from another iMIS site | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Upload a document, such as a PDF, for people to download | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Add an image to the iMIS image library | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Check that an uploaded file downloads for site visitors | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Delete an uploaded file once nothing links to it | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Create a page layout, such as a grid of rows and columns | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| See how an existing page layout is laid out | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Bring in a page layout exported from another iMIS site | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| List the website themes on your site | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Download a theme's files so you can change them | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Check a theme's files before they are uploaded | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Preview a theme built from your **AgentZ Design** set | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Create a website theme from your design set or your own files | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Change a website theme's style sheets, fonts or images | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Restore a website theme from a backup | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Publish a website theme | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Delete a website theme | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Start a custom iPart project in your AI app's workspace | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Check a custom iPart package before it is installed | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Install or replace a custom iPart | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Uninstall a custom iPart | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Bring in a custom iPart exported from another iMIS site | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| See publishing servers, content authority groups and the workflow queue | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See a profile of your site's folders, menus, layouts and themes | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Check the addresses and search settings of your public sitemap | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Check how a page displays for staff, visitors or a member | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See how a page looks on a phone or a tablet | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Find which tiles on a page or dashboard are slow | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Build a member portal, microsite or campaign pages in one go | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Add new parts to an existing page | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Check a reusable site package plan without saving it | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See the site package plans saved in iMIS | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Save a reusable site package plan in iMIS | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Change a saved site package plan | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Delete a saved site package plan | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Plan the parts of a new microsite or member portal | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See how your websites are set up | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Create a test website in **Manage websites** | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Remove a test website that AgentZ created | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Put a theme on a website | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Publish a new test website or a website's theme change | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Check that a website shows its theme | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See your website layouts, website templates and theme records | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Create a website layout, website template or theme record | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Change a website layout, website template or theme record | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Delete a website layout or theme record | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Package pages, queries, forms and panels to move to another site | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Stop a configuration package that is still being made | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Publish a configuration package as a BuildHub app | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Compare two iMIS sites, such as staging and production | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Install a configuration package on another iMIS site | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Undo a configuration package install | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Check the pages a configuration package installed | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Install a BuildHub app and follow the install | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Pick up a BuildHub app install that was interrupted | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Stop a BuildHub app install | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Repair the status of a stopped BuildHub app install and release what it was holding | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Mark an older unfinished BuildHub app install as interrupted | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Repair the record AgentZ keeps of running BuildHub app installs | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| List the iPart types you can add to a page | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See the iParts on a page and their settings | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Copy an iPart's set-up to reuse on other pages | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Add an iPart, such as a query list, chart or panel, to a page | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Change the HTML in a content iPart | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Change an iPart's settings as in its **Configure** dialog | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Remove an iPart from a page | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Add a panel to every event, for staff, the public or both | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Follow an event panel change and see how it ended | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Carry on adding event panels after an interruption | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Stop an event panel change between two steps | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Take event panels away and put the standard event pages back | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Build a checkout page and its order confirmation page | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Build a **Give Now** recurring donation page | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Build a standalone page for one event | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| See your sitemap and sidebar menu items | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Add a page to the site's menu | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Bring in menu items exported from another iMIS site | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Move a menu item before or after another, or under another menu | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| See your menu items and redirect rules together | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See your shortcuts in **Manage shortcuts** | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Create a **Custom** shortcut to a page | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Change where a **Custom** or **Editable** shortcut points | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Delete a **Custom** shortcut | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Make a website's shortcut changes take effect straight away | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Add a redirect rule to an iMIS record | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Change a redirect rule on an iMIS record | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Delete a redirect rule from an iMIS record | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Publish a page or content folder | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Launch pages: publish them, add them to menus and check they display | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| Publish pages again through **Content Designer** | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| See the result of a page display check that is still running | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Build a set of dashboard pages from your queries and charts | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Publish a dashboard and check that each page displays | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| See your content tags | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See the change history of a content tag | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Add a content tag on the iMIS **Tags** screen | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Delete a content tag that has no tags under it | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| See which tags a page has | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Add or remove tags on a page so it shows in a tagged list | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Set the image a tagged list shows beside a page | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| See your tagged list formats | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Create a tagged list format | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Delete a tagged list format | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Get the steps to make a custom tagged list format display | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Check that a custom tagged list format displays on its page | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Test that your site can save a tagged list format, with a format it then removes | [Websites and content](/docs/capabilities/websites-and-content/) | Run |  |
| List the user-defined fields on content records | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See where user-defined fields are used, and which kinds AgentZ supports | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Create a user-defined field for content records | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Delete a user-defined field | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| See the user-defined field values on a content record | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Set user-defined field values on a content record | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| See your design set and where each setting came from | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| See which brand materials are still missing | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| List your design sets for microsites and sub-brands | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Change your brand colours, fonts, logo or writing style | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Create a design set for a microsite or sub-brand | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| Reset your main design set, or remove a sub-brand set | [Websites and content](/docs/capabilities/websites-and-content/) | Delete |  |
| Copy missing design sets from another AgentZ licence on this iMIS site | [Websites and content](/docs/capabilities/websites-and-content/) | Create |  |
| See which kinds of content AgentZ applies your brand to | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Turn a pattern from your brand's examples into page markup | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Find content AgentZ made that shows an older or another site's brand | [Websites and content](/docs/capabilities/websites-and-content/) | Read |  |
| Re-apply your current brand to content AgentZ made earlier | [Websites and content](/docs/capabilities/websites-and-content/) | Update |  |
| Save a website migration project in iMIS | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Create |  |
| See your website migration projects | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Read |  |
| Read the public pages of the website you are moving | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Read |  |
| Preview the content AgentZ takes from an old site's page | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Read |  |
| Capture an old website's brand colours and fonts | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Read |  |
| Sort an old site's pages into types such as articles and events | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Read |  |
| Plan where each page of the old site goes in iMIS | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Read |  |
| Create a batch of migrated pages, folders, images and menu items | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Create |  |
| Undo a batch of migrated pages | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Delete |  |
| Check that migrated pages display and their addresses work | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Read |  |
| See what is left to do before a migrated site launches | [Migrating a website into iMIS](/docs/capabilities/migrating-a-website-into-imis/) | Read |  |
| Find a saved query, and see whether other systems and websites may run it | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| Run a saved query and see its rows | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| Save every row of a query as a CSV file on your computer | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| Change whether other systems and websites may run a query | [Queries and reports](/docs/capabilities/queries-and-reports/) | Update |  |
| See how an existing query is built, in plain terms | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| See which fields a data source offers before building a query | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| Plan the query and iParts behind a page that shows query results | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| Build a new IQA query from a description | [Queries and reports](/docs/capabilities/queries-and-reports/) | Create |  |
| Change an existing query in place, so its pages keep working | [Queries and reports](/docs/capabilities/queries-and-reports/) | Update |  |
| Put a query back as it was before AgentZ changed it | [Queries and reports](/docs/capabilities/queries-and-reports/) | Update |  |
| Replace a query with a new one and point the pages you name at it | [Queries and reports](/docs/capabilities/queries-and-reports/) | Update |  |
| Refresh a query changed outside AgentZ so it runs its newest design | [Queries and reports](/docs/capabilities/queries-and-reports/) | Update |  |
| Copy an IQA query | [Queries and reports](/docs/capabilities/queries-and-reports/) | Create |  |
| Move a query to another folder | [Queries and reports](/docs/capabilities/queries-and-reports/) | Update |  |
| Delete a query, and the folder AgentZ made for it | [Queries and reports](/docs/capabilities/queries-and-reports/) | Delete |  |
| Import a query from an iMIS export file | [Queries and reports](/docs/capabilities/queries-and-reports/) | Create |  |
| Make an iMIS export file of a query design | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| See the saved IQA prompt definitions and who changed them | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| Add a saved IQA prompt definition | [Queries and reports](/docs/capabilities/queries-and-reports/) | Create |  |
| Change a saved IQA prompt definition | [Queries and reports](/docs/capabilities/queries-and-reports/) | Update |  |
| Delete a saved IQA prompt definition | [Queries and reports](/docs/capabilities/queries-and-reports/) | Delete |  |
| List your Reporting Services reports and see how one is built | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| Create a formatted report from a description of its layout | [Queries and reports](/docs/capabilities/queries-and-reports/) | Create |  |
| Change an existing formatted report from a description of the change | [Queries and reports](/docs/capabilities/queries-and-reports/) | Update |  |
| Upload a report layout file you already have | [Queries and reports](/docs/capabilities/queries-and-reports/) | Create |  |
| Copy an existing Reporting Services report | [Queries and reports](/docs/capabilities/queries-and-reports/) | Create |  |
| Remove a report that no page uses any more | [Queries and reports](/docs/capabilities/queries-and-reports/) | Delete |  |
| Check a report displays and exports, and save its PDF or Excel file | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| Run a staff-only report in the iMIS browser | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| Preview a change to the report format settings without making it | [Queries and reports](/docs/capabilities/queries-and-reports/) | Read |  |
| List your forms with their fields, submissions and open gaps | [Forms](/docs/capabilities/forms/) | Read |  |
| Record how an existing form works before you change it | [Forms](/docs/capabilities/forms/) | Read |  |
| Plan a form and see which routes iMIS supports for it | [Forms](/docs/capabilities/forms/) | Read |  |
| Check which form fields and controls your site supports | [Forms](/docs/capabilities/forms/) | Read |  |
| Compare a form with the changes you want before editing it | [Forms](/docs/capabilities/forms/) | Read |  |
| See a form's full design in **Form Builder** | [Forms](/docs/capabilities/forms/) | Read |  |
| Build a new form in **Form Builder** | [Forms](/docs/capabilities/forms/) | Create |  |
| Change a form's fields, layout or rules | [Forms](/docs/capabilities/forms/) | Update |  |
| Deactivate a draft form | [Forms](/docs/capabilities/forms/) | Update |  |
| Delete a draft form that has no submissions | [Forms](/docs/capabilities/forms/) | Delete |  |
| Convert a form to **Advanced** mode | [Forms](/docs/capabilities/forms/) | Update |  |
| Preview a form without changing its design | [Forms](/docs/capabilities/forms/) | Run |  |
| See the earlier versions of a form | [Forms](/docs/capabilities/forms/) | Read |  |
| Restore an earlier version of a form | [Forms](/docs/capabilities/forms/) | Update |  |
| See who changed a form definition | [Forms](/docs/capabilities/forms/) | Read |  |
| Create a form definition | [Forms](/docs/capabilities/forms/) | Create |  |
| Change a form definition | [Forms](/docs/capabilities/forms/) | Update |  |
| Delete a form definition that has no submissions | [Forms](/docs/capabilities/forms/) | Delete |  |
| Record a form submission for a contact | [Forms](/docs/capabilities/forms/) | Create |  |
| Change a saved form submission | [Forms](/docs/capabilities/forms/) | Update |  |
| Delete a saved form submission | [Forms](/docs/capabilities/forms/) | Delete |  |
| Plan and check the step that runs after a form is submitted | [Forms](/docs/capabilities/forms/) | Read |  |
| Check that a form can be shown on a page | [Forms](/docs/capabilities/forms/) | Read |  |
| Find which pages a form appears on | [Forms](/docs/capabilities/forms/) | Read |  |
| Check how a form page looks to a visitor or member | [Forms](/docs/capabilities/forms/) | Read |  |
| Try a form's show and hide rules without submitting it | [Forms](/docs/capabilities/forms/) | Read |  |
| Test a form by submitting it as a visitor, member or staff member | [Forms](/docs/capabilities/forms/) | Create |  |
| Put the **On Behalf Of** contact back after a staff form test | [Forms](/docs/capabilities/forms/) | Update |  |
| Check what a form submission saved, sent and created | [Forms](/docs/capabilities/forms/) | Read |  |
| Check a form page's security, spam protection and privacy | [Forms](/docs/capabilities/forms/) | Read |  |
| See which fields you can report on from form answers | [Forms](/docs/capabilities/forms/) | Read |  |
| Check whether a form is ready to launch | [Forms](/docs/capabilities/forms/) | Read |  |
| See form submissions waiting for approval | [Forms](/docs/capabilities/forms/) | Read |  |
| Add reviewer notes to a form submission waiting for approval | [Forms](/docs/capabilities/forms/) | Update |  |
| Approve, reject or return a form submission | [Forms](/docs/capabilities/forms/) | Update |  |
| See the forms **Health Check** and its errors | [Forms](/docs/capabilities/forms/) | Read |  |
| Export the forms **Health Check** log | [Forms](/docs/capabilities/forms/) | Read |  |
| Clear the forms **Health Check** log once the faults are repaired | [Forms](/docs/capabilities/forms/) | Delete |  |
| List form groups and the forms in each | [Forms](/docs/capabilities/forms/) | Read |  |
| Create a form group | [Forms](/docs/capabilities/forms/) | Create |  |
| Rename a form group or change whether it needs approval | [Forms](/docs/capabilities/forms/) | Update |  |
| Delete a form group and move its forms to **General** | [Forms](/docs/capabilities/forms/) | Delete |  |
| List the reusable multi-row layouts used on forms | [Forms](/docs/capabilities/forms/) | Read |  |
| Create a reusable multi-row layout for forms | [Forms](/docs/capabilities/forms/) | Create |  |
| Change a reusable multi-row layout | [Forms](/docs/capabilities/forms/) | Update |  |
| Delete a reusable multi-row layout | [Forms](/docs/capabilities/forms/) | Delete |  |
| List import batches, import file types and their logs | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Read |  |
| See who changed an import batch | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Read |  |
| Explain why an import failed | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Read |  |
| Check that the records an import created exist | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Read |  |
| Compare imported contacts, gifts and orders with the batch | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Read |  |
| Import up to 50 contacts without a file | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Create |  |
| Create an import batch record | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Create |  |
| Change an import batch record | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Update |  |
| Delete an import batch record | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Delete |  |
| Post an import batch that iMIS has checked | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Run | Yes |
| Retry an import batch that failed | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Run | Yes |
| Roll back an import of contacts | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Delete |  |
| List your duplicate rules | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Read |  |
| Find possible duplicate contacts and organisations | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Read |  |
| Merge two duplicate contacts | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Run |  |
| Merge two duplicate organisations | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Run |  |
| Mark two contacts as not being duplicates | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Update |  |
| Check the status of a contact merge | [Imports and data quality](/docs/capabilities/imports-and-data-quality/) | Read |  |
| List your business objects and see one's fields | [Custom data](/docs/capabilities/custom-data/) | Read |  |
| Create a business object to hold custom panel data | [Custom data](/docs/capabilities/custom-data/) | Create |  |
| Create a contact table with calculated fields beside it | [Custom data](/docs/capabilities/custom-data/) | Create |  |
| Build an **Expression Builder** business object in the **Business Object Designer** | [Custom data](/docs/capabilities/custom-data/) | Create |  |
| Change a business object's fields, drop-down lists or access | [Custom data](/docs/capabilities/custom-data/) | Update |  |
| Bring in a business object exported from another iMIS site | [Custom data](/docs/capabilities/custom-data/) | Create |  |
| Test a business object with a temporary record it then removes | [Custom data](/docs/capabilities/custom-data/) | Run |  |
| Delete a business object that nothing uses any more | [Custom data](/docs/capabilities/custom-data/) | Delete |  |
| Restore a deleted business object from the **Recycle Bin** | [Custom data](/docs/capabilities/custom-data/) | Update |  |
| Purge a deleted business object from the **Recycle Bin** | [Custom data](/docs/capabilities/custom-data/) | Delete |  |
| List your **Panel Designer** layouts and see one's fields | [Custom data](/docs/capabilities/custom-data/) | Read |  |
| Lay out a new panel over a business object | [Custom data](/docs/capabilities/custom-data/) | Create |  |
| Change a panel's layout | [Custom data](/docs/capabilities/custom-data/) | Update |  |
| Delete a panel layout | [Custom data](/docs/capabilities/custom-data/) | Delete |  |
| List your custom panels and what each one holds | [Custom data](/docs/capabilities/custom-data/) | Read |  |
| Check which panel fields queries and pages can use | [Custom data](/docs/capabilities/custom-data/) | Read |  |
| See the records stored in a custom panel | [Custom data](/docs/capabilities/custom-data/) | Read |  |
| Add a record to a custom panel | [Custom data](/docs/capabilities/custom-data/) | Create |  |
| Change a record in a custom panel | [Custom data](/docs/capabilities/custom-data/) | Update |  |
| Remove a record from a custom panel | [Custom data](/docs/capabilities/custom-data/) | Delete |  |
| List the general lookup tables and their values | [Custom data](/docs/capabilities/custom-data/) | Read |  |
| See who changed a lookup table value | [Custom data](/docs/capabilities/custom-data/) | Read |  |
| Add a value to a general lookup table | [Custom data](/docs/capabilities/custom-data/) | Create |  |
| Change a value in a general lookup table | [Custom data](/docs/capabilities/custom-data/) | Update |  |
| Remove a value from a general lookup table | [Custom data](/docs/capabilities/custom-data/) | Delete |  |
| List **Process Automation** tasks and their settings | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Read |  |
| See who changed a **Process Automation** task | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Read |  |
| Find tasks that have a trigger on but never run | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Read |  |
| Create a **Process Automation** task that emails or runs a job | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Create |  |
| Test a task design with a switched-off copy it then removes | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Run |  |
| Change a task's schedule, trigger or action | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Update |  |
| Delete a **Process Automation** task | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Delete |  |
| Pause a **Process Automation** task | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Update |  |
| Resume a paused **Process Automation** task | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Update |  |
| Run a **Process Automation** task now | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Run |  |
| Read a task's logs and explain why it failed | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Read |  |
| List workflow tasks, pending work items and participants | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Read |  |
| Get the steps to clear a stuck workflow task or work item | [Automation and workflows](/docs/capabilities/automation-and-workflows/) | Read |  |
| Look up core settings, such as customer types, cultures and phrases | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| See how iMIS defines a kind of record in its data model | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| See who changed a customer type, culture or translated phrase | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| Add a customer type, culture or translated phrase | [System setup and security](/docs/capabilities/system-setup-and-security/) | Create |  |
| Add a diagnostic message to the iMIS log | [System setup and security](/docs/capabilities/system-setup-and-security/) | Create |  |
| Change a customer type, culture or translated phrase | [System setup and security](/docs/capabilities/system-setup-and-security/) | Update |  |
| Remove a customer type, culture or translated phrase | [System setup and security](/docs/capabilities/system-setup-and-security/) | Delete |  |
| See your **Settings > RiSE > Recent history** values | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| Change your **Settings > RiSE > Recent history** values | [System setup and security](/docs/capabilities/system-setup-and-security/) | Update |  |
| See whether a contact has a sign-in account | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| See a user's security roles | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| List the security roles set up in iMIS | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| See who changed a user's sign-in account | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| Get the steps to check who can open a protected page | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| Create a sign-in account for a contact | [System setup and security](/docs/capabilities/system-setup-and-security/) | Create |  |
| Delete a contact's sign-in account | [System setup and security](/docs/capabilities/system-setup-and-security/) | Delete |  |
| Give a user a security role | [System setup and security](/docs/capabilities/system-setup-and-security/) | Update |  |
| Remove a security role from a user | [System setup and security](/docs/capabilities/system-setup-and-security/) | Update |  |
| Look up a membership login by its ID | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| See who changed a membership login | [System setup and security](/docs/capabilities/system-setup-and-security/) | Read |  |
| Add a membership login | [System setup and security](/docs/capabilities/system-setup-and-security/) | Create |  |
| Change a membership login | [System setup and security](/docs/capabilities/system-setup-and-security/) | Update |  |
| Delete a membership login | [System setup and security](/docs/capabilities/system-setup-and-security/) | Delete |  |
| See an overview of your advertising setup and orders | [Advertising](/docs/capabilities/advertising/) | Read |  |
| See media assets, issue dates, ad sizes and rate cards | [Advertising](/docs/capabilities/advertising/) | Read |  |
| See who changed advertising setup or a media order | [Advertising](/docs/capabilities/advertising/) | Read |  |
| Add a media asset, ad size, rate card, sales rep or territory | [Advertising](/docs/capabilities/advertising/) | Create |  |
| Change a media asset, ad size, rate card, sales rep or territory | [Advertising](/docs/capabilities/advertising/) | Update |  |
| Delete a media asset, ad size, rate card, sales rep or territory | [Advertising](/docs/capabilities/advertising/) | Delete |  |
| Check you have everything needed to take a media order | [Advertising](/docs/capabilities/advertising/) | Read |  |
| Check available ad space for an issue and ad size | [Advertising](/docs/capabilities/advertising/) | Read |  |
| List media orders and see an order's details | [Advertising](/docs/capabilities/advertising/) | Read |  |
| Create a media order | [Advertising](/docs/capabilities/advertising/) | Create |  |
| Change a media order, such as its rate card or size, and reprice it | [Advertising](/docs/capabilities/advertising/) | Update |  |
| Delete a media order | [Advertising](/docs/capabilities/advertising/) | Delete |  |
| Add an adjustment to a media order | [Advertising](/docs/capabilities/advertising/) | Create |  |
| Change an adjustment on a media order | [Advertising](/docs/capabilities/advertising/) | Update |  |
| Remove an adjustment from a media order | [Advertising](/docs/capabilities/advertising/) | Delete |  |
| Upload a creative, proof or final file to a media order | [Advertising](/docs/capabilities/advertising/) | Create |  |
| Attach a signed document to an advertising buy | [Advertising](/docs/capabilities/advertising/) | Create |  |
| Post a media order, which creates a bill-me invoice | [Advertising](/docs/capabilities/advertising/) | Run | Yes |
| Unpost a media order, leaving its invoice in place | [Advertising](/docs/capabilities/advertising/) | Run |  |
| Get the steps to post or unpost a media order in iMIS, and check afterwards | [Advertising](/docs/capabilities/advertising/) | Read |  |
:::

:::faq
**Do these pages cover every part of iMIS that AgentZ works in?** Yes. If your work is not here, ask your AI app whether AgentZ can do it: it answers from the same lists.

**Will the "What AgentZ does not do" lists change?** Yes. Each release may let AgentZ do more; see [What's new](/docs/whats-new/). Some lines, such as never handling card details, stay as they are.

**Why does my AI app list {{fact:plugin-tool-count}} AgentZ tools, when this page lists {{fact:plugin-task-count}} tasks?** Your AI app works with :term[tools]{to="Tool"}, and you ask for tasks. Each tool covers one area of iMIS and does several tasks there. Many tasks that change iMIS also take two steps of their tool: one to show you the change, and one to make it once you approve; each area's page lists the changes that need your approval. This list counts each task once, whatever tools and steps it takes.

**Does AgentZ work with every version of iMIS?** No. AgentZ works with :term[iMIS EMS], the cloud version of iMIS. See [AgentZ requirements](/docs/getting-started/agentz-requirements/).
:::
