# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server (localhost:3000)
npm run build        # Production build
npm run lint         # ESLint
npm test             # Run all tests with vitest
npm test -- --run    # Run tests once (no watch)
npm test -- path/to/file.test.tsx  # Run single test file
npm run setup        # Install deps + Prisma generate + migrate
npm run db:reset     # Reset database
```

## Architecture

UIGen is an AI-powered React component generator that runs generated code in a sandboxed iframe preview.

### Core Flow
1. User describes a component in chat
2. `/api/chat/route.ts` streams responses from Claude using Vercel AI SDK
3. Claude uses `str_replace_editor` and `file_manager` tools to create/edit files in VirtualFileSystem
4. Tool calls trigger `handleToolCall` in `file-system-context.tsx`, updating the in-memory file state
5. `PreviewFrame` transforms JSX files via Babel and creates blob URLs for an ES module import map
6. Preview iframe loads the entry point (App.jsx) with all dependencies resolved via the import map

### Key Abstractions

**VirtualFileSystem** (`src/lib/file-system.ts`): In-memory file system with tree structure. Supports create, read, update, delete, rename. Serializes to JSON for persistence and API transport.

**AI Tools** (`src/lib/tools/`):
- `str_replace_editor`: view, create, str_replace, insert commands
- `file_manager`: rename, delete commands

**JSX Transformer** (`src/lib/transform/jsx-transformer.ts`): Transforms JSX/TSX to ES modules using Babel standalone. Creates import map with:
- Local files as blob URLs
- Third-party packages via esm.sh CDN
- Placeholder modules for missing imports

**Contexts**:
- `FileSystemProvider`: Wraps VirtualFileSystem, handles tool calls, manages selected file state
- `ChatProvider`: Wraps Vercel AI SDK's useChat, syncs file system state with API requests

### Data Persistence
- SQLite via Prisma (schema in `prisma/schema.prisma`)
- Projects store serialized messages and file system data as JSON strings
- Anonymous users can work without saving; authenticated users get persistence

### Generated Code Conventions
The AI generates files following these rules (defined in `src/lib/prompts/generation.tsx`):
- Entry point must be `/App.jsx` with default export
- Use Tailwind CSS for styling
- Import local files with `@/` alias (e.g., `@/components/Button`)
