# Step 2: Connect Apollo

Docs: https://docs.apollo.io/docs/apollo-mcp

1. Check whether Apollo tools are already available to you. If so, skip to 3.
2. Connect the server at `https://mcp.apollo.io/mcp`. In Claude Code:

   ```bash
   claude mcp add --transport http apollo https://mcp.apollo.io/mcp
   ```

   Then the person runs `/mcp`, picks `apollo` and signs in. In other clients, add the same URL as a remote MCP server. A restart may be needed.
3. Test with a people search. It costs no credits.
4. Explain what does cost credits: company search, job postings, enrichment (how you get an email address) and email validation. Check their balance if a tool allows it, and record a `daily_credit_cap` in `my/preferences.yaml`.

Check off step 2.
