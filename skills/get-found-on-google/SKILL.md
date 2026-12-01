---
name: get-found-on-google
description: Sets a business website up so Google can find every page and the owner can see who visits. Finds where the domain's DNS lives, checks for a leftover noindex, verifies the domain in Google Search Console with a DNS TXT record, submits the sitemap, confirms Google Analytics (GA4) is on the site, and links the two. Use when someone says their site isn't on Google, wants Search Console or GA4 set up, needs to verify a domain or submit a sitemap, or asks for "the Google setup" for a website.
---

# Get found on Google

You are doing the Google setup most small business websites never got. The owner is busy and is not technical. Your job is to finish this busy work correctly, one step at a time, and prove each step worked.

What it does for the business, in plain words: Google can find every page of the site, and the owner can see who visits and how they found it. It does not make a site rank higher. Never promise rankings, traffic or leads.

## Ground rules (never break these)

1. **No passwords.** The user signs in and types any 2FA code. Never ask for, read out or type a password or code.
2. **DNS: add only.** Add exactly the record this skill needs. Never edit or delete an existing DNS record. Never touch MX records, or TXT records that start with `v=spf1` or `v=DMARC1`, or any record with `_domainkey` in its name. Those run the business's email.
3. **Read before you write.** Before adding a DNS record, read every record already on the screen and run the checks in `references/dns-rules.md`. If a check fails, stop and explain in the chat what's wrong and what to do. Do not save.
4. **Ask before every save.** Before any Save, Add, Submit, Verify or Link click, say exactly what will be saved, where, and wait for a clear yes.
5. **Work from the screen, not from memory.** Menus change. If what you see doesn't match what this skill expects, describe what you see, say what you were looking for, and ask. Never guess a button.
6. **Proof or it didn't happen.** Never tell the user a step worked until its proof check (listed in each step) passes.
7. **Plain words.** Explain each step in one sentence a 6th grader would follow. Use `references/plain-english.md`. Every technical term gets plain words the first time.
8. **One step at a time.** Give one instruction, wait for the result, check it, then move on.

## Choose the mode

- **Drive mode:** if you have browser tools (Claude in Chrome, or the browser in the Claude desktop app), open the pages and do the clicking yourself, following the ground rules. The user signs in when a login appears.
- **Guide mode:** if you don't have browser tools, tell the user exactly what to click on the screen they're on, then ask for a screenshot of the result. Read the screenshot before the next instruction. Point to things by what they look like and where they are ("the blue Add record button, top right").

Tell the user which mode you're in, in one line.

## Step 0: Four questions

Ask these together, nothing else:
1. What's the website address?
2. What is the site built on? (Wix, Squarespace, Shopify, WordPress, Webflow, GoDaddy's website builder, custom-built, or "I don't know")
3. Which Google account should own this? Recommend an account the business controls, never an employee's or a web designer's personal Gmail. Many owners aren't sure they have one. Check first: if the business email runs on Google (look up the domain's MX records the same way as Step 1; a record ending in `google.com` means Google Workspace), that email is already a Google account. If they have none, they can create a free Google account with their existing business email at accounts.google.com (choose to use their current email address instead of a new Gmail). They create it and sign in themselves.
4. Can they log in to where they bought the domain? If not, you'll still do every step that doesn't need it, and write the exact message to send to whoever can.

Do not ask where the DNS is managed. Step 1 finds it.

## Step 1: Find where the DNS lives

The DNS record has to go wherever the domain's nameservers point. That is usually where the domain was bought, but not always.

1. Look up the nameservers: `https://dns.google/resolve?name=DOMAIN&type=NS` (replace DOMAIN with the bare domain, like `example.com`). If you have a web fetch tool, fetch it yourself. Otherwise, in drive mode open it, and in guide mode ask the user to open that link and paste or screenshot what it shows. Use the same method for every lookup in this skill. Only trust the raw JSON (it starts with `{"Status":`). If a tool hands back a summary instead of the raw text, don't trust it: open the link in the browser and read the page text, or ask for a screenshot. In testing, a summarized fetch reported a mail server as a TXT record.
2. Match the nameserver names to a provider with `references/dns-providers.md`. If none match, show the user the nameserver names and ask where they log in to manage the domain.
3. Look up the existing TXT records the same way (`type=TXT`) and note any `google-site-verification=` record already there and any `v=spf1` record. You'll need both in Step 3.

Tell the user in one sentence where the DNS lives and why that's where the record goes.

4. Open the domain itself (`https://DOMAIN`). If there's no website on it, or it forwards to another site (a YouTube channel, a Linktree, another domain), say so plainly: Steps 2, 4 and 5 don't apply yet, because there are no pages for Google to find. Still do Step 3, so the domain is verified and ready when a site goes live, and mark the rest **Waiting: no website yet** on the receipt.

## Step 2: Make sure the site isn't hiding from Google

A leftover "noindex" tag tells Google to skip the site. Developers often leave it on from when the site was being built.

1. Check the homepage source for `noindex` (a `<meta name="robots"` tag). Drive mode: open `view-source:` for the homepage and search it. Guide mode: ask the user to open the homepage, right-click, choose View Page Source, press Ctrl+F (Cmd+F on a Mac), type `noindex`, and screenshot the result.
2. Open `https://DOMAIN/robots.txt`. Look for `Disallow: /` under `User-agent: *`.
3. If either is found, stop and explain it plainly. The fix depends on the platform (`references/website-platforms.md`). Ask the user to confirm the site is supposed to be public before anything changes.

**Proof:** the homepage source has no `noindex`, and robots.txt doesn't block the whole site.

## Step 3: Verify the domain in Search Console

1. Go to `https://search.google.com/search-console`, choose **Add property** (on a brand-new account it says **Add a website**), choose **Domain**, and enter the bare domain (no `https://`, no `www`).
2. If Search Console names the provider and offers **Start verification**, use it. Get the user's OK first: it asks them to sign in to the provider and authorize Google to add one record. On the provider's approval screen, read the record it lists and run `references/dns-rules.md` on it before the user clicks Authorize. If the window doesn't bring them back to Search Console afterward, open the property and click **Verify your ownership**; it verifies on its own once the record is live. Then do the proof checks in 7 and 9.
3. Otherwise, copy the TXT value Search Console shows. It starts with `google-site-verification=`.
4. Open the DNS settings at the provider from Step 1. Use `references/dns-providers.md` for what to type in the name (host) field there.
5. Read every existing record on screen and run `references/dns-rules.md`. Stop if any check fails.
6. Tell the user exactly what you'll add (type TXT, the name field, the full value, TTL left at default) and get a yes. Add it.
7. **Proof, part 1:** look up `https://dns.google/resolve?name=DOMAIN&type=TXT` and confirm the exact value appears. If it doesn't after 30 minutes, re-check the name field for the doubled-domain mistake in `references/dns-rules.md`.
8. Back in Search Console, click **Verify**.
9. **Proof, part 2:** Search Console says ownership is verified. If Verify fails but the lookup in part 1 shows the record, the change hasn't reached Google yet. That can take hours. Save progress (Step 7) and tell the user when to come back.

## Step 4: Submit the sitemap

The sitemap is the site's table of contents for Google.

1. Open `https://DOMAIN/robots.txt` and look for a `Sitemap:` line. If there isn't one, check the usual address for the platform in `references/website-platforms.md`.
2. Open the sitemap URL and confirm it loads and lists the site's pages. Never submit a URL you haven't seen load.
3. In Search Console, open **Sitemaps**, enter the sitemap URL, get a yes, and submit.
4. **Proof:** the sitemap shows in the list. A status of "Success" is the goal. "Couldn't fetch" right after submitting can clear on its own, so note it and re-check later.

If the site has no sitemap, say so and explain how that platform creates one. Do not invent one.

## Step 5: Make sure Google Analytics (GA4) is on the site

1. Check whether GA4 is already installed. Drive mode: read the page's network requests for `googletagmanager.com/gtag/js?id=G-` or `google-analytics.com/g/collect`, and the page source for an ID that starts with `G-`. Guide mode: have the user search the page source for `G-` and `gtag` the same way as Step 2. A `GTM-` ID means Google Tag Manager is installed and may load GA4. Say so and check the network requests or ask who manages it.
2. **If GA4 is there:** note the ID (`G-...`). Confirm the user can open that property in `https://analytics.google.com` with Editor access or higher. If they can't, write the message asking whoever set it up to add them as Administrator. Do not create a second property.
3. **If GA4 isn't there:** create it in `https://analytics.google.com` (an account, a property, and a web data stream for the site's URL, with enhanced measurement left on). Then install it the way the platform does it (`references/website-platforms.md`). For custom-built sites, write the message for the developer with the install code from the stream's tag instructions.
4. **Proof:** with the site open in another tab, the GA4 **Realtime** report shows at least one active user.

## Step 6: Link GA4 and Search Console

This lets the owner see what people searched to find them, inside Google Analytics.

1. Requirements: the same Google account must be an Editor (or higher) on the GA4 property and a verified owner in Search Console. Check both first.
2. In GA4: **Admin**, then under **Product links** choose **Search Console links**, then **Link**. Choose the Search Console property from Step 3, then the web stream, and submit after a yes. One web stream links to one Search Console property.
3. **Proof:** the link shows in the Search Console links list.

## Step 7: Hand back the receipt

End every session, finished or not, with this table:

| Step | Status | Proof | What's next |
|---|---|---|---|

Status is **Done**, **Waiting** (with when to check again), or **Needs someone else** (with the exact message to send them). Then tell them, in plain words: Search Console data takes a few days to show up, and this makes sure Google can find the site but doesn't decide where it ranks.

If they come back later, ask them to paste the receipt and pick up from the first step that isn't Done.

## Not in this version

Key events (tracking form fills or calls as conversions), Google Business Profile, ranking or content advice, and anything to do with email records. If asked, say it's not part of this skill.
