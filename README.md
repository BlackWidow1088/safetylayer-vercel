# SafetyLayer — Vercel-ready static site

This is a static HTML/CSS site. No build command, framework or environment variables are required.

## Pages
- `/` — landing page
- `/demo` — interactive browser walkthrough
- `/safety-note` — safety note
- `/whitepaper` — placeholder for the future whitepaper
- `/resources` — placeholder for the future Excel workbook

## Deploy to Vercel
1. Create a new GitHub repository and upload the contents of this folder (the files inside `safetylayer-vercel`, not the parent folder).
2. In Vercel, choose **Add New → Project** and import that GitHub repository.
3. Keep Framework Preset as **Other**. Leave Build Command and Output Directory empty/default; Vercel serves the static files directly.
4. Deploy.

## Prototype and safety boundary
The walkthrough is a deterministic browser simulation. It does not call an LLM, connect to a messaging app, implement encrypted persistent storage or send reports. Use only fictional scenarios and synthetic data. Do not enter real private messages, identifying information or sensitive evidence.

The `/whitepaper` and `/resources` pages are intentional placeholders until the source documents are added.
