### User and scenario

User: a daily commuter who uses the app to get to work by bus.

Scenario: they search for a route, check when the bus is coming, pay the fare and get an alert before their stop. Some of this happens outdoors or on a noisy bus.

To check: age, abilities, device, payment method, trip length and how familiar they are with the route are all unknown.

### Overall result: 3.0, Needs improvement

(4 + 5 + 2 + 3 + 2 + 1 + 3 + 4) ÷ 8 = 24 ÷ 8 = 3.0

This is right on the boundary. One rating a single point lower would give 2.9, or Not friendly. The overall score also hides two steps that fall below 3.0.

### Step-by-step results

| Step | User goal | Ease rating | Result | Pain points | Design idea (proposal) |
|---|---|---|---|---|---|
| Search route | Find a way to work | (4 + 5) ÷ 2 = 4.5 | Friendly | None reported | Keep the current search; optionally add a saved "Work" shortcut |
| Check arrival time | Know when the bus comes | (2 + 3) ÷ 2 = 2.5 | Not friendly | Inaccurate times; text too small outdoors | Label times "live" or "scheduled", show last update, enlarge text, raise contrast |
| Pay fare | Pay without trouble | (2 + 1) ÷ 2 = 1.5 | Not friendly | Too many steps; card rejected with no reason | Saved payment method, fewer steps, clear error with a next action |
| Get stop alert | Get off at the right stop | (3 + 4) ÷ 2 = 3.5 | Needs improvement | Easy to miss on a noisy bus; possibly unreliable | Vibration, sound and a persistent on-screen alert, with adjustable timing |

To check: "helpful when it works" suggests the alert sometimes fails, but the comment doesn't say how.

### Redesigned journey (proposed)

1. Home and search: the current search stays, with a "Work" shortcut.
2. Route and arrival: large arrival time, "live" or "scheduled" label and "updated at" time. If live data is missing, the screen says so.
3. Pay fare: fare and saved method on one screen, with one clear "Pay" button.
4. Payment problem (only if payment fails): a plain-language reason where the payment provider supplies one, plus "Try again" and "Use another method". It also states whether any money was taken.
5. Stop alert setup: destination filled in from the route; the user chooses when to be alerted and how.
6. On the bus: shows the next stop and stops remaining. The alert vibrates, sounds and stays visible until dismissed.

Accessibility on all screens: follow the phone's text size setting, support screen readers, use large touch targets, and never rely on colour or sound alone.

### Priorities

| Rank | Change | Why |
|---|---|---|
| 1 | Explain payment failures and offer a way to recover | Lowest-rated comment (1); may stop the user paying at all |
| 2 | Investigate and improve arrival accuracy | Affects trip planning; a new screen design alone won't fix bad data |
| 3 | Shorten the payment flow | Payment is the lowest-scoring step |
| 4 | Improve text size and contrast | Directly reported, and matters for accessibility |
| 5 | Make stop alerts harder to miss and check reliability | Step scores 3.5, but a missed stop disrupts the trip |

This ranking is my judgement from severity; effort and frequency are unknown.

### User tests

Suggested starting point: 5 to 8 commuters, including people with low vision or hearing loss and screen reader users. The targets are proposals.

| Test | Task | Proposed pass target |
|---|---|---|
| Payment failure | Recover from a simulated card rejection | Most users recover without help |
| Payment flow | Pay a test fare in old and new designs | Fewer steps and less time, with no more errors |
| Readability | Read the arrival time outdoors in bright light | All users read it correctly |
| Stop alert | Notice the alert with bus noise, phone in pocket | All users notice it in time |
| Arrival accuracy | Compare app times with actual arrivals (data check, not a user test) | Team agrees an acceptable error margin |

After each user test, ask for the same 1 to 5 ease rating and recalculate the averages.

### Limits and checks

- There are only 8 responses, 2 per step, so treat the scores as early signals.
- It's unclear whether these came from 8 people or fewer.
- The file doesn't say how many payment steps there are, why the card was rejected or how inaccurate the times were.
- No design idea has been tested yet.