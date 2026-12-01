# PRD: G2G availability matching (AI concierge)

Status: agreed, 1 December 2026. The cold-start plan and the link with "I'd go if…" added 1 December 2026.
Works with: ["I'd go if…"](PRD-id-go-if.md)
Prototype: https://claude.ai/artifact/RfB7SWaoJdc2cTaUfMi1tQ (private, shared on request)

## Problem

Members want new, like-minded company for things they already do. They could post a hangout in The Commons today, but they don't, because they're afraid nobody will join. An empty post feels like public rejection. The blocker is that fear, not scheduling.

## Target user

- **Primary:** a G2G member who has lived in London a while, has a routine and some free slots, and wants to widen their circle with vetted, like-minded people.
- **Secondary:** a newcomer to London. Same flow, nothing extra.

## Core journey

1. **Weekly nudge.** The member gets a weekly notification to update their availability for next week.
2. **Set availability.** For each slot the member chooses:
   - a day
   - a part of the day, shown with its times: Morning (before 12:00), Afternoon (12:00 to 17:00), Evening (after 17:00)
   - an activity. Profile interests are listed first, followed by a wider list grouped as Active, Food and drink, Culture and Social.
   - one or more areas (multiple choice)
   - one-off or repeating. A repeating slot stays until the member deletes it.

   Gender and age-group preferences are optional.
3. **Matching.** The concierge looks for members with the same slot and activity who share at least one area. Any gender or age preferences must be satisfied on both sides.
4. **Private invite.** Both members get an invite: "Another member also wants to do this at this time. Interested?" Each can accept or ignore. An ignore is never shown to the other member.
5. **Hangout.** Once both accept, the concierge posts the hangout and acts as host. The two members get a chat thread and agree the visibility setting together.
6. **Join requests.** Other members see the title and area. They can ask to join, and a request must be approved.

## Why it's useful

- Nobody risks a public "nobody came", because a hangout only exists once two people have already said yes.
- Members never have to write or advertise anything. They only say when they're free.
- Repeating slots let a weekly habit turn into a regular group.

## How the two features work together

Availability matching and "I'd go if…" feed each other, so neither starts from nothing:

- **An "Interested" tap is a hint of availability.** When a member taps Interested on an idea with a rough time, the concierge can treat it as a possible slot for matching. It's used privately, only to send the usual double opt-in invite, and is never shown to anyone.
- **Unmatched slots become anonymous ideas.** When 3 or more members have the same activity, part of the day and area with no match, the concierge can post it as an idea: "3 members would go to a Sunday morning swim in Hampstead". No names are shown, only the count and the area. Members can then tap Interested or host it.
- **One measure for both.** Activities that actually happen are counted together, labelled by where they came from: a match, an idea hosted by a member, an idea hosted by the concierge, or an idea created from unmatched slots.

Privacy: members are told in plain language that their availability and interest can be used this way, and they can turn it off in settings. An anonymous idea needs at least 3 members, so it never points to one person's routine.

## Getting started (the cold start)

The biggest hurdle for both features is getting members to fill them in at the start. An empty list, or a concierge with nothing to match, tells a new user "nobody's here", which is the same fear again. The app is new, so usage history is thin. Profile interests and areas are reliable from day one.

- **Pilot group:** 40 to 60 of the most active London members, concentrated in 2 or 3 neighbouring areas so there are enough people to match. It runs for 4 weeks before opening to all London members.
- **Run by hand first:** before launch, Oben and Ludo seed 10 to 15 ideas, labelled "Suggested by Get2Gether". During the pilot they match people and host fallback activities themselves, through the concierge account. This shows what the automation needs to do.
- **Prefilled, one-tap questions:** start from profile interests and areas ("Swimming, north London?"). The member confirms or edits, and each answer improves the next suggestion. Usage history is used only once it's reliable.
- **The smallest first step:**
  - Matching: one slot, not the full week.
  - I'd go if…: a vote, not a suggestion.
- **A weekly concierge message:** a push notification opens the concierge chat in Messages, with one-tap replies. Members can also answer in their own words, and the concierge turns the answer into a slot or an idea. Weeks 1 and 2 are in-app only. WhatsApp is added in weeks 3 and 4 to compare reply rates.
- **Ask at moments of intent:** for example when an event is full, when a search finds nothing, right after an event, and during onboarding for new members.
- **Show activity before asking:** for example "8 members near you are free Saturday morning", shown before the request to add availability.

**Measures for the pilot:**
- the share of the pilot group who take part within 14 days
- the reply rate to the weekly concierge message, by channel
- the share of ideas and matches that come from members rather than from Oben and Ludo. The target is more than half by week 4.

## Smallest useful release

- Availability entry with one-off and repeating slots, multiple areas and an extended activity list
- The weekly nudge
- Optional gender and age preferences that apply both ways
- A weekly batch run that pairs members one-to-one (not real-time)
- The double opt-in invite
- The hangout auto-posted with the concierge as host, plus a chat thread
- Join requests with approval
- London only

## Out of scope for the first release

Real-time matching, the concierge forming groups larger than two itself (groups grow through join requests), calendar sync, venue suggestions, ratings, Singapore and step-free venue flags.

## Privacy and safety

- **Attendees:** visible only to members who have asked to join or have joined.
- **Exact meeting point:** visible only to members who have joined. Everyone else sees the area, so a repeating slot doesn't show strangers where someone reliably is.
- **Ignored invites:** send no signal to the other member.
- **Preferences:** gender and age preferences must be met on both sides.

## Accessibility (app)

- Screens work with VoiceOver (iOS) and TalkBack (Android) and support large text sizes.
- Every action works with a tap; there are no drag-only interactions.
- Each part of the day shows its times.
- Invite copy uses plain language.

## When there's no match

The slot stays open, and the member is notified if a match turns up later. They are never asked to post it themselves, because that would bring back the fear of rejection.

## Assumptions we can't prove yet

- **Fear of rejection is the main reason members don't post.** Validate this with 5 to 8 member interviews before or alongside the build.
- **400 London members are enough for matches.** If around 40% update each week, that's roughly 160 people spread across 21 slots, several activities and many areas. Allowing several areas per slot widens the overlap.
- **Members will keep updating their availability every week.**
- **Profile interests and areas are good enough to prefill from**, since usage history is still thin.
- **WhatsApp gets more replies than push notifications.** Test it in weeks 3 and 4 of the pilot.
- **Matching by hand in the pilot reflects what the AI concierge can do later.**
- **Members are comfortable with their interest and availability being used across both features**, given a plain explanation and a way to turn it off.
- **Join requests:** either original member can approve, and groups are capped at 6. Neither is confirmed yet.

## Measuring success

- **Baseline:** hangouts posted by members in The Commons each week, which is close to zero today.
- **Main measure:** hangouts that actually take place per 100 active members per week.
- **Funnel:** weekly availability update rate, then match rate, then the share of invites where both accept, then attendance.
- **Retention:** the same members meeting again.
- **Guardrails:** no-show rate, and reports or blocks after a hangout.
- **Together with "I'd go if…":** count activities that take place across both features, labelled by where they came from.
