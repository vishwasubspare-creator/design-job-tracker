# Design Job Tracker

Live job board + AI scoring + application tracker. Deployed on Vercel — works from any browser, no CORS issues.

---

## Deploy in 5 minutes (no coding needed)

### Step 1 — Create a GitHub account
If you don't have one: github.com → Sign up (free)

### Step 2 — Create a new repository
1. Go to github.com → click the **+** icon → "New repository"
2. Name it: `design-job-tracker`
3. Set to **Public**
4. Click **Create repository**

### Step 3 — Upload the project files
1. On the empty repo page, click **"uploading an existing file"**
2. Drag the entire `designjobs` folder contents into the upload area
   - Make sure to upload ALL files including `vercel.json`, `package.json`, and the `src/` folder
3. Click **Commit changes**

### Step 4 — Deploy to Vercel
1. Go to **vercel.com** → Sign up free with your GitHub account
2. Click **"Add New Project"**
3. Import your `design-job-tracker` repository
4. Vercel auto-detects it as a Vite/React app — **no settings to change**
5. Click **Deploy**
6. In ~60 seconds you'll get a live URL like: `design-job-tracker.vercel.app`

### Step 5 — Open your app
Visit your Vercel URL in Chrome. On first open:
1. Enter your **Apify API key** (free at console.apify.com → Integrations)
2. Click **Save & fetch jobs** — it scrapes LinkedIn live and scores every role with Claude AI
3. Your jobs, tracking data, and notes persist automatically

---

## How to use

**Board view (left panel)**
- Browse job list — click any row to see full details on the right
- Filter by match %, Remote, Visa sponsorship, New (<12h), or Tracked
- Search by title or company

**Job detail (right panel)**
- See Claude's match reason, role info, ATS keyword gaps
- Click **Apply now** — opens the real application URL directly
- Click **Check link** to verify the apply URL is live
- Click **+ Track application** to add to your pipeline

**ATS Analysis**
- Shows missing keywords for each job
- Gives you the exact sentence to add to your resume for each gap

**Tracker view**
- See all tracked applications in Applied / Interview / Offer / Rejected columns
- Click any card to jump back to that job's detail
- Status and notes are set from the job detail panel

**Refresh**
- Click **Refresh** in the nav anytime to fetch brand new listings
- Takes ~60–90 seconds (Apify scrapes LinkedIn, Claude scores each job)
- Your tracker data is never lost on refresh

---

## Your API keys

| Key | Where to get it | Cost |
|-----|----------------|------|
| Apify | console.apify.com → Integrations | Free tier covers ~50 scrapes/month |

The Anthropic (Claude) API is called through Vercel's proxy — no key needed on your end.

---

## Updating the app

Whenever you want to add features, just edit the files in GitHub and Vercel redeploys automatically within 30 seconds.
