# CLAUDE.md

## Project Overview

Agentic SEO is an open-source AI agent for autonomous SEO content strategy and optimization. It connects to Google Search Console, crawls websites, analyzes writing style, and generates SEO-optimized content — all through a conversational chat interface.

Built with Next.js 16, React 19, TypeScript (strict mode), Tailwind CSS, and Shadcn/ui. No database — all data persists as JSON files in `/data`.

## Quick Reference

```bash
npm run dev          # Start dev server (http://localhost:3000)
npm run build        # Production build
npm run start        # Start production server
npm run lint         # ESLint check
```

## Architecture

### Tech Stack

- **Framework**: Next.js 16 (App Router) with React 19
- **Language**: TypeScript (strict mode, ES2017 target)
- **Styling**: Tailwind CSS 4 with Shadcn/ui ("new-york" style)
- **Icons**: Lucide React
- **LLM Providers**: OpenAI, Anthropic, OpenRouter (20+ models)
- **Data**: JSON file storage in `/data` (no database, no ORM)
- **License**: AGPL-3.0

### Directory Structure

```
app/                    # Next.js App Router pages and API routes
├── api/                # Backend API routes (SSE streaming, CRUD, OAuth)
│   ├── auth/google/    # OAuth flow (redirect + callback)
│   ├── chat/           # POST SSE streaming chat endpoint
│   ├── crawl/          # POST site crawl with progress events
│   ├── gsc/            # Google Search Console data endpoints
│   ├── models/         # GET available LLM models
│   ├── projects/       # CRUD multi-project management
│   ├── site-context/   # Crawled page content CRUD
│   ├── sitemap/        # Sitemap URL management
│   ├── webflow/        # Webflow CMS proxy
│   └── writing-style/  # Style analysis and file management
├── chat/               # Main chat UI page
├── onboarding/         # Setup wizard
├── settings/           # Agent personality editor
└── site/               # Site profile, crawl status, content manager

components/             # Reusable React components
├── ui/                 # Shadcn/ui primitives (button, dialog, card, etc.)
├── chat/               # Chat-specific (ChatWindow, MessageBubble, ModelSelector)
└── onboarding/         # Onboarding wizard steps

lib/                    # Core business logic
├── agent/              # Agentic loop, schema builder, memory, prompts
├── crawler/            # Sitemap parser and page crawler (cheerio, JSDOM, Readability)
├── gsc/                # Google Search Console OAuth client and data sync
├── providers/          # LLM provider adapters (base, openai, anthropic, openrouter, factory)
├── store/              # JSON file store with auto-migration
├── tools/              # Agent tools (gsc-query, site-context, brief, links, writer, sandbox, webflow)
├── types.ts            # All TypeScript interfaces
└── utils.ts            # Shared utilities

data/                   # Runtime data directory (gitignored, auto-created from data.example/)
data.example/           # Template for initial data structure
docs/                   # Setup guides (Google OAuth, LLM providers)
```

### Core Architecture Patterns

**Agentic Loop** (`lib/agent/core.ts`): Processes user messages through up to 5 LLM iterations. Each iteration can invoke tools; the loop continues until the LLM responds without tool calls.

**Provider Adapter** (`lib/providers/`): Abstract `BaseProvider` with `chat()`, `stream()`, `listModels()`. Concrete implementations for OpenAI, Anthropic, and OpenRouter. `factory.ts` creates the correct provider from config. Cross-provider history flattening enables switching providers mid-conversation.

**Tool System** (`lib/tools/`): Each tool exports a `definition` (name, description, JSON schema parameters) and an `execute(args)` function returning a string. Tools are registered in `lib/agent/core.ts`. Available tools: `gsc_query`, `site_context`, `brief_generator`, `link_suggester`, `article_writer`, `code_sandbox`, `publish_to_webflow`.

**JSON File Store** (`lib/store/index.ts`): Reads/writes markdown and JSON files from `/data`. Auto-creates from `data.example/` on first access. Includes auto-migration for legacy data layouts.

**SSE Streaming**: Chat and crawl endpoints use POST with `ReadableStream`. Events are `data: {type, content}\n\n` format with types: `text`, `tool_calls`, `tool_result`, `usage`, `done`.

### Data Storage Layout

```
data/
├── config.json                    # Global config (active project, provider settings)
├── AGENT.md                       # Editable agent personality prompt
├── memory/                        # Persistent memories extracted from sessions
└── projects/{projectId}/
    ├── gsc-data.json              # Cached Google Search Console data
    ├── site-context.json          # Crawled page content
    ├── sitemap.json               # Discovered sitemap URLs
    ├── chat-history.json          # Conversation history
    └── writing/                   # 6-file writing style system
        ├── TONE.md
        ├── STRUCTURE.md
        ├── EXAMPLES.md
        ├── ANTI_WORDS.md
        ├── CONTEXT.md
        └── SENTENCE_STYLE.md
```

## Coding Conventions

### Naming

- **Components**: PascalCase (`ChatWindow`, `QuickActions`)
- **Component files**: kebab-case (`chat-window.tsx`)
- **Variables/functions**: camelCase
- **Constants**: UPPER_SNAKE_CASE
- **Tool names**: snake_case (`gsc_query`, `site_context`)
- **API routes**: kebab-case directories with `route.ts`

### TypeScript

- Strict mode enabled — do not use `any` without justification
- All shared types live in `lib/types.ts`
- Tool definitions include JSON Schema parameter validation
- Path alias: `@/*` maps to project root

### Styling

- Tailwind CSS with CSS variables for theming
- Shadcn/ui as the component library (install new components via `npx shadcn@latest add <name>`)
- Dark mode is the default (`className="dark"` on `<html>`)
- Use `cn()` from `lib/utils.ts` for conditional class merging (clsx + tailwind-merge)

### State Management

- Component-level state with `useState` — no Redux/Zustand
- Server-side config persisted in JSON files via the store
- Chat history stored per-project in JSON

### Error Handling

- Try-catch with fallback defaults in tools and API routes
- Tools return string results (including error messages as strings)
- Streaming errors sent as SSE events

### API Routes

- Use Next.js App Router `route.ts` handlers
- SSE streaming endpoints return `new Response(readableStream)` with appropriate headers
- JSON CRUD endpoints use standard `NextResponse.json()`
- OAuth uses two-step redirect + callback pattern

## Environment Variables

Required in `.env.local` (see `.env.example`):

```
GOOGLE_CLIENT_ID=              # Google OAuth client ID
GOOGLE_CLIENT_SECRET=          # Google OAuth client secret
GOOGLE_REDIRECT_URI=http://localhost:3000/api/auth/google/callback
OPENAI_API_KEY=                # Optional: OpenAI API key
ANTHROPIC_API_KEY=             # Optional: Anthropic API key
OPENROUTER_API_KEY=            # Optional: OpenRouter API key (recommended)
```

At least one LLM provider API key is required.

## Testing

- **Vitest** is installed (`vitest ^4.0.18`) but no test suites exist yet
- No CI/CD pipeline configured
- Testing is currently manual

## Key Design Decisions

1. **No database**: JSON files in `/data` keep the project portable and simple. No migrations, no connection strings.
2. **No Vercel AI SDK**: Custom provider adapters for full control over streaming and tool execution.
3. **AGENT.md personality**: The agent's behavior is defined in an editable markdown file, not hardcoded prompts.
4. **BYOK (Bring Your Own Key)**: Users supply their own API keys — no proxy or billing layer.
5. **Multi-project isolation**: Each project gets its own data directory with independent GSC data, content, and chat history.
6. **Writing style as 6 files**: Tone, Structure, Sentence Style, Examples, Anti-Words, and Context — each editable independently.

## Common Tasks for Contributors

**Add a new LLM provider**: Create a new class extending `BaseProvider` in `lib/providers/`, implement `chat()`, `stream()`, and `listModels()`, then register it in `lib/providers/factory.ts`.

**Add a new tool**: Create a file in `lib/tools/` exporting `definition` (ToolDefinition) and `execute(args)`. Register it in the tool array in `lib/agent/core.ts`.

**Add a new Shadcn/ui component**: Run `npx shadcn@latest add <component-name>`. It installs to `components/ui/`.

**Add a new API route**: Create `app/api/<route-name>/route.ts` with exported handler functions (`GET`, `POST`, etc.).
