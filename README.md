# nixref — Linux Command Reference, Cross-Distro Map & Interview Prep

A single self-contained `index.html` — no build step, no framework, no dependencies.
Everything (HTML, CSS, JS, and all the data) lives in that one file. Open it by
double-clicking and it works, even offline.

The site has **four tabs**:

1. **Commands** — 91 commands across 19 categories (navigation, permissions, users,
   processes, services, networking, LVM, scripting, **text editors**, **filesystem
   hierarchy**, etc.), each with a summary, a "use when" note, real example lines, and
   — where relevant — known alternative tools.
   - New: a **Text Editors** category (`nano`, `vim`/`vi` with core keybindings).
   - New: a **Filesystem Hierarchy** category explaining `/`, `/bin` & `/sbin`, `/etc`,
     `/home` & `/root`, `/var`, `/tmp`, `/usr`, `/opt`, `/lib`, `/proc` & `/sys`, `/dev`,
     `/boot`, `/mnt` & `/media`, and `/srv` & `/run`.
2. **Cross-Distro Map** — every command that *actually differs* by distro family
   (package managers, firewall front-ends, the sudo/admin group name, log paths),
   shown side-by-side across Debian/Ubuntu, RHEL/Fedora/CentOS, Arch, and openSUSE.
   This tab is generated automatically from the Commands data — you never edit it
   directly.
3. **Scenarios & Interview Prep** — 18 curated scenario-based Q&A, filterable by
   level (Basic / Intermediate / Advanced / Real-World Scenario), including
   step-by-step troubleshooting checklists (slow server, full disk, service won't
   start, SSH access issues).
4. **250 Practice Bank** — the full 250-question scenario/interview practice set,
   auto-categorized into 14 topic areas (Process & Performance Monitoring, Logging,
   Users & Groups, Backup & Restore, Package Management, Networking, SSH & Firewall,
   Disk/Filesystem/LVM, System Info & Auditing, Virtualization, Kernel/Boot/Modules,
   Scripting, Docker, Kubernetes). Filter by category pill or search across all 250.

---

## 1. One-time setup (GitHub → Netlify)

### 1.1 Put the project on your machine, then turn it into a git repo
```bash
cd ~/projects/nixref
git init
git add -A
git commit -m "init: nixref command reference"
```

### 1.2 Push it to GitHub
Create a **new, empty** GitHub repo (no README/license, so nothing conflicts):

```bash
git remote add origin https://github.com/<your-username>/nixref.git
git branch -M main
git push -u origin main
```

### 1.3 Connect it to Netlify (one-time)
1. Go to https://app.netlify.com and sign in with GitHub.
2. **Add new site → Import an existing project → GitHub** → pick your `nixref` repo.
3. Build settings: **Build command** empty, **Publish directory** `/` (repo root).
4. **Deploy site.** You get a live URL in under a minute; rename it under
   **Site settings → Change site name**, or attach a custom domain later.

From here on, every push to `main` auto-deploys. You never touch the Netlify
dashboard again unless you want to.

---

## 2. Day-to-day: adding content

Open `index.html` in any text editor and find one of **three** `<script type="application/json">`
blocks near the bottom of the `<body>`:

- `id="commands-data"` — the command reference (also powers the Cross-Distro Map tab
  automatically)
- `id="scenarios-data"` — the curated 18-question Scenarios & Interview Prep tab
- `id="practice-data"` — the full 250-question Practice Bank tab

Edit the array, save, **preview by just reopening `index.html` in your browser**
(no server needed — everything's inline), then ship it:

```bash
git add -A
git commit -m "add: <what you added>"
git push
```

Netlify redeploys automatically, usually live within 30–60 seconds.

### 2.1 Adding a command

Copy an existing entry as a template:

```json
{
  "id": "unique-short-id",
  "category": "Networking",
  "title": "Short, human title",
  "summary": "One sentence: what the command does.",
  "when": "One or two sentences: the real-world reason you'd reach for this.",
  "examples": [
    "the actual command --with-flags",
    "another example line, same command"
  ],
  "alternatives": "optional: mention a competing tool, or leave as \"\"",
  "universal": true,
  "variants": []
}
```

**Field notes:**
- `id` — unique, lowercase-with-dashes. Just a key, not shown on the page.
- `category` — reuse an existing category name to group under it, or introduce a new
  string to create a new category automatically — nothing else needs updating. This
  is how the **Text Editors** and **Filesystem Hierarchy** categories were added.
- `universal: true` → fill `examples` (a list of one or more command lines) and leave
  `variants` empty. This is the right choice for the ~90% of commands that behave
  identically on every distro.
- `universal: false` → leave `examples` as a placeholder comment (or empty) and instead
  fill `variants`, e.g.:
  ```json
  "universal": false,
  "variants": [
    { "distro": "debian", "label": "Debian / Ubuntu", "cmd": "sudo apt install nginx" },
    { "distro": "redhat", "label": "RHEL / Fedora / CentOS", "cmd": "sudo dnf install nginx" },
    { "distro": "arch",   "label": "Arch / Manjaro", "cmd": "sudo pacman -S nginx" },
    { "distro": "suse",   "label": "openSUSE", "cmd": "sudo zypper install nginx" }
  ]
  ```
  Any entry with `universal: false` automatically shows up as a new row in the
  **Cross-Distro Map** tab too — you don't edit that tab's data separately.
- `variants[].distro` must be one of `debian`, `redhat`, `arch`, `suse` (these are
  wired to the filter pills and color dots in the CSS/JS — see section 4 to add a
  5th family).
- `alternatives` — optional one-liner naming a competing tool (e.g. "ripgrep instead
  of grep"). Leave as `""` if there isn't a notable one.

### 2.2 Adding a scenario / interview question (curated tab)

```json
{
  "id": "unique-short-id",
  "level": "Basic",
  "question": "The question, phrased naturally.",
  "answer": "A clear, complete answer in plain prose.",
  "code": [
    "optional command line 1",
    "optional command line 2"
  ]
}
```

- `level` must be exactly one of `Basic`, `Intermediate`, `Advanced`, or
  `Real-World Scenario` (these strings are matched by the filter pills — get the
  capitalization and spacing exact).
- `code` is optional — omit it (or leave `[]`) for a pure definition-style question
  with no commands attached.

### 2.3 Adding a question to the 250 Practice Bank

```json
{
  "id": "p251",
  "category": "Networking",
  "question": "How do you do X?",
  "answer": "Plain-prose explanation of the approach.",
  "code": [
    "the actual command"
  ]
}
```

- `category` is **free text** — the Practice Bank tab builds its filter pills and
  assigns each category a color automatically from whatever category strings appear
  in the data, cycling through a 7-color palette. No other file needs updating.
- `code` is optional, same as the Scenarios tab.

---

## 3. Quick reference: the whole workflow in 4 commands

```bash
# after editing index.html locally
git add -A
git commit -m "describe what you added"
git push
# → Netlify auto-deploys, live in under a minute
```

---

## 4. Adding a 5th distro family (optional, later)

1. In `index.html`, add a pill button next to the existing ones in
   `<div class="pill-row" id="distroPills">`:
   ```html
   <button class="pill" data-distro="alpine">● Alpine</button>
   ```
2. Add matching CSS near the other `.pill[data-distro="..."]` and `.dot.*` rules:
   ```css
   .pill[data-distro="alpine"].active{background:#0D597F;}
   .dot.alpine{background:#0D597F;}
   ```
3. Add `{ "distro": "alpine", "label": "Alpine", "cmd": "..." }` to any command's
   `variants` from then on, and update the `order`/`headers` objects inside
   `buildDistroMap()` in the `<script>` section so the map table grows a column.

No other JS changes needed — filtering and rendering read whatever `distro` values
show up in the data.

---

## 5. A note on sources

The command data and the curated 18-question scenario set were built from a general
Linux reference compilation, a DevOps-focused study notebook, and standard
documentation. The 250-question Practice Bank was parsed and auto-categorized from a
DevOps Shack Linux scenario interview-prep PDF. If you spot an inaccuracy or a
miscategorized question, just fix the relevant JSON entry and push; there's no build
step to break.
