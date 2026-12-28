# Track 1 — Paid feedback MVP

**Will people pay to ask for honest feedback, and will people they trust
actually reply?** Launch the plain version in one community. Keep it available
as the comparison for the [character version](character-feedback.md), which
can be designed independently while the pilot runs.

## First market and offer

Recruit from one existing group whose members regularly see each other in
action. An adult recreational league is one candidate. Use its existing
group chat to introduce the pilot, with individual exchanges kept private.
The group organizer never gets access to members' notes.

Test a **single $5 payment for 30 days of requesting feedback**. Giving
feedback and recommending someone are free. Show the terms before payment.
No automatic renewal. Past notes remain readable. For the pilot, offer a
manual refund if no one replies during the pass.

## First release

Build four simple, mobile-friendly web views using ordinary forms and clear
privacy labels. The first exchange needs only a requester and one writer.

1. **Start a request.** Verify the requester, let them write one question
   and show the price. Confirm payment before enabling invitations. An
   active pass covers subsequent requests without another charge.
2. **Choose a writer.** Share a private invitation through an existing
   channel. A contact can suggest someone else. Show the suggestion only
   to the requester, who decides whether to invite that person. A referral
   alone grants no access and sends no message to the suggested writer.
3. **Reply or pass.** Verify the invitee before revealing the question.
   Show the recipient's name, explain that the reply is signed and private,
   then present one empty text box. Allow a free reply or a quiet decline
   without joining a paid plan.
4. **Read privately.** Show the note to its recipient. Ask, “Did this give
   you something specific to keep doing or change?” Let them start another
   request or report a problem.

The initial social graph consists of the people and relationships created
through invitations, recommendations and accepted exchanges. Distinguish
a suggested connection from one both people have confirmed. Skip contact
imports, relationship scores and automated matching for this release.

## Before taking payment

- Test the full exchange on a phone and desktop with separate accounts.
  A forwarded, expired or revoked invitation must not expose a question or
  note. A recommender cannot read someone else's reply.
- Check that failed payments grant no pass, duplicate confirmations cannot
  grant extra passes, and expiration prevents new requests without hiding
  existing replies. Honor invitations already sent until their stated expiry.
- Verify that declining stops reminders, blocking prevents new invitations
  and there is a working route to report abuse or delete a note. Keep
  private text out of logs, analytics and notification previews.

## What to measure in the first market

| Question | Measure |
| --- | --- |
| Will people pay? | Buyers divided by unique prospective requesters shown the offer. Record refunds separately. |
| Does the network work? | Count invitations, replies and useful replies separately for direct and recommended writers. |
| Do buyers get value? | Share of pass holders who receive at least one note they mark useful during the pass. |
| Is giving sustainable? | Median writing time, declines, repeat writers and the highest invitation count for one writer. |
| Do people return? | Second requests during the pass and repurchases among people whose passes have expired. |

Show counts alongside percentages. Ask nonbuyers and people who passed what
got in the way. If people pay but struggle to get a reply, fix invitations
and trust first. If replies arrive but lack substance, prioritize the
[character comparison](character-feedback.md#compare-the-two-versions).

## Later decisions

Test the original $5 annual contributor discount separately once there are
enough opportunities to give. Use the shared backend for native iOS and
Android apps if repeat use justifies them.

Revisit automatic matching if people struggle to find suitable writers or
the same volunteers get overloaded. For each topic, estimate the chance
that a particular writer will give a particular recipient a useful reply.
Only consider approved, available writers within their invitation limits.

```text
expected useful replies = sum of P(reply) × P(useful given a reply)
net value = expected useful replies − time cost − repeat invitation cost
```

Compare the suggested matches with people's own choices before adopting
them. Keep estimates private and avoid using praise as a proxy for quality.
