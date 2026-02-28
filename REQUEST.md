# REQUEST — OpenClaw Workspace Session Explorer

## 1) Product Vision
Build a hierarchical session explorer inspired by OpenClaw and modern coding assistants (Codex, Claude Code, Jules): a tree-based UI where **workspaces/repos behave like folders** and **sessions behave like conversation files**. The app should make it fast to navigate, organize, inspect metadata, and manage memory scope across system and repo levels.

## 2) Core UX Goals
- Make large numbers of sessions easy to browse via a familiar file-tree mental model.
- Surface operational context (prompts, memory, permissions, skills, capabilities) without leaving flow.
- Allow quick session management (rename, icon/emoji, settings, filter/search, quick actions).
- Keep interactions predictable: clicking a workspace and clicking a session have distinct, useful main-pane behavior.

---

## 3) Information Architecture

### 3.1 Left Sidebar Tree (Primary Navigation)
Top-level node:
- **System Workspace** (special/global root)

Under it:
- **Repo Workspaces** (each repository is represented as a workspace/folder)

Under each workspace:
- **Sessions** (displayed as child items, akin to files/conversations)

Tree behavior:
- Expand/collapse workspace nodes
- Show session count per workspace
- Optional grouping/sorting (recent, alphabetical, pinned)
- Keyboard navigation (↑↓, → expand, ← collapse, Enter open)

### 3.2 Session Row Interactions
Each session row supports:
- Primary click: open session details/conversation in main pane
- Hover reveal: **settings icon** (gear or kebab)
- Optional inline affordances: pin/star, unread badge, active indicator

Settings menu actions:
- Rename session
- Change emoji/icon
- Move to another workspace
- Duplicate session
- Archive
- Delete (with confirmation)

### 3.3 Main Pane Behavior
When **workspace** is selected:
- Show workspace overview dashboard:
  - Workspace metadata summary
  - Recent sessions list
  - Quick-create session CTA
  - Memory scope summary (repo + inherited system memory)
  - Skills/capabilities/permissions snapshot

When **session** is selected:
- Show session-centric view:
  - Conversation timeline
  - Session header (name, icon, model/tool profile, timestamps)
  - Session settings panel
  - Context inheritance preview (system + workspace + session overrides)

---

## 4) Workspace Metadata Requirements
Each workspace should expose and allow editing/viewing of:
- **System prompts** (effective prompt chain, with override markers)
- **Location** (filesystem path, repo URL, branch context if applicable)
- **Memory/Soul files** (e.g., `MEMORY.md`, `SOUL.md`, daily memory files)
- **Skills** (enabled skill packs, versions, source paths)
- **Capabilities** (tool access matrix, runtime capabilities)
- **Permissions** (security mode, approval settings, guardrails)

Display rules:
- Clear distinction between inherited vs local values
- Last-updated timestamps
- Read-only state indicators where edits are restricted

---

## 5) Multi-Level Memory Model

### 5.1 Memory Layers
1. **System-wide memory** (global baseline, applies to all workspaces)
2. **Repo-scoped memory** (workspace-local context and norms)
3. (Optional future) **Session-local memory** (ephemeral/per-session overrides)

### 5.2 Resolution Strategy
Effective memory context should resolve in this order:
1. System memory
2. Workspace memory overlay
3. Session overrides (if implemented)

Behavioral requirements:
- Show provenance of each memory fragment
- Support selective include/exclude toggles in UI
- Provide preview of “effective context” before session execution

---

## 6) Feature Set (MVP + Near-Term)

### MVP
- Sidebar tree with System workspace + repo workspaces + sessions
- Workspace/session selection and main pane switching
- Session hover settings icon and basic actions (rename, archive, delete)
- Workspace metadata viewer
- Search/filter across workspace and session names
- Emoji/icon assignment for sessions

### Near-Term
- Quick actions palette (Cmd/Ctrl+K)
- Bulk actions for sessions
- Saved filters (e.g., “recent 7 days”, “archived”, “no activity”)
- Drag-and-drop move sessions across workspaces
- Pinned sessions/workspaces

---

## 7) Technical Proposal (TypeScript)

### 7.1 Stack
- **Frontend:** React + TypeScript + Vite
- **UI:** Tailwind CSS + headless component primitives
- **State:** Zustand (UI/session state) + TanStack Query (server/cache)
- **Backend:** Node.js + TypeScript (Fastify or Express)
- **DB:** PostgreSQL (primary) + optional SQLite for local mode
- **Realtime (optional):** WebSocket channel for session updates

### 7.2 Suggested Monorepo Layout
```
/apps
  /web            # React UI
  /api            # REST/GraphQL API
/packages
  /types          # shared TypeScript schemas/types
  /ui             # reusable UI components
  /config         # eslint/tsconfig/shared config
```

### 7.3 Architecture
- **Client layer:** Tree navigation, session/workspace views, metadata panels
- **API layer:** Workspace/session CRUD, metadata retrieval, memory resolution
- **Domain layer:** Context composition engine (system + workspace + session)
- **Persistence layer:** Normalized schema for workspaces/sessions/memory artifacts

---

## 8) API & Data Model (Initial Draft)

### 8.1 Entities
- `SystemWorkspace`
- `Workspace`
- `Session`
- `MemoryArtifact`
- `SkillBinding`
- `CapabilityProfile`
- `PermissionProfile`

### 8.2 Example TypeScript Interfaces
```ts
export interface Workspace {
  id: string;
  kind: 'system' | 'repo';
  name: string;
  emoji?: string;
  path?: string;
  repoUrl?: string;
  description?: string;
  createdAt: string;
  updatedAt: string;
}

export interface Session {
  id: string;
  workspaceId: string;
  title: string;
  emoji?: string;
  status: 'active' | 'archived';
  lastMessageAt?: string;
  createdAt: string;
  updatedAt: string;
}

export interface MemoryArtifact {
  id: string;
  scope: 'system' | 'workspace' | 'session';
  workspaceId?: string;
  sessionId?: string;
  sourceType: 'file' | 'note' | 'generated';
  sourcePath?: string;
  contentHash: string;
  updatedAt: string;
}
```

### 8.3 Core Endpoints
- `GET /workspaces/tree`
- `GET /workspaces/:id`
- `PATCH /workspaces/:id`
- `GET /workspaces/:id/sessions`
- `POST /sessions`
- `PATCH /sessions/:id` (rename/icon/archive)
- `DELETE /sessions/:id`
- `GET /context/effective?workspaceId=&sessionId=`
- `GET /workspaces/:id/metadata`

---

## 9) UX Details
- Distinct icons for system workspace vs repo workspace
- Hover-only settings icon on session rows (avoid visual noise)
- Inline rename with Enter/Esc semantics
- Search box supports fuzzy match for workspace/session names
- Filters: status, last activity window, workspace, tagged/icon
- Quick actions for “new session”, “rename”, “move”, “archive”, “open metadata”

Accessibility:
- Full keyboard support for tree and actions
- ARIA roles for tree/treeitem/group
- High contrast focus states and screen-reader labels

---

## 10) Phased Roadmap

### Phase 0 — Foundation (1 week)
- Repo scaffolding, shared types, lint/test setup
- Seed data model and migration baseline

### Phase 1 — Navigation + Session Management (2 weeks)
- Sidebar tree
- Workspace/session selection
- Session row settings + rename/icon/archive/delete
- Search/filter v1

### Phase 2 — Metadata + Memory Resolution (2 weeks)
- Workspace metadata pane
- Effective context resolver API
- Provenance display for inherited vs local memory

### Phase 3 — Productivity & Polish (1–2 weeks)
- Quick actions palette
- Drag/drop move
- Saved filters + pinning
- Performance optimization for large trees

---

## 11) Acceptance Criteria

### Navigation
- System workspace always appears first.
- Repo workspaces render under system root.
- Sessions render as children under their workspace.

### Interaction
- Hovering session row reveals settings icon.
- Clicking workspace opens workspace overview in main pane.
- Clicking session opens conversation/session view in main pane.

### Metadata
- Workspace metadata includes prompts, location, memory/soul files, skills, capabilities, permissions.
- Inherited vs local values are visually distinguishable.

### Memory
- Effective memory includes system-level + workspace-level layers.
- Effective context endpoint returns source provenance.

### Productivity
- Session rename and emoji/icon change work without full page reload.
- Search/filter can find sessions across all workspaces in <200ms on moderate datasets (e.g., 5k sessions).

---

## 12) Non-Goals (for MVP)
- Full agent execution runtime
- Cross-org collaboration/ACL complexity
- Fine-grained version history UI for every metadata field

---

## 13) Risks & Mitigations
- **Large tree performance:** use virtualization and incremental loading.
- **Context ambiguity:** expose context provenance and resolution order clearly.
- **Metadata drift:** timestamp + source-of-truth indicators.
- **UX clutter:** keep controls contextual (hover/quick actions) and progressively disclosed.

---

## 14) Implementation Readiness Checklist
- [ ] Validate schema with sample production-like data
- [ ] Finalize API contract and OpenAPI spec
- [ ] Define component inventory for tree + panes
- [ ] Add integration tests for context resolution
- [ ] Create seed script for demo workspaces/sessions
