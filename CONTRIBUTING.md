# Contributing & Study Workflow

This guide documents how notes, projects, and updates are organized in **AWS Cloud Practitioner Life**.

## Folder Structure Rules
- **Module folders:** Match the AWS Skill Builder module title (e.g. `Module 1 - Introduction to the Cloud`) and include a `README.md` summary page plus an `images/` folder.
- **Topic folders:** Live inside each module folder, each with its own `README.md` cover/summary page and individual lesson `.md` files.
- **Projects:** Hands-on AWS Free Tier labs go in `projects/`, one folder per project.
- **Docs:** General study guides and exam references go in `docs/`.

## Writing & Linking Rules
- Write notes in your own words — avoid raw copy-pasted transcripts.
- Store screenshots and diagrams in the module's `images/` folder using clean, lowercase filenames (e.g. `client-server-model.png`).
- Wrap relative Markdown paths that contain spaces in angle brackets, e.g. `[Module 1](<Module 1 - Introduction to the Cloud/README.md>)`.
- Never commit AWS access keys, passwords, account secrets, or personal billing documents.

## Commit & Push Workflow
Commit and push after every meaningful step:

```bash
git add .
git commit -m "Short description of what you added"
git push