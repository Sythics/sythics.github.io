# alexblair.dev: personal website

A one-page personal site, built in the style of eric-weinstein.com. It's plain HTML and CSS, so there's no framework, no build step and nothing to update or patch. Hosting is free on GitHub Pages. The only cost is the domain, roughly A$15–25 a year.

## What's in the folder

| File | What it does | How often you'll touch it |
|---|---|---|
| `index.html` | All the words on the site. Search it for `EDIT` | Whenever something changes |
| `style.css` | Fonts, colours and spacing. The colour knobs are at the top | Rarely |
| `images/headshot.jpg` | Your photo. Swap in your own square photo with the **same file name** | Once |
| `images/banner-site.png` | The topographic strip at the top of the site | Never |
| `images/og-image.png` | The preview card shown when the link is shared on LinkedIn, X or Teams | Never |
| `images/banner-x.png` | Header image for X (1500×500) | Upload to X once |
| `images/banner-linkedin.png` | Background image for LinkedIn (1584×396) | Upload to LinkedIn once |

## Before it goes live: checklist

- [ ] Replace `images/headshot.jpg` with your photo. It's shown in black and white automatically, like Eric's
- [ ] In `index.html`, put in your real LinkedIn, X and GitHub links (search `YOUR-`)
- [ ] Find & Replace `alexblair.dev` with the domain you actually buy. This covers the email address and the link-preview tags
- [ ] Read the bio and check you're comfortable with what it says publicly about your Fortescue role (worth a glance at the company's social media policy)
- [ ] Optional: un-hide "Selected praise" or "Writing & talks" when you have content for them. The instructions are in the file

## Setting it up (about 30–45 minutes, once)

### 1. Buy the domain

- **Cloudflare Registrar** (dash.cloudflare.com → Domain Registration). It sells at cost with no renewal price jump: about US$10.46 a year for a `.com`.
- If you'd rather have a `.au` (e.g. `alexblair.dev`), any Australian registrar such as VentraIP will do. You need an Australian presence, which as a resident you have. Then add the domain to a free Cloudflare account so steps 4 and 5 work the same way.

### 2. Put the files on GitHub

1. Make a free account at github.com. Your username becomes part of the backup address, e.g. `alexblair.github.io`.
2. Click **New repository** and name it exactly `YOUR-USERNAME.github.io`. Make it **Public**, which free Pages hosting requires. Visitors can see the code, but there's nothing private in it.
3. On the new repo, choose **Add file → Upload files**. Drag in everything in this folder, *including* the `images` folder, then click **Commit changes**.

### 3. Switch on GitHub Pages

Go to the repo's **Settings → Pages**. Under *Source*, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and save. After about a minute the site is live at `https://YOUR-USERNAME.github.io`.

### 4. Point your domain at it

1. Still in **Settings → Pages**, type your domain under *Custom domain* and save.
2. In Cloudflare → your domain → **DNS**, add these records. Set each one to **DNS only** (grey cloud), not proxied:

   | Type | Name | Value |
   |---|---|---|
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | CNAME | `www` | `YOUR-USERNAME.github.io` |

3. Wait up to an hour, then back in Pages settings tick **Enforce HTTPS**. If the box is greyed out, the DNS change hasn't spread yet; give it a little longer.

### 5. Get a matching email address (free)

In Cloudflare → your domain → **Email → Email Routing**, create `hello@yourdomain` and forward it to your personal Gmail. Cloudflare adds the needed DNS records for you. Replies will come from your Gmail unless you also set up "Send mail as" in Gmail.

## Making changes later

- **Quick text edit:** open `index.html` on github.com, click the pencil icon, change the words, then click **Commit changes**. It's live in about a minute.
- **Bigger edits:** on the repo page, press the `.` key. This opens a full editor in the browser. Edit, then commit from the left-hand Source Control tab.
- **Undo:** every change is saved in the repo's history, so nothing is ever lost. On GitHub you can open any earlier version of a file and copy it back.

A quick HTML refresher: text sits between an opening and a closing tag, e.g. `<p>Some words</p>`. Change the words and leave the tags alone. A line starting with `<!--` is a note to you, and browsers ignore it.

## Why not AWS?

AWS works too: S3 holds the files and CloudFront serves them. CloudFront now has a $0/month flat-rate plan (1M requests and 100 GB a month), but it isn't available on Free Tier accounts, and setup means S3 buckets, certificates and DNS. That's a good learning project later, and you can move the same files across unchanged. For a personal site you want to keep up with little effort, GitHub Pages is simpler, and it gives you a public GitHub profile as a bonus.
