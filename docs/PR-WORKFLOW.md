# 🔀 Daily Pull Request & Code Review Playbook (`PR-WORKFLOW.md`)

> **Purpose:** A fast, repeatable daily playbook to keep your **Pull Requests** and **Code Review** percentages climbing steadily on your GitHub Activity Overview graph—turning every AWS CLF-C02 study session into clean, single-purpose PRs.

---

## 📊 Why This Playbook Increases Your PR & Review Stats

GitHub's Activity Overview chart calculates percentages by comparing **Commits**, **Issues**, **Pull Requests**, and **Code Reviews** against each other:
* **Small, focused PRs (1–2 commits per PR):** Keeps your PR-to-commit ratio high instead of burying 15 commits inside one PR.
* **Mandatory self-review (`gh pr review --comment`):** Logs real code review activity before every merge.
* **Squash merges (`--squash`):** Condenses branch work into a single clean commit on `main`.
* **Issue linking (`Closes #<number>`):** Automatically closes your Project `#13` board card when merged.

---

## ⚡ The 4-Step Daily PR Loop (Run Every Session)

### Step 1: Check Your Issue & Create a Dedicated Branch
Grab today's Issue number (`gh issue list`), ensure `main` is updated, and branch out using a clean prefix (`study/`, `fix/`, `docs/`, or `lab/`):

```bash
gh issue list
git checkout main && git pull origin main
git checkout -b study/<topic-slug>
```

---

### Step 2: Commit & Push Your Work (Keep to 1–2 Commits)
Stage your changes, write a clear conventional commit message, and push your branch to GitHub:

```bash
git add . && git commit -m "Docs: add <topic-name> study package" && git push -u origin HEAD
```

---

### Step 3: Open a Pull Request Linked to Today's Issue
Always include `Closes #<ISSUE_NUMBER>` in the `--body` so GitHub links the PR to your Issue and moves your Project board card to **Done** upon merge:

```bash
gh pr create --title "<Type>: <Clear Summary of Work>" --body "## Summary
- Added study notes, diagrams, and exercises for <Topic Name>
- Verified Markdown formatting and relative links

Closes #<ISSUE_NUMBER>"
```

**PR Title Prefixes:**
* `Study:` New AWS topic notes, summaries, and quizzes
* `Docs:` Updates to `README.md`, `PROGRESS.md`, or workflow guides
* `Refactor:` Renaming folders, fixing broken links, or restructuring files
* `Lab:` Hands-on AWS console/CLI lab documentation and screenshots

---

### Step 4: Self-Review, Squash Merge & Sync `main`
Log your self-review comment first (this boosts your **Code Review** axis), then squash-merge and delete the temporary branch:

```bash
gh pr review --comment --body "Self-review complete: verified Mermaid diagrams, relative links, and CLF-C02 exam accuracy." && gh pr merge --squash --delete-branch && git checkout main && git pull origin main
```

---

## 💡 Pro Tips to Maximize Pull Request Volume Naturally

1. **Split Distinct Tasks into Separate PRs:**
   * **PR #1:** Core lesson notes & Mermaid diagrams (`study/ec2-notes`)
   * **PR #2:** 20 practice exercises & `PROGRESS.md` update (`study/ec2-exercises`)
2. **Never Push Directly to `main`:** Even a 1-line typo fix in `README.md` goes through a `fix/readme-typo` branch → PR → self-review → squash merge.
3. **Review Specific Lines on GitHub Web (Optional Bonus):** Open the PR link printed by `gh pr create`, click **Files changed**, leave an inline note on a diagram or exam trap, and submit your review before running `gh pr merge`.

---

## ✅ 30-Second Daily PR Checklist

- [ ] Grabbed `#number` from `gh issue list`
- [ ] Created branch from updated `main` (`git checkout -b ...`)
- [ ] Committed & pushed (`1–2` clean commits)
- [ ] Opened PR with `Closes #<number>` (`gh pr create`)
- [ ] Logged self-review (`gh pr review --comment`)
- [ ] Squash-merged & pulled `main` (`gh pr merge --squash --delete-branch`)

---

* 🏠 [Repository Home](../README.md) • 📖 [AWS Service Bible Wiki](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki)
