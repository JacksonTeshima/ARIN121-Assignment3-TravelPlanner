# ARIN121 Assignment 3 – Travel Planner

A conversational travel planner built as a system prompt for Google AI Studio (Playground). It started as my Assignment 2 travel planner. Assignment 3 adds a main menu and a new multi-turn activity that helps travellers choose between destinations.

## What the travel planner can do

1. **Plan a trip** (from Assignment 2): builds a day-by-day itinerary (morning, afternoon, evening) for a chosen destination. It asks follow-up questions about who is travelling, budget level and pace; adds an "If it rains:" backup for each day plus a typical-weather and packing note; revises only the day or activity you ask to change; and asks which place you mean when a destination name is ambiguous (e.g., Kingston). It stays on travel topics only and never invents live prices or bookings.
2. **Choose a destination** (new): compares 2–3 places the traveller is considering against their top priorities, asks whether anything still worries them, refines the recommendation from their answer, and can then hand straight off to planning the trip.

The planner keeps a running list of trip details (destination, trip length, dates, who is travelling, budget level, pace, interests, constraints) and carries it forward when you switch activities, so it doesn't ask for the same information twice.

## How to use it

1. Paste the contents of `system-prompt.md` into the **System instructions** box in Google AI Studio Playground.
2. Start with a general message such as "Hi, I need help with a trip." The planner shows the menu.
3. Choose an activity by typing the **number** (`1` or `2`), the **activity name** ("Choose a destination"), or your request in your own words ("I can't decide between Lisbon and Porto").
4. **Choose a destination:** give the places you're deciding between and what matters most to you. The planner shows a comparison table and its current lean, then asks if anything still concerns you. Reply with any concern (for example, "I won't have a car") and it updates the recommendation. Say you have no more concerns to get a final recommendation and an offer to plan the trip.
5. **Switching:** at any point, ask for the other activity (for example, "Actually, let's just plan the trip") or type `menu`. The planner confirms the switch and keeps the details you have already given.

## Files

- `system-prompt.md`: the full system prompt (Assignment 2 prompt, small edits so it works with the menu, plus Assignment 3 Modules A–C).
- `README.md`: this file.

The original Assignment 2 prompt is kept in the commit history (commit "Preserve Assignment 2 starting prompt").
