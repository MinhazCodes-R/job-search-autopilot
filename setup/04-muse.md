# Step 4: Set up Muse

Muse is Meta's agent. It has a browser and can fill in forms. You can't control it: as of December 2026 we found no documented API or MCP server for it. You write its instructions, and the person pastes them in and brings the results back.

1. The person signs up at https://muse.ai or in the Muse app. If it isn't available to them, mark this step "unavailable" and tell them they can still do outreach.
2. Fill in `my/muse-brief.md` from `my/profile.md`, `my/answers.md` and `my/preferences.yaml`. It has to be self-contained, because Muse can't read this repo.
3. They paste the brief into Muse and attach their resume.
4. They sign in to any job sites themselves, in Muse's browser. Never ask them to type a password to you or into the chat.
5. **Smoke test with one real job they want.** Tell Muse to fill the form and stop before submitting. Check with them:
   - Did the resume upload? (Meta's launch post doesn't say file upload works, so verify it.)
   - Is every field true and in the right place?
   - What happened at any login or CAPTCHA?
6. Fix the brief and repeat until a test run is clean.

Product features change. Trust what they see in Muse over this file.

Check off step 4.
