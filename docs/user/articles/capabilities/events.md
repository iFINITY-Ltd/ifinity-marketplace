---
lastUpdated: 2026-12-04T20:22:07Z
title: "Events"
description: "What AgentZ can do with events in iMIS: creating them, registering, transferring and cancelling attendees, attendance, and who is coming."
describes: [src/tools/events/**, src/services/event/**, skills/event-management/**]
sidebar:
  order: 3
---

AgentZ sets up events, handles registrations and cancellations, and tells you who is coming. Before anything that charges or refunds an attendee, it shows you the charge.

## Events and registrations

AgentZ creates and changes events, registers and cancels attendees, records attendance, and tells you who is coming.

**What AgentZ does:**

- AgentZ lists upcoming events, and shows an event's details, sessions, prices and fees.
- AgentZ creates an event from scratch with its dates, capacity, location, image, time zone, registration options and sessions, or adds options and sessions to an existing event. If you leave out the closed-registration message, the category or the event pages, AgentZ uses what iMIS's own event editor gives a new event: the message "Registration is closed." once registration closes, no category, and the standard event pages for staff and the public. Without a time zone, the event uses your site's time zone, and follows it if that setting changes. The preview lists these values before you approve.
- AgentZ sets member and non-member prices for each option, and a cancellation fee. It never converts a price into another currency: if a price looks like it is in a different currency from your site's, AgentZ asks you which currency you meant, and goes on only once you have answered.
- AgentZ asks registrants questions, such as dietary needs or access requirements, and summarises their answers.
- AgentZ registers a contact for an event, shows you the charge first, and gives you the invoice number to quote.
- AgentZ books optional sessions for someone already registered. It shows you each session, its price and the places left, the total, which is added to their account to pay later, and which invoice it goes on: their registration's unpaid invoice, or a new one. If your site asks for a purchase order number to pay later, AgentZ asks you for it before you approve. It then books them on the event's page in iMIS and tells you once iMIS shows them on the registration, with the invoice number to quote. It never takes a payment or sends the order email.
- AgentZ asks iMIS to put a registrant on the waiting list, and tells you whether iMIS did.
- AgentZ cancels a registration, records attendance and credits, and refunds cancellation credits.
- AgentZ hands a registration to another person on the same event, or moves it to another event. It registers the new place first, so the place is never given up, then cancels the original, and shows you both before it starts.
- AgentZ moves a paid registration's money with it in two steps, each shown and approved: first the payment comes off the original invoice and waits as a credit for the person who paid, while the place moves; then that credit pays the new invoice in full. No money is refunded or taken again.
- AgentZ lists who is registered for an event, up to 250 registrations at a time, with counts by status, and tells you when the list is not complete.
- AgentZ reconciles an event's registrations, invoices and balances.
- AgentZ sets which page staff and the public see when they open an event.
- AgentZ shows each session and registration option it creates to visitors to your website, unless you ask for it to be for staff only, and shows or hides an existing one when you ask.
- AgentZ removes an event, and first lists what else belongs to it, such as its registration questions, its panel records and recently saved pages fixed to it. It tells you about anything left behind, and does not report the removal complete while any of the event's own records remain.
- AgentZ tells you, before it removes an event, each registrant's order and invoice, which iMIS keeps on their account, and the event's cancellation fee as iMIS holds it. Cancelling a whole event charges no cancellation fee. Afterwards, AgentZ reads the orders and invoices back and tells you what stayed.
- AgentZ tells you an event's status in words, such as Pending, and what it means for who can register.
- AgentZ tells you what your **Settings > Events > General** values are.
- AgentZ copies an existing event to a new event code and name.
- AgentZ sets up, changes and removes the rooms, equipment and staff roles your events use, and shows which ones each event has. It assigns them to an event's sessions, changes those assignments and takes them off again.
- AgentZ shows a contact's registration for an event, with the order and the invoice number to quote.

**Needs your approval:**

- Before AgentZ registers, cancels or refunds attendees, or changes attendee details, it shows you a preview of the change and any charge, and asks you to approve it.
- Before AgentZ creates, changes or removes an event, it shows you a preview of the change and asks you to approve it. Cancelling an event cannot be undone.
- Before AgentZ sets up, changes or removes a room, equipment or staff resource, or assigns one to an event session or takes it off, it shows you a preview and asks you to approve it.

**What AgentZ does not do:**

- AgentZ cannot move a registrant from the waiting list to registered, change a registration to another option, or take a session off a registration; do those in iMIS.
- AgentZ cannot yet move a paid registration's money when the invoice is part paid, was paid by more than one payment, or the new registration costs a different amount; it also cannot yet charge a cancellation fee, or bill the new place to another contact such as an organisation, while it moves a paid registration.
- AgentZ cannot provide badge scanning or kiosk check-in.
- AgentZ cannot remove a registration question that already has answers; it hides the question instead.
- AgentZ cannot tell you whether a signed-out visitor sees an event panel on a public event page.
- AgentZ cannot change your **Settings > Events > General** values yet.
- AgentZ does not remove a room, equipment or staff resource type while an event session still uses it; take it off those sessions first.

## Examples

:::example
**Ask:** "Check the Annual Conference before we open registration: capacity, prices, registration options, dates and sessions. List anything that looks wrong, with what must be fixed first, and don't change anything."

You see a readiness list for the event, read from iMIS, with the problems first.
:::

:::example
**Ask:** "Register Jane Smith, ID 12345, for the Annual Conference at the member price."

You see a preview of the registration and its charge, and approve it. AgentZ registers her and gives you the invoice number to quote.
:::

:::example
**Ask:** "Book Jane Smith onto both workshops at the Annual Conference. Our purchase order number is PO-4471."

You see each workshop, its price and the places left, the total, and the invoice it goes on: her registration's unpaid invoice, or a new one. No payment is taken and no email is sent. If your site asks for a purchase order number and you have not given one, AgentZ asks you for it first. Once you approve, AgentZ books the workshops in iMIS and tells you when iMIS shows them on her registration, with the invoice number to quote.
:::

:::example
**Ask:** "Sam Patel paid for the Annual Conference but can't go. Give his place to his colleague Ana Ruiz, ID 12346."

You see what happens, in order: Ana is registered and her invoice raised, Sam's payment comes off his invoice and waits as an **Open Credit** for Sam, and Sam's registration is cancelled. Once you approve, AgentZ does those steps and checks each one. Then you see a second preview: Sam's credit pays Ana's invoice in full. Once you approve that too, AgentZ checks that Ana's invoice is paid and the credit is spent. No money is refunded or taken again.
:::

:::example
**Ask:** "Move Sam Patel from the March workshop to the May one; he has already paid."

You see the same two steps for one person: his place moves to the May workshop, and his payment moves with it to the new invoice. AgentZ does this only when the May workshop costs the same as the March one.
:::

:::faq
**What if the new place costs a different amount?** AgentZ can't yet move a paid registration's money when the new registration costs more or less than was paid, when the invoice was paid in part or by more than one payment, when you also want a cancellation fee charged, or when the new place should be billed to another contact, such as an organisation. It tells you so before anything changes.

**Will visitors to the website see the sessions AgentZ adds?** Yes. Each session (program item) and registration option AgentZ creates shows on the public event page, as it does when you add one in iMIS. To keep one for staff only, ask for that: AgentZ sets **Display to staff users only** on it. AgentZ can also show or hide an existing session for visitors, and checks the change in iMIS afterwards.

**Can AgentZ move someone off the waiting list?** No, not yet. Do it in iMIS; AgentZ can tell you who is waiting.

**What stays when AgentZ removes an event?** iMIS keeps each registrant's order and invoice on their account, so a contact who registered keeps that history. Before you approve, AgentZ names each order and invoice and tells you the event's cancellation fee as iMIS holds it; cancelling a whole event charges no cancellation fee. Afterwards, AgentZ reads the orders and invoices back and tells you what stayed.

**Can AgentZ show me an event or a registration it has just made?** Yes. Ask AgentZ to show it to you. For an event it has created, copied or changed, it opens the event's :term[event console] with the event's name highlighted. For a registration, it opens **Events > Find registrations**, chooses **Active registrations** or **Cancelled registrations**, searches for the event and the registrant, and highlights the registration. For a resource type, it opens **Settings > Events > Resource types** with the type's category chosen and the type highlighted. For a question it has added to or reworded on an event's existing question form, in a section the event uses, it opens the **Questions** tab of the event's :term[event console] and highlights the question. For answers it has recorded, it opens the responses to the first question in such a section that it answered or changed, shows them all and highlights the registrant's answer. AgentZ can't yet show attendance it has recorded, or a resource it has added to a session.

**Can AgentZ add a panel to every event's page for staff?** Yes. See [Websites and content](/docs/capabilities/websites-and-content/), which covers the iParts AgentZ places, including on the :term[event console].
:::
