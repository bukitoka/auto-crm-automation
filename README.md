# Auto CRM automation

n8n workflows that react to things happening in the CRM. The CRM sends signed webhooks to n8n
(a new contact, a won deal), and n8n calls the CRM API back with an API key.

## Run it

```bash
cp .env.example .env
# Set N8N_ENCRYPTION_KEY (openssl rand -hex 32)
# Set AUTO_CRM_API_KEY to the AUTOMATION_API_KEY from auto-crm-api/.env

docker compose up -d
./scripts/import-workflows.sh
```

Open http://localhost:5678, create the owner account, and switch each workflow to Active. Then
subscribe the workflows to CRM events, either on the CRM's Automations page or with
`./scripts/register-webhooks.sh` (it asks for the super admin login).

Workflows send email through the API's `/emails/notify`, so they use whatever mail backend the API
has (Brevo). n8n needs no mail credential.

## Production
`.github/workflows/deploy.yml` copies `docker-compose.prod.yml` and the workflows to the Lighthouse
server and restarts n8n. Create `~/apps/auto-crm-automation/.env` from `.env.production.example`
first. n8n listens on the server's loopback only; open it with
`ssh -L 5678:127.0.0.1:5678 user@server` and visit http://localhost:5678.

## Upgrading from n8n 2.x to 3.x

n8n 3 migrates the database on first start, and 2.x should not be run on the migrated data. A push
to `main` deploys automatically, so take the backup **before** merging the new image tag.

On the server, in `~/apps/auto-crm-automation`:

1. In the editor, open Settings > Migration Report and resolve anything it lists.
2. Stop n8n and back up its data volume:

```bash
docker compose -f docker-compose.prod.yml stop
docker run --rm --user root -v auto-crm-automation_n8n_data:/d:ro -v "$PWD:/b" \
  --entrypoint tar docker.n8n.io/n8nio/n8n:2.42.7 czf /b/n8n-before-3.tgz -C /d .
```

Keep `n8n-before-3.tgz` and `.env` (it holds `N8N_ENCRYPTION_KEY`) somewhere safe, then merge.

To roll back, revert the upgrade commit so the compose file names 2.42.7 again, copy it to the
server, and restore the volume. This discards anything n8n saved after the backup:

```bash
docker compose -f docker-compose.prod.yml down
docker run --rm --user root -v auto-crm-automation_n8n_data:/d -v "$PWD:/b:ro" \
  --entrypoint sh docker.n8n.io/n8nio/n8n:2.42.7 \
  -c 'find /d -mindepth 1 -delete && tar xzf /b/n8n-before-3.tgz -C /d'
docker compose -f docker-compose.prod.yml up -d
```

## CRM routing and delivery history

The super admin can configure lead routing and first-response targets under **Automations**.
Use **Delivery history** to see failures and retry manually. Retries reuse the
`X-AutoCRM-Delivery` identifier. Run `make help` for local n8n commands.

## The workflows

| Workflow | When | What it does |
| --- | --- | --- |
| New lead scoring | A contact is created | Scores new leads with AI and creates a follow-up task for hot ones (score 70+) |
| Deal won | A deal is won | Emails the team |
| Overdue digest | Every day at 08:00 | Emails a digest of overdue tasks, grouped by person (skipped when nothing is overdue) |
| Web form intake | Someone fills in the n8n form | Creates a lead in the CRM, which then gets scored |

## Good to know

- The workflows call the CRM with the API key, a service account that is not tied to one admin.
  It can read and write every record, so keep the key private. New leads and follow-up tasks go
  to the contact owner (`owner_id`), never to the service account.
- Web form leads go to the admin set in `AUTO_CRM_LEAD_OWNER_ID`. Without it the lead belongs to
  the service account, which no admin can see.

- Webhook requests carry an `X-AutoCRM-Signature` header (HMAC-SHA256 of the body with the
  subscription secret). The starter workflows don't check it; add that before exposing n8n
  publicly.
- When testing a webhook in the editor ("Listen for test event"), use the `/webhook-test/...` URL.
- After changing workflows in the UI, run `./scripts/export-workflows.sh` and commit the JSON.
- `host.docker.internal` is how the container reaches the API running on your machine.
