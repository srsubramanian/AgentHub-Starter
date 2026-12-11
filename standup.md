Build a single-file HTML artifact called "Team Standup": a shared daily standup board drawn as an illustrated garden. Each teammate is a flower, and it grows taller the more often they check in. It should be live and multi-user: use the artifact's shared database (db) and user capabilities (user.id, user.can("data.write"), user.canEdit, user.profiles for display names).

DESIGN
- Look: an everyday team tool with one illustrated idea, drawn with restraint. It's a monoline print of a shared garden where every teammate is a plant in one bed.
- Colour: a pale blue-grey page (#dbe6f8) with one indigo ink (#2b2a5c) for every line and fill. Coral/crimson (#9c1840) is only for blockers, and green (#27755a) only for "getting help". Support light and dark mode with light-dark().
- Type: Instrument Serif for the title, Inter for everything else.
- Drawing: SVG with a single stroke weight (2.2, non-scaling, round caps). Shading is a dot pattern; the only other fills are a 10% ink tint, background white or solid ink. No gradients.
- Motion only when reduced motion isn't requested: plants sway, clouds drift, the sun's rays and windmill blades spin, and birds flutter. A plant does a little "grow" pop when its count goes up.

LAYOUT
- Desktop: a 2-column grid. The header spans the full width; the garden is on the left, and a 350px tabbed panel sits on the right at the height of the garden. Below 900px everything stacks. On a phone the garden scrolls sideways.
- Header card (rounded, 1.5px ink border): the team name as an H1, with a tagline beside it: "Check in each day to grow your flower. The more often you check in, the taller it gets." On the right: a pill-shaped day picker (prev / "Today" or "Yesterday" or weekday + short date / next, plus a "Today" button when you're on a past day, up to 20 days back) and a solid "Check in" button. That button reads "Update check-in" once you've checked in today.
- Priorities row under the title: up to 5 numbered team priorities. Editors (user.canEdit) can add, edit inline, reorder with ↑/↓ and remove them. Editors can also rename the team. Both are stored in meta docs.
- A badge in the garden's top-left corner: "N of M checked in" (with "· example" while showing sample data).

GARDEN SCENE (full width, rounded frame, scales to the space available)
- Three rolling hills with dashed ridges, the front one dot-shaded, and a solid ink strip at the bottom. Scattered bushes, stones, sprigs, mushrooms and grass tufts.
- Sky: short dash marks, birds, drifting clouds, a sun with slowly spinning rays and a hot-air balloon (wide screens only).
- A windmill with turning blades on the far hill. On wider screens, trees on the left plus a greenhouse with a picket fence and two pots on the right.
- One plant per teammate, alternating across the three hills. Each plant is a stem with up to 3 leaves (white, dotted or solid fills) and one of 4 flower heads picked by a hash of the user id: daisy, tulip, allium or six round petals. Each head has a small face.
  - Height = 30 + min(check-ins in the last 21 days, 15) × 5.6.
  - Checked in today: a solid ink head with a reversed-out face. Not checked in: an outline head drawn with a dashed (idle) stroke. Eyes are closed when it's 10pm–6am in that person's own time zone.
  - Mouth follows mood: smile for Sunny, flat for Cloudy, frown for Drizzly or Stormy.
  - An open blocker adds a coral weed beside the plant. Each thank-you adds a small heart, up to 3.
- A name label pill under each plant shows: a mood icon + name ("(you)" for you), plus one status line. That line is "Blocker, N days" in coral, "Getting help" in green, "Not yet today", or the person's local time if they're in another time zone (with "Asleep" when it's night for them).
- Clicking a plant or its label opens the reader dialog.

RIGHT PANEL (3 tabs, last-used tab remembered in localStorage)
1. Updates: one rounded card per person showing name, their "Today I'll…" plan and a mood chip. Clicking a card opens the reader.
2. Blockers (tab shows a coral count badge of open blockers): name, an "Open N days" pill for blockers older than a day, the blocker text and an "I'll help" ghost button. Once someone helps, the text is struck through and the card shows "You're on it" / "Ana and Ben are on it".
3. Thank-yous: a form with To (datalist of teammate names) and Note (140 chars), plus "Send thanks". Below it, today's thank-yous as "X thanked Y" with the time. A thank-you matches a teammate by full or first name, and their plant gets a heart that day. Sending is only allowed for today.

CHECK-IN DIALOG
- Mood picker with 5 options: Skip, Sunny, Cloudy, Drizzly, Stormy, each with a small line icon.
- "Yesterday I…" (required, 600 chars, with a "Copy my last plan" link that fills in your previous "Today I'll…").
- "Today I'll…" (required, 600 chars). Character counts appear past 450.
- Blocker (optional, 300 chars).
- Ctrl/⌘+Enter submits. After saving, show a toast: "Checked in. Your plant grew a little." or "Check-in updated."

READER DIALOG
- A round medallion portrait of the person's plant, with their name and the date (marked "their day" if their time zone differs from yours).
- Chips for mood, local time and the number of thank-yous.
- "Last three weeks": 3 rows of 7 small squares with the current day outlined, plus "N of 21 days".
- Their Yesterday / Today / Blocker text and any thank-you quotes.

DATA (one doc per user, keyed by user id; subscribe to each collection live with onSnapshot)
- garden/{uid}: { tz, days: { "YYYY-MM-DD": { y, t, weed, at } } }. Days are counted in each person's own time zone. Trim check-ins older than 40 days on save.
- moods/{uid}: { date, mood }
- pulls/{uid}: { keys: { "targetUid|date": isoTime } }, meaning "I'll help" with that blocker
- water/{uid}: { notes: [{ toName, note, at }] }, keeping the last 60
- meta/team { name } and meta/priorities { items }
- Blocker age = number of consecutive days the same person has had a blocker.
- Put settings in a CONFIG object: teamName, bloomAt 0, windowDays 21, maxBack 20, keepDays 40.

EXAMPLE GARDEN (shown until the first real check-in, never saved)
- Maya: 9 check-ins, Sunny, onboarding interview study, thanked by Theo.
- Theo: 3 check-ins, Cloudy, in a different time zone (Tokyo), refunds support macros.
- Priya: 14 check-ins, Drizzly, settings-page usability test, blocker "Still waiting on staging access to rerun task 3." open 3 days.
- Sam: 6 check-ins, no mood, benefits FAQ.
- Inès: 11 check-ins, Stormy, December on-call rota, blocker "Two people haven't confirmed their December shifts."
- "I'll help" on an example only marks it locally and says nothing was saved.

ACCESS
- The page is always viewable. When someone tries to take part without access, show a small dialog instead of hiding the page:
  - Not signed in: "Sign in to take part", with a Sign in link.
  - View-only: "Ask the page owner to make you a Contributor".
  - Opened outside Claude: "Open in Claude to take part".
- If the garden hasn't loaded after 10 seconds, show a notice: "Can't reach the shared garden yet."
- Save errors appear inline (view-only, storage full, or a connection problem).
- Re-render when the date rolls over at midnight.

Accessibility: real buttons and tabs with ARIA, a descriptive aria-label on each plant, visible focus rings, and dialogs that close when you click the backdrop.
