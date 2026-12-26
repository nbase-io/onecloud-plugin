---
name: get-started
description: Connect OneCloud and make the first deployment. Use right after installing OneCloud, when the user asks how to begin with OneCloud, or when OneCloud tools report that sign-in is needed.
---

# Get started with OneCloud

1. Call `whoami`. If it needs sign-in, ask the user to connect OneCloud in this app and approve access in the browser. Reading needs the Read permission, deploying needs Write. Do not ask for a password, token or key.
2. Call `list_projects` and tell the user in one or two lines which account is connected and what is already running.
3. Offer the next step that fits what the user is working on:
   - Code in this conversation or folder: deploy it.
   - A GitHub repository: `github_status`, then `github_connect` if nothing is connected.
   - Services that already run: check their status and recent errors.
4. Deploy only after the user says what to deploy. Follow the deploy skill.

If an answer says the permission is insufficient, the user approved without Write. They disconnect the app under Account settings, Connected apps in the OneCloud console and connect again.
