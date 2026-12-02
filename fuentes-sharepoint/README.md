# Fuentes SharePoint

Remote MCP connector for The Fuentes Firm's SharePoint (Dataverse, PI Defense Team, Transactional with all of its client subsites, and Commercial Litigation Team).

- Each user signs in with their own Microsoft 365 account. Access is limited to members of the Entra group "SharePoint MCP Users".
- File bytes go directly between the bot and SharePoint; the server never handles file content.
- Deletes always go to the site's recycle bin and are never permanent.
- New client subsites under Transactional appear automatically; no plugin change is needed.
- Usage instructions are delivered by the server when a bot connects.

## Admin setup
After adding this plugin to the team marketplace, set `SP_MCP_CLIENT_SECRET` under Plugins > Configure. Do not commit the secret to this repository.
