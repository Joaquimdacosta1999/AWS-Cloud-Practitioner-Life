# ⚙️ Everyday Study & GitHub CLI Workflow

This repository uses an issue-driven, trunk-based **Git & GitHub CLI (`gh`)** workflow. Every AWS Cloud Practitioner (CLF-C02) study topic follows a structured 3-stage engineering lifecycle—from issue creation and incremental commits to self-code review and branch merges.

---

## 🔄 Workflow Architecture

```mermaid
flowchart LR
    S1[🟢 Stage 1: Start Lesson] -->|Create Issue & Branch| S2[🔵 Stage 2: Incremental Commits]
    S2 -->|Push 4 Modular Parts| S3[🟠 Stage 3: PR, Self-Review & Merge]
    S3 -->|Sync Main| Done[✅ Clean History & Updated Tracker]
```

---

## 🟢 Stage 1: Start the Lesson (Once Before Studying)

Sync `main`, open a tracked GitHub Issue linked to the Project Board, and check out an isolated feature branch:

```bash
cd ~/AWS-Cloud-Practitioner-Life && \
git checkout main && git pull origin main && \
gh project item-add 13 --owner "@me" --url "\$(gh issue create --repo Joaquimdacosta1999/AWS-Cloud-Practitioner-Life --title "Study: [Topic Name]" --body "## Tasks
- [ ] Topic README
- [ ] Deep-Dive Notes & Diagrams
- [ ] Condensed Summary
- [ ] 20 Practice Exercises")" && \
gh issue list && \
git checkout -b study/topic-slug && code .
```

---

## 🔵 Stage 2: Work & Commit Incrementally

Commit each modular deliverable separately as you complete it (replace `#ISSUE_ID` with the active issue number):

```bash
# 1. Topic Overview README
git add . && git commit -m "Docs: add topic README and objectives (#ISSUE_ID)" && git push -u origin HEAD

# 2. Deep-Dive Lesson Notes & Mermaid Diagrams
git add . && git commit -m "Docs: add deep-dive lesson notes and Mermaid diagram (#ISSUE_ID)" && git push -u origin HEAD

# 3. Condensed Rapid-Revision Summary
git add . && git commit -m "Docs: add condensed summary sheet (#ISSUE_ID)" && git push -u origin HEAD

# 4. 20 Scenario-Based Practice Exercises
git add . && git commit -m "Docs: add 20 practice exercises with hidden answers (#ISSUE_ID)" && git push -u origin HEAD
```

---

## 🟠 Stage 3: Finish, Self-Review & Merge

### Step 1: Open Pull Request Linked to the Issue
```bash
gh pr create --title "Study: [Topic Name]" --body "Adds README, Deep-Dive Notes, Condensed Summary, and 20 Practice Exercises for [Topic Name]. Closes #ISSUE_ID"
```

### Step 2: Inspect Diff & Submit Self-Review
```bash
gh pr diff && \
gh pr review --comment --body "## Self-Review Checklist
- [x] Verified Mermaid diagrams and node labels
- [x] Checked all relative Markdown links and folder paths
- [x] Confirmed CLF-C02 exam accuracy and takeaways"
```

### Step 3: Merge to `main` & Clean Up Branch
```bash
gh pr merge --merge --delete-branch && \
git checkout main && git pull origin main
```

---

* 🏠 [Repository Home](./README.md) • 📖 [AWS Service Bible Wiki](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki) • 📚 [Workflow Playbooks](./docs/README.md)
