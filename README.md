# Consulting Interview Mastery

**Free. Independent. Accessible.**

A self-directed consulting interview preparation platform for students, aspiring consultants and professionals targeting McKinsey, Bain, BCG (MBB) and other strategy consulting roles.

**[Launch the free platform](https://coryjburk.github.io/mbb-playbook_vc/)** | **[Read the User Manual](USER_MANUAL.md)**

Current release: **Build 1.4.1** | Developed and owned by **Cory Burk**

## 1. Purpose and access

Consulting Interview Mastery is designed to make structured, high-quality interview preparation available without a subscription, mandatory registration or paid API key. The core learning materials and practice tools are free to use. Optional AI feedback uses an external service such as ChatGPT or Claude, subject to that provider's access requirements and usage limits.

The platform complements peer practice, career coaching and live mock interviews. Its teaching cases and sample answers are illustrative, not official firm materials. It is independent and is not affiliated with McKinsey, Bain or BCG. Readiness scores are coaching indicators, not validated hiring standards or predictions of interview outcomes.

## 2. Learning modules

| Tab | Content and purpose |
|---|---|
| Overview | Recommended practice, preparation sequence, four-week study plan and partner-round guidance |
| Question Bank | 120 questions across 12 categories and four difficulty levels, with four answer perspectives per question |
| Case Library | 30 consulting cases with client context, exhibits, math, walkthroughs and recommendations |
| Frameworks | 20 consulting frameworks, including guidance on tailoring structures to the problem |
| Case Math | 15 worked quantitative drills, formulas and guidance for narrating calculations |
| Fit & PEI | 20 fit and personal experience interview prompts with story structures and coaching |
| Battlecard | Quick-reference interview concepts, formulas and delivery guidance |
| Red Flags | Common interview mistakes and practical fixes |
| Readiness | Eight competency averages, evidence requirements, dated practice history, trends and progress backup |
| Sources | Consulting and business insights, with RSS headlines where available and direct publisher links |

## 3. Practice and coaching workflow

1. Choose a question or case and attempt your own response before studying the walkthrough.
2. Compare your response with the model answer and coaching notes.
3. Open the practice window and type or use supported browser speech recognition. Review the transcript and save a note if desired.
4. Select **Generate AI coaching prompt**, then **Copy prompt**. Run it in an external AI service of your choice, such as ChatGPT or Claude.
5. Paste the full reply into the Step 2 feedback field and select **Log to readiness dashboard**.
6. Review the readiness dashboard, practice history and recommendations. Revise your answer and repeat.

AI feedback is optional. Users without an AI account can read all learning content, practice independently, save notes and use the model answers or a peer coach. New readiness scores require a valid feedback block. The platform does not call a paid AI API or provide an embedded AI interviewer.

For step-by-step instructions, see the [User Manual](USER_MANUAL.md).

## 4. Readiness and learning intelligence

The dashboard tracks case structuring, business judgment, math accuracy, synthesis, fit / PEI storytelling, executive presence, communication clarity and recommendation strength. The overall observed index is the equally weighted mean of available competency averages. A level is awarded only when its score and evidence requirements are met.

| Level | Minimum index | Minimum practice reps | Coverage and safeguards |
|---|---:|---:|---|
| Emerging | 0 | 3 | 4 of 8 competencies |
| Developing | 45 | 5 | 6 of 8 competencies |
| Interview-Ready | 68 | 10 distinct logged answers | All 8; at least 2 qualifying observations each |
| MBB-Caliber | 85 | 20 distinct logged answers | All 8; at least 3 qualifying observations each; each competency average at least 75 |

Before any scores are logged, the dashboard displays **Not yet assessed**. If scores exist but no tier qualifies, it displays **Insufficient evidence**. Legacy observations remain in averages; older reps without duplicate-check identifiers are conservatively excluded from the two highest tiers' minimum evidence counts.

Recommendations prioritize unassessed competencies and lower observed averages, favoring less-practiced prompts within a curated mapping. Trends compare the latest three observations with the preceding three and require six observations. Dated session history records the prompt, date and scores for newly logged feedback; older sessions without metadata cannot be reconstructed.

The parser requires one complete `[READINESS SCORES]` block with all eight labels, each appearing once, and integer scores from 0 to 100 or `NA`. At least one numeric score is required. Identical normalized question-and-answer submissions are rejected. This is a local duplicate check, not authentication or proof of independent assessment.

## 5. Privacy and portability

- Notes, readiness history and session metadata are stored locally in the user's browser. No application account or central student database is required.
- Voice input uses browser speech recognition, which may process audio through the browser provider. The app does not provide audio recording playback. The hesitation estimate counts explicit sounds such as um, uh and erm; it is not a fluency assessment.
- Users who copy prompts into an external AI service are sharing their responses with that service. Avoid confidential employer, client or personal information. External services have their own privacy policies.
- **Readiness > Export progress (JSON)** creates a private backup of scores, dated sessions, duplicate-check identifiers and saved notes. **Import progress (JSON)** validates and replaces current progress after confirmation; it does not merge backups.
- The current backup schema is version 2 and accepts versions 1 and 2. The maximum backup size is 10 MB. Legacy storage and format identifiers are intentionally retained to preserve existing progress across releases.
- Browser storage is not a permanent backup. Clearing site data, changing browsers or devices, or using private browsing can remove or isolate progress.
- **Download** saves the HTML learning application, not a progress backup. **Print / Save PDF** prepares the educational content independently of active question filters and expands case walkthroughs. Review the browser print preview before saving; pagination varies by browser and settings.

## 6. Technical architecture

The application is a static, single-file HTML application with inline CSS, vanilla JavaScript and seven educational content arrays. No bundler, application server, database or paid API is required. GitHub Pages hosts the application; a GitHub Actions workflow refreshes the RSS data file. Free hosting is subject to provider limits and policies.

### Design system

| Color | Hex | Role |
|---|---|---|
| Charcoal | `#222222` | Header, primary text and dark panels |
| Deep maroon | `#722F37` | Primary actions and emphasis |
| Dark burgundy | `#50232A` | Active and hover states |
| Graphite gray | `#62666D` | Secondary text |
| Silver gray | `#E2E3E5` | Borders and dividers |
| Soft stone | `#F5F5F4` | Page background |
| White | `#FFFFFF` | Reading surfaces and cards |
| Muted champagne | `#A68B5B` | Restrained decorative accents |

Typography: Source Serif 4 for headings and Source Sans 3 for body text, with local font fallbacks. The application includes responsive layouts, keyboard navigation, labeled form controls and practice-dialog focus management. Formal accessibility compliance has not been independently certified.

### Repository layout

```text
mbb-playbook_vc/
  index.html                       # Application
  feeds.json                       # Generated RSS data
  README.md                        # Product and technical documentation
  USER_MANUAL.md                   # End-user instructions
  scripts/
    build_feeds.py                 # RSS processing
  .github/
    workflows/
      update-feeds.yml             # Scheduled and manual feed refresh
```

The application and `feeds.json` must be in the same directory. Documentation files do not affect the application runtime.

## 7. Deployment and updates

For the existing repository, upload a replacement `index.html` to the root of the `main` branch. Preserve `feeds.json`, `scripts/` and `.github/workflows/` unless intentionally updating the feed infrastructure. Documentation updates can be committed independently.

For a new public repository, upload the application and feed files using the structure above. In **Settings > Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save. Confirm the Pages deployment in **Actions** before opening the published URL.

For a rollback, revert the specific application commit or restore the previous version of `index.html`. Do not blindly revert the newest commit: automated feed updates may have occurred since the application release. Keep a private progress backup before testing older builds; older releases may not support the latest backup schema.

## 8. Live insights feed

The **Update feeds** workflow is scheduled daily at 11:00 UTC and supports manual execution from **Actions > Update feeds > Run workflow**. It installs the Python `feedparser` dependency, runs `scripts/build_feeds.py` and commits `feeds.json` if changed. The workflow requests `contents: write` permission. Repository or organization policies must permit that write.

The application fetches `./feeds.json` on load. If data is unavailable or an individual source has no working feed, the Sources tab falls back to publisher links. Check the displayed refresh timestamp and workflow status when troubleshooting. Third-party feed availability and publication access may vary.

## 9. Local development and release checks

From the repository root, start a local static server:

```bash
python -m http.server 8000
```

Use `python3` instead if required by your installation. Open `http://localhost:8000/` in a modern browser. Stop the server with Ctrl+C. A local server is recommended because opening an HTML file directly may restrict RSS requests, browser storage and microphone features.

Before publishing an application change, verify:

- [ ] All ten modules render and question filters work.
- [ ] All 120 questions, 30 cases and 20 frameworks are present; case calculations remain accurate.
- [ ] Practice dialogs open and close, keyboard focus returns, and text practice works.
- [ ] Supported voice input works with microphone permission; typing remains available.
- [ ] Valid feedback logs once; invalid or duplicate feedback does not change scores.
- [ ] Readiness evidence gates, history, trends and recommendations behave as expected.
- [ ] Existing notes and scores survive refresh; JSON export and replacement import work with test data.
- [ ] Print preview includes the full learning library, regardless of active filters, and excludes private practice details.
- [ ] Mobile layouts and keyboard navigation remain usable.
- [ ] Live feed refresh and link-only fallback work; the footer shows the intended release.

Use disposable test progress for destructive operations such as import and reset. Report observed test results separately from planned checks.

## 10. Support and contributions

For defects, content corrections or feature suggestions, open an issue in the [GitHub repository](https://github.com/coryjburk/mbb-playbook_vc/issues). Include the build version, browser, steps to reproduce and expected behavior. Do not attach private notes or progress backups to a public issue.

---

**Developed and owned by Cory Burk.**

© 2026 Cory Burk. All rights reserved.

Free access to the platform does not by itself grant permission to redistribute or relicense its content. Third-party names and linked materials remain the property of their respective owners.
