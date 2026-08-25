## Domain

The application domain is `letsgomealnow.tech` — live at
https://letsgomealnow.tech and https://www.letsgomealnow.tech.

It was registered by Romain Nicod through his professional GitHub account
`rnicod-bma`, using the GitHub Student Developer Pack `.TECH` offer.
Expires **25 Aug 2027**. Auto-renew is **off**.

For anything concerning the domain, including renewal, DNS records and
transfer, contact Romain Nicod.

## Setup

| Layer | Provider |
|---|---|
| Registrar | **Namify Domains** (get.tech) |
| DNS | **Cloudflare**, free plan — nameservers `macy.ns.cloudflare.com` / `vasilii.ns.cloudflare.com` |
| Host | **Heroku**, app `gomeal` (EU) |

| Record | Type | Target | Proxy |
|---|---|---|---|
| `@` | CNAME | `perpendicular-mosquito-hpvbfcl90qswqoli8e6gb059.herokudns.com` | **DNS only** |
| `www` | CNAME | `flat-carrot-fl30lc6pk0i9z1ocm3mrhrgo.herokudns.com` | **DNS only** |

> **Why Cloudflare and not Namify?** Heroku requires a CNAME-like record on the
> apex and forbids A records — its IPs are dynamic. Namify's DNS supports no
> ALIAS or ANAME, so it cannot serve the apex. Cloudflare does, via CNAME
> flattening.

> ⚠️ Both records must stay on **DNS only** (grey cloud). Cloudflare proxying
> with Flexible SSL causes an infinite redirect loop against Rails `force_ssl`.

## Certificate

TLS is managed by **Heroku Automated Certificate Management (ACM)**, enabled on
25 Aug 2026. Renewal is automatic; nothing to do manually.

| Domain | Status |
|---|---|
| `letsgomealnow.tech` | ✅ Cert issued |
| `www.letsgomealnow.tech` | ✅ Cert issued |

```bash
heroku certs:auto -a gomeal
```