# Generate Drafts in Liferay

Clickable prototype of the **Generate Drafts in Liferay** agent in Liferay CMS Projects (CMP), for epic [LPD-120662](https://liferay.atlassian.net/browse/LPD-120662) · From planning to drafting in Liferay: generate CMS drafts from CMP projects and tasks. Part of the initiative [LPD-120660](https://liferay.atlassian.net/browse/LPD-120660) · AI-assisted content lifecycle for marketing teams.

**Live:** https://mariaarcevich.github.io/LPD-120662-Generate-Drafts-in-Liferay/

## What it shows

Three guided flows, picked from the "Guided" selector at the bottom left. All of them work on the Sol Viagens — Férias de Julho project, created by the previous agent ([LPD-120661](https://mariaarcevich.github.io/LPD-120661-Generate-Project-from-Briefing/)).

1. **The Whole Project.** AI lists what the project's tasks need (contents and files) and says what it writes them from: the project's description and goals, each task's description and brief, the project's attachments and the target audience. Before creating anything, it looks in Liferay for contents and files that already fit the subtasks (a legal note and a carousel from an earlier campaign) and offers to link them instead of creating new ones. It checks the content structures: when none fits, it proposes new ones and creates them only if the person approves; if not, it asks whether to use Basic Content or leave those contents out. Then it lists every draft it would create with its title. Nothing is created yet: the person reviews the titles, changes any of them or removes drafts. AI asks for a folder, says what it can't create (a page, a video) and what it writes instead (a page script, a storyboard), and creates the drafts. Each draft is linked to its subtask and to the project, in the project's Assets tab, and opens in the normal editor. Nothing is published.
2. **One Task.** The same flow started from a single task (Landing Page): AI drafts only what that task needs. On a task or subtask page, **Complete Task** / **Complete Subtask** is in the actions menu (⋮) next to the breadcrumb; in the task list, it is in each row's actions menu.
3. **Selected Tasks.** Two tasks selected in the task list (Email Sequence and Social Media), then **Complete Tasks** in the toolbar: AI drafts them in bulk.

Drafts are created only in Liferay CMS. Creating them in Google Drive is a separate epic ([LPD-120663](https://liferay.atlassian.net/browse/LPD-120663)).

## Design

- Figma: [AI-assisted content lifecycle for marketing teams · LPD-120662](https://www.figma.com/design/yONBp5dNrvS29pjxmsIACN/AI-assisted-content-lifecycle-for-marketing-teams?node-id=37-4)
- Built with Lexicon Vanilla (plain HTML + CSS, Lexicon tokens and icons). Opens without a server.
