Most moves occur over a single day, but occasionally there will be a move which takes multiple days. There are usually two reasons for this:

- A **lockout** occurs when a person is held in police custody overnight due to unforeseen circumstances.
- An **overnight lodge** is when a person is held in police custody which is planned from the beginning of the move.

For these kinds of moves, the [existing walkthroughs should be followed](API-Walkthroughs), but with a few important differences. In any descriptions below, we can assume _A_ refers to the original location, _B_ refers to the final destination and _C_ refers to where the person will be held overnight.

## Journeys with dates

For these kinds of moves, the move should be booked from _A_ to _B_ and **not redirected** at any point to _C_. This is important is it allows the entire move to be shown to users in the right dashboard in the Book a secure move frontend. The journeys must be recorded with the move accurately as early as possibly known, this is to ensure the move appears in the dashboard for the _C_ location as soon as it's known. Using a redirection would prevent the move from remaining in the dashboard for _B_ for the next day. Crucially, the move should appear in the frontend for all three locations, _A_, _B_ and _C_.

When journeys are created, they can be associated with a date, which falls back to the move date if not specified. This should be recorded accurately as early as possibly known (the date can be amended at any point) which helps to ensure the move appears in the right place for users of Book a secure move.

Examples of creating journeys with dates are [included in the walkthroughs](API-Walkthroughs).

## Lodging events

When a move of this type occurs, the event should be recorded as early as possible so that the move state is updated in the Book a secure move frontend and users are aware of the lodging. See the documentation for the individual events for more information.

- [MoveLockout](Move-Events#movelockout)
- [MoveLodgingStart](Move-Events#movelodgingstart)
- [MoveLodgingEnd](Move-Events#movelodgingend)

The presence of a `MoveLockout` or `MoveLodgingStart` event on a move, will mean the move shows slightly differently on the Book a secure move frontend, specifically a label will be placed near the status of the move. The move remains in transit while the lodge occurs.

## Event notifications

While a person is held in police custody, certain events can happen which the suppliers will want to be notified of. To support this functionality, the [existing webhook mechanism will be used](Webhook-notifications) with a [Create event](Webhook-notifications#create-event) notification.

These will only be sent for events created on a move or a PER by a non-supplier user, so suppliers won't receive notifications for events they have created.