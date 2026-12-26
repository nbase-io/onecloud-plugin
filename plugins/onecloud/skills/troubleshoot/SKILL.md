---
name: troubleshoot
description: Find out why an app, database or job on OneCloud failed, is slow or is unreachable, and fix it. Use for failed builds or deployments, crash loops, HTTP errors, high CPU or memory, and domain or certificate problems on OneCloud.
---

# Troubleshoot on OneCloud

Read the evidence before changing anything.

1. `get_service` shows the status and recent events. `list_deployments` shows what changed and when.
2. Read the logs:
   - Failed build: `get_logs` with `stream` set to build.
   - Crash or error at run time: `get_logs` for the service, or `search_logs` across the project to find when it began. `get_log_context` shows the lines around one entry.
3. `get_metrics` shows CPU, memory, restarts and HTTP results. A restart with memory near its limit points to running out of memory.
4. For a domain, `check_domains` tests DNS, certificate, HTTP response and routing.
5. When several services fail at once, check `get_platform_status`.

| What you see | Usual cause |
| --- | --- |
| Deployed but never becomes healthy | The app does not listen on `PORT`, or listens on localhost only |
| Exits right after starting | A missing environment variable or wrong start command. `list_variables` shows the names |
| Cannot reach the database | The app and database are in different projects, or a typed address was used in place of `${{db.DATABASE_URL}}` |
| Works, then restarts under load | The memory limit is too low. See `update_service` and `scale_service` |
| Domain does not open | DNS records are missing or have not spread yet |

Tell the user the cause and the log line or number that shows it. If the logs do not settle it, say so. Fix the code or setting, deploy again, and confirm the service is running. When the user needs the service back quickly, suggest `rollback_service` and wait for their approval.
