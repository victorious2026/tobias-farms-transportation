# Tobias Farms Transportation — Website Project Summary

**Last updated:** May 2026
**Purpose:** Handoff doc to continue this project in a new chat. Paste this whole file into a new conversation to get up to speed instantly.

---

## 1. WHAT THIS IS
A one-page website for **Tobias Farms Transportation**, a small family-owned refrigerated (reefer) trucking company. Built as a single self-contained HTML file (CSS inline, no build step). Being made by Travis FOR his boss (the owner). Currently in review stage — two color versions exist for the boss to pick from.

---

## 2. FILE LOCATIONS (on Travis's MacBook Pro)
Project folder:
```
/Users/victorious2/Code Projects/tobias-farms-transportation/
```
Files inside:
- **index.html** — the GREEN version (this is what deploys as the main site)
- **green-version.html** — identical copy of the green version
- **orange-version.html** — the ORANGE version (alternate design)
- **PROJECT-SUMMARY.md** — this file
- **truck.png** — OLD stock truck image, white background (no longer used)
- **images/** folder containing:
  - truck1.jpg, truck2.jpg, truck3.jpg (real fleet photos, used in Fleet gallery)
  - **hero-truck.jpg** — ⚠️ NEEDS TO BE ADDED (see TODO #1). Both heroes point to this.

---

## 3. COMPANY DETAILS (use these EXACTLY)
- **Name:** Tobias Farms Transportation (LLC)
- **Address:** 1013 Township Rd. 984, Ashland, OH 44805 (rural Ashland County, Ohio)
- **Phone:** (567) 203-1932
- **Email:** rtobias@frontier.com
- **Apply Now link (all buttons):** https://Safety1st.ourdqf.com/Tobias-farms/apply
- **Size:** Small family-owned carrier. DO NOT mention any specific number of trucks or drivers (it changes often).
- **Freight:** ALL reefer / refrigerated. Specialize in temperature-controlled freight. (No dry van anymore.)
- **Operating area:** Primarily EAST of the Mississippi. Heavy Southeast/Southern lanes — Ohio → Carolinas → Florida, sometimes Texas. NO West Coast or Pacific Northwest. Regional + OTR. Always opening new lanes.
- **Trucks:** Well-maintained late-model Freightliners. (NOTE: the real hero photo, truck #067, is actually a black Kenworth — see "Known discrepancies" below.)

### Driver pay & perks (for the recruiting sections)
- Percentage-based pay, scales with experience
- Hard-running drivers gross **$80,000+/year**
- Typical **$1,500–$2,500+/week**
- Fuel covered via **company fuel cards**
- Tolls paid out-of-pocket by driver, then **reimbursed**
- Detention pay is rare (they keep drivers moving)
- **No performance bonuses** (base percentage is already strong)
- Weekly direct deposit
- Excellent dispatch — drivers don't sit waiting for loads

### Driver requirements
- Valid CDL-A license
- 1+ year verifiable OTR experience
- Clean MVR — no serious violations in 3 years
- Pass DOT physical + pre-employment drug screen
- Reefer experience a plus, not required
- Must be 23 or older

### Tone
Warm, honest, down-to-earth, trustworthy small family business. "Real people who actually answer the phone." NOT corporate or mega-carrier.

---

## 4. THE TWO DESIGN VERSIONS
**GREEN (index.html / green-version.html)** — the newer, more premium design:
- Colors: deep navy + emerald green + white
- Fonts: Space Grotesk (headings) + Inter (body)
- Custom hand-drawn SVG line icons (NO emoji)
- Editorial/asymmetric layout, magazine-style fleet collage
- Specifically built to NOT look AI-generated

**ORANGE (orange-version.html)** — the earlier classic design:
- Colors: navy + orange + white
- Font: Inter only
- Emoji icons, symmetric card-grid layout

Both heroes now say **"Tobias Farms Transportation"**, both use https Apply links, both reference images/hero-truck.jpg.

### Page sections (both versions)
Header (sticky nav + phone + Apply) → Hero → About (family business) → Fleet photos → Services (reefer focus) → Shippers & Brokers → Drive With Us → Requirements → Pay ("What Drivers Actually Earn") → Contact → Footer.

---

## 5. TECH / ENVIRONMENT
- macOS, user folder: victorious2 (Travis). Email: travis.stuckert@proton.me
- Tools Travis knows: VS Code, Cursor, Netlify, Vercel, Replit. Self-described "a little rusty."
- Previously built tectrav.com with AI.
- Also has iPhone 17 Pro Max (used for truck photos — note iPhone may save HEIC; use "Most Compatible" in Camera settings for JPG).
- Single-file HTML, no framework, no build step. Just open index.html in a browser.
- Git repo IS initialized in the folder with a first commit. NOT pushed to GitHub (gh CLI not installed).
- Vercel CLI not installed. Netlify is the deploy path.

---

## 6. DEPLOYMENT (Netlify)
Travis HAS a Netlify account.
- Deploy: log into app.netlify.com → site → Deploys tab → drag the whole `tobias-farms-transportation` folder onto the deploy box.
- After deploy: green = main URL, orange = `[site].netlify.app/orange-version.html`
- Plan: buy domain from **Namecheap** (a desired domain was available), then connect to Netlify after boss approves.

---

## 7. TODO / NEXT STEPS
1. ⚠️ **Add hero photo:** AirDrop black truck #067 photo from iPhone → rename `hero-truck.jpg` (lowercase) → put in `images/` folder. Until done, both heroes are blank.
2. Deploy to Netlify (drag folder).
3. Send boss BOTH links (green main URL + /orange-version.html) to compare on his phone.
4. After boss picks a version: buy Namecheap domain, connect to Netlify (5-min DNS setup — ask for help).
5. Optional: push to GitHub so ChatGPT/Grok can also help review code via a public repo link.

---

## 8. KNOWN DISCREPANCIES / THINGS TO WATCH
- **Truck brand:** Copy says "Freightliner" everywhere, but the real hero photo (#067) is a **black Kenworth**. Decide whether to change copy to "Kenworth" / generic "semi" or keep as-is.
- **truck.png** (old white-background stock image) is still in the folder but unused — can be deleted.
- File names must be lowercase (Netlify servers are case-sensitive). Already handled for truck1-3.jpg.

---

## 9. HOW TO RESUME IN A NEW CHAT
Say something like:
> "I'm continuing work on the Tobias Farms Transportation website. The files are at /Users/victorious2/Code Projects/tobias-farms-transportation/. Here's the full project summary: [paste this file]. I want to [your next task]."
