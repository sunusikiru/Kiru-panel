# Architecture (draft)

- **Panel app** – FastAPI (Python) app for admins and hosting accounts.
- **Agent** – small service on the server that runs privileged tasks (create site, issue SSL, etc.). The panel never runs root commands directly.
- **MCP server** – exposes safe panel actions to AI assistants, using the same permissions as the logged-in user.
