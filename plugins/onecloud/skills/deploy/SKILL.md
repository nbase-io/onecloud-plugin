---
name: deploy
description: Deploy or host an app, website, API, database or scheduled job on OneCloud and return the public URL. Use when the user wants to deploy, publish, host or update something on OneCloud, connect a domain, or run a job on a schedule.
---

# Deploy on OneCloud

OneCloud is organized as workspace, then project (in one region), then service (an app, a database or a scheduled job).

## Deploy an app

1. Pick exactly one source for `deploy`: `files` for code from this conversation or a small folder, `github_repo` for a repository connected to the project, `git_url` for a public repository, or `image` for a container image.
2. The app must listen on the port in the `PORT` environment variable, 8080 by default. When you send `files`, include a Dockerfile unless the project is a common Node.js or Python app.
3. Leave out dependencies, build output, `.git` and `.env` files. Never send secrets in `files`.
4. `deploy` finds or creates the project and service, builds, waits and returns the public URL. While it is still in progress, call `wait_for_deployment`.
5. Give the user the public URL. If the deployment failed, follow the troubleshoot skill.

When a service with the same name exists, `deploy` stops. Set `update=true` only when the user wants to update that service.

## GitHub repositories

`github_status` shows the connection. Without one, give the user the link from `github_connect`. Then use `list_github_repos` and `create_service_from_github`. With automatic deployment on, each push to the branch deploys again.

## Databases and settings

- `create_database` creates PostgreSQL, MongoDB or Redis. Connect an app in the same project with a reference such as `${{db.DATABASE_URL}}`, where `db` is the database service name. Do not copy passwords.
- Ordinary settings go in `variables` when you create the service. The user enters secret values in the OneCloud console.

## Domains

`add_domain` returns DNS records. Show them to the user, and call `verify_domain` after they are set. `check_domains` finds DNS and certificate problems. `add_free_domain` gives an address without DNS setup.

## Scheduled jobs

Check the schedule with `preview_schedule`, create the job with `create_scheduled_job`, test it with `run_job_now`, then read `list_job_runs` and `get_job_run_logs`.

## Ask first

Get the user's approval before `delete_project`, `delete_service`, `rollback_service`, `unset_variables` or `remove_domain`. Say exactly what will change, then pass the `confirm` value.
