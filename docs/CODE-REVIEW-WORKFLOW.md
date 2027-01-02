# 🔍 Daily Code Review & Self-Review Playbook (`CODE-REVIEW-WORKFLOW.md`)

> **Purpose:** A repeatable self-review checklist and CLI workflow to ensure every Pull Request is inspected for accuracy, formatting, and working links—steadily increasing your **Code Review** percentage on GitHub.

---

## 📊 How Solo Code Review Works on GitHub

* **Use `--comment` (not `--approve`):** GitHub blocks approving your own Pull Request, so submitting a structured review comment is the official way to log review activity on solo repositories.
* **Inspect before merging (`gh pr diff`):** Reviewing your diff before merging catches broken relative links, Mermaid syntax errors, and spelling typos before they reach `main`.
* **Add line-by-line web comments on complex PRs:** Leaving inline notes on specific diagrams or exam traps in the **Files changed** tab creates detailed, recruiter-visible review history.

---

## ⚡ The 3-Step Self-Review Workflow (Run Before Every Merge)

### Step 1: Inspect Your Pull Request Diff Locally
After running `gh pr create`, review every line you changed before submitting your sign-off:

```bash
gh pr diff
```

---

### Step 2: Submit a Structured Self-Review Comment
Run `gh pr review --comment` with a clear verification summary tailored to what you changed:

```bash
gh pr review --comment --body "## Self-Review Checklist
- [x] Verified Mermaid diagram syntax and node labels render cleanly
- [x] Checked all relative Markdown links and folder paths
- [x] Confirmed CLF-C02 exam definitions and takeaways are accurate
- [x] Verified \`Closes #<ISSUE_NUMBER>\` is linked in the PR description"
```

---

### Step 3: Optional Line-by-Line Review on GitHub Web
For major study modules or architecture diagrams:
1. Open the Pull Request URL printed by `gh pr create`.
2. Click the **Files changed** tab.
3. Hover over a line (such as a Mermaid flowchart or key exam rule), click the blue **`+`** icon, and add a brief verification note.
4. Click **Finish your review** (top right) → select **Comment** → click **Submit review**.

---

## 🛡️ AWS Study Repo Quality Gate (What to Check Every Time)

| Check Area | What to Verify Before Merging |
| :--- | :--- |
| **Folder & File Paths** | No spaces typos, hidden Unicode characters, or mismatched link targets |
| **Mermaid Diagrams** | Valid `flowchart` / `graph` syntax with quoted labels containing special characters |
| **CLF-C02 Accuracy** | Clear distinction between AWS vs. Customer responsibilities, Region/AZ rules, and service roles |
| **Issue & Board Sync** | PR description includes `Closes #<number>` so Project `#13` auto-moves the card to **Done** |
| **Clean History** | Merged with `gh pr merge --squash --delete-branch` |

---

* 🏠 [Repository Home](../README.md) • 📖 [AWS Service Bible Wiki](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki)
