# SmartBin: Project Plan

A college project: a city waste-management web app (installable on phones) where citizens report overflowing bins, the officer for that ward is alerted and resolves the task with a proof photo, and admins monitor their zone and bins, including a live camera feed watched by a YOLO model.

This file is the single source of truth for scope, design, and progress. Update the checkboxes and the Changelog as work is done.

---

## 0. Handoff (read this first on a new laptop)

- **Status:** planning complete. **No code written yet.** Start at Phase 0 (Section 11).
- **Next action:** Phase 0 setup, then Phase 1 (dataset and model), which includes a new `not_bin` class (Section 10).
- **Design reference:** the website screenshots are in the repo at `Website/` (subfolders `Admin/`, `Citizen/`, `Officer/`, plus `Login Page.png`). They are committed with the project, so no copy is needed.
- **Not in Git:** `data/`, `dataset/`, `.env` files, trained model weights (`*.pt`). Copy them separately (Section 15).
- **Decisions are final** unless marked "open" in Section 14.

---

## 1. Goals

- Alert the right officer when a bin is full, without anyone checking bins by hand.
- Let citizens report bins with a photo, and track their reports.
- Let officers complete work with proof, and let admins see their zone.
- Keep the app simple: few screens, plain words, one main action per screen.
- Use only free tools, with no paid or external AI API.
- Demo-ready for college: runs on a laptop, with a phone or webcam as the live camera.

---

## 2. Structure: City → Zones → Wards → Bins

```
City (Mumbai)
 └── Zone A  ── Admin A (manages Zone A; read-only view of other zones)
      ├── Ward 21  ── Officer 21  ── Bins: Central Park, Market Road, ...
      └── Ward 23  ── Officer 23  ── Bins: Shivaji Park, ...
 └── Zone B  ── Admin B
      └── Ward 42  ── Officer 42  ── Bins: ...
```

### Rules

- A **zone** contains many **wards**.
- A **ward** contains many **bins** and has **exactly one officer**.
- An **officer** is assigned to **one ward** only.
- An **admin** belongs to **one zone**, and there is **one admin per zone**. They have full access to their zone and **read-only** access to other zones.
- A **bin** belongs to one ward (and therefore one zone).
- **Citizens** are not tied to any zone. They pick any bin in the city when reporting.

---

## 3. Roles and access

| Role | Belongs to | Can see | Can do |
|---|---|---|---|
| **Citizen** | Nothing (any area) | Own reports, all bins, leaderboard | Report a bin (choose the bin, upload photo), track reports, earn points |
| **Officer** | One ward | Alerts and bins in their ward | Start task, upload proof, mark resolved |
| **Admin** | One zone | Own zone in full; other zones read-only | Manage wards, bins, and officers in own zone; assign and reject alerts in own zone; live camera; export PDF |

### Enforced in the backend (not only hidden in the UI)

- Officers act only on alerts where `wardId` matches their own.
- Admins can change data only where `zoneId` matches their own. Other zones return data but reject all writes with 403.
- Citizens see only their own reports and the public bin list.
- **Public registration creates citizens only.** Admins create officers (assigned to a ward) and wards. The seed script (or a developer) creates admins. The current website's register form lets anyone choose "Admin" — this must not carry over.

---

## 4. How a report flows to an officer

1. Citizen opens **Report**, picks the **bin** from a list (grouped by ward), takes or uploads a photo, and submits.
2. **Bin check (local YOLO model, no external API):**
   - Model says **not a bin** with enough confidence → popup **"The image is not a bin."** Nothing is saved and no points are given. The citizen can try again.
   - Model says **a bin** with enough confidence → continue.
   - Model is **unsure** (low confidence on every class) → saved as **needs review**. The citizen sees "Your photo is pending review. We'll update you soon." Admin of the zone sees it in Reports.
3. Photo is uploaded to Cloudinary and the fill level is read (empty / half full / full).
4. The alert goes to **the officer of that bin's ward**, automatically.
5. If the ward has no officer yet, the alert goes to the zone admin with a "No officer for this ward" warning.
6. Officer starts the task, uploads a proof photo, and marks it resolved. The citizen is notified and earns the completion points.

---

## 5. Features

Screenshot references are to the website designs in the repo folder `Website/` (`Admin/`, `Citizen/`, `Officer/`).

**Simplicity rule:** no role sees more than **4 main sections**. Each screen has one main action at the top. Plain words only ("Report a bin", not "Submit telemetry"). Status is shown with a color and a word together.

### 5.1 Shared
- **Login** (email + password). **Register** (citizens only): name, email, password (min 6 characters), city.
- After login, each role lands on its home screen.
- **Top bar:** SmartBin logo, user name, role badge, logout. Citizens also see their points.
- **Notifications:** bell icon with unread count. Click shows the list. A popup appears for new alerts (officer), for resolved reports (citizen), and for reports needing review (admin).

### 5.2 Citizen — 3 sections (bottom nav on phone)

1. **Report** (home)
   - Stat row: Total reports, Resolved, Pending.
   - Main card: **Report a bin**
     - Bin picker (search or list grouped by ward, shows fill % per bin).
     - **Take photo** or **Choose file**.
     - Optional note.
     - **Send report** button (+10 points once the photo passes the bin check).
   - Popup if the photo is not a bin: **"The image is not a bin."**
   - Message if unsure: **"Your photo is pending review."**
   - Below: cards of bins ("Tap to report this bin").
2. **My reports**
   - Cards: bin name, ward, date, fill range, status badge (Submitted / Pending review / Assigned / In progress / Resolved / Rejected), proof photo when resolved.
3. **Leaderboard**
   - Top citizens by points, with your own rank highlighted.

Points: +10 when a report passes the bin check, +20 when it is resolved.

### 5.3 Officer — 2 sections

1. **My tasks** (home)
   - Header: ward name, counts (Pending, In progress, Critical).
   - Task cards sorted by priority. Each card: bin name, address, fill bar, status, date.
   - Buttons on the card: **Start task** → **Upload proof & complete**. Proof photo is required.
   - Warning if the proof photo looks full, and a green "Verified" tag if it looks empty.
2. **Ward bins**
   - Cards for every bin in the ward with fill bar and last update. Read-only for officers.

Bell for notifications, as above.

### 5.4 Admin — 4 sections

1. **Dashboard** (home)
   - Zone name at top, with a **zone switcher** (own zone is editable; others show a "View only" badge).
   - Stat cards: Total bins, Critical, Medium, Clean, Open tasks, Officers assigned.
   - **Wards card list:** each ward with its officer, bin count, and status color.
   - **Predictions card:** "Bins likely to fill soon" and a **Run predictions** button.
   - **Export PDF** button.
2. **Reports**
   - One searchable list of all reports and tasks in the zone. Columns (on phone: stacked cards): photo, bin, ward, fill, priority, status, officer.
   - Filter by status with a single dropdown, including **Pending review**. Actions: **Approve as bin** (then it goes to the ward officer), **Reject** (with reason), or **Reassign officer** for that ward.
3. **Wards**
   - List of wards in the zone. Click a ward to see its officer and bins.
   - Inside a ward: **Assign officer** (dropdown of officers, one per ward), **Add bin** (form in a popup: bin ID, name, address, latitude, longitude, type).
   - **Add ward** button at the top.
4. **Live camera**
   - One screen: choose the **target bin** and a **source** (Phone camera / Laptop webcam / Test photo). Start / Stop button.
   - Left: live picture with the bin box and label. Right: current reading (label, confidence, fill %) and a short activity log.
   - Advanced source (IP camera URL) is hidden behind a "More options" link.

Read-only admins see the same sections for another zone, but with buttons disabled and a "View only" note.

### 5.5 Live camera details (admin)
- **Bin box:** the admin draws a box around the bin in the live picture once (saved to the bin). Only that box is classified.
- **Stability rule:** three consecutive "full" readings (about 3–5 seconds apart) before the bin becomes Critical and an alert is created.
- Camera alerts go to the officer of the bin's ward, the same as citizen alerts.
- Non-bin frames are ignored (no alert, no log entry beyond "no bin in view").

### 5.6 Removed from earlier designs (to keep the app simple)
- Separate "Tasks & Officers", "Bins", "Predictions", and "Add bin" tabs. They are now inside Wards and Dashboard.
- Live Road CCTV as a separate page. It's now the single Live camera screen.
- Navigate Optimised Path (skipped).
- Map view. Cards are used everywhere (agreed).
- Gemini / any external AI API (agreed: not used).

---

## 6. Design system (from screenshots)

- **Brand:** "SmartBin" in bold deep green, with a small wire-basket bin icon. Grey outline chip "City Waste Management".
- **Primary:** deep green (about `#166534`) for main buttons and the active section.
- **Dark stat cards:** navy (about `#1e293b`), with colored numbers and a small icon and label.
- **Surfaces:** light grey background (about `#f5f7fa`), white cards with thin borders and soft shadows, 12px radius.
- **Status colors** (always paired with a word): Critical red, High orange, Medium blue, Clean green, Empty grey, Pending review amber.
- **Fill bars:** rounded; red for full, grey for empty.
- **Navigation:** top bar on desktop; bottom nav with icons and labels on phones (max 4 items).
- **Typography:** system sans-serif (Segoe UI on Windows), bold headings, small grey labels.
- **Phone layout:** 16px side margins, no horizontal scrolling, tables become stacked cards.
- **Tokens** (colors, radius, spacing) live in one file, `frontend/src/styles/tokens.css`.

---

## 7. Tech stack (all free, no external AI API)

| Part | Choice | Why |
|---|---|---|
| Website / app | React + Vite, installable PWA | One codebase for all roles; works on phones |
| Styling | Plain CSS with tokens | Matches screenshots without extra cost |
| Charts | Chart.js (only if needed on dashboard) | Free, simple |
| Backend | Python + FastAPI + Uvicorn | Same language as the YOLO code |
| Real-time | FastAPI WebSockets | Live popups and camera readings |
| Database | MongoDB: local (Compass) for dev, Atlas M0 for deployment | Free |
| MongoDB driver | `pymongo` | Official driver |
| Auth | JWT (`pyjwt`) + bcrypt (`passlib[bcrypt]`) | Free and standard |
| Images | Cloudinary free tier | Keeps files out of MongoDB (512 MB limit on M0) |
| Bin check + fill level | **YOLO11 classification** (`yolo11n-cls`) via Ultralytics, 4 classes | Free, runs locally, one model for both jobs |
| Camera input | OpenCV (laptop webcam, phone via IP Webcam) | Free |
| PDF export | ReportLab (Python) | Free |
| Notifications | In-app only (WebSocket + stored `notifications`) | No email service needed |
| Hosting (later) | Render or Hugging Face (backend), Netlify or Vercel (frontend) | Free tiers; check current limits |

Python packages: `ultralytics fastapi uvicorn pymongo python-multipart pyjwt passlib[bcrypt] cloudinary opencv-python reportlab`

---

## 8. Data model (MongoDB)

```
zones          { _id, name, city }                                  // e.g. Zone A / Mumbai
wards          { _id, zoneId, name, number, officerId (one officer, or null) }
users          { _id, name, email, passwordHash, role: citizen|officer|admin,
                 zoneId (admin only), wardId (officer only), points (citizen), createdAt }
bins           { _id, binCode, name, address, zoneId, wardId,
                 type: street|park|other, location: GeoJSON Point,
                 fillLevel: 0-100 (last known), status: clean|medium|critical,
                 roi (box on camera view, optional), lastClassifiedAt }
reports        { _id, binId, wardId, zoneId, reportedBy, imageUrl, notes,
                 binCheck { result: bin|not_bin|unsure, label, confidence, checkedAt },
                 prediction { label, confidence, fillRange },
                 priority, status: submitted|needs_review|assigned|in_progress|resolved|rejected,
                 rejectReason, createdAt }
alerts         { _id, binId, wardId, zoneId, reportId (optional), source: citizen|camera,
                 priority, status: open|in_progress|resolved,
                 officerId (the ward's officer at time of alert),
                 proofImageUrl, proofPrediction, proofUploadedAt, resolvedAt,
                 history: [{ status, byUserId, at, note }] }
detections     { _id, binId, label, confidence, createdAt }        // TTL: 7 days
notifications  { _id, userId, type, message, link, read, createdAt }
```

**Not-a-bin photos** are **not saved** to the database or Cloudinary. Only the reason is returned to the citizen.

**Indexes:** `wards.zoneId`, `bins.wardId`, `bins.location` (2dsphere), `alerts.wardId + status`, `alerts.zoneId + status`, `reports.reportedBy`, `reports.status`, `notifications.userId + read`, `detections.createdAt` (TTL, 7 days), `users.email` (unique).

---

## 9. API outline (FastAPI)

**Auth**
- `POST /auth/register` (citizen only)
- `POST /auth/login`
- `GET /auth/me`

**Structure (admin)**
- `GET /zones`
- `GET /zones/{id}/wards`
- `POST /zones/{id}/wards` (own zone only)
- `PATCH /wards/{id}/officer` (assign or change officer; own zone only)
- `POST /users/officers` (create officer; own zone only)

**Bins**
- `GET /bins?zoneId=&wardId=` (all roles; citizens see all)
- `POST /wards/{id}/bins` (admin, own zone)
- `PATCH /bins/{id}` (admin, own zone)
- `POST /bins/{id}/roi` (admin: save camera box)

**Reports (citizen)**
- `POST /reports` (multipart: photo, binId, notes). Runs the bin check first, then fill-level classification.
- `GET /reports/me`

**Review (admin)**
- `POST /reports/{id}/approve` (own zone: marks as bin, creates alert)
- `POST /reports/{id}/reject` (own zone, with reason)

**Tasks (officer, admin)**
- `GET /alerts?status=` (officer: own ward; admin: zone, read-only outside own zone)
- `POST /alerts/{id}/start` (officer of that ward)
- `POST /alerts/{id}/complete` (officer of that ward, multipart: proof photo)
- `POST /alerts/{id}/reject` (admin, own zone, with reason)
- `POST /alerts/{id}/reassign` (admin, own zone: move to another officer in the same zone)

**Camera (admin, own zone)**
- `POST /camera/frame` (classify a frame)
- `WS /ws/camera/{binId}` (live readings)

**Notifications**
- `GET /notifications/me`
- `POST /notifications/{id}/read`
- `WS /ws/notifications`

**Dashboard and export**
- `GET /dashboard?zoneId=` (stat cards, ward list)
- `POST /predictions/run` (admin, own zone)
- `GET /export/pdf?zoneId=`

---

## 10. Classification, checks, and priority rules

### 10.1 The model has 4 classes

| Model label | Meaning | Used for |
|---|---|---|
| `empty` | Bin, 0–30% full | Fill level, Clean |
| `halffull` | Bin, 31–70% full | Fill level, Medium |
| `full` | Bin, 71–100% full | Fill level, Critical |
| `not_bin` | Anything that is not a bin | Bin check (rejects the photo) |

### 10.2 Bin check (citizen upload)

Using the predicted label and confidence (thresholds stored in `backend/.env`, defaults shown):

- `not_bin` with confidence ≥ **0.60** → **not a bin**: popup "The image is not a bin.", nothing saved, no points.
- Any bin class with confidence ≥ **0.60** → **bin**: continue to fill level and create the report.
- Highest confidence below **0.60** (unsure) → **needs review**: saved, citizen sees "Your photo is pending review", admin is notified.

**Honest limit:** this is a classifier, not a perfect check. Some non-bin photos may be accepted as bins, and some bins may be rejected. Admin review catches the unsure cases, and the test set measures the error rate (Section 16). Report this in the project write-up.

### 10.3 Training data for `not_bin`
- Collect **200–400 non-bin images**: roads, rooms, trees, animals, food, vehicles, random objects. Include some images that look like bins from a distance (chairs, buckets, boxes) to reduce false accepts.
- **Avoid photos of people** in the dataset, for privacy.
- Sources: photos taken by the team, or a free image dataset whose license allows academic use (check the license before using it).
- Split the same 70 / 15 / 15 as the bin classes.

### 10.4 Fill level (model labels → website ranges)

| Model label | Fill range | Bin status |
|---|---|---|
| `empty` | 0–30% | Clean |
| `halffull` | 31–70% | Medium |
| `full` | 71–100% | Critical |

**Alert rule:** `full` with confidence ≥ **0.80**, confirmed by **3 consecutive readings** on camera, or **1 high-confidence citizen report** (≥ 0.80) that an admin has approved (or that passed the bin check automatically).

**Priority (derived):**
- **Critical:** bin is `full`, or the bin has 3+ reports in the last 24 hours.
- **High:** `halffull` with 2+ reports, or a `full` report with confidence below 0.80.
- **Medium:** `halffull` with 1 report.
- **Low:** everything else.

**Predictions:** compare fill levels over the last few detections. Falling → "no overflow expected soon". Rising → estimated time until full.

**Points:** +10 when a report passes the bin check, +20 when resolved.

---

## 11. Step-by-step build plan

Each phase ends with a checkpoint. Mark a phase done when its checkpoint passes.

### Phase 0: Setup (about 1 day)
- [ ] Install Python 3.11, Node.js (LTS), VS Code, Git, MongoDB Compass.
- [ ] Clone the repo, create the Python virtual environment, install the packages in Section 7.
- [ ] Create the folders in Section 13.
- [ ] Create the local database `smartbin` and the collections in Section 8.
- [ ] Create a Cloudinary account. Put keys in `backend/.env` (never committed).
- [ ] Copy the `data/` image folder and the design screenshots into the repo (Section 15).

**Checkpoint:** Compass connects; `import ultralytics, fastapi, pymongo, cloudinary` works.

### Phase 1: Dataset and model (about 1–2 weeks)
- [ ] Count images per bin class; remove duplicates and bad images.
- [ ] Collect 200–400 `not_bin` images (Section 10.3).
- [ ] Take 50–100 photos of your own bin with the demo camera (empty, half, full). Add them to the dataset.
- [ ] Split 70 / 15 / 15 into `dataset/train|val|test/{empty,halffull,full,not_bin}`.
- [ ] Train: `yolo classify train model=yolo11n-cls.pt data=dataset imgsz=224 epochs=50`.
- [ ] Evaluate on the test set: aim for 90%+ on bin classes, and check how many `not_bin` photos are accepted as bins (false accepts). Check `halffull`.
- [ ] Tune the 0.60 bin-check threshold and the 0.80 alert threshold using the test set.
- [ ] Write `ml/predict.py` returning `{label, confidence, fillRange, isBin}`.

**Checkpoint:** correct labels on photos not used in training, including demo-camera photos, and a measured false-accept rate for `not_bin` written down.

### Phase 2: Backend foundation (about 1 week)
- [ ] Project layout: `routers/`, `services/`, `models/`, `core/` (config, DB, auth).
- [ ] Auth: register (citizen only), login, JWT, password hashing.
- [ ] Role, zone, and ward checks as a reusable dependency.
- [ ] Zones, wards, officers: create ward, assign one officer per ward.
- [ ] Seed script: 2 zones, 1 admin per zone, 3 wards per zone, 1 officer per ward, sample bins.

**Checkpoint:** an officer of Ward 21 gets 403 on a Ward 23 alert; an admin of Zone A can read Zone B but gets 403 on writes there.

### Phase 3: Bins and report flow (about 1–2 weeks)
- [ ] Bins API (list grouped by ward, create, edit; admin, own zone).
- [ ] Model service: load `predict.py`, return label, confidence, and the bin-check result.
- [ ] Citizen report endpoint: bin check → (reject, or) Cloudinary upload → fill level → save report; `needs_review` for unsure results.
- [ ] Admin review endpoints (approve, reject).
- [ ] "Not a bin" popup and "pending review" message on the Report screen.
- [ ] Tests with bin and non-bin photos.

**Checkpoint:** a non-bin photo shows "The image is not a bin." and creates no report; a bin photo creates a report with a Cloudinary URL and a stored prediction; an unsure photo is saved as pending review.

### Phase 4: Alerts, proof, notifications, points (about 1–2 weeks)
- [ ] Alert creation routed to the bin's ward officer; fallback to zone admin when no officer.
- [ ] Officer: Start task → Upload proof & complete (with proof classification and warnings).
- [ ] Admin: reject with reason; reassign within zone.
- [ ] `notifications` collection, WebSocket popups, bell with unread count.
- [ ] Points: +10 on passed report, +20 on resolved. Leaderboard endpoint.

**Checkpoint:** citizen report → officer of that ward gets the popup → start → proof → resolved → citizen notified and points updated.

### Phase 5: Live camera (about 1–2 weeks)
- [ ] Sources: laptop webcam (browser), phone via IP Webcam URL (backend fetch), test photo upload.
- [ ] Bin box drawing (saves `roi` per bin).
- [ ] Frame loop every 3–5 s: crop box, classify.
- [ ] Stability rule (3 consecutive full readings).
- [ ] Live panel over WebSocket and activity log.
- [ ] Camera alerts routed to the bin's ward officer.

**Checkpoint:** holding a full-bin photo to the camera creates an alert within about 15 seconds, and the officer's popup appears.

### Phase 6: Frontend (about 2–3 weeks; start after Phase 2)
- [ ] Tokens and shared components: top bar, bottom nav, stat card, status badge, fill bar, bin card, report card, task card, notification bell and popup, popup dialog, stacked table for phones.
- [ ] Login and register.
- [ ] Citizen: Report, My reports, Leaderboard (3 sections).
- [ ] Officer: My tasks, Ward bins (2 sections).
- [ ] Admin: Dashboard, Reports, Wards, Live camera (4 sections), with read-only mode for other zones.
- [ ] PWA: manifest, icons, service worker.
- [ ] Phone layout check on every screen.

**Checkpoint:** each role finishes its main task on desktop and phone, with the look matching the screenshots, and no screen has more than 4 sections.

### Phase 7: Testing (about 1 week)
- [ ] Model: test-set accuracy; accuracy on demo-camera photos; `not_bin` false-accept rate.
- [ ] Bin check: bin, non-bin, and unsure cases through the API.
- [ ] Backend (pytest): auth, zone and ward rules, report upload, classification, alert lifecycle, notifications, points.
- [ ] Frontend: click through each role's flows.
- [ ] End-to-end scenarios (Section 16).
- [ ] Test on a real phone and on the IP Webcam feed.

### Phase 8: Demo preparation (a few days before)
- [ ] Seed realistic zones, wards, bins, past alerts, and points.
- [ ] Fallback: photos of full, half, empty, and non-bin images on the phone.
- [ ] Run backend and frontend locally; have admin and officer views open side by side.
- [ ] Rehearse the demo script (Section 16.1) twice.
- [ ] Write the README (setup and how to run).

### Phase 9: Optional extras (only if time allows)
- [ ] Browser push notifications.
- [ ] Retraining with officer-verified photos (including approved and rejected reviews).
- [ ] Trend charts on the admin dashboard.

### Phase 10: Deployment (optional, about 2–3 days)
- [ ] Atlas M0 database; update connection string.
- [ ] Backend on Render (env vars for all secrets).
- [ ] Frontend on Netlify or Vercel.
- [ ] Test the live site on a phone.
- Note: the live camera works best locally because the camera is on your network.

---

## 12. Privacy notes

- Citizen photos are stored for the city's waste team, and used only for bin reports.
- Not-a-bin photos are not stored.
- Do not upload photos of people. The `not_bin` training data also avoids people.
- CCTV footage: keep only bin crops and detection results; avoid saving full video; get permission before using any real footage.

---

## 13. Project structure

```
smart_bin/
  PLAN.md
  README.md
  .gitignore
  Website/               (design reference screenshots: Admin/, Citizen/, Officer/)
  data/                  (image dataset, NOT in Git)
  dataset/               (train/val/test split, NOT in Git)
  ml/                    (training, predict.py)
  backend/
    app/
      main.py
      core/              (config, db, auth, deps)
      routers/           (auth, zones, wards, bins, reports, alerts, camera, notifications, dashboard, export)
      services/          (model, classify, cloudinary, notifications, pdf, predictions)
    tests/
    .env                 (NOT in Git)
  frontend/
    src/
      styles/tokens.css
      components/
      pages/citizen/ pages/officer/ pages/admin/ pages/auth/
    public/manifest.json
```

---

## 14. Open decisions

Decided:
- Model unsure → save as **needs review** (not blocked).
- No external AI API; the bin check uses the local YOLO model with a `not_bin` class.
- One admin per zone.
- One officer per ward.

Still open (defaults used until you say otherwise):
1. **Bin-check thresholds:** 0.60 for bin / not-bin, 0.80 for alerts. Tune after Phase 1.
2. **`not_bin` image source:** team photos (default) or a free public dataset with an academic-use license.

---

## 15. Working on another laptop and Git notes

- The conversation history stays on the laptop where it happened. Cloning the repo brings the files, not the chat. Start a new Claude Code session on the other laptop and say: "read PLAN.md and continue at the first unchecked item."
- **`PLAN.md` must be committed and pushed** (or copied) before cloning on the other laptop, otherwise it won't be there.
- `Website/` holds the design screenshots. Make sure they are committed, so they come along in the clone.
- `data/` and `dataset/` are not committed (large, and training data). Copy them by USB or cloud drive.
- Trained weights (`*.pt`) are not committed by default. Copy them, or use Git LFS.
- `.env` files are not committed. Recreate them on each laptop.
- `.gitignore` should cover: `data/`, `dataset/`, `uploads/`, `runs/`, `.env`, `node_modules/`, `__pycache__/`, `*.pt`.

---

## 16. Testing scenarios and demo script

### 16.1 Demo script (about 5 minutes)
1. Citizen logs in, opens **Report**, picks a bin, uploads a bin photo, and sees the report appear with +10 points.
2. Citizen uploads a non-bin photo (for example, a chair or a tree) and sees **"The image is not a bin."**
3. Admin opens **Live camera**, picks the bin, starts the phone or laptop feed, and shows the bin detected as full.
4. Officer of that ward gets the popup, taps **Start task**, uploads proof, and taps **Upload proof & complete**.
5. Citizen gets the "Resolved" notification with proof and points.
6. Admin shows the **Dashboard**, and a second zone in read-only mode.

### 16.2 Required test cases
- Officer of Ward 21 cannot see or complete a Ward 23 alert.
- Admin of Zone A cannot write to Zone B, but can view it.
- A ward has exactly one officer; assigning a new one replaces the old one.
- Public registration cannot create an officer or admin.
- A not-a-bin photo is rejected with the message and creates nothing.
- An unsure photo is saved as `needs_review`; admin approve moves it to an alert, admin reject closes it with a reason.
- A low-confidence `full` does not create an alert immediately.
- Three consecutive camera `full` readings do create an alert.
- A proof photo classified as `full` shows the warning.
- Resolved alert resets the bin status to `empty`.
- Notifications persist when the user was offline.

---

## 17. Changelog

- **2026-12-01:** Plan created from website screenshots and project decisions (roles, zones, in-app notifications, proof upload, Cloudinary, IP Webcam, live camera with bin boxes).
- **2026-12-01 (update 2):** Restructured to City → Zone → Ward → Bin. One officer per ward; alerts routed to the bin's ward officer. Added bin check with "The image is not a bin." popup. Kept points and leaderboard. Removed Navigate Optimised Path and map view (cards only). Simplified navigation: citizen 3 sections, officer 2, admin 4, live camera merged into one screen.
- **2026-12-01 (update 3):** Removed the Gemini API. The bin check now uses a 4th YOLO class (`not_bin`) with confidence thresholds, and unsure results go to admin review. Added Handoff section, admin review endpoints, and Git/transfer notes for another laptop.
- **2026-12-01 (update 4):** Design screenshots referenced from the repo `Website/` folder instead of a separate copy.
