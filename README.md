# Fieldnotes Studio — Educational Content Operations

A free-only, GitHub-first starter for managing multi-topic educational content across YouTube and Instagram.

## What this starter does
- Maintains a local production queue with explicit stages.
- Provides specialized playbooks for research, editorial direction, scripting, production planning, quality review, channel packaging and analytics.
- Copies structured prompts into ChatGPT for manual execution.
- Records a human approval decision before a package can be marked approved.
- Exports content packages as JSON.
- Deploys as a static GitHub Pages site.

## Important limits
This is an operational starter, not a fully autonomous hosted agent service. GitHub Pages is static hosting; it cannot call ChatGPT's consumer interface as a background model API. OpenAI API usage is separate from a ChatGPT subscription. Grok API usage is billed and is excluded from this free-only build. Connected editing apps must be authorized separately. Queue data is stored in the current browser's local storage. Publishing is not implemented; the owner must review, approve and publish manually.

Do not commit credentials, tokens, private media or personal data to this public repository.

## Deploy
1. Open repository **Settings → Pages**.
2. Under Build and deployment, choose **GitHub Actions**.
3. Push to `main`; the included workflow deploys the static site.
4. Open the Pages URL shown in repository Settings.

## Workflow
1. Create a content brief.
2. Run Research Analyst in ChatGPT and attach the sourced evidence brief.
3. Run Editorial Director and Scriptwriter.
4. Use Production Planner to create an edit decision list.
5. Edit in a connected editor; keep source footage outside this public repository.
6. Run Quality Reviewer against the final preview and source register.
7. Run Channel Packager.
8. Review the final asset, sources, rights and metadata.
9. Explicitly approve, then publish manually.
10. Enter post-publication metrics and run Performance Analyst.

See `docs/` for architecture, integration contracts, approval policy and roadmap.
