# Step 5: Test, then run daily

1. Run [the outreach playbook](../playbooks/outreach.md) once with a cap of 3. Review each draft together.
2. Run [the applications playbook](../playbooks/applications.md) once with 3 jobs.
3. Ask what time they want each day, then schedule it with whatever your app offers (a scheduled task, cron, or a reminder they act on). The prompt should be:

   ```text
   In <path to this repo>, follow playbooks/replies.md, then playbooks/outreach.md.
   ```

   Say plainly whether it runs with their computer off, and whether it will stall waiting for an approval.
4. For applications, ask Muse to repeat the brief daily if their version offers scheduled tasks. Otherwise they paste it in each day.
5. After two weeks, review reply and interview rates and adjust targets or style.

Only discuss `auto_send` once they've approved at least 20 drafts with few edits.

Check off step 5.
