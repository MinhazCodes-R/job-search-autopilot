# Daily outreach

Read `my/preferences.yaml`, `my/profile.md`, `my/outreach-styles.md`, `my/outreach.csv` and `my/do-not-contact.txt`.

## 1. Pick companies
Take target companies first, then similar ones. Prefer companies with an open role that fits, and recent applications from `my/applications.csv`. Job posting and company searches cost credits.

## 2. Find people
Use Apollo people search (free) with the titles in preferences, filtered to the company and location. Choose at most 2 people per company.

## 3. Filter before spending
Drop anyone in `my/outreach.csv` or `my/do-not-contact.txt`, or already in their Gmail sent mail.

## 4. Get emails
Tell them the credit estimate, unless it's within `daily_credit_cap`. Enrich only the people you'll write to today. Skip any address Apollo doesn't mark as verified. Never guess an address from a name pattern.

## 5. Write
Start from the approved style. Each email needs:
- one specific, checkable reason for this company or role
- one or two facts from the profile that matter for it
- one small ask
- under 120 words, plain text
- a line making it easy to say no
- the resume attached or linked, if preferences say so and your Gmail tool can

If you can't find a real reason to write to someone, skip them.

## 6. Draft or send
- `auto_send: false` (default): create Gmail drafts and show a summary for review.
- `auto_send: true`: send, spaced out rather than all at once. Stop for the day at the first bounce notice or sending-limit error.

Never exceed `emails_per_day`, follow-ups included.

## 7. Log
Add each to `my/outreach.csv` with status `drafted` or `sent`. Next run, check sent mail and update drafts they have since sent.

End with: how many, to whom, credits used, and anything you need from them.
