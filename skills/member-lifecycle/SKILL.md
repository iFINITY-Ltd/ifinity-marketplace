---
name: member-lifecycle
description: >-
  Create, onboard, renew, reinstate, cancel, resign, or non-renew iMIS
  members. Use when the user says "onboard member", "create a member",
  "new member", "renew membership", "reinstate member", "upgrade membership",
  "downgrade membership", "cancel membership", "resign", "non-renew",
  "membership lifecycle", or asks to change a member's subscription state.
  Use this skill for intentional, healthy lifecycle changes; when the member
  reports a problem or symptom, diagnose with troubleshoot-member first and
  return here only for the deliberate state change.
argument-hint: "[member-name-or-id] [action: onboard|renew|reinstate|cancel|non-renew]"
---

# Member Lifecycle

Use this skill for member creation and subscription lifecycle changes. Prefer
read-only discovery first, ask for confirmation before writes, and leave a clear
activity/audit trail.

**Party discovery tools**: `imis_find_member` finds one contact by name, email or Party ID, and lists contacts by customer type and filters (compact routing fields: IDs and names) for cohort work without dumping full contact payloads — use it before any multi-party workflow. Before creating a contact, check whether the person is already on file with `imis_find_member searchBy=match` (their name and email). `imis_member_360` gives a member's full story (contact, membership, billing, groups, activity history, relationships, giving, events, sign-in and more); with `view=organization` it gives one normalized contract for an organization (profile, roster, relationships, finance, groups, data quality). `imis_prospect_opportunities` finds non-members already spending money (subscriptions/invoices/payments) who have not joined — the conversion-opportunity scan. `imis_party_profile` creates a person contact (`preview_create_contact`/`create_contact`), removes one (`preview_remove_contact`/`remove_contact`, see Remove A Contact below), sets a contact's customer type (`preview_set_customer_type`/`set_customer_type`, see Change A Customer Type below) and owns Party reference data and adjunct records (address formats/purposes, prefixes/suffixes, salutations, statuses, notes, images).

## Onboard A New Member

1. Gather first name, last name, email, organisation, and intended membership type.
2. Check duplicates:
   - `imis_find_member` with the email address, then with the full name. A name is tried exactly first (every first/last split, the whole text as a surname), then as name beginnings, then as part of the display name; `matchedBy` says which step matched, so confirm the person when it is not `exact`. A zero result is not proof the person is absent: try the email, a Party ID, or a shorter part of the name. Email and phone appear only for an exact or near match (a Party ID, a whole email address, or a name matched exactly or by its beginnings); a match on part of the display name lists names only, and `contactDetails` says so.
3. If no duplicate should be used, create the person with `imis_party_profile action="preview_create_contact" contact={firstName, lastName, email?, prefix?}` (a prefix must be one of the site's name prefixes), then `action="create_contact"` with the same `contact` and the exact `confirmationText`. The preview lists `possibleDuplicates` (contacts with the same name or email; not a full duplicate check, which is `imis_duplicate_resolution`); the create reads the contact back and returns its `partyId`. iMIS capitalises every word of a name ("de la Cruz" is stored "De La Cruz"): the create then reads "Change verified, with a note" and its `caveats` say what was stored; tell the person. Any other difference is a mismatch. It sets name, prefix and primary email only: set the member type with `preview_set_customer_type` (Change A Customer Type below), the other details with `preview_update_contact` (Change A Contact's Details below); groups and login go through their own tools. Create an organisation the same way with `contact={kind: "organization", organizationName, email?}`. Link a person to their organisation with `imis_party_relationships`.
4. Add the membership subscription with `imis_manage_subscription operation="create"` (set `partyId`, `itemId` (the dues item, e.g. REG), `billSubscription`; run `mode=preview` first, then `mode=submit` with the exact `confirmationText`).
5. Ask whether to add chapters, committees, or groups, then use `imis_group_membership action="add_member"` (run `action="preview_add_member"` first). See Groups below for which groups take members by hand.
6. Send a welcome email only after the user confirms the content.
7. Verify with `imis_find_member` and `imis_billing_summary`.

Summarise the PartyId, membership item, billing dates, group assignments, and whether a welcome email was sent.

To set up a dues structure or membership plan (dues items, member types, billing cycle, prices) rather than one member, use `imis_item_catalog_setup action="preview_membership_plan"` then `action="apply_membership_plan"` with the exact `confirmationText`, and remove one with `preview_remove_membership_plan` / `remove_membership_plan` and the `planRecord` apply returned. iMIS has no join-only billing item (every cycle item bills at every renewal), so a one-off joining fee goes in the plan's `joiningFee`: a Miscellaneous item priced 0 on the plan's cycle, charged to new joiners by a special price read from an Expression Builder business object the plan makes (`joiningFee.amount`; it needs the AgentZ browser). Tell the person to test one join and one renewal; the preview shows each dues item's prorating as current values. commerce-operations owns the details.

## Change A Customer Type

A contact's customer type (member type, for example NM to M) goes through `imis_party_profile`, not a raw `imis_entity` Party update.

1. `imis_party_profile action="preview_set_customer_type" partyId=... customerTypeCode=...` reads the contact and the type. An unknown code is refused; list the types with `imis_core_system_configuration action=list entity=LegacyCustomerType`. `status: "no_change"` means the contact already has that type: nothing to do.
2. Tell the person what `inPlainWords` says: the current and new type, whether the new one is a member type, and that the change creates no dues and no invoice (billing uses the new type from the next cycle). Only when they agree in chat, call `action="set_customer_type"` with the same `partyId` and `customerTypeCode` and the exact `confirmationText`.
3. Report the change only when `outcome` is `verified` (the contact read back with the new type). When `serverAnswer` is present, iMIS answered with an error but the contact read back changed: report the change as done and mention the answer. An error result says what the readback showed: "not applied" only when the contact read back as before; otherwise the result is unknown (the type may have changed). Tell the person that, and read the contact with `imis_member_360` before trying again. For dues, use `imis_manage_subscription`.

## Change A Contact's Details

A contact's name, title, birth date, gender, status, emails, phones, addresses, social profiles, communication preferences and other IDs go through `imis_party_profile`, not a raw `imis_entity` Party update.

1. `imis_party_profile action="preview_update_contact" partyId=... changes={...}` with only the sections that change. A list section (`emails`, `phones`, `socialProfiles`) takes `set` (entries by type: an entry of that type is replaced, or added) and `remove` (types to take out); `addresses`, `alternateIds` and `communicationPreferences` take `set` only. AgentZ cannot remove an address or an alternate ID yet: tell the person so, and offer to change it instead. Each value must be one the site lists (name prefixes and suffixes, contact statuses, address purposes, social networks, communication types); anything else is refused before anything is sent. Status D is refused: removing or retiring a contact is Remove A Contact below.
2. Tell the person what `inPlainWords` says. Only when they agree in chat, call `action="update_contact"` with the same `partyId`, the same `changes` and the exact `confirmationText`. A change to the contact since the preview needs a new preview.
3. Report the change only from its readback: `verified` means every changed field read back as sent and nothing else changed.

## Remove A Contact

"Delete this contact" or "remove the test contact" goes through `imis_party_profile`, never a raw `imis_entity` delete (that route is closed for Party, Person and Organization and names this one).

1. `imis_party_profile action="preview_remove_contact" partyId=...` reads the contact and lists everything `attached`: orders, invoices, payments, gifts, memberships and subscriptions, event registrations, a sign-in account, relationships, logged interactions, group memberships, notes and custom panel rows.
2. `retire_ready`: the contact has orders, invoices, payments, gifts, memberships, registrations or a sign-in account, or the panel rows entry names a source in `closedToApi` (a panel source the site has closed to the REST API, so its rows cannot be seen). iMIS keeps that history and its own staff site has no contact delete, so AgentZ retires it the iMIS way instead: its status becomes Marked for deletion. Tell the person what `whyNotDeleted` says. When `otherWayForward` is present, also tell them that a system administrator can open that source to the REST API and then preview the removal again; do not change that setting yourself. Tell the person what `willRetire` says: the status change, that the contact stays in iMIS but is left out of most searches, what happens to each piece of `history` (kept and still linked; nothing cancelled or refunded), and that setting the status back to Active undoes it. Only when they agree in chat, call `action="remove_contact"` with the same `partyId` and the exact `confirmationText` (it starts `RETIRE CONTACT`). Report `retired_marked_for_deletion_verified` only from its readback (status D, no other field changed, each piece of history still there). If the person would rather erase the personal data or merge the contact into the record that should keep its history, the `retireOptions` give those routes. `already_marked_for_deletion` means there is nothing to change; `refused_contact_has_history` or `refused_panel_source_closed_to_api` means the site has no Marked for deletion status, so give the person the `retireOptions` steps.
3. `refused_remove_attached_first`: remove the relationships (`imis_party_relationships`), logged interactions (`imis_contact_activity preview_delete_interaction`) or panel rows (`imis_panel_records`) it names, then preview again.
4. `removal_ready`: tell the person what will be removed (the contact, its notes, its photos, its group memberships) and that it is a hard delete with no recycle bin. Only when they agree in chat, call `action="remove_contact"` with the same `partyId` and the exact `confirmationText`. The confirmation binds the contact and its attachments as read, so a change since the preview needs a new preview.
5. Report the result only from its readback: `removed_verified_not_found` means the contact, each note and each photo read back as not found. `removed_partial_residue` lists what was left and the call that removes it.

An organisation is removed the same way. The people linked to it are history that keeps it: such an organisation is retired (Marked for deletion), not removed.

## Groups

- Find a group with `imis_group_membership action="list_groups" paramsObject={"Name":"contains:<part of name>"}`. iMIS matches a plain `Name` exactly; use `contains:` or `startsWith:` for part of a name. `list_group_classes` and `list_members` take `paramsObject` the same way.
- Members can be added, changed or removed by hand only in groups whose class is not read-only (committees, chapters and organisation rosters on stock tenants). Groups of a read-only class, such as dynamic (IQA) and purchased-product groups, are filled by iMIS: every member preview refuses them with `blocked_group_read_only` before issuing a confirmation. Change the underlying query or product instead.
- Creating a group: `preview_create_group groupDesignObject={kind, name, ...}`, then `create_group` with the exact `confirmationText`. Where iMIS cannot create groups over REST, a committee (`kind: "committee"`) is still created, on iMIS's own Add committee screen in the AgentZ app (`method: "native_committee_screen"`); give it only `name`, `description`, `category` (a value from that screen's Group list) and, if needed, `groupId` `COMMITTEE/<code>` (up to 15 letters, digits or underscores). It takes every committee position, all active, with Committee as its default stage; roles, stages, a default role and an inactive status are refused there. `blocked_group_already_exists` means the id is taken. Other kinds return `blocked_rest_group_create_unavailable` on such a site: tell the person AgentZ can't create that kind of group there yet. Kind `simple` resolves only to a simple class that is not read-only, and refuses when the tenant has none.

## Add Or Read A Note

A note on a contact's record is a PartyNote, not an interaction. Add one with `imis_party_profile action="preview_create" entity="PartyNote" payloadObject={"PartyId":"…","Purpose":"<subject>","Text":"<the note>"}`, then `action="create"` with the exact `confirmationText`; it reads the note back. Any other field (Subject, Note) and a note without `Text` are refused before anything is sent. Read one contact's notes with `action="list" entity="PartyNote" partyId="…"`: only their notes come back, whole, and `listScope.rowsDropped` says if iMIS returned anyone else's.

## Add A Contact's Photo Or Logo

A contact's photo or an organisation's logo is a PartyImage. Give the image as a file, never as base64 text:
1. `imis_party_profile action="preview_create" entity="PartyImage" payloadObject={"PartyId":"…","Purpose":"Photo","IsPreferred":true} localFilePath="<the image file>"`. To replace an image, use `action="preview_update" id="<PartyImageId>"` with the same `localFilePath`.
2. Call `action="create"` (or `"update"`) with the same arguments and the exact `confirmationText`. If the file changes after the preview, the write is refused: preview again.
3. Report the image as stored only when the status is `created_with_readback` (or `updated_with_readback`) and `imageBytes.matched` is true: the image iMIS stored has the same SHA-256 as the file. On a `*_readback_mismatch` status, read `imageBytes` first. `matched: false` with a `stored` hash means iMIS holds other bytes: replace the image from the file again. `stored: null` means the image could not be read back: read the PartyImage with `action="get"` before writing again. `matched: true` means the image is right and another field differs: `readbackComparison` names it.

Do not also send `payloadObject.Image`. `localFilePath` is refused for every other entity and action.

## Log An Interaction

Resolve `interactionTypeCode` and `interactionActionCode` with `imis_contact_activity action="list_type_actions"`, run `action="preview_log" partyId=... description=...` with those codes, then `action="log"` with the exact `confirmationText`. `preview_log` runs iMIS validation and gives no confirmation for a note iMIS would refuse; when the tenant has no interaction type/action set up, its `nextStep` says how to create one pair (`catalog_preview_create`/`catalog_create`). Remove a logged note with `preview_delete_interaction contactInteractionId=...` then `delete_interaction`, which reads back its absence.

## Renew, Upgrade, Downgrade, Or Reinstate

1. Find the member with `imis_find_member`.
2. Read billing state with `imis_billing_summary`.
3. Identify current subscription ItemId, PaidThrough date, outstanding invoices, and payment history.
4. For upgrades or downgrades, list candidate membership products before changing anything.
5. Use `imis_manage_subscription operation="renew"` for renewal (run `mode=preview` then `mode=submit` with `confirmationText`); without dates the new term starts the day after the current one ends, and Paid Through moves to the new term's end (or `paidThrough`); a renew never moves it back (correct it with `update`). Tell the person the new Paid Through date only when the result's readback is verified; if the result's `status` is `not_accepted`, iMIS turned the change down and the subscription is unchanged: give the person its `tellThePerson` sentence and do not send the same change again; for an update or renew, if what they need is the contact's Paid Through date, offer `whatStillWorks` (`imis_entity action=update entityType=Party` with `PaidThruDate` in `AdditionalAttributes`, previewed and confirmed). Use `operation="update"` only to correct the Paid Through date (`paidThrough`); a tier change is create-new + cancel-old, not an in-place update.
6. For reinstatement, check the lapse duration and whether groups or access were removed.
7. Re-add groups only after confirmation.
8. Log the interaction with `imis_contact_activity` (`preview_log`, then `log` with the exact `confirmationText`; see Log An Interaction).

If payment allocation, write-off, or card/bank collection is needed, explain that staff-site or payment-gateway handling may be required.

## Cancel, Resign, Or Non-Renew

Before any cancellation write, present the member identity, current membership, PaidThrough date, outstanding balance, group memberships, and auto-pay state.

Ask for confirmation on:
- immediate cancellation vs end-of-term non-renewal
- outstanding balance handling
- group removals
- auto-pay deactivation
- cancellation reason

Use:
- `imis_manage_subscription operation="cancel"` for immediate cancellation (`mode=preview` then `mode=submit` with `confirmationText`).
- `imis_manage_subscription operation="update"` for non-renewal/end-of-term handling when supported by the client's policy (`mode=preview` then `mode=submit` with `confirmationText`).
- `imis_manage_autopay action="cancel_instruction"` for active auto-pay instructions (run `action="preview_cancel_instruction"` first); use `action="cancel_account"` to stop the whole auto-pay account.
- `imis_group_membership action="remove_member"` for confirmed group removals (run `action="preview_remove_member"` first).
- `imis_contact_activity` for the final interaction (`preview_log`, then `log` with the exact `confirmationText`; see Log An Interaction).

Summarise the effective date, subscriptions changed, groups removed or retained, auto-pay action, outstanding balance status, and logged activity.
