# Extended Thinking POC - Execution Plan

## Overview

Build extended thinking capabilities incrementally on top of Step 1's working chat interface. Each phase delivers testable value and can stand alone if we pause.

**Refer to SPEC.md for:** Feature details, architecture diagrams, technical requirements, what's in/out of scope.

**This plan covers:** Order of operations to build it efficiently with minimal friction.

---

## Phase 0: Foundation Verification

**Goal:** Ensure Step 1 codebase is solid, committed, and easy to roll back to.

**Tasks:**
1. Verify current chat works: Start backend, start frontend, send message, confirm streaming works
2. Check git status in `chat-learning-poc/` directory
3. Commit current working state if uncommitted changes exist
4. Create git branch: `feature/extended-thinking` (makes rollback trivial)
5. Document current baseline: "At this commit, basic streaming chat works perfectly"

**Deliverable:** Clean git state with working baseline tagged/committed.

**Test:** 
- `curl http://localhost:3000/health` returns 200
- Send "Hello" in UI, get streaming response
- Git shows clean working tree or all changes committed

---

## Phase 1: Research & Documentation

**Goal:** Get fresh API documentation so we're working with current Anthropic specs, not stale LLM knowledge.

**Tasks:**
1. Web search: "Anthropic Claude extended thinking API documentation"
2. Web search: "OpenRouter Anthropic thinking parameter support"
3. Find and read:
   - Anthropic's official thinking parameter structure
   - OpenRouter's documentation on passing thinking parameters
   - SSE event format for `thinking_delta` vs `text_delta`
   - Content block structure (start/delta/stop events)
4. Note any differences from what's described in SPEC.md (APIs change!)
5. Verify minimum thinking budget (should be 1024 tokens per docs)

**Deliverable:** Accurate understanding of current API requirements, documented in comments or notes.

**Test:** Can answer: "What exact JSON structure does OpenRouter expect for the thinking parameter?"

---

## Phase 2: Backend - Add Thinking Parameter Support

**Goal:** Backend can receive thinking config from frontend and pass it to OpenRouter, but keep it simple (thinking OFF by default, everything else unchanged).

**Tasks:**
1. Modify `/api/chat` endpoint to accept optional `thinkingConfig` in request body
2. Add conditional logic: if `thinkingConfig.enabled === true`, add `thinking` object to OpenRouter request
3. Structure thinking object per fresh docs: `{ type: "enabled", budget_tokens: <number> }`
4. Add validation: clamp budget between 1024 and 15000
5. Add logging: `[THINKING] Enabled with budget: X tokens` (only when enabled)
6. If thinking disabled, request should be identical to Step 1 (no regression)

**Deliverable:** Backend accepts thinking config and forwards to API correctly.

**Test (curl):**
```bash
# With thinking
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Test"}], "thinkingConfig":{"enabled":true,"budget":2000}}'

# Without thinking (should work like before)
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Test"}]}'
```

Check backend logs show `[THINKING]` only for first request.

---

## Phase 3: Verify Thinking API Response

**Goal:** Confirm OpenRouter/Anthropic returns thinking content blocks correctly before building frontend parsing.

**Tasks:**
1. Use curl from Phase 2 with thinking enabled
2. Manually inspect SSE stream in terminal output
3. Verify you see events like:
   - `content_block_start` with `type: "thinking"`
   - `thinking_delta` events with reasoning text
   - `signature_delta` events
   - `content_block_start` with `type: "text"`
   - `text_delta` events with answer
4. Document the actual event sequence in terminal logs
5. If events don't match expectations, troubleshoot (model name, API key permissions, etc.)

**Deliverable:** Backend successfully receives and logs thinking content blocks from API.

**Test:** Terminal shows distinct thinking text appearing before answer text, logged with `[THINKING-DELTA]` and `[TEXT-DELTA]` prefixes.

**Troubleshooting:** If no thinking blocks appear, verify model is `anthropic/claude-3.7-sonnet` or `anthropic/claude-sonnet-4-5` (not haiku).

---

## Phase 4: Frontend - Add Thinking Controls (Isolated)

**Goal:** Add UI controls for thinking without hooking them up to functionality yet. Get the UI component working in isolation.

**Tasks:**
1. Create new component area in App.jsx header (near existing debug toggle)
2. Add state: `const [thinkingEnabled, setThinkingEnabled] = useState(false)`
3. Add state: `const [thinkingBudget, setThinkingBudget] = useState(4000)`
4. Add state: `const [selectedModel, setSelectedModel] = useState('anthropic/claude-3.7-sonnet')`
5. Build UI elements:
   - Checkbox: "Enable Extended Thinking"
   - Range slider: "Thinking Budget" (1024-15000, step 100)
   - Dropdown: Model selector (claude-3.7-sonnet, claude-sonnet-4-5)
6. Display current values in UI (e.g., "Budget: 4,000 tokens")
7. Style consistently with existing UI (simple, functional)

**Deliverable:** Thinking controls visible and interactive (even if they don't do anything yet).

**Test:** 
- Toggle checkbox, see state update in React DevTools
- Drag slider, see budget value change
- Switch model dropdown, see selection update
- Controls look clean and match existing UI style

---

## Phase 5: Frontend - Wire Up Thinking Config to API

**Goal:** Send thinking config to backend when enabled, maintain backward compatibility when disabled.

**Tasks:**
1. Modify `handleSend()` function to include thinkingConfig in fetch body
2. Structure: `{ messages: [...], thinkingConfig: { enabled: bool, budget: number, model: string } }`
3. If thinking disabled, omit thinkingConfig (keep request identical to Step 1)
4. Add console log: `[THINKING-CONFIG] Enabled: X, Budget: Y, Model: Z`
5. Don't change SSE parsing yet—response will have thinking but we'll ignore it for now

**Deliverable:** Frontend sends thinking config to backend, backend logs show it's received.

**Test:** 
- Enable thinking, send message, check browser console shows `[THINKING-CONFIG]`
- Check backend logs show `[THINKING] Enabled with budget: X`
- Disable thinking, send message, logs should show no thinking-related output
- Chat still works (answer displays normally even if thinking is in response)

---

## Phase 6: Frontend - Parse Thinking vs Text Streams

**Goal:** Update SSE parser to distinguish thinking_delta from text_delta events and handle content blocks correctly.

**Tasks:**
1. Review SSE parsing code in App.jsx `handleSend()` function
2. Add content block tracking:
   - `currentBlockIndex` (tracks which block: 0=thinking, 1=text)
   - `currentBlockType` (tracks type: "thinking" or "text")
3. Handle new event types:
   - `content_block_start`: Set currentBlockType, log block start
   - `content_block_delta` with `thinking_delta`: Append to thinking text
   - `content_block_delta` with `text_delta`: Append to answer text
   - `content_block_delta` with `signature_delta`: Store signature
   - `content_block_stop`: Log block completion
4. Maintain separate accumulation strings: `thinkingContent` and `answerContent`
5. Add detailed logging for each event type
6. For now, just log thinking content—don't display it yet

**Deliverable:** SSE parser correctly separates thinking from answer text, logged distinctly.

**Test:**
- Enable thinking, send "Why are primes infinite?"
- Browser console shows:
  - `[CONTENT-BLOCK] thinking started at index 0`
  - Multiple `[SSE-THINKING]` logs with reasoning text
  - `[CONTENT-BLOCK] thinking completed`
  - `[CONTENT-BLOCK] text started at index 1`
  - Multiple `[SSE-TEXT]` logs with answer text
- Answer still displays correctly in UI (thinking is logged but not shown yet)

---

## Phase 7: Frontend - Display Thinking Panel

**Goal:** Create collapsible thinking display component that shows reasoning before the answer.

**Tasks:**
1. Create new component: `ThinkingBlock.jsx`
   - Props: `thinking` (string), `isExpanded` (bool), `onToggle` (function)
   - Renders collapsible panel with monospace text
   - Use `<details>` element or CSS toggle (keep simple)
   - Style: Gray background, smaller font, clear "Model's Reasoning" header
2. Modify message rendering in App.jsx:
   - Track which messages have thinking blocks
   - Store thinking separately from answer in message object
   - Render ThinkingBlock above ChatMessage when thinking exists
3. Update message state structure:
   - Add `thinkingContent` field to assistant messages
   - Keep `content` field for answer (backward compatible)
4. Wire up streaming: As `thinking_delta` events arrive, update thinking panel in real-time

**Deliverable:** Thinking displays in collapsible panel above answer, streams live.

**Test:**
- Enable thinking, send query
- See gray thinking panel appear first
- Watch reasoning text stream in character by character
- Panel is collapsible (can hide/show)
- Then see answer panel appear below with normal styling
- Answer streams after thinking completes

---

## Phase 8: Frontend - Token Counter & Cost Display

**Goal:** Show real-time breakdown of thinking vs output tokens and cost estimate.

**Tasks:**
1. Track token counts during streaming:
   - Estimate thinking tokens: `thinkingContent.length / 4` (rough approximation)
   - Estimate output tokens: `answerContent.length / 4`
2. Display in header or near thinking controls:
   - "Thinking: X | Output: Y | Total: Z tokens"
   - "Estimated cost: $0.0XX"
3. Use Anthropic pricing (hardcoded for simplicity):
   - Input: ~$3/1M tokens
   - Output: ~$15/1M tokens
   - Calculate: `(thinkingTokens + outputTokens) * (15/1000000)`
4. Update counter live as tokens stream in
5. Show percentage: "92% thinking tokens" when ratio is notable

**Deliverable:** Live token breakdown with cost estimate visible during streaming.

**Test:**
- Enable thinking with 5000 budget
- Send query, watch counter increment in real-time
- Final display shows: "Thinking: ~4,200 | Output: ~300 | Total: ~4,500"
- Cost estimate is reasonable (around $0.06-0.08 for that usage)
- Compare with different budgets (1K vs 10K) and see cost difference

---

## Phase 9: Debug Panel - Thinking Event Tracking

**Goal:** Enhance existing debug panel to show thinking-specific SSE events and content block timeline.

**Tasks:**
1. Add new debug panel section: "Content Blocks"
   - Shows timeline of block start/stop events
   - Displays: Block index, type, start time, token count
2. Enhance SSE event viewer:
   - Distinguish `thinking_delta` (green) vs `text_delta` (blue) in event list
   - Show signature chunks separately (yellow)
   - Display content block context with each delta
3. Add "Signature" field display (in collapsed/expandable section)
   - Show the full signature string
   - Add tooltip: "Cryptographic verification for multi-turn tool use"
4. Show thinking budget vs actual usage:
   - "Budget: 5,000 | Used: 4,234 (85%)"

**Deliverable:** Debug panel provides deep visibility into thinking mechanics.

**Test:**
- Enable debug panel and thinking
- Send query
- See content block timeline showing:
  - Block 0 (thinking): started at 14:23:01, completed at 14:23:08
  - Block 1 (text): started at 14:23:08, completed at 14:23:11
- SSE events clearly color-coded by type
- Signature field visible (even though it's opaque)

---

## Phase 10: Model Switching & Comparison

**Goal:** Support switching between Claude 3.7 (full thinking) and Claude 4.5 (thinking summary), demonstrate billing asymmetry.

**Tasks:**
1. Wire up model selector dropdown to actually change the model in API requests
2. Pass selected model to backend in request
3. Backend uses model from request (with fallback to default)
4. Add visual indicator of which model was used for each message
5. Optional: Add side-by-side comparison mode
   - Send same query to both models simultaneously
   - Display responses in two columns
   - Show thinking text length difference (3.7 full, 4.5 summary)
   - Show that both have similar cost despite different visible text

**Deliverable:** Can switch models and observe thinking text differences.

**Test:**
- Send "Why infinite primes?" to Claude 3.7, note thinking text length
- Send same query to Claude 4.5, note thinking text is shorter (summary)
- Verify both still work, both show thinking panel
- Token counts in usage should be similar (both generate full thinking internally)
- If side-by-side implemented: visually compare the two responses

---

## Phase 11: Edge Cases & Polish

**Goal:** Handle edge cases gracefully, add helpful guardrails, clean up rough edges.

**Tasks:**
1. Budget validation:
   - Auto-clamp to 1024 minimum with warning log
   - Auto-clamp to max_tokens maximum with warning log
   - Show warning in UI if budget adjusted
2. Error handling:
   - If model doesn't support thinking, show clear error
   - If thinking fails (API error), fall back gracefully
   - Display error messages in UI, not just console
3. Conversation persistence with thinking:
   - Verify multi-turn works (Anthropic auto-strips thinking from context)
   - Log what's sent vs received to demonstrate stripping behavior
4. UI polish:
   - Ensure thinking panel doesn't jump/jitter during streaming
   - Auto-scroll works with both thinking and answer panels
   - Thinking toggle disabled during streaming (prevent mid-stream changes)
5. Code cleanup:
   - Add comments explaining thinking-specific logic
   - Extract thinking parsing into named functions
   - Ensure logging is clean and consistent

**Deliverable:** Polished, robust implementation handling edge cases well.

**Test:**
- Try budget of 500 (should warn and use 1024)
- Try budget of 50000 (should warn and cap)
- Toggle thinking mid-conversation, verify it works
- Send 3-4 messages in a row, verify thinking doesn't break multi-turn
- Check logs show thinking blocks stripped from subsequent requests
- Try disabling thinking after using it, verify backward compatibility

---

## Phase 12: Documentation & Commit

**Goal:** Document what was built, update README, commit working implementation.

**Tasks:**
1. Update `chat-learning-poc/README.md`:
   - Add "Extended Thinking" section (see template in SPEC.md)
   - Document new features and how to use them
   - Add screenshots or descriptions of UI changes
2. Update `LEARNING_LOG.md`:
   - Document insights about thinking tokens vs output tokens
   - Note SSE event sequence for thinking responses
   - Capture "aha moments" about cost implications
3. Test the full flow one more time end-to-end
4. Commit changes with clear message: "Add extended thinking support (Phase 2)"
5. Optional: Tag release: `v0.2-extended-thinking`

**Deliverable:** Clean, documented, committed implementation ready for next phase.

**Test:**
- Fresh checkout would work following updated README
- LEARNING_LOG captures key insights
- Git history is clean and descriptive

---

## Success Criteria (Overall)

When all phases complete, you should be able to:

✅ Toggle thinking on/off and see immediate difference
✅ Adjust budget slider and observe reasoning depth changes  
✅ Watch thinking stream before answer in real-time
✅ See token breakdown showing thinking vs output split
✅ Calculate cost impact of different budgets
✅ Switch between Claude 3.7 and 4.5 models
✅ View detailed SSE events in debug panel
✅ Explain why a short answer can cost 10× more (hidden thinking)
✅ Trace a request from button click → thinking generation → answer display

## Notes for AI Coding Agent

**Commit Hygiene:** Commit after each phase that works. This lets us roll back easily if something breaks.

**Testing First:** Before moving to next phase, verify current phase works with both thinking ON and OFF.

**Logging is Critical:** Add detailed logs at each phase. The user can't see your screen, so logs are how they understand what's happening.

**Web Search Timing:**
- Phase 1: Get fresh API docs
- Phase 3: If events don't match expectations, search for updated formats
- Phase 10: If model switching has issues, search for OpenRouter model naming

**Don't Skip Phases:** Each builds on the previous. Trying to jump ahead will cause integration headaches.

**Pause Points:** Natural stopping points where we have working value:
- After Phase 3: Backend supports thinking (testable via curl)
- After Phase 7: Full thinking display works in UI
- After Phase 9: Complete with debug visibility
- After Phase 12: Polished and documented

**Communication Style:** 
- Explain what you're doing before each phase
- Show logs/outputs after implementing
- Point out interesting observations (e.g., "Notice how thinking tokens arrive before text tokens")
- Surface learnings as you go





