---
title: Self-Host Runbook
description: Install, enroll, run and upgrade a CasePack self-hosted deployment with Docker Compose or Podman.
---

This runbook takes a CasePack self-hosted deployment from a fresh server to signed-in users, and covers renewal and upgrades. It is for the design-partner preview; read [Self-Hosting](/self-hosting/) first for what the preview supports.

:::note[What this runbook covers]
Every step here runs in our self-host QA against the published bundle: install, enrollment, first sign-in, inviting users, credential renewal, and upgrading between releases. [Not yet validated](#not-yet-validated) lists what isn't covered yet. For those, contact us and we'll do it with you.
:::

## Before You Start

You need:

- A Linux server (or a Mac for evaluation) with **Docker Engine 28+ and Docker Compose v2**, or **Podman with `podman compose`**. Before Docker Engine 28, other machines on the same network can reach ports published only to the server itself, such as the Keycloak admin console.
- `git` and `openssl`.
- At least 15 GB of free disk for the images and your data.
- Outbound HTTPS from the server to `https://licensing.samuelumeh.com`.
- An **SMTP server**. CasePack sends user invitations through it, and won't invite users without it.
- A **CasePack Self-Hosted entitlement**, and an account on the [licensing portal](https://licensing.samuelumeh.com/portal).

:::caution[HTTPS for your team]
Browsers allow CasePack's sign-in only over HTTPS or on the server itself (`localhost`). Over plain HTTP, your team can't sign in from their own PCs. To serve them, use the [HTTPS setup](#serve-your-team-over-https): a DNS name for the server and a certificate for it. Plan it before the first start.
:::

Over plain HTTP, the bundle uses these ports on the server:

| Port | Service | Who needs to reach it |
|---|---|---|
| 3000 | Web app | Your users' browsers |
| 8080 | API | Your users' browsers |
| 8081 | Keycloak sign-in (only the `casepack` realm) | Your users' browsers |
| 8333 | Evidence storage (S3) | Your users' browsers, for evidence uploads and downloads |
| 8082 | Keycloak admin console | Only you. It listens on the server itself (`127.0.0.1`). |

With the HTTPS setup, only its TLS front is published: CasePack on 443, the API on 8443, sign-in on 8444 and evidence storage on 8445, all on your DNS name. PostgreSQL isn't published either way. To reach the admin console from another machine, open an SSH tunnel and then go to `http://localhost:8082/admin/`:

```bash
ssh -L 8082:localhost:8082 <your-server>
```

## 1. Get the Bundle

```bash
git clone https://github.com/sammyeby/casepack.git
cd casepack
```

## 2. Configure

Create your configuration from the template and make it readable only by you:

```bash
cp .env.example .env
chmod 600 .env
```

Edit `.env` and fill in these settings. Generate each secret separately. Never reuse one, and never use an example value.

| Setting | Value |
|---|---|
| `DB_PASS`, `DB_APP_PASS`, `KC_DB_PASS`, `KC_ADMIN_PASS` | One `openssl rand -hex 32` each. `DB_APP_PASS` is the API's own database role; the API doesn't connect as the database superuser. |
| `S3_ACCESS_KEY` | `openssl rand -hex 16` |
| `S3_SECRET_KEY` | `openssl rand -hex 32` |
| `CASEPACK_KEYCLOAK_SA_CLIENT_SECRET` | `openssl rand -hex 32` |
| `CASEPACK_SELF_HOST_BOOTSTRAP_ADMIN_EMAIL` | The first CasePack administrator's email address |
| `CASEPACK_SELF_HOST_BOOTSTRAP_ADMIN_INITIAL_PASSWORD` | `openssl rand -base64 18`. A temporary password: you choose a new one at first sign-in. Every CasePack password needs at least 12 characters, and can't be the username or email. |
| `KC_SMTP_HOST`, `KC_SMTP_PORT`, `KC_SMTP_FROM`, `KC_SMTP_USER`, `KC_SMTP_PASSWORD` | Your mail server. Adjust `KC_SMTP_STARTTLS`, `KC_SMTP_SSL` and `KC_SMTP_AUTH` if it needs to. |

Leave these as shipped:

- `CASEPACK_LICENSE_PUBLIC_KEY`: the public key CasePack uses to verify its licence credentials.
- `LICENSING_API_URL` and `LICENSING_PORTAL_URL`.
- `CASEPACK_API_VERSION` and `CASEPACK_SPA_VERSION`: the versions this bundle was tested with.

:::caution
Keycloak reads its realm settings only on its **first** start: SMTP, the service-account secret, and the address users sign in from (the HTTPS setup). Set them before you start. To change SMTP later, see [Sign In and Invite Users](#6-sign-in-and-invite-users). To rotate the service-account secret, open the Keycloak admin console (`http://localhost:8082/admin/`, realm **casepack**; see [the ports](#before-you-start) for the tunnel) at **Clients** → **casepack-user-manager** → **Credentials** and click **Regenerate**. Copy the new secret into `CASEPACK_KEYCLOAK_SA_CLIENT_SECRET` in `.env`, then run `docker compose up -d`.
:::

### Serve your team over HTTPS

Skip this to evaluate CasePack on the server itself. To let your team sign in from their PCs:

1. Choose a DNS name for the server, such as `casepack.example.com`, and point it at the server.
2. Get a certificate for that name from your usual certificate authority. Save the certificate with its intermediates as `tls/fullchain.pem`, and the key as `tls/privkey.pem`:

   ```bash
   chmod 600 tls/privkey.pem
   ```

3. In `.env`, set:

   ```bash
   CASEPACK_HOSTNAME=casepack.example.com
   COMPOSE_FILE=docker-compose.yml:docker-compose.https.yml
   ```

   With Podman, use `COMPOSE_FILE=docker-compose.yml:docker-compose.podman.yml:docker-compose.https.yml`. `COMPOSE_FILE` makes every `docker compose` command below, and `activate.sh`, use the HTTPS setup.

Your team then opens `https://casepack.example.com`. The API, sign-in and evidence storage use the same name on ports 8443, 8444 and 8445, so allow those through your firewall too. To use other ports, see the HTTPS section of `.env.example`.

When the certificate is renewed, replace the two files and run:

```bash
docker compose run --rm tls-certs
docker compose restart tls-front
```

## 3. Start CasePack

```bash
docker compose up -d
```

With Podman, include the Podman override in every Compose command:

```bash
podman compose -f docker-compose.yml -f docker-compose.podman.yml up -d
```

The API is ready when its health check answers `UP`:

```bash
curl -s http://localhost:8080/actuator/health
```

Until it's enrolled, CasePack runs in **setup mode**: it creates no customer data, and nobody can sign in yet. The API log says so:

```bash
docker compose logs api | grep "entered SETUP"
```

## 4. Create an Enrollment Code

1. Sign in to the [licensing portal](https://licensing.samuelumeh.com/portal).
2. Under **CasePack Self-Hosted entitlement**, choose the deployment to enroll: **Primary**, or **Recovery/test** for a second deployment.
3. Click **Create enrollment code**.

The code works once and expires after **10 minutes**, so have the next step ready. Don't put the code in `.env`, in a command line or in a ticket.

Each deployment slot holds one installation. To move CasePack to another server, or to free the Recovery/test slot, click **Revoke** next to the old deployment in the portal first. It stops renewing at once, and becomes read-only when its current credential expires. Then create a code for the slot and enroll the new server.

## 5. Enroll

From the `casepack` directory, run `activate.sh` and paste the code when it asks. It doesn't show what you paste:

```bash
./activate.sh
```

To enroll from a script instead, save the code to a file only you can read, and pass the file:

```bash
(umask 077; read -rsp 'Enrollment code: ' code && printf '%s' "$code" > ~/casepack-enrollment-code); echo
./activate.sh --code-file ~/casepack-enrollment-code
rm ~/casepack-enrollment-code
```

`activate.sh` refuses a file others can read, and passes the code to CasePack on its input, never on a command line. It uses Docker Compose if it's installed, and Podman Compose otherwise. A successful enrollment prints:

```text
Enrollment complete.
Installation: inst_4d551e2545ea4a3bbb029df00171f749
Credential sequence: 1
Credential expires: 2026-12-26T08:13:31Z
Enrollment complete. The durable identity is in the licensing-state volume.
Next: docker compose up -d
If CasePack is already running, it applies the enrollment within a minute.
```

Your installation ID will differ. If CasePack is running, there's nothing more to do: within a minute the API applies the credential and creates the first administrator and workspace, without a restart. To watch for it:

```bash
docker compose logs -f api | grep -E "Applied a new Connected credential|Self-host bootstrap complete"
```

If the code expired before you used it, create a new one. If `activate.sh` reports any other error, send us its output and the result of [the status command](#7-check-status-and-renewal). It never contains the code.

## 6. Sign In and Invite Users

Open `https://` and your DNS name with the HTTPS setup, or `http://localhost:3000` on the server itself, and sign in with the administrator email and initial password from `.env`. Keycloak asks you to choose a new password.

To add people, use **Create User** on the users page. See [Users & Roles](/users-roles/) for the roles. Each person gets an invitation email to set their password and verify their address.

If SMTP isn't configured, CasePack refuses the invitation with **"Email isn't set up for this CasePack installation…"** and creates nothing. To set up email after the first start, use the Keycloak admin console:

1. Open `http://localhost:8082/admin/` on the server, or through the [SSH tunnel](#before-you-start), and sign in as `admin` with `KC_ADMIN_PASS`.
2. Switch to the **casepack** realm.
3. Open **Realm settings**, then the **Email** tab, and enter your mail server.

## 7. Check Status and Renewal

```bash
docker compose run --rm --no-deps api licensectl status
```

```text
Status: ENROLLED
Installation: inst_4d551e2545ea4a3bbb029df00171f749
Credential sequence: 2
Credential present: true
```

CasePack renews its credential automatically about once a day. Each credential is valid for up to 30 days, so the server can be offline from the licensing service for up to 30 days without losing write access. A renewal raises the **credential sequence** by one. The licensing portal shows each deployment's sequence and when it was last seen.

To renew now:

```bash
docker compose run --rm --no-deps api licensectl refresh
```

The running API applies the new credential within a minute, with no restart.

## 8. Upgrade

Your `.env` pins the versions you installed, so `git pull` alone doesn't upgrade CasePack. When we announce a release:

1. Back up first. See [Backup, Restore, and Redeploy](/self-hosting/#backup-restore-and-redeploy).
2. Get the new bundle files:

   ```bash
   git pull
   ```

3. Check whether the new `.env.example` adds settings your `.env` lacks:

   ```bash
   diff <(grep -oE '^[A-Z0-9_]+=' .env.example | sort) <(grep -oE '^[A-Z0-9_]+=' .env | sort)
   ```

   Add any setting listed with `<`, and read its comment in `.env.example`.
4. Set `CASEPACK_API_VERSION` and `CASEPACK_SPA_VERSION` in `.env` to the announced versions.
5. If the bundle's `compatibility.yaml` lists **`realmChanges`** since your version, apply each in the Keycloak admin console as described there. Keycloak reads the realm file only on its first start, so an upgrade doesn't apply them.
6. Pull the images and restart:

   ```bash
   docker compose pull
   docker compose up -d
   ```

An upgrade keeps the installation, its credential and your data: CasePack doesn't enroll again. Afterwards, `licensectl status` shows the same installation ID.

## Not Yet Validated

Not yet covered by our QA, so contact us before you rely on them:

- Restoring from backup, and reconciling the licensing state afterwards.
- Rolling back to an earlier version.
- Replacing a deployment's identity, for example after losing the `licensing-state` volume.
- A licensing outage longer than the 30-day credential.
- Kubernetes/Helm, or more than one API replica.

## Related

- [Self-Hosting](/self-hosting/): what the preview supports, privacy, recovery states and backups.
- [Licensing & Access States](/licensing-access/)
- [Users & Roles](/users-roles/)
