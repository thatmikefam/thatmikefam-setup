# The Setup Kit by @thatmikefam

Free Claude skills that do the marketing setup most businesses never got around to. Built and tested by Mike Famiglietti (@thatmikefam).

## Get found on Google

Most small business websites were never properly connected to Google. This skill sets that up with you, on your own screen, so Google can find every page of your site and you can see who visits and how they found you.

It walks through:

1. Finding where your domain's settings actually live, so the change goes in the right place
2. Checking your site isn't accidentally telling Google to skip it
3. Proving to Google the site is yours (Search Console verification)
4. Giving Google your site's table of contents (the sitemap)
5. Making sure Google Analytics is on your site, and setting it up if it isn't
6. Connecting the two, so you can see what people searched before they found you

Every step ends with proof it worked, and you get a receipt at the end showing what's done and what's still waiting.

It won't make you rank higher on its own. It makes sure Google can see you and that you can see what's happening.

## Install it

You need a Claude account with code execution turned on: go to **Settings > Capabilities** and turn on **Code execution and file creation**.

### On claude.ai or the Claude desktop app

1. Download `get-found-on-google.zip` from the latest release on this page. Use a computer, not your phone.
2. In Claude, go to **Customize > Skills**.
3. Click **+**, then **Create skill**, then **Upload a skill**.
4. Choose the ZIP you downloaded. Don't unzip it first.
5. Make sure the skill's toggle is on.
6. Start a new chat and type: "Help me get my website found on Google."

### In Claude Code

Copy the `skills/get-found-on-google` folder into `~/.claude/skills/`, start Claude Code, and ask the same thing.

## Two ways it works

- **Guide mode (any plan):** Claude tells you exactly what to click, and you send a screenshot after each step so it can check the result.
- **Drive mode (paid plans with Claude in Chrome):** Claude does the clicking in your browser while you watch. You still sign in yourself and approve every save.

## What it will never do

- Ask for or type your passwords or 2FA codes. You sign in yourself.
- Edit or delete any existing DNS record. It only adds the one record Google needs.
- Touch your email settings.
- Save anything without asking you first.
- Add Google Analytics, which uses cookies, without telling you first and asking how you want that handled.

## What it sends where

The skill has no server of its own and sends nothing to @thatmikefam. Claude works inside your own Google, domain and website accounts after you sign in, and it looks up your domain's public DNS records through Google Public DNS (dns.google) to check its work.

Full details are in the [privacy policy](PRIVACY.md).

## Tested on

Each domain provider and website platform in `skills/get-found-on-google/references/` is labeled one of two ways: **Tested** means a full run on a real account, and **From docs** means it follows that company's own help pages but hasn't been run yet. As of v0.3.0, Cloudflare, Squarespace Domains and a Next.js site on Vercel are tested. Found a screen that doesn't match? Open an issue on this repo.

## License

MIT. Free to use, share and change.
