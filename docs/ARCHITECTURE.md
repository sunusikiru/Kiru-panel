# Architecture (draft)

- **Panel app** – Laravel web app for users and admins.
- **Agent** – small service on the server that runs privileged tasks (create site, issue SSL, etc.). The panel never runs root commands directly.
- **MCP server** – exposes safe panel actions to AI assistants, using the same permissions as the logged-in user.
