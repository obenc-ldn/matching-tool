# PRD: "I'd go if…" (member suggestions)

Status: agreed, 1 December 2026. Gallery placements added 1 December 2026.
Prototype: https://obenc-ldn.github.io/matching-tool/prototype-id-go-if/
Alternative to: [availability matching](PRD.md)

## Problem

Members want new, like-minded company. They could post a hangout today but they don't, because they fear nobody will join and an empty post feels like public rejection. Member-posted hangouts are close to zero a week.

"I'd go if…" tackles the same fear differently. Members post a *wish* instead of a *plan*. Others mark themselves interested. Anyone can then host it, knowing there's demand. If nobody does, the concierge hosts it.

## Target user

- **Primary: the would-be host.** A member who would organise something if they knew people wanted it. This is the bottleneck: without a host, nothing happens.
- **Suggester:** a member with an idea but no wish to organise it.
- **Interested member:** anyone browsing who taps "Interested". This is the cheapest way to take part.

## Core journey

1. **Suggest.** A member writes "I'd go if someone organised…" and picks:
   - an activity
   - an area
   - a rough time: a day and a part of the day (Morning before 12:00, Afternoon 12:00 to 17:00, Evening after 17:00), the same options as matching
   - an optional note
2. **Browse and mark interest.** Suggestions appear in an "I'd go if…" section of the Gallery feed (see "Where ideas appear in the Gallery"), visible to all members. Each shows the activity, area, rough time and a public count of interested members. Tapping "Interested" is a light signal, not a commitment, and can be undone.
3. **Host.** Any member can tap "Host this". They set the exact date, time, meeting point and group size (up to 6). The suggestion becomes a live activity with them as host.
4. **Notify interested members.** Everyone who marked interest is notified first. They then send a join request like everyone else, and the host approves it.
5. **Concierge fallback.** If a suggestion reaches **6 interested** and nobody has hosted it within **7 days**, the concierge takes over. It privately invites the interested members for the suggested day and part of the day. The activity is posted once at least 2 have accepted, so the concierge never posts an empty activity.
6. **Expiry.** Suggestions that nobody hosts expire after **21 days**.

## Where ideas appear in the Gallery

Ideas show up where members already are, not behind a separate entry point. Each place has its own job:

1. **A section in the feed, for voting.** The "I'd go if…" section comes after the first two events. It's a sideways row of compact idea cards, each with an "Interested" button, so members can vote without leaving the feed. The cards have a dashed border and an "Idea" tag, so they aren't mistaken for real events. The row ends with a "Suggest something" card, and a "See all" link opens the full list.
2. **A choice inside "Post a Hangout", for creating ideas.** Tapping "Post a Hangout" first offers two routes: "Post an idea" (no date, no promise to organise) or "Post a hangout now". The idea route comes first, because this is the moment the research says members give up.
3. **A prompt when a search finds nothing.** If a search finds no events, members see "Nothing planned for … yet" with any matching ideas and their interested counts, plus "Suggest it as an idea" with the form already filled in.

We considered and rejected a card at the top of the Gallery. It hides the ideas behind an extra tap and competes with "My plans".

## Why it's useful

- **Splitting the suggester from the host spreads the fear.** The suggester isn't promising to turn up or organise anything, so a quiet suggestion means "not many people want that this week", not "nobody wants to come to *my* thing". The host didn't come up with the idea and starts with visible demand, so a small turnout feels less personal. This is the core hypothesis.
- Posting a wish feels lower stakes than posting a plan.
- A host starts with evidence of demand, and the people who said they were interested are notified automatically.
- Marking interest takes seconds, which gives members more frequent reasons to open the app than a weekly availability update does.
- The concierge fallback means a popular idea still happens when nobody steps up to host.

## How it compares with availability matching

| | Availability matching | I'd go if… |
|---|---|---|
| Exposure to rejection | None. Nothing is public until two members accept. | Two points: a suggestion with few votes, and an activity nobody joins. |
| Reasons to open the app | Weekly update, plus an occasional invite | New suggestions, interest in yours, "someone's hosting your idea" |
| Members needed | High. Slot, activity and area must all line up. | Lower. Interest builds up over days. |
| Interest turning into attendance | Strong. Both members have committed to a time. | Weak. "Interested" costs nothing. |
| Who does the work | The concierge | A member host, with the concierge as fallback |

**Verdict:** "I'd go if…" is the stronger bet for engagement and opens. Matching is the stronger bet for producing hangouts without public exposure. The risk with "I'd go if…" is that it looks busy: plenty of interest and few meet-ups. So success is judged on activities that actually happen, not on votes.

## Smallest useful release

- Create a suggestion: activity, area, day, part of the day and an optional note
- An "I'd go if…" section in the Gallery feed after the first two events, with public interested counts and a "See all" list
- The "Post an idea" or "Post a hangout now" choice inside "Post a Hangout"
- The "Suggest it as an idea" prompt when a search finds no events, with matching ideas shown
- An "Interested" toggle that can be undone
- "Host this": date, time, meeting point and a cap of 6, then posted as a live activity
- Notifications for interested members when a suggestion is hosted
- Join requests with host approval
- Concierge fallback at 6 interested and 7 days with no host, using a double opt-in among the interested members
- Expiry after 21 days
- London only

## Out of scope for the first release

Comments on suggestions, merging duplicate suggestions, ranking or trending algorithms, repeating suggestions, groups larger than 6, Singapore, venue suggestions, ratings and a notification for every single vote.

## Privacy and safety

- **Who posted a suggestion and who's interested:** visible to members, because this is a members-only app. See the open decisions below.
- **Attendees of a live activity:** visible only to members who have asked to join or have joined, the same as matching.
- **Exact meeting point:** visible only to members who have joined. Everyone else sees the area.
- **Hosting:** a host can cancel, and interested members are told the activity was cancelled, not who cancelled it.

## Accessibility (app)

- The "Interested" button is a toggle that VoiceOver and TalkBack announce with its state and the count, for example "Interested, selected. 5 members interested".
- Every action works with a tap. There are no swipe-to-vote or drag-only interactions.
- The feed section is never swipe-only. "See all" opens the full list, screen readers read the row as a list, and at large text sizes the row becomes a vertical list.
- The search field has a proper label, and the result count is announced.
- Cards reflow at large text sizes: the title wraps and the buttons stack, with nothing cut off.
- State is never shown by colour alone. "Interested" changes its label and icon as well as its colour.
- Each part of the day shows its times, and the copy uses plain language.

## Open decisions (proposed, not agreed)

These mitigations would soften public counts without hiding them:

- Sort by newest by default, not by votes.
- Show faces ("Priya and 3 others") instead of a bare number.
- Show only ideas with 3 or more interested in the feed section, so 0-vote ideas stay on the full list. This would keep counts public but move them off the busiest screen. Worth testing in the interviews.
- Don't send the suggester a notification when their suggestion expires with few votes.

## Assumptions we can't prove yet

- **Fear of rejection is the main reason members don't post.** This is shared with matching. Validate it with 5 to 8 member interviews.
- **Public counts reduce fear rather than create a new scoreboard.** This is the riskiest assumption. Test it in the same interviews by showing a suggestion with 0 interested and one with 7, and asking whether each would make the member more or less willing to post or host.
- **Splitting suggester and host reduces the fear for both.** The suggester's name is still shown, so some of the fear may stay with them. Ask in the interviews whether members would suggest more if their name were hidden.
- **"Interested" turns into attendance.** We don't know what share of interested members actually join.
- **Members will host a suggestion that someone else posted.**
- **400 London members create enough suggestions and interest.** Roughly 160 weekly active members need to keep several suggestions alive at once.
- **6 interested, 7 days and 21 days are the right numbers.** Tune them after the pilot.
- **Offering "Post an idea" first won't take posts away from hangouts that would have happened anyway.**
- **The concierge fallback won't put members off hosting** by teaching them to wait for Get2Gether.
- **Interested members can match the suggested rough time** when the concierge invites them.

## Measuring success

- **Baseline:** member-posted hangouts per week, close to zero today.
- **Main measure:** activities from suggestions that actually take place, per 100 active members per week. This is the same measure as matching, so the two concepts can be compared directly.
- **Funnel:**
  1. suggestions posted per week
  2. share with at least 1 interested within 48 hours
  3. share reaching 6 interested
  4. share hosted, split by member host and concierge
  5. join requests
  6. attendance
- **Engagement:** weekly active members, and members who mark interest at least once a week.
- **Where ideas come from and where votes happen:**
  - the share of suggestions created from "Post a Hangout", from an empty search and from the full list
  - the split between "Post an idea" and "Post a hangout now"
  - the share of interest marked in the feed section compared with the full list
- **Signals of the fear:** share of suggestions that expire with 0 or 1 interested. Also whether members whose first suggestion got few votes ever post again, compared with those whose first suggestion did well.
- **Guardrails:** no-show rate, and reports or blocks after an activity.
- **Comparing with matching:** 400 members is too few for a reliable A/B test. Show both concepts in the interviews, then pilot one at a time for 4 weeks each and compare the main measure.
