# DNS providers

Match the nameservers from Step 1 to a provider. Every row says how much it has been checked:

- **Tested:** the full Step 3 was run on a real account and passed both proof checks.
- **From docs:** taken from the provider's own help pages (checked Dec 1, 2026), not run on a real account yet.

For anything that isn't Tested, follow the screen and `dns-rules.md`, and rely on the lookup in Step 3 to catch mistakes. Help pages and screens change. When they disagree, the screen wins.

| Provider | Nameservers usually look like | Name field for the root | Search Console's automatic flow | Checked |
|---|---|---|---|---|
| Cloudflare | `name.ns.cloudflare.com` | `@`, or let Search Console add it | Yes | Tested Dec 1, 2026 |
| Squarespace Domains (including domains moved over from Google Domains) | `ns-cloud-XX.googledomains.com` | `@` | Wasn't offered | Tested Dec 1, 2026 |
| GoDaddy | `nsXX.domaincontrol.com` | `@` | Not in their docs | From docs |
| Namecheap | `dns1.registrar-servers.com`, `dns2.registrar-servers.com` | `@` | Not in their docs | From docs |
| Wix | `nsXX.wixdns.net` | Leave it blank (Wix says blank wherever you're told `@`) | Not in their docs | From docs |
| Shopify | Shopify's own nameservers (their docs list no names) | Not in their docs. Their docs say not to edit the name field when adding a TXT record | Not in their docs | From docs |
| Hostinger | Often `ns1.dns-parking.com` and `ns2.dns-parking.com`, but Hostinger says pairs differ per domain | `@` | Their docs show only the manual record | From docs |
| Bluehost | `ns1.bluehost.com`, `ns2.bluehost.com` | `@` | Their docs show only the manual record | From docs |
| IONOS | `ns1XXX.ui-dns.com`, `.de`, `.org` or `.biz` | `@` | Yes (Start verification, then Connect, then Allow) | From docs |
| Network Solutions | `nsXX.worldnic.com` | Pick `@` from the "Refers to" list, if offered | Their docs show only the manual record | From docs |

## Notes per provider

### Cloudflare (tested Dec 1, 2026)

- Search Console recognizes Cloudflare and offers **Start verification**. The user signs in to Cloudflare, which shows an "Authorize DNS records from Google" screen listing one TXT record on the bare domain, marked DNS only, and says it's a one-time authorization with no future access. Check the record on that screen against `dns-rules.md`, then the user clicks **Authorize**.
- The record showed up in the public lookup right away.
- The window didn't return to Search Console on its own. Opening the property and clicking **Verify your ownership** gave "Ownership auto verified" (method: Domain name provider).

### Squarespace Domains (tested Dec 1, 2026)

- Search Console offered only the manual TXT record, no automatic flow.
- The DNS screen is at account.squarespace.com, then **Domains**, the domain, **DNS**, then **DNS Settings**. New records go under **Custom records** with the **ADD RECORD** button.
- Clicking ADD RECORD can open a "Verify to continue as..." box that asks the user to sign in with Google again. The user does that, then clicks ADD RECORD again.
- If the domain's email runs on Google Workspace, a banner says "This domain is managed by Google Workspace." Adding a TXT record doesn't change anything Workspace uses. Tell the user that in one line.
- The form asks for Type, Name, TTL and the value. Once TXT is picked, the value field is labeled **Text**, not Data. Name is `@`. Leave TTL at the default (4 hrs).
- A "Squarespace Domain Connect" preset (a CNAME on `_domainconnect`) sits above the custom records. Leave it alone.
- After saving, the record showed in the public lookup within about a minute. The first lookup returned an older saved answer without it, and a second lookup with `&random_padding=1` showed it. Search Console then verified on the first try.

### GoDaddy (from docs)

- Their docs path: **Domain Portfolio**, the domain, **DNS**, **Add New Record**, type **TXT**, Name `@`. An older copy of the same help article says **Edit DNS**, then **Add**, so follow the screen.
- GoDaddy's docs describe the Name field as the part before the domain, without the domain name. Never type the full domain there.
- A `_domainconnect` CNAME is normal at GoDaddy. Leave it alone.

### Namecheap (from docs)

- **Domain List**, **Manage** next to the domain, **Advanced DNS** tab, **Add New Record**, **TXT Record**, Host `@`.
- Namecheap's docs say the domain must never go in the Host field, even if another site's instructions say to.

### Wix (from docs)

- In the Wix account: **Domains**, the actions menu next to the domain, **Manage DNS Records**, the **TXT (Text)** section, **+ Add Record**.
- For the root, leave Host Name blank. Wix says to use blank wherever another site says `@`.

### Shopify (from docs)

- **Settings**, **Domains**, the domain, **DNS settings**, **Manage**, **Add custom record**, **TXT**.
- Shopify's docs say not to edit the name field when adding a TXT record, and don't say more. Read the form's hint text, and rely on the Step 3 lookup to confirm the record landed on the bare domain.

### Hostinger, Bluehost, IONOS, Network Solutions (from docs)

- **Hostinger:** hPanel, **Domains**, the domain, **DNS / Nameservers**, **Add record**, type **TXT**, Name `@`.
- **Bluehost:** **Domains**, the domain, **DNS** tab, **Manage Advanced DNS Records**, **+ ADD RECORD**, type **TXT**, Refers to `@`.
- **IONOS:** the settings icon next to the domain, **DNS**, **Add Record**, type **TXT**, Host name `@`. IONOS also supports Search Console's automatic flow (Start verification, sign in, **Connect**, **Allow**).
- **Network Solutions:** **Domains**, the domain, **Manage**, **DNS** tab, **+Add Record**. Their older screens use **Advanced Tools**, so follow what's on screen.
