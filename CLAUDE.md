# web-access Skill Development Guide

A comprehensive guide for AI assistants developing, maintaining, and extending the web-access skill for Claude Code.

## Project Overview

**web-access** is a sophisticated Claude Code skill that extends Claude's web capabilities beyond basic search and fetch operations. It provides:

- **Intelligent tool selection**: WebSearch, WebFetch, curl, Jina, or CDP browser—automatically choosing based on task requirements
- **Browser automation**: CDP (Chrome DevTools Protocol) proxy for real browser control with user login state
- **Site experience tracking**: Domain-specific patterns and workarounds stored in `references/site-patterns/`
- **Parallel execution**: Sub-agent distribution for independent research tasks
- **Human-like browsing philosophy**: Goal-driven navigation rather than step-by-step instruction-following

**Key statistics:**
- Language: Primarily Chinese documentation with implementation in bash/Node.js
- Dependencies: Node.js 22+, Chrome with remote debugging enabled
- Architecture: HTTP API proxy (port 3456) bridging Claude to local Chrome via WebSocket

---

## Repository Structure

```
web-access/
├── README.md                      # User-facing installation & quickstart (Chinese)
├── SKILL.md                       # Complete skill guide for AI assistants
├── CLAUDE.md                      # This file - development documentation
├── .gitignore                     # Standard git ignore (minimal)
├── scripts/
│   ├── check-deps.sh             # Environment validation + auto-start CDP Proxy
│   ├── cdp-proxy.mjs             # Main CDP Proxy server implementation
│   └── match-site.sh             # Site pattern matcher (referenced in SKILL.md)
├── references/
│   ├── cdp-api.md                # Complete CDP Proxy API reference
│   └── site-patterns/            # Domain-specific operation patterns
│       ├── .gitkeep              # Placeholder
│       └── {domain}.md           # Site experience files (auto-generated)
```

### Key Files Explained

| File | Purpose | Owner |
|------|---------|-------|
| **SKILL.md** | The authoritative guide for AI assistants using this skill. Defines browsing philosophy, tool selection strategy, site experience format, and reference index. Read before every operation. | Skill users |
| **README.md** | User installation and basic introduction in Chinese. Links to extended docs (MP article). | Users |
| **cdp-proxy.mjs** | HTTP proxy server. Maintains persistent WebSocket to Chrome, translates REST calls to CDP protocol. Core implementation ~400 lines. | Developers |
| **check-deps.sh** | Pre-flight validation: Node.js version, Chrome port discovery, Proxy startup. Runs before every session. | Developers |
| **cdp-api.md** | Low-level API documentation for cdp-proxy endpoints. Reference when debugging proxy behavior or implementing new endpoints. | Developers |
| **references/site-patterns/** | Domain-specific knowledge base. Format: frontmatter + sections (Platform Features, Valid Patterns, Known Traps). Auto-loaded per site. | AI assistants |

---

## Architecture & Design

### CDP Proxy Server (cdp-proxy.mjs)

The proxy bridges two worlds:

```
Claude Code (AI)
    ↓ (curl HTTP API)
CDPProxy (:3456)
    ↓ (WebSocket)
Chrome DevTools Protocol
    ↓
User's Local Chrome Instance
```

**Key design principles:**
- **No spawned browser**: Connects to user's existing Chrome via `chrome://inspect`. Preserves login state, tabs, extensions, history.
- **Minimal intrusion**: Operations happen in background tabs created by the skill; user's existing tabs remain untouched.
- **Persistent connection**: Once started, Proxy runs continuously. Restart requires Chrome re-authorization.

**Proxy state management:**
- `sessions`: Maps `targetId` (tab ID) → `sessionId` (CDP session ID)
- `pending`: In-flight command tracking with timeout handling
- `cmdId`: Auto-incrementing command ID for CDP messages

### Message Flow Example: Clicking an Element

```
curl /click?target=abc123 -d 'button.submit'
    ↓
HTTPHandler receives POST
    ↓
finds session for targetId='abc123'
    ↓
sends CDP command: Runtime.evaluate({ expression: 'document.querySelector("button.submit").click()' })
    ↓
Proxy waits for result (timeout: 30s)
    ↓
returns { success: true }
```

### Tool Selection Strategy (from SKILL.md)

```
Task Type                              → Tool Choice
─────────────────────────────────────────────────
Search keywords, find info sources    → WebSearch
URL known, extract specific info      → WebFetch
Need raw HTML (meta, JSON-LD)         → curl
Non-public content or anti-scrape     → CDP Browser
Login required or interactive ops     → CDP Browser
```

---

## Development Setup

### Prerequisites

```bash
# Check environment
bash ~/.claude/skills/web-access/scripts/check-deps.sh

# Requirements:
# - Node.js 22+ (native WebSocket support)
# - Chrome with remote debugging enabled
# - Port 3456 available (configurable: CDP_PROXY_PORT env var)
```

### Enable Chrome Remote Debugging

1. Open Chrome → `chrome://inspect/#remote-debugging`
2. Check "Allow remote debugging for this browser instance"
3. May require browser restart

### Quick Start for Development

```bash
# 1. Navigate to repo
cd ~/.claude/skills/web-access

# 2. Start CDP Proxy manually
node scripts/cdp-proxy.mjs

# 3. In another terminal, test connectivity
curl -s http://localhost:3456/targets | jq .

# 4. Create a test tab
curl -s "http://localhost:3456/new?url=https://example.com" | jq .
```

---

## Core Concepts

### 1. Browsing Philosophy

**Principle**: Goal-driven, adaptive navigation. Not step-following.

**Four-step cycle:**
1. **Clarify success criteria**: What defines task completion?
2. **Choose entry point**: Pick the most direct path to verify
3. **Validate progress**: Does each result point toward the goal?
4. **Complete judgment**: Confirm success; don't over-operate

**Key principle**: If a static approach fails, evaluate root cause—don't retry the same way. Failure signals a direction change, not a technique refinement.

### 2. Site Experience Accumulation

**Location**: `references/site-patterns/{domain}.md`

**Format**:
```markdown
---
domain: example.com
aliases: [示例, Example]
updated: 2026-03-19
---

## 平台特征 (Platform Features)
- Architecture, anti-scraping behavior, login requirements, content loading

## 有效模式 (Valid Patterns)
- Verified URL patterns, operation strategies, CSS selectors

## 已知陷阱 (Known Traps)
- What fails and why (dated discoveries)
```

**When to update**:
- After successful CDP operations on a new or under-documented domain
- When discovering verified patterns, URL structures, or workarounds
- Use ONLY verified facts; mark discovery dates

**Usage**: When targeting a domain, read its pattern file first for prior knowledge (treat as hints, not guarantees).

### 3. Sub-Agent Distribution

**When to split tasks**:
- Independent, parallel research targets
- Each task is substantial (multi-page scraping, not single-query lookup)
- Saves main context, improves speed

**Pattern**:
```python
For each independent goal:
    spawn_sub_agent(
        prompt="[goal-oriented description]",
        note="必须加载 web-access skill 并遵循指引"
    )
```

**Important**: Describe **what** you need, not **how** to get it. Avoid action verbs that anchor to tools ("搜索" suggests WebSearch; "获取" is tool-agnostic).

### 4. Media Resource Extraction

**Strategy**: Query DOM directly for URLs, don't screenshot unless necessary.

```javascript
// Extract all images from DOM
JSON.stringify(
  Array.from(document.querySelectorAll('img'))
    .map(el => ({ src: el.src, alt: el.alt }))
)

// Then use /eval or separate fetch to get media
```

**Video handling**: Use `/eval` to control `<video>` element (seek, play, pause), `/screenshot` to capture frames.

---

## Development Workflows

### Adding a New CDP Proxy Endpoint

**Checklist:**

1. **Define HTTP interface**:
   - Method (GET/POST)
   - Query parameters
   - Return format

2. **Implement in cdp-proxy.mjs**:
   ```javascript
   case '/newEndpoint':
     const result = await sendCDP('Command.method', { /* params */ });
     res.writeHead(200, { 'Content-Type': 'application/json' });
     res.end(JSON.stringify(result));
     break;
   ```

3. **Add to cdp-api.md**:
   - Endpoint signature
   - Example curl command
   - Use case description
   - Error conditions

4. **Update SKILL.md** if it affects user-facing operations

5. **Test**:
   - Manual curl tests
   - Various page types
   - Error cases

### Updating Site Patterns

**When you discover a working pattern**:

1. Open or create `references/site-patterns/{domain}.md`
2. Confirm the pattern works across multiple instances
3. Document in appropriate section with discovery date
4. Commit with message: `docs: update site pattern for {domain}`

**Example discovery narrative** (from SKILL.md):
- 小红书 (Xiaohongshu): xsec_token mechanism, creator platform state validation, draft workflow

### Testing a Modified Proxy

```bash
# Terminal 1: Start proxy with debug output
DEBUG=1 node scripts/cdp-proxy.mjs

# Terminal 2: Run test commands
curl -s http://localhost:3456/new?url=https://example.com
curl -s http://localhost:3456/targets | jq .

# Check logs in Terminal 1
```

### Debugging Common Issues

| Issue | Diagnosis | Solution |
|-------|-----------|----------|
| `proxy: not connected` | Chrome port not discoverable | Check `chrome://inspect`, enable remote debugging |
| `/targets` returns `[]` | Proxy running but no tabs open | Open any page in Chrome first |
| Timeout on `/click` | JS selector doesn't exist or is in iframe | Use `/eval` to check DOM; consider iframe traversal |
| Screenshot shows blank page | Page hasn't rendered | Add delay via `/scroll` or `/eval` with Promise |
| File upload fails with clickAt | Element not clickable (hidden, covered) | Use `/setFiles` instead |

---

## Key Conventions

### Naming & Paths

- **Env var**: `CDP_PROXY_PORT` (default 3456)
- **Proxy root**: `http://localhost:3456`
- **Log location**: `/tmp/cdp-proxy.log` (auto-created on startup)
- **Chrome port discovery**: `~/.config/google-chrome/DevToolsActivePort` (Linux)

### Error Handling in Scripts

- **check-deps.sh**: Early exit (code 1) on missing prerequisites; descriptive error messages
- **cdp-proxy.mjs**: Timeout handling (30s default), graceful degradation for unsupported features
- **All tools**: JSON responses include `error` field on failure; HTTP status codes indicate operation result

### Commit Message Style

```
docs: add site pattern for github.com
fix: timeout handling in /eval endpoint
feat: add /viewport endpoint for setting viewport size
refactor: simplify session management in cdp-proxy.mjs
```

---

## Extending the Skill

### Scenario 1: Add Support for a New Website Category

1. **Analyze the site**:
   - Open it in CDP, explore DOM structure
   - Identify login requirements
   - Test URL patterns for consistency

2. **Document in site patterns**:
   - Create `references/site-patterns/{domain}.md`
   - Record effective selectors, navigation flows

3. **Update SKILL.md** if adding new guidance (optional)

4. **Commit**: `docs: add site pattern for {domain}`

### Scenario 2: Add a New Proxy Endpoint

1. **Identify need**: What CDP capability isn't exposed?
2. **Prototype**: Test in Node.js CDP client first
3. **Implement**:
   - Add to cdp-proxy.mjs
   - Implement in HTTP handler
   - Add timeout/error handling
4. **Document**: Update cdp-api.md with examples
5. **Test**: Curl tests, edge cases
6. **Commit**: `feat: add /newEndpoint for [purpose]`

### Scenario 3: Improve Tool Selection Logic

1. **Identify scenario**: When does current selection sub-optimally?
2. **Prototype decision**: Add to SKILL.md's tool selection table with conditions
3. **Update usage examples**: Show when to apply new logic
4. **Commit**: `docs: refine tool selection for [scenario]`

---

## Testing & Validation

### Manual Testing Checklist

Before committing changes:

- [ ] `check-deps.sh` passes (Node.js 22+, Chrome port found, Proxy starts)
- [ ] `/targets` returns valid JSON (even if empty)
- [ ] `/new?url=https://example.com` creates and closes tab successfully
- [ ] `/eval` can execute simple JS on a test page
- [ ] `/click` works on common element types (button, link, input)
- [ ] `/screenshot` produces valid PNG/JPEG
- [ ] `/scroll` triggers lazy loading on test pages
- [ ] Site pattern files validate (frontmatter + Markdown)

### Testing Multi-Site Operations

1. Open test domains in separate tabs
2. Verify `/targets` lists all
3. Execute operations on each via unique targetId
4. Confirm isolation (operations don't interfere)

### Integration Test

```bash
# End-to-end test: simulate a real task
bash ~/.claude/skills/web-access/scripts/check-deps.sh

# Manually trigger a search + fetch workflow
# (AI assistant would do this automatically)
```

---

## Troubleshooting Guide for Developers

### Proxy Won't Start

```bash
# Check logs
cat /tmp/cdp-proxy.log

# Common causes:
# 1. Port 3456 in use: lsof -i :3456
# 2. Chrome not running or debugging disabled
# 3. Node.js version < 22: node --version

# Solutions:
pkill -f cdp-proxy.mjs
# Fix issue (upgrade Node, enable Chrome debugging)
node scripts/cdp-proxy.mjs
```

### Tab Operations Timeout

```bash
# Probable cause: Page taking > 30s to load
# Solution: 
# 1. Check page in Chrome manually
# 2. Consider pre-loading with dummy /navigate
# 3. Increase timeout in cdp-proxy.mjs (careful: breaks latency expectations)
```

### Site-Specific Failures

1. **Check site pattern file**: `references/site-patterns/{domain}.md`
2. **Verify DOM structure**: Use `/eval` with `console.log` equivalent
3. **Check for JavaScript rendering**: Use `/screenshot` to see rendered state
4. **Review error messages**: CDP often includes specific failure reasons in response

---

## Performance Considerations

### Proxy Performance Profile

- **Tab creation**: ~500ms (load wait)
- **Simple /eval**: ~50-100ms (just JS execution)
- **Navigation**: 1-5s (depends on page load time)
- **Screenshot**: ~200-500ms (render + encode)
- **/scroll + lazy-load**: ~800ms (scroll + wait buffer)

### Optimization Tips

- **Batch operations**: Combine multiple /eval calls when possible
- **Lazy evaluation**: Only screenshot what's visible; use /eval for off-screen content
- **Parallel tabs**: Use multiple targetIds to parallelize independent tasks
- **Avoid re-navigation**: Reuse tabs when possible; new tab = new session cost

### Memory & Connection

- Chrome maintains session state per targetId
- Long-running tabs accumulate memory; close after use
- Proxy maintains ~100 concurrent targetIds without issue
- WebSocket auto-reconnects on transient failures

---

## Documentation Maintenance

This file should be updated when:

- ✅ New proxy endpoints are added
- ✅ Core architecture changes
- ✅ Major site patterns emerge
- ✅ New development tools or workflows introduced
- ✅ Error patterns or debugging tips discovered

**Update frequency**: As-needed; review quarterly for staleness.

---

## Related Documents

- **SKILL.md**: User-facing skill guide (browsing philosophy, tool selection, site patterns)
- **README.md**: Installation & quickstart (user-focused)
- **references/cdp-api.md**: Low-level API reference
- **references/site-patterns/*.md**: Domain-specific operation guides

---

## Quick Reference: Common Tasks

### Check If Proxy Is Running

```bash
curl -s http://localhost:3456/health
# Success: { "status": "ok", "targets": N }
```

### List Open Tabs

```bash
curl -s http://localhost:3456/targets | jq '.[] | { id: .id, url: .url }'
```

### Execute Code on a Page

```bash
curl -s -X POST "http://localhost:3456/eval?target=abc123" \
  -d 'document.querySelectorAll("a").length'
```

### Extract Structured Data

```bash
curl -s -X POST "http://localhost:3456/eval?target=abc123" \
  -d 'JSON.stringify(Array.from(document.querySelectorAll(".item")).map(e => ({ title: e.textContent, href: e.href })))'
```

### Navigate to a New URL

```bash
curl -s "http://localhost:3456/navigate?target=abc123&url=https://example.com/page2"
```

### Close a Tab

```bash
curl -s "http://localhost:3456/close?target=abc123"
```

---

**Last Updated**: 2026-04-24  
**Maintained by**: AI assistants extending web-access  
**License**: MIT (same as parent project)
