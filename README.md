# PromptStudio AI

[Live demo](https://prompt-aistudio.netlify.app/) · [Run locally](#run-locally)

PromptStudio turns reusable prompt templates into forms. Save a template once, fill in its variables, and copy the finished prompt into your preferred AI tool.

## Try a template

1. Open the playground and paste the following text.

   `Review this {{language}} function for {{goal}}. Explain the most important change.`

2. Enter **Python** for **language** and **readability** for **goal**.
3. Check the live preview and copy the result.

> Review this Python function for readability. Explain the most important change.

The preview shows the assembled prompt. Model names organize the library. To generate a response, paste the prompt into the model of your choice.

## Features

- **Dashboard** shows totals, category and model distributions, and recently updated templates.
- **Library** supports grid and table views. Search titles, descriptions, tags, and prompt text. Filter by category, model, or favorites and sort by name or date.
- **Template editor** lets you create, inspect, update, and delete templates. It displays variables, system roles, and temperature settings. Deletion requires confirmation.
- **Playground** detects placeholders in saved or custom templates and updates the preview as you type.
- **Feedback** includes input validation, character limits, and toast notifications.

## Storage and privacy

The app stores templates in the current browser’s localStorage through PromptService. No account or external database is required. Templates stay in that browser profile. Clearing site data removes them. Keep secrets and API keys out of templates.

## Run locally

Use Node.js 22.12+ and npm.

```bash
git clone https://github.com/erenhasankasap/prompt-studio-ai.git
cd prompt-studio-ai
npm install
npm run dev
```

Open the address printed by Vite, usually http://localhost:5173.

| Command | Purpose |
| --- | --- |
| `npm run lint` | Check the source with Oxlint |
| `npm run build` | Run the TypeScript build and create production assets |
| `npm run preview` | Serve the production build locally |

## Implementation

React 19 and TypeScript power the UI. Vite handles development and builds. Tailwind CSS v4 and Lucide React provide styles and icons.

| Path | Responsibility |
| --- | --- |
| `src/pages/` | Dashboard, library, playground, and about views |
| `src/components/` | Shared UI, charts, prompt cards, tables, filters, and dialogs |
| `src/interfaces/` | Types for prompts, filters, notifications, and statistics |
| `src/hooks/` | Prompt state and notifications |
| `src/services/` | Browser storage and template operations |
| `src/utils/` | Initial data and helper functions |
| `src/App.tsx` | Layout and dialog state |
| `src/main.tsx` | React entry point |
| `src/index.css` | Theme and global styles |

## License

MIT
