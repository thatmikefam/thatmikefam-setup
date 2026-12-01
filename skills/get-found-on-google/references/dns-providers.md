# DNS providers

Match the nameservers from Step 1 to a provider. "Tested" means the full Step 3 was run on a real account and passed both proof checks. For an untested provider, follow the screen and `dns-rules.md`, and rely on the lookup in Step 3 to catch mistakes.

<!-- DRAFT: every row must be checked against the provider's own help page and tested on a real account before release. Update "Tested" with the date. -->

| Provider | Nameservers usually look like | Name field for the root | Tested |
|---|---|---|---|
| GoDaddy | `nsXX.domaincontrol.com` | `@` | No |
| Cloudflare | `name.ns.cloudflare.com` | `@`, or let Search Console add it | Yes, Dec 1, 2026 (Search Console's automatic flow) |
| Namecheap | `dns1.registrar-servers.com` | `@` | No |
| Squarespace Domains (including domains moved over from Google Domains) | `ns-cloud-XX.googledomains.com` | `@` | Yes, Dec 1, 2026 (manual TXT record) |
| Wix | to verify | to verify | No |
| Shopify | to verify | to verify | No |
| Hostinger | to verify | to verify | No |
| Bluehost | to verify | to verify | No |
| IONOS | to verify | to verify | No |
| Network Solutions | to verify | to verify | No |

## Notes per provider

Add one short section per provider once tested: where the DNS screen is, what the add-record form asks for, and anything that trips people up.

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
