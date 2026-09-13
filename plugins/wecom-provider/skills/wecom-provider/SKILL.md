---
name: wecom-provider
description: >-
  Use the multi-tenant WeCom (WeChat Work / 企业微信) MCP server to message members of MANY customer
  organisations from one deployment (managed self-built model — each customer runs their own self-built
  app). Business tools (send/publish/read/directory) are scoped to the caller's org via its Bearer key;
  admin tools onboard customers and mint per-tenant keys. Triggers on multi-org WeCom messaging,
  onboarding a WeCom customer, issuing a tenant key, or WeCom broadcast/notification to a client's staff.
---

# WeCom Multi-Tenant MCP server (managed self-built)

One deployment serves many customer orgs. Each customer creates their own self-built WeCom app; you
onboard it once and its agent messages that org via a per-tenant key. Two roles by Bearer:

- **Admin** (`PROVIDER_ADMIN_KEY`) — onboarding:
  - `wecom_admin_add_tenant { tenant_id, corpid, agentid, secret, callback_token?, callback_aeskey?, verified_ack:true }`
    → stores creds (encrypted), returns a per-tenant Bearer + callback URL.
  - `wecom_admin_list_tenants`, `wecom_admin_issue_key`, `wecom_admin_revoke_key`,
    `wecom_admin_remove_tenant`, `wecom_admin_tenant_status`.
- **Tenant** (a per-customer key) — scoped to that org:
  - `wecom_message_send`, `wecom_message_send_news`, `wecom_messages_get`,
    `wecom_directory_get_user`, `wecom_directory_list_departments`.

## Onboarding a customer
1. Customer creates a self-built app in their WeCom admin; gives you CorpID / AgentID / Secret
   (+ callback Token/AESKey for inbound); adds relay IP `47.82.68.105` to their Trusted IP.
2. Admin: `wecom_admin_add_tenant` → hand the returned Bearer to that customer's agent; give them the
   callback URL to paste.
3. `wecom_admin_tenant_status { tenant_id }` → `access_token_ok:true` confirms it works.

## Rules & gotchas
- **Tenant isolation is by Bearer** — a tenant key only touches its own org; business tools need a
  tenant key (the admin key can't send). 
- **Broadcasts guarded:** `@all` / whole department / tag require `confirm_broadcast:true`. Sends are
  rate-limited per tenant.
- **Onboard only verified customer orgs** and ramp gently (ban-safety) — a fresh unverified org doing
  an `@all` blast is what gets banned, not self-built apps as such.
- **Recipients are org members** (`touser`/`toparty`/`totag`) in the app's visible range.
- `60020` = that customer hasn't added the relay IP to their Trusted IP; `301002`/`48002` = missing
  scope/interface license in their org.
- Not a WeCom 服务商 app — overseas entities can't be service providers; this uses each customer's own
  self-built app instead.
