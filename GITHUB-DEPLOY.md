# South House — GitHub Pages Deployment Guide

This guide walks you through publishing the South House site on GitHub Pages so your client can preview it at a live URL.

---

## What You Need

- A free [GitHub account](https://github.com) (create one if you don't have one)
- The `south-house-github` folder from this zip

---

## Step 1 — Create a New GitHub Repository

1. Go to [github.com](https://github.com) and sign in
2. Click the **+** icon in the top right → **New repository**
3. Name it something like `south-house-site`
4. Set it to **Public** (required for free GitHub Pages)
5. Leave everything else as default
6. Click **Create repository**

---

## Step 2 — Upload the Site Files

### Option A — Upload via Browser (Easiest)

1. On your new repository page, click **uploading an existing file**
2. Drag and drop **all files** from the `south-house-github` folder into the upload area
   - Make sure to include the `assets/` folder and all its contents
3. Scroll down, add a commit message like `Initial site upload`
4. Click **Commit changes**

### Option B — Upload via Git (If you're comfortable with the command line)

```bash
cd south-house-github
git init
git add .
git commit -m "Initial site upload"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/south-house-site.git
git push -u origin main
```

---

## Step 3 — Enable GitHub Pages

1. In your repository, click the **Settings** tab
2. In the left sidebar, click **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Set the branch to **main** and folder to **/ (root)**
5. Click **Save**

GitHub will show a message: *"Your site is being published..."*

Wait about 1–2 minutes, then refresh the page. You'll see your live URL:

```
https://YOUR-USERNAME.github.io/south-house-site/
```

---

## Step 4 — Share the Preview Link

Send the client this URL. The full site will be live and working:

- Entrance page with video
- Events page pulling from Sanity CMS
- Slot machine game
- About page with Instagram follow link
- Email signup forms (show success message — Mailchimp not yet connected)

---

## Important Notes

| Feature | Status on GitHub Pages |
|---|---|
| Events (Sanity CMS) | Fully working |
| Slot machine game | Fully working |
| Navigation / sidebar | Fully working |
| Email signups | Shows success — no data saved yet (Mailchimp pending) |
| Instagram feed | Shows follow button — live feed pending |
| Entrance video | Works if video file is under 100MB |

### Video File Size

GitHub has a 100MB file size limit per file. The entrance video (`entrance-video.mp4`) is about 7MB, so it will upload fine.

---

## Custom Domain (Optional)

If the client has a domain (e.g. `southhousenyc.com`):

1. In the **Pages** settings, enter the domain under **Custom domain**
2. Add a `CNAME` DNS record at your domain registrar pointing to `YOUR-USERNAME.github.io`
3. Check **Enforce HTTPS**

---

## Next Steps After Preview Approval

Once the client approves the preview:

1. **Mailchimp** — Add Mailchimp API key to replace the simulated signup confirmations
2. **Instagram feed** — Add SnapWidget embed code to show real Instagram posts
3. **Custom domain** — Point the client's domain to GitHub Pages

All of these are simple one-file edits once the accounts are set up.
