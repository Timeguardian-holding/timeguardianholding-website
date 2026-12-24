# Put timeguardianholding.com live on Vercel

A manual guide for the Time Guardian Holding website. No coding, Git or command line needed.

## What you need

- The file `timeguardian-holding-website.zip` (do not unzip it)
- A Vercel account
- The GoDaddy login that owns `timeguardianholding.com`

**Plan:** Vercel's free Hobby plan is for personal, non-commercial use only. A company website needs **Pro**, listed at $20 a month. Check the price on screen before you pay.

You do not need GoDaddy hosting. GoDaddy only keeps the domain.

---

## Part 1: Upload the website

1. Open [vercel.com/drop](https://vercel.com/drop) and sign in. Use a company email, so the company owns the account.
2. Choose **file** and pick `timeguardian-holding-website.zip`. On a computer you can also drag it onto the page.
3. Choose your Vercel team.
4. Enter the project name: `timeguardianholding`
5. Select **Deploy**.
6. Open the link Vercel gives you, ending in `.vercel.app`.

Sign in before you upload. A site uploaded without an account is temporary and expires unless you claim it.

**Check before you continue**

- [ ] The page opens with "Protect it. Move it. Pass it on."
- [ ] The logo, team photos and partner logos all show
- [ ] The Time Guardian, Athar and Veil buttons respond when tapped
- [ ] It looks right on your phone

---

## Part 2: Add the domain in Vercel

1. Open the project in Vercel.
2. Go to **Settings**, then **Domains**.
3. Select **Add Existing** and enter `timeguardianholding.com`.
4. If Vercel offers to add `www.timeguardianholding.com` too, accept.
5. Make `timeguardianholding.com` the main address and have `www` redirect to it. Vercel may suggest the opposite. The website is already set up to use the address without `www`.
6. Vercel now shows the DNS records to add. **Keep this page open.** You need the values in Part 3.

---

## Part 3: Point the domain from GoDaddy to Vercel

1. In a new tab, sign in to GoDaddy and open your **Domain Portfolio**.
2. Select `timeguardianholding.com`, then **DNS**.
3. Set these two records:

| Type | Name | Value | TTL |
| --- | --- | --- | --- |
| A | `@` | The IP address Vercel shows you | Default |
| CNAME | `www` | The address Vercel shows you | Default |

**Use the values on your own Vercel screen.** They can differ between projects, so do not copy them from another guide.

4. If an **A** record named `@` or a **CNAME** named `www` already exists, edit it instead of adding a second one. If there is more than one A record named `@`, keep only the Vercel one.
5. If domain forwarding is turned on for this domain, turn it off.
6. Save.

**Do not touch**

- Nameservers (NS)
- MX and TXT records, which are used for email and verification. If Vercel asks for a TXT record, add it as a new one.

---

## Part 4: Wait and check

1. Most changes work within an hour. They can take up to 48 hours.
2. Return to **Settings > Domains** in Vercel. The domain should no longer show **Invalid Configuration**.
3. Vercel adds the security certificate (https) by itself once the domain connects.

**Final check**

- [ ] `https://timeguardianholding.com` opens the site
- [ ] `https://www.timeguardianholding.com` goes to the same site
- [ ] The browser shows no security warning
- [ ] Sharing the link on WhatsApp or LinkedIn shows the preview image

---

## Updating the website later

Do **not** use vercel.com/drop again for a new version, because it creates a separate project.

1. On a computer, unzip the new version into a folder.
2. Open the existing `timeguardianholding` project in the Vercel dashboard.
3. Drag the folder onto the project.

Vercel replaces the live version. The domain stays connected.

---

## If something goes wrong

| Problem | What to do |
| --- | --- |
| Vercel shows **Invalid Configuration** | Compare both GoDaddy records with Vercel, character by character. Then wait an hour. |
| The old or an empty GoDaddy page still shows | Look for an extra A record named `@`, or forwarding that is still on. Then try a private browser window. |
| Security warning in the browser | The certificate may not be ready yet. Wait, then reload. |
| 404 page | `index.html` must be at the top level, not inside another folder. Upload the original zip, unchanged. |
| Images are missing | The `img` and `fonts` folders must be uploaded together with `index.html`. |
| Vercel says the domain is used by another account | Add the TXT record Vercel shows to GoDaddy's DNS, then verify again. |

---

## Sources

- [Vercel: Deploying with Vercel Drop](https://vercel.com/docs/drop)
- [Vercel: Adding a custom domain](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Vercel: Troubleshooting domains](https://vercel.com/docs/domains/troubleshooting)
- [Vercel: Fair use guidelines](https://vercel.com/docs/limits/fair-use-guidelines)
- [GoDaddy: Add an A record](https://www.godaddy.com/help/add-an-a-record-19238)
- [GoDaddy: Add a CNAME record](https://www.godaddy.com/en/help/add-a-cname-record-19236)

Checked on 24 December 2026. Button names may change.
