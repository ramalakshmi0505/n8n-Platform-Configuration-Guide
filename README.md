# n8n Platform Configuration Guide

A practical checklist for taking n8n from "a workflow a teammate built" to a properly governed automation platform. This covers the configuration a platform engineer owns once n8n moves into production: source control, SSO, log streaming, secrets, access control, and scaling.

> Source control/environments, SSO, log streaming, and external secrets are available on n8n's **Business and Enterprise** plans (self-hosted or Cloud). The Community Edition doesn't include these.

## Table of contents

- [1. Source control & environments (Git)](#1-source-control--environments-git)
- [2. Single sign-on (SAML / OIDC)](#2-single-sign-on-saml--oidc)
- [3. Log streaming](#3-log-streaming)
- [4. External secrets](#4-external-secrets)
- [5. Role-based access control (RBAC)](#5-role-based-access-control-rbac)
- [6. Queue mode & horizontal scaling](#6-queue-mode--horizontal-scaling)
- [7. Variables & environment promotion](#7-variables--environment-promotion)
- [References](#references)

## 1. Source control & environments (Git)

**Why:** lets you treat workflows like code — version them, review changes, and promote them through environments instead of manually exporting/importing JSON.

**Steps:**
1. Set up your Git repository with one branch per n8n environment (e.g. `dev`, `staging`, `main`).
2. In n8n, go to **Settings > Environments > Connect** and point it at your repository.
3. Set up authentication, either:
   - SSH using a deploy key (n8n supports ED25519 and RSA; ED25519 is the default), or
   - HTTPS using a Personal Access Token (PAT).
4. Choose the branch each instance tracks. Instance owners/admins can both push and pull; project admins can push but not pull.
5. Promote changes between environments by merging branches (`dev` → `staging` → `main`) — the same way you'd promote any other code change.

## 2. Single sign-on (SAML / OIDC)

**Why:** centralizes authentication and keeps access reviews tied to your identity provider instead of a separate n8n user list.

**Steps:**
1. Go to **Settings > SSO** and select a protocol — SAML or OIDC.
2. For SAML: note the n8n Redirect URL and Entity ID, then register them with your IdP.
3. For OIDC: register n8n as a client application with your IdP (Azure AD, Okta, Auth0, and Google Workspace are all supported) and add the client ID/secret and discovery endpoint.
4. Map IdP attributes to n8n instance roles and project roles so access is provisioned automatically on first login.
5. Optional: configure SSO entirely through environment variables instead of the UI (supported from n8n v2.18.0), so the setup is reproducible across environments.

## 3. Log streaming

**Why:** gives your SIEM/observability stack visibility into workflow and execution events instead of relying on someone noticing a failure manually.

**Steps:**
1. Go to **Settings > Log Streaming > Add new destination**.
2. Choose a destination type (Syslog, Webhook, Sentry, etc.) and enter its connection details.
3. Under **Select Events**, choose which event types to stream, then save.
4. For encrypted transport into your SIEM, use the Syslog destination with TLS over TCP.
5. On self-hosted instances, destinations can be defined as code instead of clicked through the UI:

   ```bash
   N8N_LOG_STREAMING_MANAGED_BY_ENV=true
   N8N_LOG_STREAMING_DESTINATIONS='[{"type": "syslog", "host": "...", "port": 6514, "tls": true}]'
   ```

   n8n reapplies these on every startup and locks the Log Streaming UI to read-only — useful if log destinations should live in your infra repo rather than be clicked through manually.

## 4. External secrets

**Why:** keeps API keys and credentials out of n8n's own credential store and under the same vault your other infrastructure already trusts.

**Steps:**
1. Go to **Settings > External Secrets**.
2. Connect a provider — n8n supports AWS Secrets Manager, Azure Key Vault, GCP Secrets Manager, HashiCorp Vault, 1Password (via Connect Server), and Infisical.
3. n8n loads secrets from the vault at execution time rather than storing the values itself.
4. Choose global vs. project-level vaults depending on whether a secret should be shared instance-wide or scoped to one project.
5. From n8n v2.13.0, instance owners/admins can grant project editors and admins access to external secrets without giving them full instance access.

## 5. Role-based access control (RBAC)

**Why:** scopes who can see and change what, at both the instance and project level.

**Two tiers:**
- **Instance-level (account types):** Owner, Admin, Member
- **Project-level (role types):** Project Admin, Project Editor, Project Viewer

**Notes:**
- Scope access by project first, then refine permissions within the project.
- Variables and tags are global and aren't scoped by RBAC — keep that in mind when naming them.

## 6. Queue mode & horizontal scaling

**Why:** decouples triggering a workflow from running it, so traffic spikes queue up instead of taking the instance down.

**Steps:**
1. Set `EXECUTIONS_MODE=queue` on the main instance and on every worker.
2. Point the main instance and all workers at the same Redis instance (the queue broker) and the same database — avoid SQLite in queue mode.
3. Run workers as separate processes/containers; each one can handle multiple concurrent executions.
4. On Kubernetes, scale worker replica count based on queue depth rather than running everything in a single pod.
5. The main instance keeps handling triggers and webhooks; workers only pick executions off the queue.

## 7. Variables & environment promotion

**Why:** keeps environment-specific values (API endpoints, tenant IDs, base URLs) out of the workflow definition so the same workflow runs correctly in dev, staging, and prod.

**Steps:**
1. Go to **Settings > Variables** and define values per environment instead of hardcoding them in nodes.
2. Reference variables inside workflows rather than pasting literal values.
3. Variables sync through source control alongside workflows, so promoting a workflow between environments doesn't require re-entering values — just setting the variable once per environment.

## References

- [Source control and environments](https://docs.n8n.io/source-control-environments/)
- [Set up SSO](https://docs.n8n.io/hosting/securing/set-up-sso/)
- [Log streaming](https://docs.n8n.io/log-streaming/)
- [External secrets](https://docs.n8n.io/external-secrets/)
- [RBAC role types](https://docs.n8n.io/user-management/rbac/role-types/)
- [Configuring queue mode](https://docs.n8n.io/hosting/scaling/queue-mode/)

---

Maintained by [Ramalakshmi Mani](https://linkedin.com/in/ramalakshmim) · [github.com/ramalakshmi0505](https://github.com/ramalakshmi0505/)
