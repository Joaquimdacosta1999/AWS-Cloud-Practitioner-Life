# ☁️ AWS CLF-C02 Daily GitHub & Study Roadmap

> **Goal:** Turn every study session into a structured software engineering workflow (**Plan Issue → Branch → Code → Self-Review → Squash Merge → Release**) so both your knowledge and your GitHub contribution graph (**Commits, Issues, Pull Requests, Code Reviews**) grow consistently every day.

---

## 🌙 Phase 1: Night Before (5 Minutes — Prepare Tomorrow's Issue)

Never start a study session with an empty terminal. Before closing your laptop each night, create tomorrow's Issue and add it to your **AWS CLF-C02 Study Tracker** board (`Project #13`).

### 1. Create Tomorrow's Study Issue + Add to Project Board

Copy this template, swap in tomorrow's Module/Topic title, and run it in your terminal:

```bash
gh project item-add 13 --owner "@me" --url "$(gh issue create --repo Joaquimdacosta1999/AWS-Cloud-Practitioner-Life --title "Study: Module [X] - [Topic Name]" --body "## 🎯 Goal
Complete study notes, architecture diagrams, and active recall exercises for **[Topic Name]**.

## ✅ Tasks
- [ ] Create topic folder and \`README.md\` with lesson objectives
- [ ] Write \`01-Deep-Dive-Notes.md\` with real-world scenarios & Mermaid diagrams
- [ ] Create \`02-Condensed-Summary.md\` (2-page rapid revision sheet)
- [ ] Build \`03-Practice-Exercises.md\` (20 CLF-C02 questions with hidden answers)
- [ ] Update \`PROGRESS.md\` and main \`README.md\`")"
```

### 2. Issue Title Naming Conventions (Keep Your Board Scannable)

* `Study: Module 2 - Amazon EC2 Basics` *(New lesson package)*
* `Refactor: Fix folder names in Module 1` *(Cleanup / renaming)*
* `Docs: Update README and PROGRESS.md` *(Portfolio & progress updates)*
* `Lab: Deploy static site on Amazon S3` *(Hands-on AWS lab)*

---

## ☀️ Phase 2: Start of Study Session (2 Minutes — Terminal Setup)

When you sit down to study, go straight from your Issue list into a dedicated Git branch.

### Step 1: Check Your Open Issues & Grab the Issue Number

```bash
gh issue list
```

*(Note the `#number` at the start of today's task, e.g., `#4`.)*

### Step 2: Make Sure `main` Is Clean & Up to Date

```bash
git checkout main && git pull origin main
```

### Step 3: Create Today's Feature Branch & Open VS Code

Use a clean, lowercase branch name with hyphens (never spaces or colons):

```bash
git checkout -b study/module-2-ec2-basics && code .
```

*(Use `fix/...` for bug/typo fixes, `docs/...` for README updates, or `lab/...` for hands-on AWS builds.)*

---

## 💻 Phase 3: Deep Work (Write Notes, Diagrams & Exercises)

Inside VS Code, build your 4-part study package for the topic:

1. **`README.md`**: Topic overview, exam weight, and lesson checklist.
2. **`01-Deep-Dive-Notes.md`**: Core concepts, real-world analogies, Mermaid diagrams, and CLF-C02 exam traps.
3. **`02-Condensed-Summary.md`**: Quick-reference tables and 30-second exam takeaways.
4. **`03-Practice-Exercises.md`**: 20 scenario-based questions with `<details>` hidden answers.

---

## 🚀 Phase 4: End of Session (5 Minutes — PR, Self-Review & Merge)

This phase boosts your **Pull Requests**, **Code Reviews**, and **Issues** stats while automatically updating your GitHub Project board.

### Step 1: Stage, Commit & Push Your Branch

*(Keep to 1–2 clean commits per branch so your PR-to-commit ratio stays high.)*

```bash
git add . && git commit -m "Docs: add Module 2 EC2 study package" && git push -u origin HEAD
```

### Step 2: Open a Pull Request Linked to Today's Issue

Always include `Closes #<ISSUE_NUMBER>` in the `--body` so GitHub automatically closes the Issue and moves its Project card to **Done** upon merge:

```bash
gh pr create --title "Study: Module 2 - Amazon EC2 Basics" --body "Adds README, Deep-Dive Lesson Notes, Condensed Summary, and 20 Practice Exercises. Closes #4"
```

### Step 3: Leave a Self-Review Comment (Increases `Code Review` %)

GitHub counts PR review comments toward your **Code Review** graph axis:

```bash
gh pr review --comment --body "Self-review complete: verified Mermaid diagram syntax, relative links, and CLF-C02 exam takeaways."
```

### Step 4: Squash Merge, Clean Up Branch & Sync `main`

```bash
gh pr merge --squash --delete-branch && git checkout main && git pull origin main
```

---

## 🏷️ Phase 5: Weekly or Milestone Release (Optional — Ship a Version Tag)

Whenever you finish a full topic cluster or module, publish a dated release (`vYYYY.MM.DD`) to highlight the milestone on your repo's front page:

```bash
gh release create v2027.01.01 "PROGRESS.md" --title "Day 5 (2027-01-01) — [Topic Title]" --notes "## What I studied today
[Module & Topic summary]

## What I added
- Topic README, Deep-Dive Notes, Condensed Summary, and 20 Practice Questions

## Key takeaways
- [Takeaway 1]
- [Takeaway 2]

## Workflow
- Shipped via branch and pull request (#[PR_NUMBER]), closing issue #[ISSUE_NUMBER]."
```

---

## ⚡ Quick Notion Daily Checklist (Copy Into Each Daily Entry)

* **Start:** Run `gh issue list` → grab today's `#number`
* **Branch:** Run `git checkout main && git pull && git checkout -b study/<topic-slug>`
* **Build:** Complete `README.md`, `01-Deep-Dive-Notes.md`, `02-Condensed-Summary.md`, `03-Practice-Exercises.md`
* **Push & PR:** Commit + `gh pr create` with `Closes #<number>`
* **Review & Merge:** Run `gh pr review --comment` → `gh pr merge --squash --delete-branch`
* **Prep Tomorrow:** Create tomorrow's Issue and add to Project `#13`

---

* 🏠 [Repository Home](../README.md) • 📖 [AWS Service Bible Wiki](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki)
