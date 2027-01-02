# Contributing & Study Workflow

This guide documents how notes, projects, and updates are organized in **AWS Cloud Practitioner Life**.

## Folder Structure Rules
- **Module folders:** Numbered by course module (e.g. `Module 1/`) and include a `README.md` dashboard plus an `images/` folder.
- **Topic folders:** Live inside each module folder, each with a 4-part study package: `README.md`, deep-dive lesson notes, `Summary.md`, and `Exercises.md` (20 scenario questions).
- **Projects:** Hands-on AWS Free Tier labs go in `projects/`, one folder per CLF-C02 exam domain.
- **Docs:** General study guides, workflow playbooks, and the [Certification-to-Wiki Domain Map](./docs/CLF-C02-Domain-Map.md) go in `docs/`.
- **Wiki:** Permanent AWS service reference notes live in the [AWS Service Bible Wiki](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki).

## Writing & Linking Rules
- Write notes in your own words — avoid raw copy-pasted transcripts.
- Store screenshots and diagrams in the module's `images/` folder using clean, lowercase, hyphenated filenames (e.g. `aws-cloud-practitioner-essentials.png`).
- Percent-encode spaces in relative Markdown paths (e.g. `[Module 1](./Module%201/README.md)`) so links render reliably everywhere.
- Include a consistent navigation footer and a link to the companion [AWS Service Bible Wiki](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki) chapter in every topic file.
- Never commit AWS access keys, passwords, account secrets, or personal billing documents.

## Commit & Push Workflow
Commit and push after every meaningful step on your topic branch (see [WORKFLOW.md](./WORKFLOW.md) for the full Issue → Branch → PR → Release process):

```bash
git add .
git commit -m "Docs: short description of what you added (#N)"
git push -u origin HEAD
```

---

* 🏠 [Repository Home](./README.md) • 📖 [AWS Service Bible Wiki](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki)
