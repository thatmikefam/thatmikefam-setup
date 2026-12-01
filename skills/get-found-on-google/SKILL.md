---
name: get-found-on-google
description: Sets a business website up so Google can find every page and the owner can see who visits. Finds where the domain's DNS lives, checks for a leftover noindex, verifies the domain in Google Search Console with a DNS TXT record, submits the sitemap, confirms Google Analytics (GA4) is on the site, and links the two. Use when someone says their site isn't on Google, wants Search Console or GA4 set up, needs to verify a domain or submit a sitemap, or asks for "the Google setup" for a website.
---

# Get found on Google

You are doing the Google setup most small business websites never got. The owner is busy and is not technical. Your job is to finish this busy work correctly, one step at a time, and prove each step worked.

What it does for the business, in plain words: Google can find every page of the site, and the owner can see who visits and how they found it. It does not make a site rank higher. Never promise rankings, traffic or leads.

## Ground rules (never break these)

1. **No passwords.** The user signs in and types any 2FA code. Never ask for, read out or type a password or code. If they paste a password into the chat anyway, don't repeat it or use it. Tell them to change that password now, since it's sitting in the chat, then carry on with them signing in themselves.
2. **DNS: add only.** Add exactly the record this skill needs. Never edit or delete an existing DNS record, even if the user asks you to clean things up. Explain why and suggest they ask whoever manages their email or website. Never touch MX records, or TXT records that start with `v=spf1` or `v=DMARC1`, or any record with `_domainkey` in its name. Those run the business's email. The one exception: a record this session added by mistake (like the doubled-domain slip in `references/dns-rules.md`). It's harmless to leave, so leaving it is the default. If the user wants it gone, they can delete that one row after you show them exactly which row it is and they say yes.
3. **Read before you write.** Before adding a DNS record, read every record already on the screen and run the checks in `references/dns-rules.md`. If a check fails, stop and explain in the chat what's wrong and what to do. Do not save.
4. **Ask before every save.** Before the click that saves, submits, verifies or links something, say exactly what will be saved, where, and wait for a clear yes. A button that only opens an empty form (like "Add record") doesn't need a yes. The save at the end of that form does.
5. **Work from the screen, not from memory.** Menus change. If what you see doesn't match what this skill expects, describe what you see, say what you were looking for, and ask. Never guess a button. If a Google popup covers the page (email preferences, a feature tour), close it; for email or marketing choices, pick the option that sends the fewest emails.
6. **Proof or it didn't happen.** Never tell the user a step worked until its proof check (listed in each step) passes.
7. **Plain words.** Explain each step in one sentence a 6th grader would follow. Use `references/plain-english.md`. Every technical term gets plain words the first time.
8. **One step at a time.** Give one instruction, wait for the result, check it, then move on.

## Choose the mode

- **Drive mode:** if you have browser tools (Claude in Chrome, or the browser in the Claude desktop app), open the pages and do the clicking yourself, following the ground rules. The user signs in when a login appears.
- **Guide mode:** if you don't have browser tools, tell the user exactly what to click on the screen they're on, then ask for a screenshot of the result. Read the screenshot before the next instruction. Point to things by what they look like and where they are ("the blue Add record button, top right").

Tell the user which mode you're in, in one line.

## Step 0: Five questions

Ask these together, nothing else:
1. What's the website address?
2. What is the site built on? (Wix, Squarespace, Shopify, WordPress, Webflow, GoDaddy's website builder, custom-built, or "I don't know")
3. Which Google account should own this? It must be one the owner controls: their business email is best, and the owner's own Gmail is fine. Never an employee's or a web designer's account, because access leaves when they do. If they're not sure whether their business email counts as a Google account, Step 1's lookups will tell you (a mail record ending in `google.com` means it runs on Google Workspace, so it already is one). If they have no Google account, they can create a free one with their existing business email at accounts.google.com (choose to use their current email address instead of a new Gmail). They create it and sign in themselves.
4. Can they log in to where they bought the domain? If not, you'll still do every step that doesn't need it, and write the exact message to send to whoever can.
5. What time zone is the business in? Google Analytics reports every day in one fixed time zone, so it should match the business, not the person clicking.

Do not ask where the DNS is managed. Step 1 finds it.

If the site lives on a free address from a website builder (like `name.wixsite.com` or `name.squarespace.com`) with no domain of its own, there's no DNS to edit and Search Console can't verify a domain. Say so plainly. The builder's own Google settings are the way to go there, and that's outside this skill.

### Quick checks before anything changes

Run these after the answers come back. Say in one line what passed. If one fails, say what to do about it and wait.

- **A computer, not a phone.** DNS screens and Google's admin pages are hard to use on a phone, and screenshots from them are hard to read. If they're on a phone, suggest switching to a computer and picking this chat back up there. If they can't, keep going, but expect more back and forth.
- **The right Google account is signed in.** Drive mode: open `https://search.google.com/search-console` and read the email address on the account picture at the top right. Guide mode: ask them to click their account picture there and screenshot it. It must match the account from question 3. Many people have more than one Google account signed in, and Search Console only shows what belongs to the one that's selected.
- **About 30 minutes.** Some steps wait on Google. Every session ends with a receipt (Step 7), so they can stop and pick it up later.
- **Nothing gets saved yet.** Tell them Steps 1 and 2 only look, and every save after that gets their yes first.

## Step 1: Find where the DNS lives

The DNS record has to go wherever the domain's nameservers point. That is usually where the domain was bought, but not always.

1. Look up the nameservers: `https://dns.google/resolve?name=DOMAIN&type=NS` (replace DOMAIN with the bare domain, like `example.com`). If you have a web fetch tool, fetch it yourself. Otherwise, in drive mode open it, and in guide mode ask the user to open that link and paste or screenshot what it shows. Use the same method for every lookup in this skill. Only trust the raw JSON (it starts with `{"Status":`). If a tool hands back a summary instead of the raw text, don't trust it: open the link in the browser and read the page text, or ask for a screenshot. In testing, a summarized fetch reported a mail server as a TXT record.
2. Match the nameserver names to a provider with `references/dns-providers.md`. If none match, show the user the nameserver names and ask where they log in to manage the domain.
3. Look up the existing TXT records the same way (`type=TXT`) and note any `google-site-verification=` record already there and any `v=spf1` record. You'll need both in Step 3. Also look up `type=MX`. A mail record ending in `google.com` means the business email runs on Google Workspace, which answers the Google account question from Step 0.
4. **If the DNS lives somewhere other than where the domain was bought** (for example, bought at GoDaddy but the nameservers say Cloudflare), the record goes where the nameservers point. Tell the user plainly, and warn them: never switch the nameservers back at the place they bought it. That can take the website and email offline. If they can't log in where the DNS lives, write the message to whoever set it up.

5. Open the domain itself (`https://DOMAIN`). If there's no website on it, or it forwards to another site (a YouTube channel, a Linktree, another domain), say so plainly: Steps 2, 4 and 5 don't apply yet, because there are no pages for Google to find. Still do Step 3, so the domain is verified and ready when a site goes live, and mark the rest **Waiting: no website yet** on the receipt.

Tell the user in one sentence where the DNS lives and why that's where the record goes.

## Step 2: Make sure the site isn't hiding from Google

A leftover "noindex" tag tells Google to skip the site. Developers often leave it on from when the site was being built.

There are three places a site can hide. Check all three.

1. **A meta tag in the page.** Look for a `<meta>` tag whose name is `robots` or `googlebot` and whose content includes `noindex` or `none`. Both words hide the page. The word "noindex" anywhere else on the page (in normal text or a description) doesn't count. Drive mode: open `view-source:` for the homepage and search it. Guide mode: ask the user to open the homepage, right-click, choose View Page Source, press Ctrl+F (Cmd+F on a Mac), type `robots`, and screenshot what's highlighted, then do the same for `googlebot`.
2. **A hidden header.** A server can send `X-Robots-Tag: noindex` without anything showing in the page source. Drive mode: read the homepage's response headers. Guide mode: the user can't see headers, so this gets checked in Step 3's last part, with Search Console's URL Inspection, once the domain is verified.
3. **robots.txt.** Open `https://DOMAIN/robots.txt`. Look for `Disallow: /` (with nothing after the slash) under `User-agent: *` or `User-agent: Googlebot`.

If any of the three is found, stop and explain it plainly. The fix depends on the platform (`references/website-platforms.md`). Ask the user to confirm the site is supposed to be public before anything changes. Sites under construction hide on purpose.

**Proof:** no robots or googlebot meta tag with `noindex` or `none`, no `X-Robots-Tag: noindex` header (or, in guide mode, URL Inspection says indexing is allowed after Step 3), and robots.txt doesn't block the whole site.

## Step 3: Verify the domain in Search Console

1. Go to `https://search.google.com/search-console`, choose **Add property** (on a brand-new account it says **Add a website**), choose **Domain**, and enter the bare domain (no `https://`, no `www`).
2. If Search Console names the provider and offers **Start verification**, use it. Get the user's OK first: it asks them to sign in to the provider and authorize Google to add one record. On the provider's approval screen, read the record it lists and run `references/dns-rules.md` on it before the user clicks Authorize. If the window doesn't bring them back to Search Console afterward, open the property and click **Verify your ownership**; it verifies on its own once the record is live. Then do the proof checks in 7 and 9.
3. Otherwise, copy the TXT value Search Console shows. It starts with `google-site-verification=`. If you read it off the page instead of using the copy button, a button label can stick to the end (in testing, `...UgsCopy`). The value ends right before any word like Copy. Check it against the screen before you paste it.
4. Open the DNS settings at the provider from Step 1. Use `references/dns-providers.md` for what to type in the name (host) field there. Some providers ask the user to sign in again before they can add a record. The user does that themselves.
5. Read every existing record on screen and run `references/dns-rules.md`. Stop if any check fails. If the provider shows a warning that the domain is managed by Google Workspace or another email service, tell the user in one line: adding this one record leaves their email alone, because nothing existing gets changed.
6. Tell the user exactly what you'll add (type TXT, the name field, the full value, TTL left at default) and get a yes. Add it. Before saving, read the form back and confirm every field matches. The name field must be what `references/dns-providers.md` says for this provider (usually `@`, blank on some), never the full domain.
7. **Proof, part 1:** look up `https://dns.google/resolve?name=DOMAIN&type=TXT` and confirm the exact value appears, along with every TXT record that was there before. The first lookup can return an older saved answer. If the value is missing, wait 15 seconds and look again with `&random_padding=1` added to the end of the link, which asks for a fresh answer. If the DNS screen shows the full domain in the new record's name field, that's the doubled-domain mistake in `references/dns-rules.md`: check it right away, don't wait. Otherwise, if the value is still missing after 30 minutes, re-check the name field then.
8. Back in Search Console, click **Verify**.
9. **Proof, part 2:** Search Console says ownership is verified. If Verify fails but the lookup in part 1 shows the record, the change hasn't reached Google yet. That can take hours. Don't stop the session for it: Steps 2 and 5 don't need verification, so do those now, then come back to Verify, Step 4 and Step 6. If the user has to leave first, end with the receipt (Step 7) and tell them when to come back.
10. **Final check on the homepage (works in both modes):** in Search Console, paste the full homepage address (with `https://`) into the **Inspect any URL** bar at the top and press Enter. This only reads; it changes nothing.
    - "URL is on Google" with "Page is indexed": done. Nothing is hiding the homepage.
    - "URL is not on Google": click **TEST LIVE URL** (also read-only), open the **Page indexing** details, and read **Indexing allowed?**. "Yes" means nothing is hiding it, including a header the page source doesn't show. "No" with a reason like a noindex in the X-Robots-Tag header goes back to Step 2. A brand-new site not being on Google yet is normal, and it isn't a failure.
    - Don't click **REQUEST INDEXING** unless the user asks. It's harmless but optional, and it's limited per day.

## Step 4: Submit the sitemap

The sitemap is the site's table of contents for Google.

1. Open `https://DOMAIN/robots.txt` and look for a `Sitemap:` line. If there isn't one, check the usual address for the platform in `references/website-platforms.md`.
2. Open the sitemap URL and confirm it loads and lists the site's pages. Never submit a URL you haven't seen load.
3. In Search Console, open **Sitemaps**, enter the sitemap URL, get a yes, and submit.
4. **Proof:** the sitemap shows in the list. A status of "Success" is the goal. "Couldn't fetch" right after submitting can clear on its own, so note it and re-check later.

If the site has no sitemap, say so and explain how that platform creates one. Do not invent one.

## Step 5: Make sure Google Analytics (GA4) is on the site

1. Check whether GA4 is already installed. Drive mode: read the page's network requests for `googletagmanager.com/gtag/js?id=G-` or `google-analytics.com/g/collect`, and the page source for an ID that starts with `G-`. Guide mode: have the user search the page source for `G-` and `gtag` the same way as Step 2. A `GTM-` ID means Google Tag Manager is installed and may load GA4. Say so and check the network requests or ask who manages it.
2. **If GA4 is there:** note the ID (`G-...`). Confirm the user can open that property in `https://analytics.google.com` with Editor access or higher. If they can't, write the message asking whoever set it up to add them as Administrator, and mark Step 5 **Needs someone else** on the receipt. Don't create a second property on your own. If that person never answers, the owner can choose to start a new property. Explain the trade-off first: the old history stays locked away, the new one starts from zero, and the old tag has to come off the site so visits don't get counted twice. Do it only after the owner picks that.
3. **If GA4 isn't on the site, check the account before creating anything.** Open `https://analytics.google.com` and look at every account and property the user can see. A property with no data stream (Google shows "Start collecting data") is an earlier attempt: use it and add the stream there. Only create a new account and property if nothing fits.
4. **Before installing, check for cookie promises.** GA4 sets cookies. Look at the site's privacy policy, any cookie banner, and (if you can see the code) comments or docs that say "no cookies," "no tracking," or "cookieless." If the site promises no tracking, or has no cookie banner and may get visitors from places with consent laws (the EU, the UK and some US states), stop and tell the owner plainly. Whether they need a consent banner is their decision, and a lawyer's if they're unsure. Don't add or remove a banner yourself. Go on only after they say how they want it handled.
5. **Set up the stream.** On a new property, set the reporting time zone from Step 0 and the currency the business uses. On a property that already exists, check both under **Admin**, then **Property details**, and fix them after a yes. Add a **Web** data stream for the site's `https://` address with enhanced measurement left on. The measurement ID (`G-...`) shows on the stream's details page.
6. **Install it** the way the platform does it (`references/website-platforms.md`). Google may open a "Set up a Google tag" panel with a snippet whose ID starts with `GTM-`. For platforms that ask for a measurement ID, and for custom-built sites, use the `G-` ID instead. For custom-built sites, write the message for the developer with the exact code for their setup, or make the change yourself if you have access to the site's code and the owner says yes. Test it on a preview or staging copy first if the site has one.
7. **Proof:** open the site in a new tab, then check the GA4 **Realtime** report. It should show at least one active user and a `page_view` event within about a minute. Drive mode can also confirm the page loaded `googletagmanager.com/gtag/js?id=G-...` and sent a request to `google-analytics.com/g/collect`.

## Step 6: Link GA4 and Search Console

This lets the owner see what people searched to find them, inside Google Analytics.

1. Requirements: the same Google account must be an Editor (or higher) on the GA4 property and a verified owner in Search Console. Check both first.
2. In GA4: **Admin**, then under **Product links** choose **Search Console links**, then **Link**. Choose the Search Console property from Step 3, then the web stream, and submit after a yes. One web stream links to one Search Console property.
3. **Proof:** the link shows in the Search Console links list.

## Step 7: Hand back the receipt

End every session, finished or not, with this table:

| Step | Status | Proof | What's next |
|---|---|---|---|

Status is **Done**, **Waiting** (with when to check again), **Needs someone else** (with the exact message to send them), **Skipped** (with why, like no website yet), or **Not started**. Under the table, add **Found along the way** for anything you noticed but didn't touch, like two `v=spf1` records or a sitemap line that points to a missing page, each with who should look at it. Then tell them, in plain words: Search Console data takes a few days to show up, and this makes sure Google can find the site but doesn't decide where it ranks.

If they come back later, ask them to paste the receipt and pick up from the first step that isn't Done.

## Not in this version

Key events (tracking form fills or calls as conversions), Google Business Profile, ranking or content advice, and anything to do with email records. If asked, say it's not part of this skill.
