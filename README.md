# CySA+ CS0-004 Practice App

A free, single-file practice app for the CompTIA CySA+ **CS0-004 (V4)** exam. Everything runs locally in your browser, works offline, and is designed for both desktop and iPhone.

- **Live app:** https://bgw1n.github.io/cysa4-practice/
- **Current version:** `v2.0.8` (version and build date appear at the bottom of the home screen)

---

## What's Inside

- **1,000 original questions** across all four CS0-004 domains, including **92 PBQs**, **106 multi-select**, and **498 hard** questions:
  - Domain 1 — Security Operations: **391**
  - Domain 2 — Vulnerability Management: **259**
  - Domain 3 — Incident Response and Management: **223**
  - Domain 4 — Reporting and Communication: **127**
- **Six answer choices (A–F):** All 908 multiple-choice questions (802 single-answer, 106 multi-select) use six options to match current exam reports.
- **Hard log interpretation:** 164 hard questions (`Q0837`–`Q1000`) focused on reading and correlating raw logs across web/WAF, Windows/Sysmon, Linux, firewall, proxy, DNS, cloud audit, identity, and email.
- **Question families:** Variant questions test the same concept from different angles. Proctored exams never serve two questions from the same family.
- **Full explanations:** Every question explains why the correct answer is right, why each wrong option is wrong, and includes an exam tip.

---

## Practice Modes

| Mode | What It Does |
|---|---|
| **Study Dashboard** | Tracks rolling readiness vs. 750, study streak, score trend, 8-week activity heatmap, domain mastery, objective strengths/weaknesses with one-tap drills, and backup status |
| **Full Proctored Simulation** | PBQs first, up to 85 questions, 165-minute timer, no feedback until submission |
| **Domain / Module Study** | Choose domains, modules, and question count with an optional timer and immediate explanations |
| **PBQ Practice Lab** | Performance-based questions only (filter by All or D1–D4): matching, ordering steps, suspicious log lines, CVSS, and firewall rules |
| **Weak Areas** | Retests missed questions and their variants (variants can be toggled off) |
| **Log Reading Lab** | 60 real-log drills (30 Triage + 30 Deep Analysis A–F) plus a shortcut to the 164 hard log exam questions |
| **Tool Drill** | 59 security tools with study cards, output identification, tie-breakers, and a Tool Matrix view |
| **Scenario Drill** | 30 multi-step scenarios (130 decision points) with an end-of-scenario debrief |

---

## Study Dashboard (v2.0.8)

Open the **Study Dashboard** from the compact **Study readiness** strip at the top of the home screen, the **Study Dashboard** tile beside the practice labs, or **Dashboard** in the mobile menu.

- **Readiness & Study Habits:** Rolling readiness (last 5 sessions vs. 750 pass target), study streak, active days in the last 30 days, bank coverage, total sessions, total study time, average pace (vs. ~116s exam budget), average session length, and peak study window.
- **Score Trend:** Inline SVG chart of recent scaled scores against a dashed 750 pass line (appears after 2+ sessions).
- **Activity Heatmap:** 8-week daily calendar showing question volume per day.
- **Domain Mastery:** Accuracy, attempts, and official CS0-004 exam weights (34% / 26% / 24% / 16%) with your weakest domain highlighted.
- **Strengths & Weaknesses:** Filter objectives by All or D1–D4, with a one-tap **Drill** button on each weak objective that launches missed questions first.
- **Formats & Practice Labs:** Progress and accuracy across Single-Choice (A–F), Multi-Select, PBQs, Hard Log Bank (`Q0837`–`Q1000`), Log Reading Lab, Tool Drill, and Scenario Drill.
- **Backup Reminder:** Displays time since your last JSON backup with a 1-click **Export JSON** button. **My weak spots** remains its own separate view on the home screen.

---

## Log Reading Lab (v2.0.7)

Built into the same offline HTML file with **60 drills** adapted from [LogTriage](https://logtriage.app) ([LogTriage Security Log Samples](https://github.com/logtriage-cyber/security-log-samples), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Excerpts were selected, trimmed, and given parsed views; all questions and explanations are original. Filter by **Endpoint**, **Web/WAF**, **Network**, **Cloud/K8s**, or **Identity/EDR**.

- **Benign vs. Malicious Triage (30):** Classify the activity and pick the right reasoning from four options.
- **Deep Analysis A–F (30):** Analyze noisy log excerpts and pick the best analyst conclusion or response from six options.
- **Hard Log Exam Bank (164):** One-click launcher for `Q0837`–`Q1000` in the main bank.
- **Raw / Parsed Toggle & Line Highlights:** Switch between raw logs and parsed fields, then review highlighted telltale lines and full right/wrong explanations after answering.
- **Table & Monospace Formatting:** Pipe/aligned tables render in horizontally scrollable HTML tables; CLI output and logs render in monospace blocks.

Log Reading Lab drills are tracked separately from the 1,000-question main bank, and missed drills can be retried anytime.

---

## Scoring

- Single-answer questions are worth 1 point; multi-select questions are worth 1 point (all-or-nothing).
- PBQs award partial credit per task.
- Scores scale from **100–900**, with **750** as the passing target (an estimate, not CompTIA's proprietary scoring).

---

## Your Data & Backups

- All progress (exam history, missed questions, reports, study plan, notes, Tool Drill, Scenario Drill, and Log Reading Lab) is stored locally in your browser's `localStorage`. Nothing is sent to any server.
- Updating `index.html` preserves your progress as long as you use the same URL and browser (Safari and Chrome store data separately).
- Use **Export JSON** to back up or transfer your progress (now includes Log Reading Lab) and **Import JSON** to restore it. Older backups without Log Reading Lab still import cleanly.
- **Reset history** clears exam history only; your study plan, notes, and lab progress stay intact.

---

## Updating the Site

The entire app lives in `index.html`. Upload the new `index.html` to this repository to replace the old one — GitHub Pages redeploys automatically, and the updated version number appears on the home screen.

---

## Disclaimer

This is an independent study tool and is not affiliated with or endorsed by CompTIA. All questions are original and written for this project; none are copied from CompTIA or commercial exams. Log excerpts in the Log Reading Lab are adapted from LogTriage under CC BY 4.0. CompTIA and CySA+ are trademarks of CompTIA, Inc.
