# Extended Thinking POC - Build Specification

## Project Context & Learning Goals

**Primary Goal:** Build on the existing chat POC to deeply understand how extended thinking/reasoning works at the primitive level—how thinking tokens differ from output tokens, how they're streamed, counted, billed, and managed across conversation turns.

**Learning Philosophy:** "Build to learn" by adding extended thinking capabilities to your working chat interface. Success means understanding the two-phase generation process (thinking → output), token type distinctions, cost implications, and state management challenges.

**Key Concepts to Internalize:**
- How thinking tokens are generated before output tokens (two-phase generation)
- Difference between visible thinking (Anthropic) vs hidden thinking (OpenAI)
- Token counting: thinking tokens vs output tokens and billing asymmetries
- Streaming mechanics: `thinking_delta` vs `text_delta` events
- State management: when thinking blocks persist vs get stripped
- Cost control: thinking budgets and their impact on response quality
- The tradeoff between thinking time and answer quality

## Success Criteria

You'll know this POC is successful when:

1. **Visible Thinking Works:** You can toggle thinking on/off and see the model's reasoning stream in real-time before the answer
2. **You Understand Token Economics:** You can explain why a short answer might cost 10× more than a long one (hidden thinking tokens)
3. **Budget Impact is Clear:** You can adjust thinking budget and observe the effect on reasoning depth and response quality
4. **State Management Makes Sense:** You understand when thinking blocks need to be preserved (tool use) vs stripped (regular chat)
5. **You Can Trace a Request:** From button click through thinking generation → answer generation → display, understanding every primitive

## What to Build: Incremental Addition to Existing POC

### Core Features (MUST HAVE)

**1. Thinking Toggle & Budget Control**
- Checkbox/toggle to enable/disable extended thinking
- Slider or input to set thinking budget (1K-15K tokens)
- Visual indicator when thinking is active
- Default: thinking OFF (matches current behavior)

**2. Dual-Stream Display**
- Separate visual sections for thinking vs answer
- Thinking section: Collapsible panel showing reasoning in real-time
- Answer section: Final response (existing message display)
- Clear visual distinction (thinking = gray/muted, answer = normal)
- Thinking streams first, then answer streams (sequential)

**3. Token Breakdown Visibility**
- Live counter showing: thinking tokens | output tokens | total tokens
- Cost estimate based on token counts (using Anthropic pricing)
- Display cumulative thinking vs output token ratio
- Show "hidden cost" when thinking budget is high but output is short

**4. Model Comparison**
- Quick toggle between Claude models that support thinking:
  - `claude-3-7-sonnet` (shows full thinking text)
  - `claude-sonnet-4-5` (shows thinking summary, bills for full)
- Side-by-side comparison mode showing both responses
- Clear labeling of which model and thinking budget was used

**5. Enhanced Debug Panel**
- SSE event stream showing `thinking_delta` vs `text_delta` events
- Content block tracking (when thinking block starts/ends)
- Signature field display (Anthropic's cryptographic verification)
- Request payload showing the `thinking` parameter structure

### What's Already Built (Leverage This)

✅ **From Step 1:**
- Working Express backend with OpenRouter integration
- SSE streaming infrastructure
- Message history management
- React frontend with real-time updates
- Debug panels showing requests/events
- Token estimation logic

**Incremental Changes Needed:**
- Add `thinking` parameter to API requests (backend)
- Parse thinking vs text content blocks (frontend)
- Update UI to display thinking section (frontend)
- Add thinking controls to settings area (frontend)
- Extend debug panel to show thinking-specific events (frontend)

## Technology Stack & Decisions

### Continue Using (No Changes)

**✅ Frontend:** React + Vite + inline styles
- **Why:** Already working, familiar, no need to change
- **Addition:** Add collapsible thinking panel component

**✅ Backend:** Node.js + Express
- **Why:** Already working, easy to add thinking parameter
- **Addition:** Modify OpenRouter request to include `thinking` config

**✅ LLM Provider:** OpenRouter
- **Why:** Already configured, supports Anthropic models
- **Models to Use:**
  - `anthropic/claude-3.7-sonnet` - Returns full thinking text
  - `anthropic/claude-sonnet-4-5` - Returns thinking summary (more current)
  - Both accessible through same OpenRouter API

**✅ Storage:** In-memory state (no persistence yet)
- **Why:** Keeps it simple, focus on primitives not persistence
- **Note:** Thinking blocks temporarily stored in message array while streaming

### New Additions

**Thinking Display Component**
- Simple collapsible panel (no fancy libraries)
- Uses basic HTML `<details>` element or CSS toggle
- Shows thinking text in monospace font for readability

**Token Counter Component**  
- Live updating display of token counts
- Simple calculation based on SSE event data
- Cost estimation using hardcoded Anthropic pricing

**Settings Panel Enhancement**
- Add thinking toggle (checkbox)
- Add budget slider (range input 1024-15000)
- Add model selector (dropdown)
- Keep styling consistent with existing UI

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND (React)                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [Thinking Controls]                                            │
│   • Enable/Disable Toggle                                       │
│   • Budget Slider (1K-15K)                                      │
│   • Model Selector                                              │
│                                                                 │
│  ┌────────────────────┐  ┌──────────────────────┐             │
│  │ 🧠 Thinking Block  │  │  💬 Message Display  │             │
│  │ (Collapsible)      │  │  (Existing)          │             │
│  │ • Streams first    │  │  • Streams second    │             │
│  │ • Monospace font   │  │  • Regular styling   │             │
│  │ • Can collapse     │  │  • Full message      │             │
│  └────────────────────┘  └──────────────────────┘             │
│                                                                 │
│  [Token Counter]                                                │
│   Thinking: 3,421 | Output: 287 | Total: 3,708                │
│   Cost: ~$0.042  [92% thinking tokens]                         │
│                                                                 │
│  [Enhanced Debug Panel]                                         │
│   SSE Events: thinking_delta vs text_delta                     │
│   Content blocks: #0 (thinking), #1 (text)                     │
│   Signature: WaUjzkypQ2mUEVM36O2Tx...                         │
│                                                                 │
└──────────────────┬──────────────────────────────────────────────┘
                   │ HTTP/SSE
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND (Express + Node)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  POST /api/chat                                                 │
│   • Receive: messages + thinkingConfig                         │
│   • Add to payload:                                            │
│     {                                                           │
│       "thinking": {                                             │
│         "type": "enabled",                                      │
│         "budget_tokens": 5000                                   │
│       }                                                          │
│     }                                                            │
│   • Forward SSE stream with both:                              │
│     - thinking_delta events (reasoning)                        │
│     - text_delta events (answer)                               │
│                                                                 │
│  Logging:                                                       │
│   [THINKING] Budget: 5000 tokens                               │
│   [THINKING] Received thinking block start                     │
│   [THINKING] Streaming 127 thinking deltas                     │
│   [TEXT] Received text block start                             │
│   [TEXT] Streaming 43 text deltas                              │
│                                                                 │
└──────────────────┬──────────────────────────────────────────────┘
                   │ HTTPS
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                OPENROUTER → ANTHROPIC CLAUDE                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Models Available:                                              │
│   • claude-3.7-sonnet (full thinking text)                     │
│   • claude-sonnet-4-5 (thinking summary)                       │
│                                                                 │
│  Response Structure:                                            │
│   Stream chunks containing:                                     │
│   1. content_block_start: type="thinking"                      │
│   2. thinking_delta: incremental reasoning                     │
│   3. signature_delta: verification string                      │
│   4. content_block_stop (thinking complete)                    │
│   5. content_block_start: type="text"                          │
│   6. text_delta: incremental answer                            │
│   7. content_block_stop (text complete)                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

STATE MANAGEMENT PRIMITIVES:

┌─────────────────────────────────────────────────────────────────┐
│ Message Array (in memory)                                       │
├─────────────────────────────────────────────────────────────────┤
│ [                                                               │
│   {                                                             │
│     role: "user",                                               │
│     content: "Why are there infinite primes?"                   │
│   },                                                            │
│   {                                                             │
│     role: "assistant",                                          │
│     content: [                                                  │
│       {                                                         │
│         type: "thinking",                                       │
│         thinking: "Let me approach this step by step...",       │
│         signature: "WaUjzkypQ2mUEVM..."                        │
│       },                                                        │
│       {                                                         │
│         type: "text",                                           │
│         text: "There are infinitely many primes because..."     │
│       }                                                         │
│     ]                                                           │
│   }                                                             │
│ ]                                                               │
│                                                                 │
│ NOTE: For non-tool conversations, thinking blocks are           │
│ automatically stripped by Anthropic on subsequent turns.        │
│ We'll demonstrate this by logging what gets sent vs received.  │
└─────────────────────────────────────────────────────────────────┘
```

## What's IN SCOPE

**✅ Must Include:**

**Backend Changes:**
- Add `thinkingConfig` parameter to `/api/chat` endpoint
- Parse thinking config from request: `{ enabled: boolean, budget: number }`
- Conditionally add `thinking` object to OpenRouter request
- Log thinking-related events separately (`[THINKING]` prefix)
- Forward thinking content blocks in SSE stream

**Frontend Changes:**
- Add thinking controls panel (toggle + budget slider + model selector)
- Create `ThinkingBlock` component (collapsible, monospace text)
- Modify SSE parser to distinguish `thinking_delta` vs `text_delta`
- Track content blocks separately (thinking in block 0, text in block 1)
- Display signature field in debug panel
- Add token breakdown counter
- Add cost estimation display
- Update message state to handle content arrays (not just strings)

**Learning Features:**
- Side-by-side comparison mode (same query, different budgets/models)
- "Thinking vs Output" ratio visualization
- Collapsible thinking (focus on answer, expand to see reasoning)
- Clear labeling of what came from thinking vs output

**Observable Behavior:**
- Log when thinking block starts/ends
- Log thinking token count vs output token count
- Display signature field (even though it's opaque)
- Show content block indices in debug panel
- Clear visual separation of thinking stream vs text stream

## What's OUT OF SCOPE

**❌ Explicitly Skip:**

**No Tool Use:**
- Don't implement function calling or tool use
- Thinking block preservation is complex with tools
- Focus on simple chat first, tools can be later phase

**No Persistence of Thinking Blocks:**
- Don't save thinking to localStorage
- Don't worry about conversation export with thinking
- Keep thinking ephemeral (matches Anthropic's auto-stripping behavior)

**No Advanced Thinking Features:**
- No adaptive thinking budget (auto-adjust based on query complexity)
- No thinking pattern analysis or reasoning chain export
- No "thinking quality" scoring or evaluation
- No retry with different thinking budgets

**No OpenAI o1 Series:**
- Don't implement hidden reasoning models (o1/o3)
- Stick to Anthropic's visible thinking for learning
- OpenAI's hidden reasoning doesn't teach the primitives as well

**No Production Features:**
- No thinking block caching (Anthropic doesn't cache thinking anyway)
- No thinking budget cost controls/alerts
- No user preferences for default thinking settings
- No A/B testing framework for thinking strategies

**No Multi-Turn Thinking Complexity:**
- Don't handle thinking block preservation for tool use
- Don't implement signature verification logic
- Don't handle redacted thinking blocks (safety feature)
- Focus on single-turn thinking → answer flow

**No Fancy Visualizations:**
- No animated reasoning graphs or thought trees
- No syntax highlighting for thinking content
- No markdown rendering in thinking blocks
- Plain text display is sufficient

## AI Agent Self-Sufficiency Features

### Enhanced Logging Strategy

**Backend logging patterns:**
```javascript
// Thinking-specific logs
console.log('[THINKING] Enabled with budget:', budget, 'tokens');
console.log('[THINKING] Using model:', model);
console.log('[THINKING-BLOCK-START] Content block index:', 0);
console.log('[THINKING-DELTA] Token:', thinkingText.substring(0, 30) + '...');
console.log('[SIGNATURE-DELTA] Received signature chunk');
console.log('[THINKING-BLOCK-END] Total thinking:', thinkingTokens, 'tokens');
console.log('[TEXT-BLOCK-START] Content block index:', 1);
console.log('[TEXT-DELTA] Token:', textToken);
console.log('[COMPLETE] Thinking:', thinkingTokens, 'Output:', outputTokens, 'Total:', total);
```

**Frontend logging patterns:**
```javascript
console.log('[THINKING-CONFIG] Enabled:', enabled, 'Budget:', budget);
console.log('[SSE-THINKING] Received thinking_delta, length:', delta.length);
console.log('[SSE-TEXT] Received text_delta, content:', delta);
console.log('[CONTENT-BLOCK] Started block', index, 'type:', type);
console.log('[TOKEN-COUNT] Updated - Thinking:', thinking, 'Output:', output);
```

### Health Check Endpoints (Add to Backend)

```javascript
// GET /health/thinking - Test thinking capability
// Returns: { models: [...], thinkingSupported: true }

// GET /health/cost-estimate - Get current pricing
// Returns: { thinkingTokenPrice: 3.00, outputTokenPrice: 15.00 }
```

### Curl-Testable Endpoints

```bash
# Test thinking with minimal request
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "What is 2+2?"}],
    "thinkingConfig": {"enabled": true, "budget": 2000}
  }'

# Test without thinking (should work like before)
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "Hello"}],
    "thinkingConfig": {"enabled": false}
  }'
```

### Debug Panel Enhancements

**Add thinking-specific debug info:**
- Content block timeline (when each block started/ended)
- Thinking vs text event counts
- Signature field display (with explanation tooltip)
- Token accumulation over time (live graph optional)
- Budget vs actual usage comparison

### Clear Error Messages

```javascript
// No API key
"❌ OPENROUTER_API_KEY not set. Check backend/.env file"

// Thinking not supported by model
"❌ Model ${model} doesn't support thinking. Use claude-3.7-sonnet or claude-sonnet-4-5"

// Budget too low
"⚠️ Thinking budget ${budget} is below minimum 1024 tokens. Increasing to 1024."

// Budget too high
"⚠️ Thinking budget ${budget} exceeds max ${maxTokens}. Capped to ${maxTokens}."
```

## Technical Implementation Details

### Backend Request Modification

**Current request format (Step 1):**
```javascript
{
  model: 'anthropic/claude-3-haiku',
  messages: [...],
  stream: true
}
```

**New request format (Step 2):**
```javascript
{
  model: 'anthropic/claude-3.7-sonnet',  // or claude-sonnet-4-5
  messages: [...],
  stream: true,
  thinking: {
    type: "enabled",        // When thinkingConfig.enabled = true
    budget_tokens: 5000     // From thinkingConfig.budget
  }
}
```

**Conditional logic:**
```javascript
const requestBody = {
  model: req.body.model || 'anthropic/claude-3.7-sonnet',
  messages: req.body.messages,
  stream: true
};

// Only add thinking if enabled
if (req.body.thinkingConfig?.enabled) {
  requestBody.thinking = {
    type: "enabled",
    budget_tokens: req.body.thinkingConfig.budget || 4000
  };
  console.log('[THINKING] Enabled with budget:', requestBody.thinking.budget_tokens);
}
```

### Frontend SSE Parsing Changes

**Current parsing (Step 1):**
```javascript
// Looks for: data.choices[0].delta.content
if (data.choices?.[0]?.delta?.content) {
  appendToken(data.choices[0].delta.content);
}
```

**New parsing (Step 2):**
```javascript
// Track current content block
let currentBlockIndex = null;
let currentBlockType = null;

// Parse SSE event
if (event.type === 'content_block_start') {
  currentBlockIndex = event.index;
  currentBlockType = event.content_block.type;
  console.log('[CONTENT-BLOCK]', currentBlockType, 'started at index', currentBlockIndex);
  
  if (currentBlockType === 'thinking') {
    showThinkingPanel();
  }
}

if (event.type === 'content_block_delta') {
  if (event.delta.type === 'thinking_delta') {
    appendToThinking(event.delta.thinking);
  } else if (event.delta.type === 'text_delta') {
    appendToAnswer(event.delta.text);
  } else if (event.delta.type === 'signature_delta') {
    storeSignature(event.delta.signature);
  }
}

if (event.type === 'content_block_stop') {
  console.log('[CONTENT-BLOCK]', currentBlockType, 'completed');
}
```

### Message State Structure

**Current (Step 1):**
```javascript
messages = [
  { role: "user", content: "Hello" },
  { role: "assistant", content: "Hi there!" }
]
```

**New (Step 2):**
```javascript
messages = [
  { role: "user", content: "Hello" },
  { 
    role: "assistant", 
    content: "Hi there!",  // For display compatibility
    contentBlocks: [       // New: preserve structure
      {
        type: "text",
        text: "Hi there!"
      }
    ]
  },
  { role: "user", content: "Why infinite primes?" },
  {
    role: "assistant",
    content: "There are infinitely many primes...",  // Display text
    contentBlocks: [
      {
        type: "thinking",
        thinking: "Let me prove this using Euclid's method...",
        signature: "WaUjzkypQ2mUEVM..."
      },
      {
        type: "text", 
        text: "There are infinitely many primes..."
      }
    ],
    thinkingTokens: 3421,
    outputTokens: 287,
    model: "claude-3.7-sonnet"
  }
]
```

## Testing Checklist

**Basic Functionality:**
- [ ] Thinking toggle OFF: works exactly like Step 1 (no regression)
- [ ] Thinking toggle ON: shows thinking panel above message
- [ ] Thinking streams before answer (sequential, not simultaneous)
- [ ] Budget slider changes thinking depth (test 1K vs 10K on same query)
- [ ] Token counter shows breakdown (thinking | output | total)
- [ ] Cost estimate updates in real-time during streaming
- [ ] Debug panel shows thinking_delta and text_delta events separately
- [ ] Signature field appears in debug panel
- [ ] Model selector switches between claude-3.7 and claude-4.5

**Learning Validation:**
- [ ] Can explain why thinking tokens appear before output tokens
- [ ] Can describe the SSE event sequence for thinking responses
- [ ] Understands thinking_delta vs text_delta distinction
- [ ] Can calculate cost impact of thinking budget
- [ ] Recognizes when thinking budget was fully used vs underutilized

**Observable Behavior:**
- [ ] Backend logs show `[THINKING]` and `[TEXT]` events distinctly
- [ ] Content block indices logged correctly (0 = thinking, 1 = text)
- [ ] Token counts match between frontend display and backend logs
- [ ] Signature appears in response (even if not validated)

**Edge Cases:**
- [ ] Very low budget (1024): minimal thinking, fast response
- [ ] Very high budget (15000): extensive thinking, slower response
- [ ] Simple query with high budget: thinking underutilized (budget > actual)
- [ ] Complex query with low budget: thinking maxed out (actual = budget)
- [ ] Toggling thinking mid-conversation works correctly

## Common Pitfalls & Solutions

**Content Block Parsing Complexity:**
- Anthropic sends thinking and text as separate content blocks
- Must track block index and type to route deltas correctly
- Solution: Maintain `currentBlockIndex` and `currentBlockType` state during streaming

**Message State Backwards Compatibility:**
- Old messages have `content` as string
- New messages have `content` as array or keep string + add `contentBlocks`
- Solution: Store both `content` (flat text for display) and `contentBlocks` (structured data)

**Token Counting Asymmetry:**
- Claude 4 bills for full thinking but returns summary
- Visible text doesn't match billed tokens
- Solution: Rely on usage object from API, not visible text length

**Thinking Budget Validation:**
- Minimum: 1024 tokens (Anthropic requirement)
- Maximum: Less than `max_tokens` (unless interleaved mode, which we skip)
- Solution: Clamp budget to valid range before sending request

**Signature Field Mystery:**
- It's opaque, can't parse or interpret it
- Required for multi-turn tool use (which we're not implementing)
- Solution: Display it in debug panel with explanation, don't validate it

## What Good Looks Like

When this POC is complete, you should be able to:

1. **Toggle thinking on:** See model "think out loud" before answering
2. **Adjust thinking budget:** Observe how more thinking budget → deeper reasoning
3. **Compare costs:** Understand why extended thinking is expensive (3-10× normal chat)
4. **Trace the stream:** Watch thinking_delta events → text_delta events in debug panel
5. **Explain the primitives:** Two-phase generation, content blocks, token types, signature verification

**Example Learning Session:**

```
Query: "Prove there are infinitely many primes"

Thinking OFF (baseline):
- Response time: 3 seconds
- Output tokens: 245
- Cost: $0.0037
- Answer quality: Good but doesn't show reasoning

Thinking ON (budget: 1024):
- Response time: 6 seconds  
- Thinking tokens: 891
- Output tokens: 198
- Cost: $0.0163 (4.4× more expensive)
- Visible reasoning: Brief outline of Euclid's proof
- Answer quality: More confident, structured

Thinking ON (budget: 8000):
- Response time: 25 seconds
- Thinking tokens: 6,432
- Output tokens: 312
- Cost: $0.0981 (26.5× more expensive)
- Visible reasoning: Detailed exploration, considers alternatives, verifies steps
- Answer quality: Comprehensive, catches subtle points

INSIGHT: More thinking budget doesn't just mean longer responses—
it means the model explores more thoroughly before committing to an answer.
The actual answer might be similar length, but the reasoning depth differs.
```

## README Updates

**After implementing, update main README with:**

```markdown
## Extended Thinking (Phase 2) ✨

Now supports Anthropic's extended thinking feature!

**New Features:**
- 🧠 Toggle thinking on/off to see model reasoning in real-time
- 📊 Thinking budget control (1K-15K tokens)
- 💰 Live cost breakdown: thinking vs output tokens
- 🔍 Enhanced debug: thinking_delta vs text_delta events
- 🤝 Model comparison: Claude 3.7 vs 4.5 thinking modes

**Try It:**
1. Enable "Extended Thinking" toggle
2. Set thinking budget (start with 5000)
3. Ask a reasoning question: "Why are there infinite primes?"
4. Watch the thinking panel stream the model's reasoning
5. Compare cost vs answer quality at different budgets

**Learning Points:**
- Thinking tokens are generated BEFORE output tokens
- More thinking budget → deeper reasoning (not just longer answers)
- Thinking costs ~3× as much as output tokens
- Claude 3.7 shows full thinking, Claude 4.5 shows summary but bills for full
```

## Final Notes

This spec builds incrementally on Step 1 while adding deep visibility into extended thinking primitives. Every feature serves the learning goal: understanding how reasoning models work differently from standard chat models.

The focus is ruthlessly on the core mechanics:
- Two-phase generation (thinking → output)
- Token type distinctions and billing
- Streaming structure (content blocks, deltas, signatures)
- Budget impact on reasoning depth

Everything else is deferred to potential future phases. This keeps the scope tight and the learning focused.

**Remember:** The goal isn't to build a production thinking interface—it's to build deep intuition for how extended thinking works at the primitive level. If you understand this POC, you understand the fundamental shift from reactive chat to deliberative reasoning in LLMs.

