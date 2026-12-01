# DNS rules: read before you add

Run every check below on the records already on screen before adding the Search Console TXT record. If a check says STOP, do not save anything. Explain the problem in the chat in plain words and say what to do or who to ask.

## 1. Is this the right place?

The nameservers from Step 1 must belong to the provider whose screen you're on.
- Match: continue.
- No match: STOP. Records added here won't do anything. Tell the user where the DNS actually lives and go there instead.

## 2. The name (host) field

The verification record goes on the root of the domain, the bare `example.com`.
- Most providers use `@` for the root. Some want the field left blank. Check `dns-providers.md` for this provider, and read the field's hint text on screen.
- Many providers add the domain to the end of whatever you type. Typing `example.com` there creates a record on `example.com.example.com`, which Google never sees. This is the most common mistake. Never type the full domain into the name field unless the screen clearly asks for it.
- After saving, the lookup in Step 3 must show the record on the bare domain. If it doesn't, this field is the first thing to check.

## 3. A CNAME record on the root

A name that has a CNAME record can't hold other records.
- If the root (`@`) already has a CNAME record: STOP. Don't remove it, because it may be what keeps the website online. Explain this and offer the other route: verify a URL-prefix property in Search Console with the HTML tag method or through Google Analytics, which needs no DNS record.

## 4. Old Google verification records

A TXT record that already starts with `google-site-verification=` is fine to leave alone. Adding another one is normal. Don't delete the old one, since someone else may rely on it.

## 5. Several TXT records on the root

Several TXT records on the same name are normal. Add the new one as its own record. Never paste the Google value into an existing TXT record.

## 6. Email records: look, don't touch

- More than one record starting with `v=spf1`: flag it. Only one is allowed, and two can stop the business's email from being trusted. Do not fix it. Tell the user to ask whoever manages their email, and keep going with the Google setup.
- Never edit, delete or "clean up" MX records, `v=spf1`, `v=DMARC1`, or anything with `_domainkey` in the name.

## 7. The value

- Paste the full value exactly as Search Console shows it, including `google-site-verification=`.
- Don't add quote marks unless the provider's own form shows them.
- Leave TTL at the provider's default.

## 8. When something doesn't match

If the screen has a record type, warning or layout these rules don't cover: STOP, describe exactly what you see, and ask. Being wrong here can take a website or its email down.
