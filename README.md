# Berlin Weekly – website setup guide

Your website has two files:

- **index.html**: the app (design, screens, buttons). You rarely change this.
- **data.json**: the content (news, events, markets, deals, holidays, transport). This is the file you replace when you update.

When you're done, your site will be at: **https://yasir-ay.github.io/berlin-weekly/**

---

## Part 1: Put the site online (about 10 minutes, one time)

### 1. Create the repository
1. Sign in to GitHub as **yasir-AY**.
2. Click **+** (top right) → **New repository**.
3. Repository name: `berlin-weekly`
4. Choose **Public**. Free GitHub Pages needs a public repository.
5. Tick **Add a README file**.
6. Click **Create repository**.

### 2. Upload the files
1. In the new repository, click **Add file** → **Upload files**.
2. Drag in `index.html`, `data.json` and this `README.md` (replace the README if asked).
3. At the bottom, click **Commit changes**.

### 3. Turn on GitHub Pages
1. In the repository, open **Settings** → **Pages** (left menu).
2. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)** → **Save**.
4. Wait 1–2 minutes and refresh the Pages settings page. It shows "Your site is live at https://yasir-ay.github.io/berlin-weekly/".
5. Open the link on your phone. In Safari: Share → **Add to Home Screen**. In Chrome: ⋮ → **Add to Home screen**. It then opens like an app.

---

## Part 2: Update the content (whenever you want)

### 1. Get a fresh data.json from Claude
In a Claude chat (personal account), attach your current `data.json` and send:

> Research current Berlin news (last 7 days), events for the next 3 weeks (concerts, shows, exhibitions, family and free events), Christmas or seasonal markets if in season, shopping Sundays, sales, discounts and free museum days, Berlin public holidays and school holidays for the next 3 months, and BVG/S-Bahn disruptions or strikes. Give me a new data.json in exactly the same format as the attached file: 25–45 items, everything in English and in your own words, no invented facts, prices or addresses, and only real source URLs. Drop items that have ended. Set "updated" to the current Berlin time. Give me the whole file as a downloadable file.

### 2. Replace data.json on GitHub
1. In the repository, click **data.json** → the **pencil icon** (Edit).
2. Select all the text and delete it, paste the new content, then click **Commit changes**.
   You can also use **Add file** → **Upload files** and drop in the new `data.json`.
3. Wait about a minute and refresh the site.

**If the site shows "Couldn't load today's data":** the JSON has a mistake, usually a missing comma or quote. Paste it into https://jsonlint.com to find it, or ask Claude to fix it.

**You don't need to update every day.** The site works out "Today", "Tomorrow" and countdowns from the current date, and hides items once they've ended. Updating every few days or once a week is enough.

### Data format (one item)
```json
{
  "cat": "events",
  "title": "Phoebe Bridgers – The Lost Tour",
  "summary": "One short sentence for the list.",
  "details": "2–4 sentences for the detail page.",
  "date": "2026-12-10",
  "end": "2026-12-11",
  "time": "20:00",
  "place": "Uber Arena",
  "address": "Uber-Platz 1, 10243 Berlin",
  "price": "from €45",
  "free": false,
  "holiday": false,
  "tips": ["Nearest station: Warschauer Straße"],
  "timeline": [{"when": "Thu 10 Dec", "what": "Doors 19:00"}],
  "source": "visitBerlin",
  "url": "https://www.visitberlin.de/..."
}
```
- `cat` is one of: `news`, `events`, `xmas`, `deals`, `holidays`, `transport`
- Required: `cat`, `title`, `summary`, `details`, `date`, `source`, `url`. Everything else is optional; leave a field out if you don't know it.
- `holiday: true` only for public holidays (used for the countdown tile).

---

## Part 3 (later): Use your own domain

1. Buy a domain, e.g. at IONOS, Namecheap, INWX or Cloudflare (about €5–15 a year for `.de` or `.com`).
2. In GitHub: **Settings** → **Pages** → **Custom domain** → enter e.g. `www.berlindaily.de` → **Save**.
3. At your domain provider, open the DNS settings and add:
   - A **CNAME** record: name `www`, value `yasir-ay.github.io`
   - To also make `berlindaily.de` (without www) work, add four **A** records for `@`:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
4. Wait for the DNS check in GitHub's Pages settings to turn green (minutes to a few hours), then tick **Enforce HTTPS**.

Nothing else changes. You still update by replacing `data.json`.

---

## Before you share it publicly (Germany)
- A publicly shared site may need an **Impressum** (legal notice) and a **privacy notice**. GitHub Pages logs visitors' IP addresses, and the page loads Google Fonts. For a private learning project shared only with friends this is low risk. Add both before you promote it widely.
- Keep summaries in your own words and always link to the source.
