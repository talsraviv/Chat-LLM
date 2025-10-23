# Web Search LLM POC - Build Specification

## Project Context & Learning Goals

**Primary Goal:** Build on the existing chat POC to deeply understand how web search augmentation transforms LLMs from static to dynamic knowledge systems—the architectural shift from parametric to non-parametric knowledge.

**Learning Philosophy:** "Build to learn" by adding web search RAG (Retrieval-Augmented Generation) to your working chat interface. Success means understanding the multi-stage pipeline (query → search → retrieval → ranking → context injection → generation with citations).

**Key Concepts to Internalize:**
- Context augmentation: how web content gets injected into LLM prompts
- Query reformulation: transforming natural questions into search queries
- Retrieval and ranking: finding and prioritizing relevant content
- Source grounding: how citations reduce hallucinations
- The fundamental shift: separating knowledge storage from knowledge generation
- Cost tradeoffs: search latency vs response quality vs API costs

## Success Criteria

You'll know this POC is successful when:

1. **Search Decision Works:** You can see when/why the system decides to search vs answer from memory
2. **Query Reformulation Visible:** You observe how your question gets transformed into search queries
3. **Context Injection Clear:** You see exactly what web content gets added to the prompt
4. **Citations Traceable:** Each claim links back to specific sources you can verify
5. **You Understand RAG:** You can explain the full pipeline from user query to cited answer
6. **Cost Impact Clear:** You understand the latency/cost tradeoff of adding web search

## What to Build: Incremental Addition to Existing POC

### Core Features (MUST HAVE)

**1. Search Toggle & Controls**
- Checkbox to enable/disable web search
- Search strategy selector: "Always search" vs "Auto-decide" vs "Manual trigger"
- Number of results to fetch (1-5 sources)
- Default: search OFF (maintains current behavior)

**2. Query Analysis & Reformulation Display**
- Visual indicator showing: "Analyzing if search needed..."
- Display the decision: ✅ "Searching" vs ❌ "Using memory only"
- Show the reformulated search query (your question → optimized keywords)
- Reasoning display: "Why searching: [temporal/factual/knowledge gap]"

**3. Source Retrieval & Ranking Panel**
- Collapsible panel showing retrieved sources
- Each source shows: Title, URL, snippet, relevance score
- Visual ranking (1st, 2nd, 3rd) with scores
- Indication of which sources were selected for context

**4. Context Augmentation Visualization**
- "Before search" prompt preview (your messages only)
- "After search" prompt preview (messages + injected sources)
- Character/token count comparison
- Clear visual separation of user content vs retrieved content

**5. Response with Inline Citations**
- Answer text with citation markers [1], [2], [3]
- Clickable citations that highlight the source in the panel
- Source list at bottom with full URLs
- Visual distinction: cited claims vs model's own synthesis

**6. Search Analytics Dashboard**
- Query → Search → Results → Selection → Tokens → Cost flow
- Search latency breakdown (API call, content fetch, ranking)
- Cost comparison: with search vs without search
- Cumulative: searches performed, sources used, avg relevance

### What's Already Built (Leverage This)

✅ **From Steps 1 & 2:**
- Working Express backend with OpenRouter integration
- React frontend with real-time updates
- SSE streaming infrastructure (can stream citations progressively)
- Debug panels and logging infrastructure
- Message history management
- Token tracking and cost estimation

**Incremental Changes Needed:**
- Add search decision logic (backend or LLM-based)
- Integrate web search API (new backend service)
- Parse and rank search results (backend)
- Inject sources into context (backend)
- Display citations in UI (frontend)
- Add search visualization panels (frontend)

## Technology Stack & Decisions

### Continue Using (No Changes)

**✅ Frontend:** React + Vite
- **Why:** Already working, add new components for search UI
- **Addition:** SearchPanel, CitationLink, ContextDiff components

**✅ Backend:** Node.js + Express  
- **Why:** Already configured, easy to add search endpoint
- **Addition:** `/api/chat-with-search` endpoint, search service module

**✅ LLM Provider:** OpenRouter
- **Why:** Already working, supports models with search capabilities
- **Models:** Continue with Claude (can use tool calling for search)

### New Technology Decisions

#### **Web Search API (Choose One)**

**OPTION A: Tavily API** ⭐ RECOMMENDED
- **Pros:** 
  - Designed specifically for AI/RAG use cases
  - Returns clean, extracted content (not just snippets)
  - Built-in relevance scoring
  - Includes full page content + metadata
  - Simple REST API, good for learning
  - Free tier: 1000 requests/month
- **Cons:**
  - Newer service (less established than Google/Bing)
  - Smaller index than major search engines
- **Learning Value:** HIGH - shows AI-optimized search clearly
- **Cost:** ~$1 per 1000 searches after free tier

**OPTION B: SerpAPI (Google/Bing wrapper)**
- **Pros:**
  - Access to Google's full index
  - Rich snippets and metadata
  - Well-documented, mature service
  - Multiple search engines (Google, Bing, DuckDuckGo)
- **Cons:**
  - Returns raw search results (need to extract content yourself)
  - Requires separate content fetching step
  - More complex pipeline
- **Learning Value:** MEDIUM - teaches full pipeline but more work
- **Cost:** ~$50/month for 5000 searches

**OPTION C: Simple Web Scraping (DIY)**
- **Pros:**
  - Full control and visibility
  - No API costs
  - Learn content extraction primitives
- **Cons:**
  - Rate limiting issues
  - Scraping detection and blocks
  - Content extraction is hard (cleaning HTML)
  - Not reliable for learning focus
- **Learning Value:** HIGH but too much friction
- **Cost:** Free but unreliable

**RECOMMENDATION:** **Tavily API** - best balance of learning value, ease of use, and cost. Shows the primitives clearly without getting lost in scraping complexity.

#### **Search Strategy (Choose One)**

**OPTION A: LLM Tool Calling** ⭐ RECOMMENDED
- **How:** LLM decides when to search via tool/function calling
- **Pros:**
  - Model naturally determines when search helps
  - Matches production patterns (Claude, ChatGPT approach)
  - Can do multi-step: search → refine → search again
- **Cons:**
  - Adds one LLM call before main response
  - Slightly more complex flow
- **Learning Value:** HIGH - teaches agentic behavior
- **Implementation:** Use Claude's tool calling with `web_search` function

**OPTION B: Keyword Detection**
- **How:** Backend checks for temporal keywords ("today", "latest", "current")
- **Pros:**
  - Simple, deterministic, no extra LLM calls
  - Fast decision
- **Cons:**
  - Misses nuanced cases
  - Brittle (lots of edge cases)
- **Learning Value:** LOW - too simplistic
- **Implementation:** Regex/keyword matching in backend

**OPTION C: Always Search**
- **How:** Every query triggers search
- **Pros:**
  - Simplest implementation
  - Consistent behavior
- **Cons:**
  - Wastes API calls on "What's 2+2?" type queries
  - Slower responses
- **Learning Value:** MEDIUM - good for initial testing
- **Implementation:** Just call search API every time

**RECOMMENDATION:** **LLM Tool Calling** - best reflects production systems and teaches the agentic decision-making primitive. Start with "Always search" for testing, then add tool calling.

#### **Content Ranking (Choose One)**

**OPTION A: Search API Built-in Ranking**
- **How:** Use relevance scores from Tavily/SerpAPI directly
- **Pros:**
  - Zero implementation effort
  - Already optimized
- **Cons:**
  - Black box (can't learn how it works)
- **Learning Value:** LOW
- **Implementation:** Just sort by `score` field

**OPTION B: Simple Text Similarity** ⭐ RECOMMENDED
- **How:** Compare query keywords to content (TF-IDF style)
- **Pros:**
  - Understandable algorithm
  - Shows basic ranking primitive
  - No ML dependencies
- **Cons:**
  - Less accurate than embeddings
- **Learning Value:** HIGH - teaches ranking fundamentals
- **Implementation:** ~50 lines of code

**OPTION C: Embedding-based Semantic Search**
- **How:** Embed query + results, rank by cosine similarity
- **Pros:**
  - Most accurate
  - Matches production RAG systems
- **Cons:**
  - Requires embedding API (OpenAI, Cohere)
  - Adds complexity and cost
  - Can obscure the learning
- **Learning Value:** MEDIUM - important primitive but can overwhelm
- **Implementation:** Use OpenAI embeddings API

**RECOMMENDATION:** **Start with API built-in ranking** to get working quickly, then **optionally add simple text similarity** to see ranking primitives. Skip embeddings for this POC unless specifically interested.

### Storage & State

**✅ Continue:** In-memory (no persistence)
- Search results stored in message metadata temporarily
- Sources attached to assistant messages
- No caching (each query searches fresh)

**Future:** Could add source caching by URL to reduce redundant fetches

## Architecture Overview

```
┌────────────────────────────────────────────────────────────────────────┐
│                         FRONTEND (React)                               │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [Search Controls]                                                     │
│   • Enable/Disable Toggle                                              │
│   • Strategy: Always | Auto | Manual                                   │
│   • Max Sources: 1-5                                                   │
│                                                                        │
│  ┌──────────────────────┐  ┌─────────────────────────────────┐       │
│  │ 🔍 Search Analysis   │  │  📚 Retrieved Sources           │       │
│  │                      │  │                                 │       │
│  │ Decision: ✅ Search  │  │  1. [Score: 0.94] ████████████ │       │
│  │ Reason: Temporal     │  │     "Article title..."          │       │
│  │ Query: "GDP 2025 Q4" │  │     domain.com                  │       │
│  │                      │  │                                 │       │
│  │ Original:            │  │  2. [Score: 0.87] ████████▒▒▒  │       │
│  │ "What's the GDP?"    │  │     "Another source..."         │       │
│  └──────────────────────┘  │     example.org                 │       │
│                            │                                 │       │
│                            │  ✓ Selected for context         │       │
│                            │  ▢ Below relevance threshold    │       │
│                            └─────────────────────────────────┘       │
│                                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐ │
│  │ 📝 Context Augmentation (Before → After)                        │ │
│  │                                                                  │ │
│  │  BEFORE: [User msgs: 245 tokens]                                │ │
│  │  AFTER:  [User msgs: 245 + Sources: 892 = 1,137 tokens]        │ │
│  │                                                                  │ │
│  │  ⚡ Added 892 tokens of web content to context                  │ │
│  └─────────────────────────────────────────────────────────────────┘ │
│                                                                        │
│  💬 [Message Display with Citations]                                  │
│                                                                        │
│      "The U.S. GDP for Q4 2024 was $28.6T[1], showing                │
│       3.2% growth[2] compared to the previous quarter."              │
│                                                                        │
│      Sources:                                                         │
│      [1] Bureau of Economic Analysis - bea.gov/...                   │
│      [2] Federal Reserve Report - federalreserve.gov/...            │
│                                                                        │
│  [Search Analytics]                                                   │
│   Query→Search(285ms)→Fetch(412ms)→Rank(23ms)→Context(+892tok)      │
│   Cost: +$0.0089 search | +$0.0134 extra tokens = $0.0223 total     │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
                                    │ HTTP/SSE
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                    BACKEND (Express + Node)                            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  POST /api/chat-with-search                                           │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │ 1. SEARCH DECISION                                           │    │
│   │    • Parse user query                                        │    │
│   │    • Check search config (enabled? strategy?)               │    │
│   │    • If "Auto": Call LLM to decide (tool calling)           │    │
│   │    • If "Always": Proceed to search                         │    │
│   │    • Output: shouldSearch (boolean) + reason                │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                        │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │ 2. QUERY REFORMULATION                                       │    │
│   │    • Original: "What's happening with the economy?"          │    │
│   │    • Reformed: "US economy latest news 2025"                │    │
│   │    • Method: LLM call or simple keyword extraction           │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                        │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │ 3. WEB SEARCH (Tavily API)                                   │    │
│   │    • POST to Tavily with reformed query                      │    │
│   │    • Receive: [{title, url, content, score}, ...]           │    │
│   │    • Log: "Retrieved 5 results in 285ms"                     │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                        │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │ 4. RANKING & SELECTION                                       │    │
│   │    • Sort by relevance score (from Tavily)                   │    │
│   │    • Or: Calculate text similarity to query                  │    │
│   │    • Select top N results (user configurable)                │    │
│   │    • Filter: Remove below threshold (e.g., score < 0.6)     │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                        │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │ 5. CONTEXT ASSEMBLY                                          │    │
│   │    • Format sources:                                         │    │
│   │      "Source 1 (nytimes.com): [content excerpt]"             │    │
│   │      "Source 2 (reuters.com): [content excerpt]"             │    │
│   │    • Build augmented prompt:                                 │    │
│   │      System: "Answer using provided sources, cite with [N]"  │    │
│   │      Sources: [formatted sources]                            │    │
│   │      Messages: [conversation history]                        │    │
│   │      User: [current question]                                │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                        │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │ 6. LLM GENERATION WITH CITATIONS                             │    │
│   │    • Send augmented prompt to OpenRouter                     │    │
│   │    • Stream response with citation markers                   │    │
│   │    • Parse citations from response                           │    │
│   │    • Attach source metadata to message                       │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                        │
│  Logging Categories:                                                  │
│   [SEARCH-DECISION] Auto-decided to search (reason: temporal query)   │
│   [QUERY-REFORM] "what's GDP" → "US GDP 2025 latest"                 │
│   [SEARCH-API] Tavily returned 5 results in 285ms                     │
│   [RANKING] Top result: score=0.94 "BEA GDP Report"                  │
│   [CONTEXT] Added 892 tokens of source content                        │
│   [CITATION] Response includes 3 citations                            │
│   [COST] Search: $0.009, Extra tokens: $0.013                        │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
                                    │ HTTPS
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                         EXTERNAL SERVICES                              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  Tavily Search API                                                     │
│   • POST /search                                                       │
│   • Returns: results[], search_metadata                               │
│   • Each result: {title, url, content, score, published_date}        │
│                                                                        │
│  OpenRouter → Claude                                                   │
│   • Same as current setup                                             │
│   • Now receives augmented context                                    │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘

DATA FLOW EXAMPLE:

User Query: "What's the latest on AI regulation?"
                    ↓
[1] Search Decision: ✅ Yes (reason: temporal "latest")
                    ↓
[2] Query Reform: "AI regulation news 2025"
                    ↓
[3] Tavily Search API:
    - Result 1: "EU AI Act Updates" (score: 0.96)
    - Result 2: "US AI Safety Rules" (score: 0.89)
    - Result 3: "China AI Guidelines" (score: 0.82)
                    ↓
[4] Select Top 2 (threshold: 0.85)
                    ↓
[5] Build Context:
    "Source 1 (europa.eu): The EU AI Act was updated in January 2025..."
    "Source 2 (whitehouse.gov): New US AI safety requirements..."
    + User's question
                    ↓
[6] LLM Response:
    "The latest AI regulation developments include the EU AI Act 
    updates in January 2025[1] and new US safety requirements[2]..."
    
    Sources:
    [1] EU AI Act - europa.eu/...
    [2] US AI Safety - whitehouse.gov/...
```

## What's IN SCOPE

**✅ Must Include:**

**Backend Implementation:**
- `/api/chat-with-search` endpoint (separate from `/api/chat`)
- Search decision logic (start simple: always search, then add auto-decision)
- Tavily API integration (search + content retrieval)
- Query reformulation (LLM-based or keyword extraction)
- Simple ranking (use Tavily scores, optionally add text similarity)
- Context assembly (format sources + inject into prompt)
- Citation extraction from LLM response
- Comprehensive logging: decision → search → rank → inject → cite

**Frontend Implementation:**
- Search toggle and controls panel
- Search decision display ("Why searching: temporal query")
- Query reformulation display (before → after)
- Retrieved sources panel (collapsible, ranked list)
- Context augmentation diff ("Before: X tokens → After: Y tokens")
- Message display with inline citations [1], [2], [3]
- Clickable citations that highlight sources
- Source list at bottom of messages
- Search analytics: latency breakdown, cost comparison

**Learning Features:**
- Visual pipeline: Query → Decision → Search → Rank → Inject → Generate
- Compare responses: same question with/without search
- Cost breakdown: base response vs search-augmented
- Source relevance visualization (score bars)
- Token count impact of context injection
- Citation traceability (click [1] → highlights source)

**Observable Behavior:**
- Log every pipeline stage with timing
- Show reformulated queries vs original
- Display relevance scores for each source
- Indicate which sources made it into context
- Track: searches performed, sources used, citations generated
- Cost per search + cost per extra token

## What's OUT OF SCOPE

**❌ Explicitly Skip:**

**No Advanced Search Features:**
- Multi-query search (generating multiple queries per question)
- HyDE (Hypothetical Document Embeddings)
- Recursive search (search → read result → search again)
- Search result caching or deduplication
- Image/video search (text only)
- Real-time news alerts or monitoring

**No Semantic Search Complexity:**
- Embedding models and vector databases
- Cross-encoder reranking
- Hybrid search (sparse + dense vectors)
- Custom trained retrieval models
- Query expansion or augmentation

**No Source Verification:**
- Fact-checking across sources
- Source reliability scoring
- Bias detection
- Content freshness validation beyond dates
- Duplicate content detection

**No Advanced Citations:**
- Multi-hop reasoning with source chains
- Confidence scoring per claim
- Contradiction detection between sources
- Source aggregation or synthesis
- Alternative source suggestions

**No Production Features:**
- API key rate limiting
- Source content caching
- Search result persistence
- User search history
- A/B testing search strategies
- Search analytics dashboard
- Cost controls or budgets

**No Own Infrastructure:**
- Web crawler or scraper
- Content extraction pipeline (HTML → clean text)
- Search index building
- Ranking algorithm training
- Distributed search

**No Multi-turn Search Complexity:**
- Conversational search refinement
- Follow-up question handling with context
- Search result threading across conversation
- Dynamic source prioritization based on conversation

## AI Agent Self-Sufficiency Features

### Enhanced Logging Strategy

**Backend search pipeline logs:**
```javascript
// Decision phase
console.log('[SEARCH-DECISION] Analyzing query:', userQuery);
console.log('[SEARCH-DECISION] Strategy:', strategy); // 'always', 'auto', 'manual'
console.log('[SEARCH-DECISION] Result:', shouldSearch ? 'YES' : 'NO');
console.log('[SEARCH-DECISION] Reason:', reason); // 'temporal', 'factual', 'skip'

// Reformulation phase
console.log('[QUERY-REFORM] Original:', originalQuery);
console.log('[QUERY-REFORM] Reformed:', reformedQuery);
console.log('[QUERY-REFORM] Method:', 'llm' | 'keyword-extract');

// Search API phase
console.log('[SEARCH-API] Calling Tavily with query:', reformedQuery);
console.log('[SEARCH-API] Retrieved', results.length, 'results in', latency, 'ms');
console.log('[SEARCH-API] Results:', results.map(r => ({title: r.title, score: r.score})));

// Ranking phase
console.log('[RANKING] Sorting by relevance scores');
console.log('[RANKING] Top result:', results[0].title, 'score:', results[0].score);
console.log('[RANKING] Selected', selectedCount, 'of', results.length, 'sources');
console.log('[RANKING] Threshold:', threshold, 'Lowest selected score:', lowestScore);

// Context injection phase
console.log('[CONTEXT] Original prompt tokens:', originalTokens);
console.log('[CONTEXT] Source content tokens:', sourceTokens);
console.log('[CONTEXT] Total augmented tokens:', totalTokens);
console.log('[CONTEXT] Injected sources:');
sources.forEach((s, i) => console.log(`  [${i+1}] ${s.title} (${s.tokens} tokens)`));

// Citation phase
console.log('[CITATION] Detected', citationCount, 'citations in response');
console.log('[CITATION] Citations:', citations); // [1, 2, 1, 3]
console.log('[CITATION] Unique sources cited:', uniqueSources);
```

**Frontend search event logs:**
```javascript
console.log('[SEARCH-CONFIG] Enabled:', enabled, 'Strategy:', strategy, 'Max sources:', maxSources);
console.log('[SEARCH-DECISION] Received decision:', decision, 'Reason:', reason);
console.log('[SEARCH-RESULTS] Received', count, 'results');
console.log('[SEARCH-SELECT] User selected source', index, 'for viewing');
console.log('[CITATION-CLICK] User clicked citation', citationNum, '→ highlighting source', sourceIndex);
```

### Health Check Endpoints

```javascript
// GET /health/search - Test search API connectivity
// Returns: { tavilyConnected: true, apiKey: 'configured', testQuery: {...} }

// GET /health/search/test - Perform actual test search
// Returns: { query: 'test', resultCount: 5, latency: 234, sources: [...] }

// POST /debug/search-decision - Test decision logic
// Body: { query: "What's the weather?" }
// Returns: { shouldSearch: false, reason: 'simple factual', reformedQuery: null }
```

### Curl-Testable Endpoints

```bash
# Test search API directly (no LLM)
curl -X POST http://localhost:3000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query": "latest AI news", "maxResults": 3}'

# Test full pipeline with search
curl -X POST http://localhost:3000/api/chat-with-search \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "What happened today?"}],
    "searchConfig": {"enabled": true, "strategy": "always", "maxSources": 3}
  }'

# Test without search (should work like before)
curl -X POST http://localhost:3000/api/chat-with-search \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "What is 2+2?"}],
    "searchConfig": {"enabled": false}
  }'

# Test search decision only
curl -X POST http://localhost:3000/debug/should-search \
  -H "Content-Type: application/json" \
  -d '{"query": "What is quantum computing?", "strategy": "auto"}'
```

### Debug Panel Enhancements

**Add search-specific debug info:**
- Search decision timeline (when decision was made, how long)
- Query reformulation (original → reformed, method used)
- Search API response (raw results JSON)
- Ranking visualization (scores, selection threshold)
- Context diff (before/after augmentation)
- Citation mapping (which [N] maps to which source)
- Cost breakdown (search API + extra tokens)

### Clear Error Messages

```javascript
// No Tavily API key
"❌ TAVILY_API_KEY not set. Add to backend/.env file. Get key: app.tavily.com"

// Search API failed
"❌ Search failed: ${error.message}. Check API key is valid and has credits."

// No results found
"⚠️ Search returned 0 results for query: '${query}'. Try reformulating question."

// All results below threshold
"⚠️ No sources met relevance threshold (${threshold}). Answering without search."

// Citation parsing failed
"⚠️ Could not parse citations from response. Sources available but not linked."
```

## Technical Implementation Details

### Search Decision Logic

**Option A: Always Search (Start Here)**
```javascript
const shouldSearch = searchConfig.enabled && searchConfig.strategy === 'always';
const reason = 'Strategy set to always search';
```

**Option B: Auto-Decide via LLM Tool Calling**
```javascript
// First LLM call: should we search?
const toolResponse = await callLLM({
  messages: [{ role: 'user', content: query }],
  tools: [{
    name: 'web_search',
    description: 'Search the web for current information. Use for: temporal queries (today, latest, current), recent events, factual lookups needing verification.',
    parameters: { query: 'string' }
  }]
});

const shouldSearch = toolResponse.tool_calls?.some(t => t.name === 'web_search');
const reformedQuery = toolResponse.tool_calls?.[0]?.arguments?.query || query;
```

### Tavily API Integration

```javascript
// Search request
const tavilyResponse = await fetch('https://api.tavily.com/search', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    api_key: process.env.TAVILY_API_KEY,
    query: reformedQuery,
    search_depth: 'basic', // or 'advanced' for more results
    max_results: searchConfig.maxSources || 3,
    include_raw_content: false, // true if you want full page content
    include_images: false
  })
});

// Response format
{
  "results": [
    {
      "title": "Article Title",
      "url": "https://example.com/article",
      "content": "Clean extracted content from the page...",
      "score": 0.94,
      "published_date": "2025-01-15"
    }
  ],
  "search_metadata": {
    "search_time": 0.285
  }
}
```

### Context Assembly

```javascript
// Format sources for injection
const formattedSources = selectedSources.map((source, idx) => 
  `Source ${idx + 1} (${new URL(source.url).hostname}):\n${source.content}\n`
).join('\n---\n');

// Build augmented prompt
const augmentedMessages = [
  {
    role: 'system',
    content: `You are a helpful assistant. Answer questions using the provided sources below. 
    Cite sources using [1], [2], [3] notation. If the sources don't contain relevant information, say so.
    
    Sources:
    ${formattedSources}`
  },
  ...conversationHistory,
  { role: 'user', content: userQuery }
];
```

### Citation Extraction

```javascript
// After LLM responds, extract citations
const citationPattern = /\[(\d+)\]/g;
const citationsInText = [...response.matchAll(citationPattern)].map(m => parseInt(m[1]));

// Build citation metadata
const citationList = citationsInText
  .filter((v, i, a) => a.indexOf(v) === i) // unique
  .map(num => ({
    number: num,
    source: selectedSources[num - 1], // 1-indexed
    title: selectedSources[num - 1]?.title,
    url: selectedSources[num - 1]?.url
  }));

// Attach to message
const messageWithCitations = {
  role: 'assistant',
  content: response,
  citations: citationList,
  sources: selectedSources,
  searchMetadata: {
    query: reformedQuery,
    resultsCount: allResults.length,
    selectedCount: selectedSources.length,
    searchLatency: searchTime,
    decision: searchDecision
  }
};
```

## Testing Checklist

**Basic Functionality:**
- [ ] Search toggle OFF: works exactly like Steps 1 & 2 (no regression)
- [ ] Search toggle ON: triggers search for queries
- [ ] "Always search" strategy: searches every query
- [ ] "Auto-decide" strategy: searches temporal/factual queries only
- [ ] Tavily API returns results (check logs for 200 status)
- [ ] Query reformulation visible in debug panel
- [ ] Sources displayed with titles, URLs, scores
- [ ] Top N sources selected based on config
- [ ] Sources injected into context (see augmented prompt)
- [ ] Response includes citation markers [1], [2], [3]
- [ ] Citations link to correct sources
- [ ] Source list appears at message bottom

**Learning Validation:**
- [ ] Can explain when/why system decides to search
- [ ] Can describe how query gets reformulated  
- [ ] Understands relevance ranking (scores)
- [ ] Can trace source content → context → response
- [ ] Recognizes citation pattern in responses
- [ ] Sees token count increase from injected sources
- [ ] Understands cost impact of web search

**Observable Behavior:**
- [ ] Backend logs show full pipeline: decision → search → rank → inject
- [ ] Search latency logged separately from LLM latency
- [ ] Relevance scores displayed for each source
- [ ] Context diff shows token count before/after
- [ ] Citations clickable and highlight sources
- [ ] Search analytics show cumulative stats

**Comparison Testing:**
- [ ] Same question with search OFF vs ON shows different responses
- [ ] Search ON provides more current/accurate information
- [ ] Citations verify claims (click through to sources)
- [ ] Cost with search is higher (quantify the delta)

**Edge Cases:**
- [ ] Query with no good search results: graceful degradation
- [ ] Search API timeout: fallback to no-search response
- [ ] All sources below relevance threshold: skip augmentation
- [ ] Response with no citations: sources shown but not cited
- [ ] Very long search results: truncated appropriately

## Common Pitfalls & Solutions

**Search API Rate Limits:**
- Tavily free tier: 1000 requests/month
- SerpAPI: 100 requests/month (free)
- Solution: Log search count, warn when approaching limit
- Cache search results by query (optional optimization)

**Context Window Overflow:**
- 5 sources × 200 tokens each = 1000 tokens of context
- Plus conversation history can exceed model limits
- Solution: Truncate oldest messages or source content
- Monitor total token count before sending

**Citation Mismatch:**
- LLM might cite [5] when only 3 sources provided
- Or use different citation format
- Solution: Validate citations against source count
- Add clear citation instructions in system prompt

**Relevance Threshold Too High:**
- If threshold = 0.9, might exclude all sources
- Results in search executed but no augmentation
- Solution: Dynamic threshold or min 1 source guarantee
- Log when threshold filters out all results

**Query Reformulation Degrades Quality:**
- Original: "What's the latest on X?"
- Reformed: "X" (loses temporal signal)
- Solution: Preserve temporal keywords
- Or skip reformulation, use original query

**Cost Explosion:**
- Every search adds ~$0.01 + token costs
- 100 searches = $1-2 in API costs
- Solution: Disable auto-search during testing
- Use manual trigger mode for experimentation

## What Good Looks Like

When this POC is complete, you should be able to:

1. **Toggle search on:** See immediate shift to search-augmented responses
2. **Observe the pipeline:** Watch decision → search → rank → inject → cite in real-time
3. **Trust the citations:** Click [1] and verify the claim against the source
4. **Compare costs:** Understand search adds $0.01-0.03 per query + 500-1500 extra tokens
5. **Explain RAG:** Describe the full context augmentation process with confidence

**Example Learning Session:**

```
Query: "What's the latest on Anthropic's new models?"

WITHOUT SEARCH:
- Response time: 2.3s
- Token count: 156 output
- Cost: $0.0023
- Content: Generic info from training data (outdated)
- Citations: None

WITH SEARCH (Always):
- Search decision: ✅ Always enabled
- Query reform: "What's the latest on Anthropic's new models?" 
  → "Anthropic new models 2025 latest news"
- Search API: 3 results in 287ms
  1. [0.96] "Anthropic Announces Claude 4.5" - techcrunch.com
  2. [0.89] "Claude Extended Thinking Released" - anthropic.com
  3. [0.81] "Anthropic Model Comparison" - arstechnica.com
- Selected: Top 2 (threshold: 0.85)
- Context injection: +1,247 tokens from sources
- Response time: 3.8s (search: 0.3s, LLM: 3.5s)
- Token count: 223 output + 1,247 context = 1,470 total
- Cost: $0.0088 search + $0.0187 tokens = $0.0275 total
- Content: Current info about Claude 4.5 and extended thinking
- Citations: [1][2] with links to verify

INSIGHT: Search adds 1.5s latency and 12× cost, but provides
current, verifiable information. For temporal queries, the tradeoff
is worth it. For evergreen content, skip search to save cost/time.
```

## README Updates

**After implementing, update main README with:**

```markdown
## Web Search Integration (Step 3) 🔍

Transform static chat into a dynamic knowledge engine with web search!

**New Features:**
- 🔍 Web search toggle: Access real-time information
- 🧠 Smart search decisions: Auto-detect when search helps
- 📊 Query reformulation: See how questions become search queries
- 📚 Source ranking: Visualize relevance scores
- 🔗 Inline citations: Every claim linked to sources
- 📈 Search analytics: Cost, latency, and relevance metrics

**Try It:**
1. Enable "Web Search" toggle
2. Choose strategy: "Always" or "Auto-decide"
3. Set max sources (1-5)
4. Ask a current question: "What's happening with AI regulation?"
5. Watch the pipeline: decision → search → rank → inject → cite
6. Click citations [1], [2] to verify sources

**Learning Points:**
- Context augmentation: web content injected into LLM prompt
- RAG primitives: retrieve → rank → generate with grounding
- Search increases cost 5-10× but provides current, verifiable info
- Citations reduce hallucinations through source grounding
- Query reformulation improves search relevance

**Tech Stack:**
- Search API: Tavily (AI-optimized web search)
- Strategy: LLM tool calling for smart decisions
- Ranking: Relevance scores from search API
- Citations: Inline [N] markers linked to sources
```

## Cost Estimation

**Per Query With Search:**
- Tavily API: ~$0.001 per search
- Search decision (if auto): ~$0.001 LLM call
- Context tokens (~1000 extra): ~$0.003 input tokens
- Response generation: ~$0.015 output tokens (normal)
- **Total: ~$0.020 per search-augmented query**

**Without Search:**
- Context tokens (messages only): ~$0.001
- Response generation: ~$0.015
- **Total: ~$0.016 per normal query**

**Delta: +$0.004 (25% increase) for search capability**

**Monthly Costs (100 queries):**
- No search: $1.60
- With search: $2.00
- Difference: $0.40

**This is acceptable for a learning POC with moderate usage.**

## Environment Variables Needed

```bash
# Backend .env file additions
TAVILY_API_KEY=tvly-xxxxxxxxxxxxxxxxxxxxx  # Get from app.tavily.com
SEARCH_ENABLED=true                         # Global toggle
SEARCH_MAX_RESULTS=3                        # Default max sources
SEARCH_RELEVANCE_THRESHOLD=0.7              # Min score to include
```

## Final Notes

This spec builds incrementally on Steps 1 & 2 while adding deep visibility into web search RAG primitives. Every feature serves the learning goal: understanding how context augmentation transforms static LLMs into dynamic knowledge systems.

**The focus is ruthlessly on core RAG mechanics:**
- Query analysis and reformulation
- Web search and content retrieval
- Relevance ranking and selection
- Context injection and augmentation
- Generation with source grounding
- Citation extraction and display

Everything else is deferred to future phases. This keeps scope tight and learning focused.

**Remember:** The goal isn't to build production search—it's to build deep intuition for how RAG works at the primitive level. If you understand this POC, you understand the fundamental architectural shift that makes Claude with search, ChatGPT with browsing, and Perplexity possible.

The key learning: **separating knowledge storage (web) from knowledge generation (LLM)** unlocks dynamic, verifiable, and current AI systems without expensive retraining.

