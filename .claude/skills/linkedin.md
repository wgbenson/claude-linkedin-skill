# LinkedIn Skill

Use the LinkedIn MCP tools to interact with LinkedIn. Match the user's request to the best tool below.

## Available operations

### Your profile
- **Get my profile**: Use `mcp__linkedin__get_my_profile` — returns name, headline, location, about, and analytics.
  - Add `sections` param (comma-separated) for more detail: `experience`, `education`, `skills`, `certifications`, `projects`, `contact_info`, `posts`, `interests`, `honors`, `languages`

### People
- **Look up a person**: Use `mcp__linkedin__get_person_profile` with their LinkedIn URL or username.
  - Same `sections` param available as above.
- **Search for people**: Use `mcp__linkedin__search_people` with a keyword query. Supports filters like company, title, location.
- **Connect with someone**: Use `mcp__linkedin__connect_with_person` with their profile URL and an optional message.

### Companies
- **Look up a company**: Use `mcp__linkedin__get_company_profile` with the company name or LinkedIn URL.
- **Browse employees**: Use `mcp__linkedin__get_company_employees` with the company URL.
- **See company posts**: Use `mcp__linkedin__get_company_posts` with the company URL.
- **Search companies**: Use `mcp__linkedin__search_companies` with a keyword query.

### Jobs
- **Search jobs**: Use `mcp__linkedin__search_jobs` with keywords, location, and optional filters (remote, job type, experience level).
- **Get job details**: Use `mcp__linkedin__get_job_details` with the job posting URL.

### Messaging
- **View inbox**: Use `mcp__linkedin__get_inbox` to list recent conversations.
- **Read a conversation**: Use `mcp__linkedin__get_conversation` with the conversation URL or ID.
- **Search messages**: Use `mcp__linkedin__search_conversations` with a keyword.
- **Send a message**: Use `mcp__linkedin__send_message` with the recipient's profile URL and message text.

### Feed & discovery
- **View feed**: Use `mcp__linkedin__get_feed` to see recent posts from your network.
- **Sidebar profiles**: Use `mcp__linkedin__get_sidebar_profiles` to see who LinkedIn is surfacing.

### Session
- **Close session**: Use `mcp__linkedin__close_session` to end the browser session when done.

## Usage tips
- Always confirm before sending messages or connection requests — these actions are visible to others.
- When searching people or companies, start broad and narrow down with filters.
- For profile lookups, the default fetch returns the overview; request specific `sections` only when needed to keep responses fast.

## Setup (share this with coworkers)

To use this skill, coworkers need the LinkedIn MCP server configured in Claude Code. Add the following to your project's `.claude/settings.json` or your global `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "linkedin": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-linkedin"]
    }
  }
}
```

Then place this file at `.claude/skills/linkedin.md` inside the shared project repo and commit it.
