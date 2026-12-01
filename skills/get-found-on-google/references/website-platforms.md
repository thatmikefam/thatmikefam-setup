# Website platforms

Where the sitemap usually is, how GA4 gets installed, and where a noindex setting usually hides, per platform. Always confirm on the live site and the user's screen. If a row says "to verify," treat it as unknown and work from the screen.

<!-- DRAFT: every row must be checked against the platform's own help page and tested before release. -->

| Platform | Usual sitemap | How GA4 gets installed | Where "hide from search" lives | Tested |
|---|---|---|---|---|
| WordPress | `/wp-sitemap.xml` (built in), or `/sitemap_index.xml` with an SEO plugin | A plugin such as Google's Site Kit, or code in the site header | Settings > Reading > "Discourage search engines from indexing this site" | No |
| Shopify | `/sitemap.xml` | to verify | to verify | No |
| Squarespace | `/sitemap.xml` | to verify | to verify | No |
| Wix | `/sitemap.xml` | to verify | to verify | No |
| Webflow | `/sitemap.xml` (when turned on) | to verify | to verify | No |
| GoDaddy website builder | to verify | to verify | to verify | No |
| Custom-built: Next.js (App Router), often hosted on Vercel | `/sitemap.xml`, usually made by `app/sitemap.ts` (check robots.txt for the `Sitemap:` line) | The `GoogleAnalytics` component from `@next/third-parties` in the root layout (below) | The `robots` setting in the root layout's `metadata`, often switched by an environment variable | Yes, Dec 1, 2026 (on a Vercel preview deployment) |
| Custom-built: anything else | ask the developer | write the developer a message with the install code | ask the developer | n/a |

## Notes per platform

### Next.js App Router (tested Dec 1, 2026)

- **Spot it:** the page source loads files from `/_next/`. A Vercel host shows up in DNS as a `www` CNAME ending in `vercel-dns...com` or an A record pointing at Vercel.
- **Noindex:** check `app/layout.tsx` (or `src/app/layout.tsx`) for `robots: { index: false }` in `metadata`. Sites often turn it on until launch with an environment variable, so also confirm the live homepage source has no `noindex`.
- **Install GA4** (send this to the developer, or do it yourself with access and a yes):

```bash
# Add only this package. Next.js's own guide also updates next itself; keep that out of this change.
npm install @next/third-parties@latest
```

```tsx
// app/layout.tsx: keep the existing code and add the import and the one component.
import { GoogleAnalytics } from '@next/third-parties/google'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
      {/* GA4. Counts page views on every route, including client-side navigation. */}
      <GoogleAnalytics gaId="G-XXXXXXXXXX" />
    </html>
  )
}
```

- **Test before production:** on Vercel, any branch other than the main one gets its own preview link. Push the change to a branch, open the preview, and run the Step 5 proof there before merging. Merging to the main branch puts it on the live site.
- **Cookie check matters here:** custom sites are the ones most likely to have been built "cookieless" on purpose (for example, with Vercel Analytics only). Look for that in the code comments and docs before installing.
- Check that the site uses the App Router: an `app/layout.tsx` file. If it has `pages/_app.tsx` instead, it uses the older Pages Router, so tell the user and look up that setup rather than guessing.
