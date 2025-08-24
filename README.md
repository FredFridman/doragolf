# Create a ready-to-deploy GitHub Pages site with images (placeholders + external links as primary)
import os, textwrap, json, pathlib

root = "/mnt/data/lil-dora-charity-golf"
assets_css = os.path.join(root, "assets", "css")
assets_img = os.path.join(root, "assets", "img")
os.makedirs(assets_css, exist_ok=True)
os.makedirs(assets_img, exist_ok=True)

index_html = """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Lil Dora Charity Golf Tournament · 2026</title>
  <meta name="description" content="Presidents Day Weekend 2026 · Tampa, Florida · Lil Dora Charity Golf Tournament" />
  <link rel="stylesheet" href="assets/css/styles.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
</head>
<body>
  <header class="hero">
    <div class="hero-bg"></div>
    <div class="wrap">
      <span class="kicker">Lil Dora Charity Golf Tournament</span>
      <h1>Presidents Day Weekend · 2026 · Tampa, Florida</h1>
      <p class="subhead">
        The inaugural <strong>Lil Dora Charity Golf Tournament</strong>—named for my daughter, who is arriving even as this event comes together—is the first chapter of a tradition we’ll grow every year. Expect great golf, real competition, and meaningful giving.
      </p>
      <div class="chips">
        <span class="chip">3 Rounds · 8 Players · Teams of 2 (fixed)</span>
        <span class="chip">Hybrid Scoring · 90% HCP · 10-round min (6 mo)</span>
        <span class="chip">$200/player · St. Jude donation + match</span>
      </div>
    </div>
  </header>

  <main class="wrap">
    <section class="card">
      <h2>Welcome & Overview</h2>
      <p>
        Gentlemen, you are formally invited to the <strong>1st Annual Lil Dora Charity Golf Tournament</strong>.
        We’ll play South Florida in winter with our base in <strong>Tampa</strong> over <strong>Presidents Day Weekend 2026</strong> (which coincides with Valentine’s Day weekend).
        Fly into <strong>TPA (Tampa)</strong> or <strong>MCO (Orlando)</strong>.
      </p>
      <p>
        Alongside bragging rights, we’re playing for impact:
        <strong>$200 from the prize pool will be donated to St. Jude Children’s Research Hospital</strong>—a leader in developing cures and lifesaving care for children with cancer and other life‑threatening diseases, where
        <em>families never receive a bill for treatment, travel, housing or food</em>. I’ll personally match that $200 and will match any additional donations from the group.
      </p>
    </section>

    <section class="card">
      <h2>Tournament Format</h2>
      <div class="grid-2">
        <div>
          <p><strong>Teams:</strong> Four teams of two (fixed for all rounds)</p>
          <p><strong>Handicap policy:</strong> 90% of GHIN index applied. Eligibility requires <strong>≥10 posted rounds in the last 6 months</strong>.</p>
          <ul>
            <li><strong>Day 1 — Scramble (Stroke Play):</strong> Both tee off, play the best shot until holed. Scoring: Gross & Net. Day 1 contest: <em>Closest to the Pin</em> (gift item).</li>
            <li><strong>Day 2 — Shamble (Modified Stableford · Net):</strong> Choose best drive, then each plays own ball. Points: DB or worse 0 · Bogey 1 · Par 2 · Birdie 3 · Eagle 5 · Albatross 8.</li>
            <li><strong>Day 3 — Best Ball (Stroke Play):</strong> Each plays own ball; best score counts. Scoring: Gross & Net.</li>
          </ul>
        </div>
        <div>
          <p><strong>Overall Team Points</strong> (by round result):</p>
          <ul>
            <li>Scramble: Win 3 · Tie 1 · Loss 0</li>
            <li>Shamble: Win 4 · Tie 2 · Loss 0</li>
            <li>Best Ball: Win 5 · Tie 3 · Loss 0</li>
          </ul>
          <p class="muted">
            Leaderboards: Team (cumulative points) · Individual Gross (3‑round total) · Individual Net (3‑round total, 90% HCP).
            No double‑dipping: Gross takes precedence; Net rolls to next eligible.
          </p>
        </div>
      </div>
    </section>

    <section class="card">
      <h2>Prize Pool</h2>
      <p>Buy‑in: <strong>$200 per player</strong> · Total pool: <strong>$1,600</strong></p>
      <ul>
        <li><strong>$800</strong> — Best Overall Team (2‑man team, cumulative points)</li>
        <li><strong>$350</strong> — Best Individual Gross</li>
        <li><strong>$250</strong> — Best Individual Net</li>
        <li><strong>$200</strong> — <em>Donated to St. Jude Children’s Research Hospital</em></li>
      </ul>
      <p><strong>Closest to the Pin:</strong> Day 1 — non‑cash gift.</p>
    </section>

    <section class="card">
      <h2>Courses & Highlights</h2>
      <div class="courses-grid">
        <article class="course-card">
          <a class="course-media" href="https://www.ocngolf.com/panther-lake/" target="_blank" aria-label="Panther Lake at Orange County National">
            <picture>
              <!-- Primary: external image; Fallback: local placeholder -->
              <source srcset="https://www.ocngolf.com/wp-content/uploads/sites/8234/2021/08/ocn-pantherlake.jpg" />
              <img src="assets/img/placeholder-ocn.svg" alt="Panther Lake course image" loading="lazy" />
            </picture>
          </a>
          <div class="course-body">
            <h3>Panther Lake · Orange County National</h3>
            <p class="muted rating">Champ tees: <strong>75.2 / 141</strong> · Par 72 · 7,269 yds</p>
            <p>Former Q‑School Finals site routed across natural wetlands and rare Florida elevation. Big visuals, strategic options, and no housing—pure golf.</p>
            <p class="muted small"><a href="https://course.bluegolf.com/bluegolf/course/course/orangecountynational/detailedscorecard.htm" target="_blank">Scorecard</a> · <a href="https://www.ocngolf.com/panther-lake-yardage-book/" target="_blank">Yardage Book</a></p>
          </div>
        </article>

        <article class="course-card">
          <a class="course-media" href="https://www.tpctampabay.com/" target="_blank" aria-label="TPC Tampa Bay">
            <picture>
              <source srcset="https://golfpass-cdn.azureedge.net/images/96140/1024.jpg" />
              <img src="assets/img/placeholder-tpc.svg" alt="TPC Tampa Bay course image" loading="lazy" />
            </picture>
          </a>
          <div class="course-body">
            <h3>TPC Tampa Bay</h3>
            <p class="muted rating">Champ tees: <strong>73.9 / 139</strong> · Par 71 · ~6,887 yds</p>
            <p>PGA TOUR pedigree with 21 consecutive Champions Tour events. Wetlands framing, fast surfaces, and thoughtful angles reward precision.</p>
            <p class="muted small"><a href="https://course.bluegolf.com/bluegolf/course/course/tpctampabay/detailedscorecard.htm" target="_blank">Scorecard</a> · <a href="https://www.tpctampabay.com/" target="_blank">Course Site</a></p>
          </div>
        </article>

        <article class="course-card">
          <a class="course-media" href="https://www.streamsongresort.com/golf-courses/" target="_blank" aria-label="Streamsong Resort">
            <picture>
              <source srcset="https://www.streamsongresort.com/wp-content/uploads/2021/03/Blue-2021-Scorecard.jpg" />
              <img src="assets/img/placeholder-streamsong.svg" alt="Streamsong course image" loading="lazy" />
            </picture>
          </a>
          <div class="course-body">
            <h3>Streamsong · Red / Blue / Black (TBD)</h3>
            <p class="muted rating">Examples — Red: <strong>74.1 / 137</strong> · Blue: <strong>74.0 / 134</strong> · Black: <strong>74.7 / 135</strong></p>
            <p>Three distinct Top‑100 experiences over reclaimed dunes and sandy waste—Coore/Crenshaw (Red), Tom Doak (Blue), Gil Hanse (Black). <em>Bookings open 21 days out.</em></p>
            <p class="muted small"><a href="https://www.streamsongresort.com/golf-courses/" target="_blank">Resort Golf</a> · <a href="https://www.streamsongresort.com/wp-content/uploads/2021/03/Red-2021-Scorecard.pdf" target="_blank">Red Scorecard</a> · <a href="https://www.streamsongresort.com/wp-content/uploads/2021/03/Blue-2021-Scorecard.pdf" target="_blank">Blue Scorecard</a> · <a href="https://www.streamsongresort.com/wp-content/uploads/2021/03/Black-2021-Scorecard.pdf" target="_blank">Black Scorecard</a></p>
          </div>
        </article>
      </div>
    </section>

    <section class="card">
      <h2>Lodging</h2>
      <p>We’ll share a <strong>private Airbnb in Tampa</strong> so everyone has their own bedroom and space to unwind. Address, check‑in details, and room assignments will be posted once confirmed.</p>
    </section>

    <footer class="footer">
      <p>Questions or special requests? Ping the host. © 2026 Lil Dora Charity Golf Tournament</p>
    </footer>
  </main>
</body>
</html>
"""

styles_css = """/* Lil Dora Charity Golf Tournament — GitHub Pages styles */
:root{
  --bg:#0f172a; --panel:#0b1220; --card:#0c1220; --text:#e5e7eb; --muted:#94a3b8;
  --border:#1f2937; --accent:#10b981; --accent-2:#34d399;
}
*{box-sizing:border-box}
html,body{margin:0}
body{font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;background:var(--bg);color:var(--text);line-height:1.65}
.wrap{max-width:1120px;margin:0 auto;padding:28px 20px}
h1{font-size:clamp(2rem,4vw,3rem);line-height:1.1;margin:10px 0 14px}
h2{font-size:clamp(1.35rem,2.2vw,1.8rem);margin:0 0 10px}
p{margin:0 0 12px}
a{color:var(--accent-2);text-decoration:none}
a:hover{text-decoration:underline}
.muted{color:var(--muted)}
.small{font-size:.9rem}

.hero{position:relative;border-bottom:1px solid var(--border)}
.hero-bg{position:absolute;inset:0;background:
  radial-gradient(1200px 600px at 10% -10%, rgba(16,185,129,.25), transparent 60%),
  radial-gradient(900px 500px at 90% 10%, rgba(59,130,246,.20), transparent 60%);}
.kicker{display:inline-block;letter-spacing:.12em;text-transform:uppercase;color:var(--accent-2);font-weight:800;font-size:.8rem}
.subhead{color:var(--muted);max-width:70ch}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
.chip{display:inline-block;border:1px solid var(--border);color:var(--muted);padding:6px 10px;border-radius:999px;font-size:.9rem;background:rgba(255,255,255,.02)}

.card{border:1px solid var(--border);background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0));border-radius:18px;padding:22px 22px 24px;margin:28px 0}
.grid-2{display:grid;grid-template-columns:1fr;gap:18px}
@media (min-width:900px){.grid-2{grid-template-columns:1.1fr .9fr}}

.courses-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:18px}
.course-card{border:1px solid var(--border);border-radius:16px;overflow:hidden;background:var(--card)}
.course-media{display:block;aspect-ratio:16/9;background:#0b1220}
.course-media img{width:100%;height:100%;object-fit:cover;display:block}
.course-body{padding:14px 14px 16px}
.rating{font-variant-numeric:tabular-nums}

.footer{border-top:1px solid var(--border);text-align:center;color:var(--muted);padding:24px 0;margin-top:40px}
"""

# Simple SVG placeholders (work offline and avoid hotlink failures)
def svg_placeholder(title, color="#10b981"):
    return f"""<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 675">
  <defs>
    <linearGradient id="g" x1="0" x2="1">
      <stop stop-color="{color}" stop-opacity=".25" offset="0"/>
      <stop stop-color="#60a5fa" stop-opacity=".22" offset="1"/>
    </linearGradient>
  </defs>
  <rect width="1200" height="675" fill="#0b1220"/>
  <rect width="1200" height="675" fill="url(#g)"/>
  <g font-family="Inter,Arial,sans-serif" fill="#e5e7eb" text-anchor="middle">
    <text x="600" y="360" font-size="64" font-weight="700">{title}</text>
    <text x="600" y="420" font-size="28" fill="#cbd5e1">Image placeholder</text>
  </g>
</svg>"""

with open(os.path.join(assets_img, "placeholder-ocn.svg"), "w") as f:
    f.write(svg_placeholder("Panther Lake · OCN"))
with open(os.path.join(assets_img, "placeholder-tpc.svg"), "w") as f:
    f.write(svg_placeholder("TPC Tampa Bay", "#34d399"))
with open(os.path.join(assets_img, "placeholder-streamsong.svg"), "w") as f:
    f.write(svg_placeholder("Streamsong — TBD", "#22c55e"))

with open(os.path.join(root, "index.html"), "w") as f:
    f.write(index_html)

with open(os.path.join(assets_css, "styles.css"), "w") as f:
    f.write(styles_css)

# Create a README with GitHub Pages instructions
readme = """# Lil Dora Charity Golf Tournament (GitHub Pages Site)

This folder contains a ready-to-deploy static website for the **Lil Dora Charity Golf Tournament · 2026**.

## 🚀 How to Deploy on GitHub Pages

1. Create a new GitHub repo, e.g. `lil-dora-charity-golf`.
2. Upload these files/folders:
   - `index.html`
   - `assets/css/styles.css`
   - `assets/img/placeholder-*.svg`
3. In the repo: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** (or `master`), folder: **/ (root)**
   - Save
4. After a minute, your site will be live at `https://<your-username>.github.io/lil-dora-charity-golf/`

## 🖼 Adding Real Images

Each course card uses a `<picture>` element with an external image as the first choice and a local SVG placeholder as backup. To ensure images always load:
- Download your preferred course photos to `assets/img/` (name them `ocn.jpg`, `tpc.jpg`, `streamsong.jpg`), and
- Change the `<source srcset=\"...\">` URL to `assets/img/ocn.jpg` (etc.) in `index.html`.

## ✏️ Editing Text

Open `index.html` and edit:
- Intro/Welcome
- Format and points
- Prize pool
- Lodging

Style tweaks live in `assets/css/styles.css`.
"""
with open(os.path.join(root, "README.md"), "w") as f:
    f.write(readme)

# Zip the project
import shutil
zip_path = "/mnt/data/lil-dora-charity-golf.zip"
shutil.make_archive(zip_path.replace(".zip",""), "zip", root)

zip_path
