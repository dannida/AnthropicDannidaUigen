# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (installs deps, generates Prisma client, runs migrations)
npm run setup

# Development server (Turbopack, requires node-compat.cjs shim)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset the database
npm run db:reset
```

Set `ANTHROPIC_API_KEY` in `.env` to use the real Claude API. Without it, the app falls back to a `MockLanguageModel` that returns static components.

## Architecture

This is a **Next.js 15 App Router** application that lets users describe React components in a chat and see them rendered live in a sandboxed preview.

### Core data flow

1. **Chat** (`src/app/api/chat/route.ts`) — POST endpoint using Vercel AI SDK's `streamText`. The system prompt is prepended with Anthropic prompt caching. The model (real or mock) calls two tools: `str_replace_editor` and `file_manager` to manipulate the virtual file system.

2. **Virtual File System** (`src/lib/file-system.ts`) — An in-memory tree of `FileNode` objects. No files are written to disk. The server receives the serialized VFS with each request, operates on it via tools, and the final state is saved to the database (for authenticated users).

3. **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`) — Client-side React context that owns the `VirtualFileSystem` instance. It intercepts AI tool calls (`handleToolCall`) to mirror server-side file operations into the client state, triggering re-renders via `refreshTrigger`.

4. **Preview** (`src/components/preview/PreviewFrame.tsx` + `src/lib/transform/jsx-transformer.ts`) — When `refreshTrigger` changes, all files are passed to `createImportMap`, which:
   - Transpiles each `.jsx/.tsx` file with Babel standalone
   - Creates blob URLs for each file
   - Builds an ES module import map (wiring `@/` aliases, third-party packages via `esm.sh`, and placeholders for missing imports)
   - Renders the result as an `srcdoc` into a sandboxed `<iframe>` with Tailwind CDN injected

### AI tooling

The two Claude tools are defined in `src/lib/tools/`:
- `str_replace_editor` — supports `create`, `str_replace`, and `insert` commands to write/modify files
- `file_manager` — supports `rename` and `delete`

The generation system prompt lives in `src/lib/prompts/generation.tsx`.

### Auth & persistence

- JWT-based session stored in an `httpOnly` cookie (`src/lib/auth.ts`), signed with `JWT_SECRET` env var
- SQLite database via Prisma (`prisma/schema.prisma`): `User` and `Project` models
- `Project.messages` and `Project.data` store the full chat history and serialized VFS as JSON strings
- Anonymous users can chat but projects are not persisted; saving requires authentication
- Project pages are at `src/app/[projectId]/page.tsx`

### Provider fallback

`src/lib/provider.ts` exports `getLanguageModel()`. If `ANTHROPIC_API_KEY` is absent, it returns `MockLanguageModel`, which produces static Counter/Form/Card components and simulates multi-step tool calls without hitting the API. The real model is `claude-haiku-4-5`.

### Testing

Tests use **Vitest** with jsdom and React Testing Library. Test files live alongside their source under `__tests__/` directories. The vitest config (`vitest.config.mts`) includes `vite-tsconfig-paths` for `@/` alias resolution.
