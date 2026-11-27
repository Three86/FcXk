# Notes for Claude

## Plugin recommendations

The owner asked to be reminded about useful plugins at the right moment.

- Before suggesting one, call ListPlugins and skip any that are already enabled.
- Suggest a plugin only when the current task clearly matches its trigger below, and at most once per session. Use the plugin suggestion card (SearchPlugins, then SuggestPluginInstall).
- Don't nag: if the owner ignores or declines a suggestion, drop it for that session.

Project: backpack.tf live listings viewer (React 19, Vite, Tailwind, shadcn/ui, Dexie).

### Recommended (owner chose to install these)
If one of these isn't enabled yet, suggest it the first time it would help.
- **frontend-design**: UI and layout work.
- **playwright**: check the running page in a real browser.

### Later: suggest only when the trigger happens
- **E2E Test Generator**: suggest when the owner wants automated tests.
- **UI Design Review**: suggest when the owner asks to polish or critique the look of the page.
- **dataviz** (built in): use for any price chart.

### Not tied to this repo
- **Remotion**: suggest if the owner wants to make a video (intros, animated clips, showcase videos for a project).
- **Chrome Extension Builder**: suggest if the owner wants to extend the Brave start page extension or build another browser extension.
