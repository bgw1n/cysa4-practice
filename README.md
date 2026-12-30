CySA+ CS0-004 Practice App

A free, single-file practice app for the CompTIA CySA+ CS0-004 (V4) exam. Everything runs in your browser, works offline, and is built to be easy to use on an iPhone.

Live app: https://bgw1n.github.io/cysa4-practice/

Current version: v2.0.7. The version and build date appear at the bottom of the home screen.

What's inside

1,000 original questions covering all four exam domains, including 92 performance-based questions (PBQs), 106 multi-select questions, and 498 hard questions

Domain 1, Security Operations: 391
Domain 2, Vulnerability Management: 259
Domain 3, Incident Response and Management: 223
Domain 4, Reporting and Communication: 127

Six answer choices (A–F): all 908 multiple-choice questions (802 single-answer and 106 multi-select) now offer six options, matching reports that the real exam often uses six choices.

Hard log interpretation: 164 hard questions (Q0837–Q1000) ask you to read and correlate raw logs, such as web and WAF, Windows and Sysmon, Linux, firewall, proxy, DNS, cloud audit, identity, and email records.

Question families: many questions have variants that test the same idea from a different angle. A proctored exam never serves two questions from the same family.

Full explanations: every question says why the correct answer is right and why each wrong option is wrong, with an exam tip.

Modes

Mode What it does

Full Proctored Simulation	PBQs first, up to 85 questions, 165-minute timer, no feedback until you submit

Domain / Module Study	Pick the domains, modules, and question count; optional timer; explanations right after each answer

PBQ Practice Lab	Performance-based questions only, with a filter for All, D1, D2, D3, or D4. Tasks include matching, ordering steps, picking suspicious log lines, CVSS, and firewall rules

Weak Areas	Retests questions you missed, plus their variants (you can turn the variants off)

Tool Drill	59 security tools, each with a card covering what it's for, what it reads, how it works, its IR phase, its output, clue words, and look-alikes. Includes "which tool made this output," tie-breakers, and a Tool Matrix view

Log Reading Lab	60 drills using LogTriage security log samples: 30 Benign vs. Malicious Triage and 30 Deep Analysis A–F, plus a shortcut to the 164 hard log questions

Scenario Drill	30 multi-step scenarios (130 decision points) that walk through how you'd actually handle a problem, with a debrief at the end
Log Reading Lab

Version v2.0.7 adds the Log Reading Lab inside the same offline HTML file, accessible from the home screen and the mobile menu. It contains 60 drills built from security log samples by LogTriage, from LogTriage Security Log Samples, licensed under CC BY 4.0. The excerpts were selected, trimmed, and in some cases condensed, and parsed views were added. All drill questions and explanations are original. Drills can be filtered by Endpoint, Web/WAF, Network, Cloud/K8s, and Identity/EDR.

Benign vs. Malicious Triage (30) — classify the activity, then choose the reason from four options.
Deep Analysis A–F (30) — analyze noisy excerpts and choose the best analyst conclusion or response from six options.
Hard Log Exam Bank (164) — opens a Study session with Q0837–Q1000 from the main question bank.
Raw / Parsed toggle — switch between the raw log and parsed fields for supported drills. The numbered log viewer scrolls within its own box on small screens.

Line highlights and explanations — after answering, the app highlights the telltale lines and explains why the correct answer is right and why each wrong option is wrong.

Progress and missed drills are saved in browser local storage, and missed drills can be retried.

The Log Reading Lab drills are separate from the 1,000-question main exam bank.

Table and monospace formatting: questions containing tables now render aligned HTML tables inside horizontally scrollable containers. Command-line output, such as Nmap scans, and log excerpts render in monospace blocks.

Scoring
Single-answer questions are worth 1 point. Multi-select questions are worth 1 point and are all-or-nothing.
PBQs give partial credit for each task.

Scores are scaled to 100–900, and 750 is passing. This is an estimate, not CompTIA's actual scoring.

Your data

Exam history, missed questions, reports, your study plan, notes, and tool, scenario, and Log Reading Lab progress are saved in your browser's local storage on your device. Nothing is sent anywhere.

Updating the app keeps your data, as long as you open it at the same web address in the same browser. Safari and Chrome keep separate copies.

Use Export JSON to back up your data or move it to another device, and Import JSON to restore it.

Reset history clears your exam history only. Your plan, notes, and tool and scenario data are kept.
Updating the site

The whole app is the single file index.html. To publish a new build, upload the new index.html to this repo, replacing the old one. GitHub Pages redeploys it, and the new version number appears on the home screen.

Disclaimer
This is an independent study tool. It is not affiliated with or endorsed by CompTIA. All questions are original and were written for this project. No questions were copied from CompTIA or any commercial practice exam. Log excerpts used in the Log Reading Lab are adapted from LogTriage as credited above. CompTIA and CySA+ are trademarks of CompTIA, Inc.
