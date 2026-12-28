> **Old plan, status unknown (note added 2026-12-28).**
> This came out of an old Claude Code session (file dated 2026-01-08) and was committed only to preserve it.
> It is unclear how much of it was done, whether it is still relevant, and how much of it the user read, supervised or approved.
> Don't treat it as an approved spec: check with the user before following it.

# Tabs Map - Browser Extension Plan

## Overview
Clone of Tabs Outliner: tree-style tab manager with suspend/restore functionality.

**Stack:** WXT framework + Svelte + IndexedDB (Dexie) + TypeScript
**Browser:** Firefox-first (Manifest V3), Chrome later
**Storage:** Local with optional cloud sync later

## Architecture

```
┌─────────────────────────────────────────────────────┐
│              SIDEBAR UI (Svelte)                     │
│  TreeContainer → TreeNode → TabNode/SuspendedNode   │
│  Stores: treeState, selectedNodes, searchQuery      │
└─────────────────────┬───────────────────────────────┘
                      │ browser.runtime.sendMessage
┌─────────────────────▼───────────────────────────────┐
│           BACKGROUND SERVICE WORKER                  │
│  TabTracker (browser API) → TreeManager (logic)     │
│  MessageRouter ↔ StorageManager (Dexie/IndexedDB)   │
└─────────────────────────────────────────────────────┘
```

## Core Data Types

```typescript
type TreeNode = WindowNode | TabNode | SuspendedTabNode | GroupNode;

interface TabNode {
  id: string;              // UUID - stable across sessions
  type: 'tab';
  tabId: number;           // Browser's tab ID
  parentId: string | null; // Window or parent tab (opener)
  childIds: string[];      // Child tabs opened from this one
  url: string;
  title: string;
  favIconUrl: string | null;
}

interface SuspendedTabNode {
  id: string;
  type: 'suspended';
  parentId: string | null;
  childIds: string[];
  url: string;
  title: string;
  favIconUrl: string | null;
  suspendedAt: number;
}
```
Note: we might choose to use a unified type for both. Will be dec

## Project Structure

```
tabs-map/
├── src/
│   ├── entrypoints/
│   │   ├── background/          # Service worker
│   │   │   ├── index.ts         # Main entry
│   │   │   ├── tab-tracker.ts   # Browser API listeners
│   │   │   ├── tree-manager.ts  # Tree state logic
│   │   │   └── storage-manager.ts
│   │   └── sidepanel/           # Firefox sidebar
│   │       ├── index.html
│   │       └── Sidebar.svelte
│   ├── components/
│   │   └── tree/
│   │       ├── TreeNode.svelte
│   │       ├── TabNode.svelte
│   │       └── SuspendedNode.svelte
│   ├── stores/tree.ts
│   ├── lib/database.ts          # Dexie schema
│   └── types/tree.ts
├── tests/
│   ├── unit/                    # Vitest
│   └── e2e/                     # Playwright
├── wxt.config.ts
└── package.json
```

## Implementation Phases

Before each step - iterate with the developer to write a document with the full detailed requirements for the plugin behaviour.
After each step - verify that it works. Ask the user to test and address the feedback or add it to the plan.

### Phase 1: Project Setup
- [ ] Initialize WXT with Svelte: `pnpm create wxt@latest tabs-map --template svelte`
- [ ] Configure TypeScript, ESLint
- [ ] Set up Vitest (unit tests) and Playwright (e2e)
- [ ] Create basic sidebar that displays "Tabs Map"
- [ ] Verify extension loads in Firefox Developer Edition

The current user might need to install basic tools for TypeScript development. instruct him. do not install global tools yourself!
Do not get tangled with installations - it consts too much context tokens. tell the user to do it. he might start a different claude.

### Phase 2: Read-Only Tree Display
- [ ] Implement TabTracker with `browser.tabs.*` listeners
- [ ] Build TreeManager with addTab/removeTab/addWindow
- [ ] Create TreeNode, TabNode, WindowNode Svelte components
- [ ] Set up message passing between background ↔ sidebar
- [ ] Display all open tabs in tree view
- [ ] Double click tab → focus it in browser
- [ ] Handle browser actions such as: changed focus to a new tab. closed tab, opened tab, moved tab in a window / between windows / to a new window. opened a new window.

Note: the goal is to copy the visual style of Tabs Outliner - simple tree, dense vertical space, buttons on hover only.

### Phase 3: Tree Organization
- [ ] Drag-and-drop with svelte-dnd-action
- [ ] Reorder tabs, move between windows
- [ ] Create custom groups/folders
- [ ] Collapse/expand sections
Note: built it with support for future organization features:
1. the built in organization from tab-groups
2. optional: some way to distinguish windows that live in a different monitor or different windows desktop

### Phase 4: Suspend/Restore
- [ ] Add "Suspend" context menu action + button on each node (only on hover)
      it close the tab but keep SuspendedTabNode in tree
- [ ] Add "Restore" action to reopen suspended tabs
- [ ] Visual distinction (grayed out) for suspended tabs
- [ ] Add "Close" context menu action + button on each node (only on hover).
      for an active tab: it closes the tab (same as pressing the close button in the browser) - and the tab is removed from the tree view as well
      for a suspended tab - it removes it from the tree-view.
      using the close action in the browser or this close button is the only way to remove a tab from the tree-view
      in the future, we will want a way to suspend/close/restore a node (tab/group/window) with all his children.

### Phase 5: Persistence
- [ ] Set up Dexie with IndexedDB schema
- [ ] Save tree state on changes (debounced)
- [ ] Load and reconcile state on startup
- [ ] Auto-save session snapshots for crash recovery
Auto save should happen on each change, so the persistence layer should support that.
when quitting the browser, all tabs should be marked as suspended.
when starting the browser again, the user can see the tree with all the previous tabs and windows (suspended) and also any new windows/tabs opened during this startup.
so, he can revive a specific window or tab if he wants. unless it is 'closed' using the it stays in the tree forever.

Crash recovery: the user should disable the built-in crash recovery.
basically the same thing - i open the browser after a crash. it don't open any windows, but since the tree is persistence between program restarts, i see the whole tree of any previous session.
so the tree is cumulative over sessions.

for each window, a small note will tell the user
- nothing, if the window was suspended manually in the past
- "crashed on TTTTT", if the browser crashed while this window was open
- "closed on TTTTT", if the browser was closed while this windows was open

### Phase 6: Performance
- [ ] Virtual scrolling for 500+ tabs
- [ ] Performance optimization

### Phase 7: More features
- [ ] Search button/bar/option to filter by title/URL
- [ ] Keyboard navigation
- [ ] export/import the full state to/from a file
- [ ] snapshot to a text/html file

### Phase 8: Polish & Beta
- [ ] Light/dark theme
- [ ] Options page
- [ ] Submit to Firefox Add-ons


## Key Technical Details

**Parent-child auto-organization:** Use `openerTabId` from browser API to automatically nest tabs under the tab that opened them.

**Suspend mechanism:**
1. Store tab info in SuspendedTabNode
2. Call `browser.tabs.remove(tabId)`
3. Node stays in tree but shows as suspended

**Firefox sidebar:** Uses `sidebar_action` manifest key with `browser.sidebarAction.toggle()`.


## Testing Strategy

**Unit tests (Vitest):** TreeManager logic, tree utilities, storage operations
- Mock browser APIs with `vi.fn()`

**E2E tests (Playwright):**
- Firefox with extension loaded (non-headless required)
- Test: open tabs appear, suspend/restore works, drag-drop works

```bash
# Dev
pnpm dev          # WXT dev mode with HMR

# Test
pnpm test         # Vitest unit tests
pnpm test:e2e     # Playwright e2e tests

# Build
pnpm build        # Production build
pnpm zip          # Create .xpi for Firefox
```

## Verification Checklist

After MVP complete, verify:
1. Extension installs cleanly in Firefox
2. Sidebar opens via toolbar icon
3. All open tabs/windows appear in tree
4. Opening new tab updates tree in real-time
5. Click tab in sidebar → browser focuses that tab
6. Right-click → Suspend closes tab but keeps in tree
7. Click restore → tab reopens with same URL
8. Close Firefox, reopen → tree state preserved
9. Drag tab → reorders correctly
10. Works smoothly with 100+ tabs

## Dependencies

```json
{
  "devDependencies": {
    "wxt": "latest",
    "@wxt-dev/module-svelte": "latest",
    "svelte": "^4",
    "typescript": "^5",
    "dexie": "^4",
    "svelte-dnd-action": "^0.9",
    "vitest": "latest",
    "@playwright/test": "latest"
  }
}
```

## Notes

- Chrome tab history restoration NOT possible via extension API (Firefox only)
- Extensions require non-headless browser for Playwright testing
- WXT handles manifest generation - customize in wxt.config.ts
- Firefox sidebar has dedicated `sidebarAction` API (Chrome uses `sidePanel`)



KEEP THIS FILE UP-TO-DATE
