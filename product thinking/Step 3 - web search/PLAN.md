# Web Search POC - Execution Plan

## Overview

Build web search RAG capabilities incrementally on top of the existing chat POC (Steps 1 & 2). Each phase delivers working, testable functionality.

**Core Strategy:** Start with "always search" mode to establish the pipeline, then add intelligence. Prioritize visibility into every stage.

---

## Phase 0: Foundation Verification & Fresh Docs

**Goal:** Ensure existing chat POC is solid and get current documentation.

**Tasks:**
- Verify Steps 1 & 2 work: start backend/frontend, send message, get streaming response
- Check current git status, ensure clean state
- Web search for fresh documentation:
  - "Tavily API documentation 2025" - understand request/response format
  - "Express.js Server-Sent Events best practices" - review SSE patterns
  - "OpenRouter tool calling with Claude" - understand tool/function calling
- Commit checkpoint: `git commit -m "Phase 0: Verified foundation"`

**Test:**
```bash
curl http://localhost:3000/health
# Should return: {"status":"ok"}

# Frontend should load and allow sending messages
```

**Success:** Can explain Tavily API format, existing chat works flawlessly.

---

## Phase 1: Tavily API Integration (Backend Only)

**Goal:** Get Tavily API key, create isolated search service, test with curl.

**Tasks:**
- Get Tavily API key from app.tavily.com (free tier: 1000 requests/month)
- Add to `backend/.env`: `TAVILY_API_KEY=tvly-xxx...`
- Create `backend/services/tavily.js`:
  - `searchWeb(query, maxResults)` function
  - POST to `https://api.tavily.com/search`
  - Return: `{results: [{title, url, content, score}], metadata: {searchTime}}`
- Add health check: `GET /health/tavily` - test API connectivity
- Add debug endpoint: `POST /api/search-direct` - raw search (no LLM)
- Comprehensive logging: `[TAVILY]` category for all search operations

**Test:**
```bash
# Health check
curl http://localhost:3000/health/tavily
# Should return: {"connected": true, "apiKey": "configured"}

# Direct search
curl -X POST http://localhost:3000/api/search-direct \
  -H "Content-Type: application/json" \
  -d '{"query": "latest AI news", "maxResults": 3}'
# Should return: {results: [...], searchTime: 285}
```

**Logs should show:**
```
[TAVILY] Searching for: "latest AI news"
[TAVILY] Retrieved 3 results in 285ms
[TAVILY] Top result: "Article Title" (score: 0.94)
```

**Commit:** `git commit -m "Phase 1: Tavily API integration"`

---

## Phase 2: Basic Search Endpoint (Always Search, No Citations)

**Goal:** Create `/api/chat-with-search` endpoint that searches, injects sources into context, gets LLM response.

**Tasks:**
- New endpoint: `POST /api/chat-with-search`
- Flow for EVERY request (no decision logic yet):
  1. Extract user's last message
  2. Call Tavily API with query (use message as-is, no reformulation)
  3. Take top 2 results (hardcoded for now)
  4. Format sources: `"Source 1 (domain.com): [content]"`
  5. Inject into system message before calling OpenRouter
  6. Return normal streaming response (no citation parsing yet)
- Log every stage: `[SEARCH-FLOW]` category
- Track timing: search latency separate from LLM latency

**Request format:**
```json
{
  "messages": [{"role": "user", "content": "What's happening with AI?"}],
  "searchEnabled": true
}
```

**Response:** Normal SSE stream (sources in context, but invisible to user for now)

**Test:**
```bash
curl -X POST http://localhost:3000/api/chat-with-search \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "What is Anthropic doing?"}],
    "searchEnabled": true
  }'
```

**Logs should show:**
```
[SEARCH-FLOW] Query: "What is Anthropic doing?"
[TAVILY] Retrieved 5 results in 287ms
[SEARCH-FLOW] Selected top 2 sources
[CONTEXT] Original tokens: 45, added: 892, total: 937
[OPENROUTER] Sending request with augmented context
```

**Success:** Response quality improves with web context (compare same question with/without search).

**Commit:** `git commit -m "Phase 2: Basic search-augmented chat"`

---

## Phase 3: Frontend Search Toggle & Source Display

**Goal:** Add UI controls and display retrieved sources (no citations yet).

**Tasks:**
- Add search controls to frontend:
  - Checkbox: "Enable Web Search"
  - Number input: "Max Sources" (1-5, default: 2)
- Modify API call to send `searchEnabled` and `maxSources` config
- Create `SourcesPanel.jsx` component:
  - Display retrieved sources with title, URL, score
  - Visual ranking (1st, 2nd, 3rd with score bars)
  - Collapsible panel
- Update backend to return sources in metadata:
  ```json
  {
    "content": "response text",
    "sources": [{title, url, score, content}],
    "searchMetadata": {latency, resultsCount}
  }
  ```
- Frontend logs: `[SEARCH-UI]` category

**Test:**
- Enable search toggle
- Send query: "What's new with Claude?"
- Should see: sources panel with 2 results, titles, URLs, scores
- Disable toggle, send query: no sources panel (works like Steps 1&2)

**Success:** Can see which web sources were retrieved, ranked by relevance.

**Commit:** `git commit -m "Phase 3: Search toggle and source display"`

---

## Phase 4: Citation Generation & Display

**Goal:** LLM generates citations, frontend displays them inline with source links.

**Tasks:**
- Update system prompt to request citations:
  ```
  "Answer using provided sources. Cite sources using [1], [2], [3] notation.
  Each [N] should correspond to Source N in the provided list."
  ```
- Backend: After LLM response, extract citations:
  - Regex: `/\[(\d+)\]/g` to find all `[N]` markers
  - Map to sources: `[1]` → sources[0], `[2]` → sources[1]
  - Attach citation metadata to message
- Frontend: Create `CitationLink.jsx`:
  - Render `[1]` as clickable link
  - Click → scroll to and highlight that source in panel
- Display source list below message with full URLs

**Test:**
- Send query: "What are the latest Anthropic models?"
- Response should contain: "Claude 4.5[1] and extended thinking[2]..."
- Click [1]: highlights first source in panel
- See source list at bottom with URLs

**Success:** Every claim is traceable to a source, citations are interactive.

**Commit:** `git commit -m "Phase 4: Citations and source linking"`



---

## Phase 6: Query Reformulation

**Goal:** Transform natural questions into optimized search queries.

**Tasks:**
- Web search: "best practices for search query reformulation" - understand patterns
- Create `reformQuery(originalQuery)` function:
  - Extract key entities and intent
  - Add temporal keywords if needed ("latest", "2025")
  - Remove conversational fluff
  - Example: "What's happening with the economy?" → "US economy latest news 2025"
- Two approaches (pick one):
  - **Simple:** Keyword extraction + temporal detection (regex-based)
  - THIS ONE: **LLM-based:** Quick LLM call to reformulate (adds ~100ms)
- Display in UI:
  - Original query
  - Reformed query
  - Method used (simple/LLM)
- Log: `[QUERY-REFORM] "original" → "reformed"`

**Test:**
```bash
# Test reformulation endpoint
curl -X POST http://localhost:3000/debug/reform-query \
  -H "Content-Type: application/json" \
  -d '{"query": "What is happening with climate change?"}'
# Returns: {"original": "...", "reformed": "climate change latest developments 2025"}
```

**Frontend should show:**
```
Original: "What's happening with climate change?"
Reformed: "climate change latest developments 2025"
```

**Success:** Search queries are optimized for better retrieval.

**Commit:** `git commit -m "Phase 6: Query reformulation"`

---

## Phase 8: Context Augmentation Visualization

**Goal:** Show exactly what gets added to the prompt.

**Tasks:**
- Create `ContextDiff.jsx` component:
  - "Before search" section: show original messages only
  - "After search" section: show messages + injected sources
  - Character/token count for each
  - Visual separation (different background colors)
  - Expandable/collapsible for readability
- Backend: Return both `originalPrompt` and `augmentedPrompt` in metadata
- Display token delta: "+892 tokens from web sources"

**Test:**
- Send query with search enabled
- Expand context diff panel
- Should see:
  - Original: [User messages: 245 tokens]
  - Augmented: [User messages: 245 + Sources: 892 = 1,137 tokens]
  - Clear visual of injected content

**Success:** Complete transparency into prompt augmentation.

**Commit:** `git commit -m "Phase 8: Context augmentation visualization"`

---

## Phase 9: Polish & Edge Cases

**Goal:** Handle failures gracefully, improve UX, update docs.

**Tasks:**
- Error handling:
  - No Tavily API key: clear error with setup instructions
  - Search API timeout: fallback to no-search response
  - Zero results: show warning, continue without search
  - All sources below threshold: skip augmentation
- UX improvements:
  - Loading states: "Searching..." → "Found 3 sources..." → "Generating..."
  - Empty states: helpful messages when no sources
  - Keyboard shortcuts: Toggle search with keyboard
- Update README.md with:
  - Web search section
  - Setup instructions (Tavily API key)
  - Feature overview
  - Cost implications
- Update LEARNING_LOG.md with insights:
  - RAG pipeline stages
  - Context augmentation mechanics
  - Citation pattern observations
  - Cost vs quality tradeoffs discovered

**Test edge cases:**
- Invalid API key: helpful error message
- Query with no results: graceful degradation
- Very long sources: truncation works correctly
- Network timeout: doesn't hang frontend

**Success:** Robust, user-friendly search experience with complete documentation.

**Commit:** `git commit -m "Phase 9: Polish and edge cases"`

---

## Testing Strategy (Throughout All Phases)

**Backend self-testing:**
- Every endpoint curl-testable without frontend
- Health checks for each external service
- Debug endpoints for isolated testing
- Comprehensive logging for autonomous debugging

**Frontend verification:**
- Each UI component works in isolation
- Search can be toggled on/off without breaking
- Compare responses: same query with/without search
- All panels collapsible/expandable

**Integration validation:**
- Full pipeline trace in logs: decision → search → rank → inject → cite
- Cost tracking accurate (verify against API usage)
- Citations map correctly to sources (click through)
- Works well with existing thinking tokens feature (Steps 1&2)

---

## Rollback Strategy

Each phase commits working code. To rollback:
```bash
git log --oneline  # Find last good commit
git reset --hard <commit-hash>
```

Keep commits atomic: one phase = one commit.

---

## Success Metrics

**By Phase 5:** Functional search-augmented chat with citations
**By Phase 7:** Intelligent search decisions
**By Phase 9:** Production-quality learning POC

**Final capability:** Ask "What are the latest AI regulations?" and get:
- ✅ Smart decision to search (temporal query)
- ✅ Reformed query for better results
- ✅ 3 relevant sources retrieved and ranked
- ✅ Context augmented with +1000 tokens
- ✅ Response with citations [1][2][3]
- ✅ Clickable sources for verification
- ✅ Full cost/latency analytics
- ✅ Complete understanding of RAG pipeline

---

## Notes for AI Coding Agent

- **Pause points:** After each phase, wait for user confirmation before proceeding
- **Fresh docs:** Web search at start of Phases 1, 6, and 7 for current documentation
- **Self-test:** Use curl and logs to verify each phase independently
- **Refer to SPEC.md:** For detailed tech decisions, architecture, and what to skip
- **Logging discipline:** Every significant action gets a categorized log entry
- **Commit hygiene:** Short messages, atomic changes, clean history

