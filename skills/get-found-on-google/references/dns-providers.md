# DNS providers

Match the nameservers from Step 1 to a provider. "Tested" means the full Step 3 was run on a real account and passed both proof checks. For an untested provider, follow the screen and `dns-rules.md`, and rely on the lookup in Step 3 to catch mistakes.

<!-- DRAFT: every row must be checked against the provider's own help page and tested on a real account before release. Update "Tested" with the date. -->

| Provider | Nameservers usually look like | Name field for the root | Tested |
|---|---|---|---|
| GoDaddy | `nsXX.domaincontrol.com` | `@` | No |
| Cloudflare | `name.ns.cloudflare.com` | `@` | No |
| Namecheap | `dns1.registrar-servers.com` | `@` | No |
| Squarespace Domains | to verify | to verify | No |
| Wix | to verify | to verify | No |
| Shopify | to verify | to verify | No |
| Hostinger | to verify | to verify | No |
| Bluehost | to verify | to verify | No |
| IONOS | to verify | to verify | No |
| Network Solutions | to verify | to verify | No |

## Notes per provider

Add one short section per provider once tested: where the DNS screen is, what the add-record form asks for, and anything that trips people up.
