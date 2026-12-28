# Gitea

Painless self-hosted Git service with issues, pull requests, wikis, packages and CI. MIT-licensed.

## What Harbor does

- Runs Gitea on 127.0.0.1 with SQLite and all data in a retained volume.
- Keeps ROOT_URL and DOMAIN in step with the published address.

## Storage

- `data`: Repositories, database and configuration.
- Managed volumes and your folders are retained on remove; Harbor never deletes them.

## First run

1. Open Gitea; the installer shows SQLite pre-selected. Fill in the administrator account section and click Install Gitea.
2. Create an organization or repository and push over HTTPS.

## Notes

- SSH is disabled because Harbor publishes HTTP endpoints only; use HTTPS clone URLs with an access token.
- Registration is closed by default; the admin creates accounts.
- Gitea Actions runners are not included; register an external `act_runner` if you want CI.

Upstream: https://about.gitea.com

## Pictures

- The icon is `assets/logo.svg` from [the project's own repository](https://github.com/go-gitea/gitea).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
