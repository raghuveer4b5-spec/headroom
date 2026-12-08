# Discovery: Headroom as a Claude connector for family members

Date: 8 Dec 2026. Status: discovery, nothing built.

## Idea

Each family member adds Headroom to their own Claude as a custom connector and signs in with Google
once. In chat they set goals, agree a weekly plan, and ask "what should I do today?". Headroom reads
Google Health live, works out readiness, and adjusts the day's session. It isn't limited to running:
any activity the watch logs counts.

## Findings

### Claude side

| Question | Finding | Source |
|---|---|---|
| Which plans can add a custom connector? | Free, Pro, Max, Ultra, Team and Enterprise. **Free allows one custom connector.** | support.claude.com, "Get started with custom connectors using remote MCP" |
| Where is it added? | Web (claude.ai), Claude Desktop or Cowork. Once added, it also works in the mobile app. | same |
| Who calls the server? | Anthropic's cloud, not their phone. The server must be public over HTTPS. | same |
| Sign-in | OAuth, using either Claude's client (CIMD) or automatic registration (DCR). The redirect URL is `https://claude.ai/api/mcp/auth_callback`. | claude.com/docs/connectors/building/authentication |

### Google side

| Question | Finding | Source |
|---|---|---|
| Can we stop the 7-day sign-in expiry? | Testing mode: refresh tokens always expire after 7 days. In production but unverified: any Google user can sign in, they see a "Danger" unverified-app warning, and the cap is 100 users over the project's lifetime. Google says this is "strongly discouraged", but it's allowed. It is not listed as having the 7-day expiry. | developers.google.com/identity/protocols/oauth2/production-readiness/overview; support.google.com/cloud/answer/15549945 |
| Personal mode? | It has no expiry and no warning, but only the account that created the app can sign in. It works for Raghuveer only, not for family. | support.google.com/cloud/answer/15549945 |
| Full verification | Restricted scopes need a security assessment (CASA). Not worth it for a family app. | restricted-scope-verification page |
| Client type | A server needs a **Web application** OAuth client with the Worker's callback URL. The current client is a Desktop client. | Google Health setup page |

### Gemini (later)

Gemini's custom apps (MCP) require users who are 18+, **in the US**, on a personal Google account,
with Gemini history on. The same server would work once that opens up for the family.
Source: support.google.com/gemini/answer/17209137.

### Hosting

- Cloudflare has a ready template, `cloudflare/ai/demos/remote-mcp-google-oauth`: a remote MCP
  server where users sign in with Google, built on `workers-oauth-provider` (OAuth 2.1 with DCR
  and CIMD).
- That library stores each user's upstream data (the Google refresh token) encrypted. Only that
  user's own access token can decrypt it, so Raghuveer can't casually read it and neither can a
  leaked database. The side effect is that a server job running with nobody signed in can't
  fetch their data. That rules out a morning email unless the tokens are stored differently.

### Codebase fit

- `src/core/` (readiness, load, stats) has no Node-only dependencies. It can run in a Worker
  unchanged.
- `src/adapters/google-health.js` uses `fs` only for the client and token files. It needs a token
  store passed in, and the HTTP calls already go through `fetchImpl`.
- `src/core/plan.js` is running-specific (km, paces, long runs). The family plan needs a new
  sport-neutral format: each day is an activity, an intensity (hard, moderate, easy or rest) and
  minutes. `plan.js` stays for Raghuveer's own running.
- The backlog items now matter: strength load is undercounted from average HR (session RPE), and
  the advice wording is running-flavoured.

## Risks

1. ~~Google may block restricted Health scopes for an unverified production app.~~ **Resolved
   8 Dec 2026:** the app was published (unverified). A test sign-in got all three scopes, and the
   token response had no `refresh_token_expires_in`, so the 7-day expiry is gone. Each new person
   sees Google's "unverified app" warning once and has to click Advanced to continue, and each one
   counts toward the 100-user lifetime cap. Sign-ins made while the app was in Testing still
   expire, so both siblings need to sign in once more.
2. **Health data passes through Anthropic** as part of the chat, and through Raghuveer's server.
   Family members should know this.
3. **Running a public server with OAuth.** The template and library cover most of it. Keep tools
   to reading data and saving goals and plans, with no deletes.
4. **Free plan limit.** If a sibling already uses their one custom connector, Headroom can't be
   added.
5. **The 100-user lifetime cap** on the Google project. That's fine for family, but it rules this
   out as a public product without verification.

## Open questions for the family (user discovery)

1. Which Claude plan do they have? Do they already use a custom connector?
2. What do they want out of this in their own words (for example fat loss, badminton fitness,
   strength, consistency), and how many sessions a week do they actually manage now?
3. Would they ask Claude each morning, or do they need a nudge (a notification or email)?
4. What does a "flexible day" mean to them: a shorter session, an easier one, swapping to another
   activity, or permission to rest?
5. Are they comfortable with their health data going to Claude and to a server Raghuveer runs?

## Questions for Raghuveer

1. Does he have a Cloudflare account? The free tier covers this.
2. Is he OK switching the Google app to "In production" (unverified), and creating a Web client?
