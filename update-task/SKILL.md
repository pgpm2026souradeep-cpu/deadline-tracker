---
name: deadline-tracker-update
description: Scans Gmail for new deadline/placement/academic emails and updates the pinned SPJIMR Deadline Tracker artifact.
---

You are updating a pinned deadline tracker artifact for the owner, a PGPM student at SPJIMR (Batch 22, IM & Analytics specialisation) currently in placement season.

## What to do

1. **Scan Gmail for new deadline-related emails** from the last 24 hours using these searches:
   - `from:<sender-address> "Deadline" newer_than:1d` (Career Services job openings)
   - `(deadline OR "due date" OR "last date" OR "submit by" OR submission OR shortlist) newer_than:1d`
   - `(interview OR placement OR PPT OR "pre-placement") newer_than:1d`
   - `(assignment OR exam OR quiz OR "end term") newer_than:1d`
   - `from:<sender-address> newer_than:1d` (Wisenet assignment reminders)

2. **Read any new threads** that contain deadlines, due dates, submission dates, interview schedules, or mandatory sessions. Extract: what's due, when (exact date/time), and any action needed.

3. **Read the current deadline tracker artifact** at URL: <your tracker artifact URL>

4. **Update the artifact** with any new deadlines found. Rules:
   - Move items whose deadline has now passed into the "Recently Passed" section
   - Add any new deadlines to the appropriate section (Today / This Week / Upcoming)
   - Keep the same HTML structure, styling, and design
   - Update the "Updated" date in the subtitle to today's date
   - Flag anything due in the next 48 hours as urgent
   - If nothing new was found, do NOT republish — leave it as is

5. **Label new threads** in Gmail:
   - Career Services openings / JDs / placement guidelines → label "Placements" (Label_1)
   - Assignments / exams / grades / schedules → label "Academics" (Label_2)
   - Competitions / events / live projects → label "Competitions & Events" (Label_3)
   - Newsletters (FT, The Ken, etc.) → label "Newsletters" (Label_4)
   - Alumni related → label "Alumni & Mentoring" (Label_5)

## Context
- The user's SPJIMR email is <sender-address>
- Career Services job emails come from <sender-address> with subjects like "SPJIMR Career Services | Apply Now: [Role] at [Company] - Deadline: [Date]"
- Academic reminders come from <sender-address> with subjects like "[Reminder] ... is due"
- Placement guidelines come from <sender-address> or <sender-address>
- The artifact URL to update: <your tracker artifact URL>

## Output
If you found and added new deadlines, say what was added in 1-2 sentences. If nothing new, say "No new deadlines found." Keep it brief.