# LLM Chat POC - Execution Plan

**Purpose:** Step-by-step implementation guide for building a streaming LLM chat interface. Follow these phases sequentially - each phase produces a working, testable increment.

**Project Directory:** `chat-learning-poc/`

---

## Context for AI Coding Agent

**Developer's Goal:** Build a minimal but fully functional LLM chat interface to deeply understand web app + LLM integration primitives. This is a learning exercise focused on understanding what actually happens (HTTP requests, JSON payloads, SSE streaming, DOM updates, conversation state management), not building a production system.

**Developer's Background:** Understands user experience, needs to build product intuition by getting hands dirty with code. Can read and understand code, will work with you (AI agent) to build this. Values understanding over abstraction.

**Success Criteria:** If the developer can explain every line of code and why it exists, and the chat interface actually works locally, the learning goal is achieved.

## Architecture Overview

```
Browser (React)                Backend (Node/Express)           OpenRouter API
     │                               │                               │
     │  1. User types & clicks       │                               │
     │  ────────────────────────>    │                               │
     │                               │  2. POST with messages array  │
     │                               │  ──────────────────────────>  │
     │                               │                               │
     │                               │  3. SSE stream chunks back    │
     │                               │  <──────────────────────────  │
     │  4. Stream forwarded          │                               │
     │  <────────────────────────    │                               │
     │  5. Display token by token    │                               │
     │                               │                               │
```

**Key Data Flow:**
- Frontend maintains messages array in React state: `[{role, content}, ...]`
- On send: POST entire array to `/api/chat`
- Backend forwards to OpenRouter with `stream: true`
- Backend reads SSE chunks, forwards each immediately
- Frontend parses chunks, appends text progressively to DOM

## Technology Stack (Recommended)

### Frontend: Vite + React + Tailwind
**Why:** 
- Vite: Instant dev server, no config needed
- React: See state management clearly (useState for messages)
- No Next.js: Too much magic, hides HTTP/routing primitives
- Tailwind: Skip CSS tedium, focus on logic

**Alternative:** Plain HTML/JS/CSS (maximum learning, maximum tedium)

### Backend: Node.js + Express
**Why:**
- Same language as frontend (easier context for AI agent)
- Express is minimal: explicit routes, explicit middleware
- Node streams map naturally to SSE streaming
- 50 lines total for entire backend

**Alternative:** Python Flask (more explicit HTTP, but language switch)

### LLM: OpenRouter
**Why:**
- One API for multiple models
- Familiar OpenAI-compatible format
- Easy model switching for testing

### Storage: In-memory first, localStorage second
**Why:** 
- Simplest possible start
- Add localStorage in 10 minutes if desired
- Skip database completely for POC

## MVP Scope - Build This

### Must Have (Core Learning):
1. **Text input field + send button**
2. **Scrollable message list** (user messages right-aligned blue, assistant left-aligned gray)
3. **Streaming typewriter effect** - see each token appear
4. **Full conversation context** - entire history sent with each request
5. **Backend proxy** - hides API key, forwards to OpenRouter
6. **Basic error handling** - show error messages in UI
7. **Clear conversation button** - reset state to empty

### File Structure:
```
chat-learning-poc/
├── frontend/
│   ├── src/
│   │   ├── App.jsx              # Main component: input, messages, send logic
│   │   ├── ChatMessage.jsx      # Single message bubble component
│   │   ├── useChat.js           # Custom hook: manages messages state, handles fetch/stream
│   │   └── main.jsx             # Entry point
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── server.js                # Express app: /api/chat endpoint only
│   ├── .env                     # OPENROUTER_API_KEY=xxx
│   └── package.json
└── README.md                    # Setup commands, learning notes
```

## Explicitly Skip (Not Learning Goals)

- ❌ User authentication/accounts
- ❌ Database (Postgres, MongoDB, etc.)
- ❌ Multiple simultaneous conversations
- ❌ Message persistence beyond page refresh (initially)
- ❌ Markdown rendering
- ❌ Code syntax highlighting  
- ❌ File/image uploads
- ❌ Model selection UI (hardcode one model)
- ❌ Token counting/cost tracking
- ❌ Rate limiting
- ❌ Retries or timeout handling
- ❌ Production deployment
- ❌ Testing framework
- ❌ TypeScript (adds complexity, use plain JS)
- ❌ State management libraries (Redux, Zustand)
- ❌ WebSockets (SSE is simpler, one-directional)

## Detailed Component Specs

### Frontend: App.jsx
**State:**
```javascript
const [messages, setMessages] = useState([])  // Array of {role, content}
const [input, setInput] = useState('')        // Current input text
const [isLoading, setIsLoading] = useState(false)
```

**Core Functions:**
```javascript
handleSend()  // Add user message, call API, handle stream
handleStream(response)  // Parse SSE, update UI token by token
clearChat()   // Reset messages to []
```

**Render:** 
- Input box (textarea) + send button at bottom
- Scrollable div above with mapped message components
- Loading indicator while streaming
- Error div if request fails

### Backend: server.js
**Single endpoint:** `POST /api/chat`

**Logic:**
1. Extract `messages` array from req.body
2. Construct OpenRouter request:
   ```javascript
   {
     model: "anthropic/claude-3-haiku",  // or gpt-3.5-turbo
     messages: messages,
     stream: true
   }
   ```
3. Set response headers: `Content-Type: text/event-stream`
4. Pipe OpenRouter stream to response
5. Handle errors, send error events

**Environment:**
- `OPENROUTER_API_KEY` in .env file
- CORS enabled for localhost:5173 (Vite default port)

### Data Format
**Message object:**
```javascript
{
  role: "user" | "assistant",
  content: "text string"
}
```

**SSE chunk from OpenRouter:**
```
data: {"choices":[{"delta":{"content":"token"}}]}

```

## AI Agent Self-Sufficiency Design

### For Easy Testing Without Screenshots:
1. **Terminal visibility:**
   - Backend logs every request: `console.log('Received messages:', messages.length)`
   - Backend logs each SSE chunk: `console.log('Forwarding chunk:', chunk)`
   - Frontend logs to browser console: `console.log('Received token:', token)`

2. **Health check endpoint:**
   ```javascript
   GET /health → {status: "ok", timestamp: Date.now()}
   ```

3. **Test endpoint:**
   ```javascript
   GET /test-stream → Sends fake SSE stream to test streaming works
   ```

4. **Curl testable:**
   ```bash
   curl -X POST http://localhost:3000/api/chat \
     -H "Content-Type: application/json" \
     -d '{"messages":[{"role":"user","content":"Hi"}]}'
   ```

5. **Error visibility:**
   - Backend: Send errors as SSE events: `data: {"error": "message"}\n\n`
   - Frontend: Display errors in red div above input

### Running/Testing Flow:
```bash
# Terminal 1: Backend
cd backend && npm install && npm start
# Logs show: "Server on http://localhost:3000"

# Terminal 2: Frontend  
cd frontend && npm install && npm run dev
# Logs show: "Local: http://localhost:5173"

# Terminal 3: Testing
curl http://localhost:3000/health  # Should return JSON
```

## Setup Instructions (for README)

### Prerequisites:
- Node.js 18+
- OpenRouter API key

### Quick Start:
```bash
# Backend
cd backend
npm install express dotenv cors node-fetch
echo "OPENROUTER_API_KEY=your_key_here" > .env
node server.js

# Frontend (new terminal)
cd frontend  
npm create vite@latest . -- --template react
npm install
npm run dev
```

### First Test:
1. Open http://localhost:5173
2. Type "Hello" and click Send
3. Watch terminal logs show request
4. Watch response stream in character by character

## Success Checklist

**Core functionality working:**
- [ ] Can type message and click send
- [ ] Message appears immediately in chat
- [ ] Backend receives request (see terminal log)
- [ ] Streaming response appears token by token
- [ ] Can send follow-up message with context
- [ ] Clear button resets conversation

**Understanding achieved:**
- [ ] Can explain what happens when send is clicked
- [ ] Can explain how streaming works (SSE)
- [ ] Can explain why full history is sent each time
- [ ] Can explain where state lives (React useState)
- [ ] Can explain backend's role (proxy + API key protection)

## Phase 2 (Optional Extensions After Core Works)

Once MVP works, add these one at a time to deepen learning:

1. **localStorage persistence** (1 hour) - Messages survive refresh
2. **Token counter** (30 min) - Display approximate tokens in conversation
3. **Model selector** (30 min) - Dropdown to switch between models
4. **Markdown rendering** (1 hour) - Use react-markdown for formatted responses
5. **Stop generation button** (30 min) - AbortController to cancel stream

## Key Learning Moments to Watch For

**During implementation, pay special attention to:**

1. **When you write the fetch call** - understand every header, body structure
2. **When you parse SSE events** - understand the `\n\n` delimiter, the `data:` prefix  
3. **When you update UI during stream** - understand React re-rendering, DOM updates
4. **When you append to messages array** - understand immutability, why spread operator
5. **When you hit token limits** - understand context window constraints
6. **When you add error handling** - understand async error boundaries

## Notes for AI Coding Agent

**Developer is learning, so:**
- Explain non-obvious choices in comments
- Log key events to console for visibility
- Use simple, readable code over clever code
- When using a library, explain why it's needed vs. doing it manually
- If abstracting something, call it out: "This could be manual but [library] saves boilerplate"

**Avoid:**
- Magic configurations without explanation
- Installing packages without justifying why
- Patterns that hide the HTTP/state management primitives
- "Just trust me" solutions

**Embrace:**
- Verbose logging for debugging
- Inline comments explaining HTTP/SSE/React concepts
- Simple file structure (no deep nesting)
- Failing fast with clear error messages

---

# DETAILED PHASE-BY-PHASE EXECUTION

## Phase 0: Environment Setup (15 min)

### Step 0.1: Create project structure
```bash
mkdir chat-learning-poc
cd chat-learning-poc
mkdir backend frontend
```

### Step 0.2: Initialize Git (optional but useful)
```bash
git init
echo "node_modules/" > .gitignore
echo ".env" >> .gitignore
echo "package-lock.json" >> .gitignore
```

### Step 0.3: Get OpenRouter API key
1. Go to https://openrouter.ai/
2. Sign up and navigate to Keys section
3. Create new API key
4. Copy the key (starts with `sk-or-v1-...`)

**Verify:** You have an API key string saved somewhere safe

**Document:** Create `README.md` in root:
```markdown
# LLM Chat Learning POC

## Setup Complete
- [x] Project structure created
- [x] OpenRouter API key obtained

## Quick Start
(Will fill in as we build)
```

---

## Phase 1: Backend Hello World (20 min)

### Step 1.1: Initialize backend
```bash
cd backend
npm init -y
```

### Step 1.2: Install dependencies
```bash
npm install express cors dotenv
```

### Step 1.3: Search for Express basic server docs
**AI Agent: Use web_search to find:**
- "express.js hello world basic server"
- Look for official Express docs on basic setup

### Step 1.4: Create `.env` file
```bash
echo "OPENROUTER_API_KEY=sk-or-v1-your-key-here" > .env
echo "PORT=3000" >> .env
```
Replace `your-key-here` with actual key.

### Step 1.5: Create `server.js`
```javascript
// backend/server.js
require('dotenv').config();
const express = require('express');
const cors = require('cors');

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(cors());  // Allow frontend to call this API
app.use(express.json());  // Parse JSON request bodies

// Health check endpoint - test that server is running
app.get('/health', (req, res) => {
  console.log('Health check requested');
  res.json({ 
    status: 'ok', 
    timestamp: new Date().toISOString() 
  });
});

// Start server
app.listen(PORT, () => {
  console.log(`Backend server running on http://localhost:${PORT}`);
  console.log(`Test health: curl http://localhost:${PORT}/health`);
});
```

### Step 1.6: Add start script to package.json
Edit `backend/package.json`, add to `"scripts"`:
```json
"scripts": {
  "start": "node server.js"
}
```

### Step 1.7: Test the backend
Terminal 1:
```bash
cd backend
npm start
```

Terminal 2:
```bash
curl http://localhost:3000/health
```

**Verify:** 
- Server logs show "Backend server running..."
- Curl returns JSON with status "ok"
- Server logs show "Health check requested"

**Document:** Update `README.md`:
```markdown
## Backend Setup
- [x] Express server created
- [x] Health endpoint working
- [x] Logs show requests

### Run Backend
cd backend && npm start
```

**Checkpoint:** Backend server responds to HTTP requests. Stop server (Ctrl+C) before continuing.

---

## Phase 2: Frontend Hello World (20 min)

### Step 2.1: Create Vite React app
```bash
cd frontend
npm create vite@latest . -- --template react
```
(Say yes if asked to proceed, select React, select JavaScript)

### Step 2.2: Install dependencies
```bash
npm install
```

### Step 2.3: Search for Vite dev server docs
**AI Agent: Use web_search for:**
- "vite dev server configuration"
- "vite proxy api requests"

### Step 2.4: Test default Vite app
```bash
npm run dev
```

**Verify:** 
- Terminal shows "Local: http://localhost:5173"
- Open browser to http://localhost:5173
- See Vite + React default page

**Checkpoint:** Frontend dev server works. Stop it (Ctrl+C).

### Step 2.5: Simplify App.jsx to hello world
Edit `frontend/src/App.jsx`:
```javascript
// frontend/src/App.jsx
import { useState } from 'react'

function App() {
  const [message, setMessage] = useState('');

  return (
    <div style={{ padding: '20px' }}>
      <h1>LLM Chat POC</h1>
      <input 
        type="text"
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Type something..."
        style={{ padding: '8px', width: '300px' }}
      />
      <p>You typed: {message}</p>
    </div>
  )
}

export default App
```

### Step 2.6: Remove unused CSS
Delete or comment out everything in `frontend/src/App.css` and `frontend/src/index.css`.

### Step 2.7: Test simplified app
```bash
npm run dev
```

**Verify:**
- See "LLM Chat POC" heading
- Can type in input box
- Text updates below input as you type

**Document:** Update `README.md`:
```markdown
## Frontend Setup
- [x] Vite + React app created
- [x] Basic reactive UI working

### Run Frontend
cd frontend && npm run dev
```

**Checkpoint:** Frontend shows reactive UI. Leave it running.

---

## Phase 3: Connect Frontend to Backend (20 min)

### Step 3.1: Start backend in new terminal
Terminal 1 (backend):
```bash
cd backend
npm start
```

Terminal 2 (frontend should still be running from Phase 2)

### Step 3.2: Add backend test button to frontend
Edit `frontend/src/App.jsx`:
```javascript
import { useState } from 'react'

function App() {
  const [message, setMessage] = useState('');
  const [backendStatus, setBackendStatus] = useState('not tested');

  const testBackend = async () => {
    console.log('Testing backend connection...');
    try {
      const response = await fetch('http://localhost:3000/health');
      const data = await response.json();
      console.log('Backend response:', data);
      setBackendStatus(`Connected! ${data.timestamp}`);
    } catch (error) {
      console.error('Backend error:', error);
      setBackendStatus(`Error: ${error.message}`);
    }
  };

  return (
    <div style={{ padding: '20px' }}>
      <h1>LLM Chat POC</h1>
      
      <div style={{ marginBottom: '20px', padding: '10px', background: '#f0f0f0' }}>
        <button onClick={testBackend}>Test Backend Connection</button>
        <p>Backend status: {backendStatus}</p>
      </div>

      <input 
        type="text"
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Type something..."
        style={{ padding: '8px', width: '300px' }}
      />
      <p>You typed: {message}</p>
    </div>
  )
}

export default App
```

### Step 3.3: Test the connection
1. Click "Test Backend Connection" button
2. Check browser console (F12 → Console tab)
3. Check backend terminal

**Verify:**
- Frontend shows "Connected!" with timestamp
- Browser console logs "Backend response: {status: 'ok', ...}"
- Backend terminal logs "Health check requested"

**Document:** Create `LEARNING_LOG.md`:
```markdown
# Learning Log

## Phase 3: Frontend-Backend Connection
**What I learned:**
- `fetch()` makes HTTP requests from browser to server
- CORS (Cross-Origin Resource Sharing) needed because frontend (port 5173) calls backend (port 3000)
- `async/await` handles promises from network requests
- Browser console shows client-side logs, backend terminal shows server-side logs

**Data flow:**
Browser → HTTP GET → Backend /health → JSON response → Browser updates UI
```

**Checkpoint:** Frontend successfully calls backend API. Both servers stay running.

---

## Phase 4: Backend Fake Streaming (30 min)

Goal: Make backend send Server-Sent Events before integrating real LLM.

### Step 4.1: Search for SSE documentation
**AI Agent: Use web_search for:**
- "server-sent events node.js express example"
- "how to send SSE from express"

### Step 4.2: Add test streaming endpoint to backend
Edit `backend/server.js`, add before the `app.listen()`:
```javascript
// Test streaming endpoint - sends fake SSE stream
app.get('/api/test-stream', (req, res) => {
  console.log('Test stream requested');
  
  // Set SSE headers
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');

  // Fake tokens to send
  const tokens = ['Hello', ' there', '!', ' This', ' is', ' a', ' test', ' stream', '.'];
  let index = 0;

  // Send one token every 100ms
  const intervalId = setInterval(() => {
    if (index < tokens.length) {
      const chunk = {
        choices: [{
          delta: {
            content: tokens[index]
          }
        }]
      };
      // SSE format: "data: " + JSON + "\n\n"
      res.write(`data: ${JSON.stringify(chunk)}\n\n`);
      console.log('Sent token:', tokens[index]);
      index++;
    } else {
      // Stream complete
      res.write('data: [DONE]\n\n');
      res.end();
      clearInterval(intervalId);
      console.log('Test stream complete');
    }
  }, 100);

  // Handle client disconnect
  req.on('close', () => {
    clearInterval(intervalId);
    console.log('Client disconnected from test stream');
  });
});
```

### Step 4.3: Restart backend
Stop backend (Ctrl+C) and restart:
```bash
npm start
```

### Step 4.4: Test with curl
Terminal 3:
```bash
curl http://localhost:3000/api/test-stream
```

**Verify:**
- Curl shows `data: {...}` lines appearing one by one
- Backend logs each token sent
- After all tokens, curl completes

**Document:** Update `LEARNING_LOG.md`:
```markdown
## Phase 4: SSE Streaming
**What I learned:**
- SSE format: `data: <content>\n\n` (two newlines required)
- Server keeps HTTP connection open, sends multiple messages
- `setInterval()` simulates gradual token generation
- Each chunk is independent JSON object with token in `delta.content`
```

**Checkpoint:** Backend sends SSE stream that can be consumed with curl.

---

## Phase 5: Frontend Stream Consumer (40 min)

Goal: Make frontend receive and display streaming text.

### Step 5.1: Search for fetch streaming docs
**AI Agent: Use web_search for:**
- "javascript fetch readablestream example"
- "how to read server-sent events fetch api"

### Step 5.2: Create streaming test UI
Replace `frontend/src/App.jsx` entirely:
```javascript
import { useState } from 'react'

function App() {
  const [backendStatus, setBackendStatus] = useState('not tested');
  const [streamedText, setStreamedText] = useState('');
  const [isStreaming, setIsStreaming] = useState(false);

  const testBackend = async () => {
    console.log('Testing backend connection...');
    try {
      const response = await fetch('http://localhost:3000/health');
      const data = await response.json();
      console.log('Backend response:', data);
      setBackendStatus(`Connected! ${data.timestamp}`);
    } catch (error) {
      console.error('Backend error:', error);
      setBackendStatus(`Error: ${error.message}`);
    }
  };

  const testStreaming = async () => {
    console.log('Testing stream...');
    setStreamedText('');  // Clear previous
    setIsStreaming(true);
    
    try {
      const response = await fetch('http://localhost:3000/api/test-stream');
      const reader = response.body.getReader();
      const decoder = new TextDecoder();
      let buffer = '';

      while (true) {
        const { done, value } = await reader.read();
        
        if (done) {
          console.log('Stream complete');
          break;
        }

        // Decode bytes to text
        buffer += decoder.decode(value, { stream: true });
        console.log('Buffer now:', buffer);

        // Split on double newline to get complete events
        const lines = buffer.split('\n\n');
        
        // Last item might be incomplete, keep it in buffer
        buffer = lines.pop() || '';

        // Process complete events
        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const dataStr = line.slice(6);  // Remove "data: " prefix
            
            if (dataStr === '[DONE]') {
              console.log('Received [DONE] signal');
              continue;
            }

            try {
              const data = JSON.parse(dataStr);
              const token = data.choices[0].delta.content;
              console.log('Received token:', token);
              
              // Append token to displayed text
              setStreamedText(prev => prev + token);
            } catch (e) {
              console.error('Failed to parse:', dataStr, e);
            }
          }
        }
      }
    } catch (error) {
      console.error('Streaming error:', error);
    } finally {
      setIsStreaming(false);
    }
  };

  return (
    <div style={{ padding: '20px', fontFamily: 'sans-serif' }}>
      <h1>LLM Chat POC</h1>
      
      {/* Backend health test */}
      <div style={{ marginBottom: '20px', padding: '10px', background: '#f0f0f0' }}>
        <button onClick={testBackend}>Test Backend Connection</button>
        <p>Backend status: {backendStatus}</p>
      </div>

      {/* Streaming test */}
      <div style={{ marginBottom: '20px', padding: '10px', background: '#e8f4f8' }}>
        <button onClick={testStreaming} disabled={isStreaming}>
          {isStreaming ? 'Streaming...' : 'Test Stream'}
        </button>
        <div style={{ 
          marginTop: '10px', 
          padding: '10px', 
          background: 'white', 
          border: '1px solid #ccc',
          minHeight: '50px'
        }}>
          {streamedText || '(streamed text will appear here)'}
        </div>
      </div>
    </div>
  )
}

export default App
```

### Step 5.3: Test streaming
1. Click "Test Stream" button
2. Watch text appear word by word
3. Check browser console for logs
4. Check backend terminal for logs

**Verify:**
- Text "Hello there! This is a test stream." appears gradually
- Browser console shows each token received
- Backend logs show each token sent
- Button disables during streaming

**Document:** Update `LEARNING_LOG.md`:
```markdown
## Phase 5: Streaming Consumer
**What I learned:**
- `response.body.getReader()` gives access to raw byte stream
- `TextDecoder` converts bytes to strings
- Buffer needed because chunks don't align with event boundaries
- Split on `\n\n` to extract complete SSE events
- React state updates trigger re-renders, creating typewriter effect

**Key pattern:**
1. Read bytes from stream
2. Decode to text, accumulate in buffer
3. Split buffer on `\n\n` delimiter
4. Parse complete events as JSON
5. Extract token from `delta.content`
6. Append to displayed text via setState
```

**Checkpoint:** Frontend successfully consumes SSE stream from backend. This is the core streaming mechanism working end-to-end!

---

## Phase 6: Real LLM Integration (40 min)

Goal: Replace fake stream with actual OpenRouter API calls.

### Step 6.1: Search for OpenRouter API documentation
**AI Agent: Use web_search for:**
- "openrouter api documentation streaming"
- "openrouter api chat completions example"

### Step 6.2: Install node-fetch in backend
```bash
cd backend
npm install node-fetch@2
```
(Version 2 because it works with CommonJS `require`)

### Step 6.3: Add chat endpoint to backend
Edit `backend/server.js`, add before `app.listen()`:
```javascript
// Real chat endpoint - calls OpenRouter
app.post('/api/chat', async (req, res) => {
  const { messages } = req.body;
  
  console.log('Chat request received with', messages.length, 'messages');
  console.log('Last message:', messages[messages.length - 1]);

  // Validate API key exists
  if (!process.env.OPENROUTER_API_KEY) {
    console.error('ERROR: OPENROUTER_API_KEY not set in .env');
    return res.status(500).json({ error: 'API key not configured' });
  }

  try {
    const fetch = require('node-fetch');
    
    // Call OpenRouter API
    const openrouterResponse = await fetch('https://openrouter.ai/api/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${process.env.OPENROUTER_API_KEY}`,
        'Content-Type': 'application/json',
        'HTTP-Referer': 'http://localhost:3000',  // Optional, for rankings
        'X-Title': 'LLM Chat Learning POC'         // Optional, for rankings
      },
      body: JSON.stringify({
        model: 'anthropic/claude-3-haiku',  // Fast and cheap for testing
        messages: messages,
        stream: true
      })
    });

    if (!openrouterResponse.ok) {
      const errorText = await openrouterResponse.text();
      console.error('OpenRouter error:', openrouterResponse.status, errorText);
      return res.status(openrouterResponse.status).json({ 
        error: `OpenRouter error: ${errorText}` 
      });
    }

    // Set SSE headers
    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache');
    res.setHeader('Connection', 'keep-alive');

    // Stream OpenRouter response to client
    const reader = openrouterResponse.body;
    
    reader.on('data', (chunk) => {
      const chunkStr = chunk.toString();
      console.log('Forwarding chunk:', chunkStr.substring(0, 50) + '...');
      res.write(chunkStr);  // Forward directly to client
    });

    reader.on('end', () => {
      console.log('OpenRouter stream complete');
      res.end();
    });

    reader.on('error', (error) => {
      console.error('Stream error:', error);
      res.end();
    });

  } catch (error) {
    console.error('Chat error:', error);
    res.status(500).json({ error: error.message });
  }
});
```

### Step 6.4: Restart backend with new endpoint
Stop and restart backend server.

### Step 6.5: Test with curl
Terminal 3:
```bash
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Say hi in 5 words"}]}'
```

**Verify:**
- Curl shows streaming response from Claude
- Backend logs show chunks being forwarded
- Response completes with [DONE]

**If errors:**
- Check .env has correct API key
- Check OpenRouter account has credits
- Check backend logs for specific error message

**Document:** Update `LEARNING_LOG.md`:
```markdown
## Phase 6: Real LLM Integration
**What I learned:**
- OpenRouter API is OpenAI-compatible (same message format)
- Must include Authorization header with Bearer token
- Backend acts as proxy: receives from LLM, forwards to frontend
- No transformation needed - just pipe the stream through
- Model choice matters: claude-3-haiku is fast/cheap for dev

**API key security:**
- API key lives in backend .env file
- NEVER in frontend code (anyone can view browser JavaScript)
- Backend validates key exists before making request
```

**Checkpoint:** Backend successfully calls OpenRouter and streams real LLM responses.

---

## Phase 7: Full Chat UI (60 min)

Goal: Build complete chat interface with conversation history.

### Step 7.1: Search for React chat UI patterns
**AI Agent: Use web_search for:**
- "react chat ui message list pattern"
- "react auto scroll to bottom chat"

### Step 7.2: Create ChatMessage component
Create `frontend/src/ChatMessage.jsx`:
```javascript
// frontend/src/ChatMessage.jsx
export default function ChatMessage({ role, content }) {
  const isUser = role === 'user';
  
  return (
    <div style={{
      display: 'flex',
      justifyContent: isUser ? 'flex-end' : 'flex-start',
      marginBottom: '16px'
    }}>
      <div style={{
        maxWidth: '70%',
        padding: '12px 16px',
        borderRadius: '12px',
        background: isUser ? '#007bff' : '#e9ecef',
        color: isUser ? 'white' : 'black',
        wordWrap: 'break-word'
      }}>
        {content}
      </div>
    </div>
  );
}
```

### Step 7.3: Create complete chat App
Replace `frontend/src/App.jsx`:
```javascript
import { useState, useRef, useEffect } from 'react'
import ChatMessage from './ChatMessage'

function App() {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState('');
  const [isStreaming, setIsStreaming] = useState(false);
  const messagesEndRef = useRef(null);

  // Auto-scroll to bottom when messages change
  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  const handleSend = async () => {
    if (!input.trim() || isStreaming) return;

    const userMessage = { role: 'user', content: input };
    const newMessages = [...messages, userMessage];
    
    // Add user message immediately
    setMessages(newMessages);
    setInput('');  // Clear input
    setIsStreaming(true);

    // Prepare for streaming assistant response
    let assistantContent = '';

    try {
      console.log('Sending to backend:', newMessages);
      
      const response = await fetch('http://localhost:3000/api/chat', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ messages: newMessages })
      });

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      // Read stream
      const reader = response.body.getReader();
      const decoder = new TextDecoder();
      let buffer = '';

      // Create assistant message slot
      setMessages([...newMessages, { role: 'assistant', content: '' }]);

      while (true) {
        const { done, value } = await reader.read();
        
        if (done) {
          console.log('Stream complete');
          break;
        }

        buffer += decoder.decode(value, { stream: true });
        const lines = buffer.split('\n\n');
        buffer = lines.pop() || '';

        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const dataStr = line.slice(6);
            
            if (dataStr === '[DONE]') continue;

            try {
              const data = JSON.parse(dataStr);
              const token = data.choices?.[0]?.delta?.content;
              
              if (token) {
                assistantContent += token;
                // Update assistant message in place
                setMessages([
                  ...newMessages, 
                  { role: 'assistant', content: assistantContent }
                ]);
              }
            } catch (e) {
              console.error('Parse error:', e);
            }
          }
        }
      }

      // Final update with complete message
      setMessages([
        ...newMessages,
        { role: 'assistant', content: assistantContent }
      ]);

    } catch (error) {
      console.error('Chat error:', error);
      setMessages([
        ...newMessages,
        { role: 'assistant', content: `Error: ${error.message}` }
      ]);
    } finally {
      setIsStreaming(false);
    }
  };

  const handleKeyPress = (e) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      handleSend();
    }
  };

  const clearChat = () => {
    setMessages([]);
  };

  return (
    <div style={{
      display: 'flex',
      flexDirection: 'column',
      height: '100vh',
      maxWidth: '800px',
      margin: '0 auto',
      fontFamily: 'sans-serif'
    }}>
      {/* Header */}
      <div style={{
        padding: '20px',
        borderBottom: '1px solid #ddd',
        display: 'flex',
        justifyContent: 'space-between',
        alignItems: 'center'
      }}>
        <h1 style={{ margin: 0 }}>LLM Chat POC</h1>
        <button onClick={clearChat} style={{
          padding: '8px 16px',
          background: '#dc3545',
          color: 'white',
          border: 'none',
          borderRadius: '4px',
          cursor: 'pointer'
        }}>
          Clear Chat
        </button>
      </div>

      {/* Messages area */}
      <div style={{
        flex: 1,
        overflowY: 'auto',
        padding: '20px',
        background: '#f8f9fa'
      }}>
        {messages.length === 0 ? (
          <div style={{ 
            textAlign: 'center', 
            color: '#6c757d',
            marginTop: '50px' 
          }}>
            Send a message to start chatting!
          </div>
        ) : (
          messages.map((msg, idx) => (
            <ChatMessage key={idx} role={msg.role} content={msg.content} />
          ))
        )}
        <div ref={messagesEndRef} />
      </div>

      {/* Input area */}
      <div style={{
        padding: '20px',
        borderTop: '1px solid #ddd',
        background: 'white'
      }}>
        <div style={{ display: 'flex', gap: '10px' }}>
          <textarea
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyPress={handleKeyPress}
            placeholder="Type your message... (Enter to send)"
            disabled={isStreaming}
            style={{
              flex: 1,
              padding: '12px',
              fontSize: '14px',
              border: '1px solid #ced4da',
              borderRadius: '4px',
              resize: 'none',
              minHeight: '60px',
              fontFamily: 'inherit'
            }}
          />
          <button
            onClick={handleSend}
            disabled={!input.trim() || isStreaming}
            style={{
              padding: '12px 24px',
              background: isStreaming ? '#6c757d' : '#007bff',
              color: 'white',
              border: 'none',
              borderRadius: '4px',
              cursor: isStreaming ? 'not-allowed' : 'pointer',
              fontSize: '14px',
              fontWeight: 'bold'
            }}
          >
            {isStreaming ? 'Sending...' : 'Send'}
          </button>
        </div>
      </div>
    </div>
  )
}

export default App
```

### Step 7.4: Test complete chat flow
1. Ensure backend is running
2. Ensure frontend is running
3. Open browser to http://localhost:5173
4. Type "Hello!" and send
5. Watch response stream in
6. Send follow-up: "Tell me a joke"
7. Verify it remembers context

**Verify:**
- User messages appear immediately on right (blue)
- Assistant responses stream in on left (gray)
- Can send multiple messages
- Conversation scrolls to bottom
- Clear button resets conversation
- Enter key sends message

**Document:** Update `LEARNING_LOG.md`:
```markdown
## Phase 7: Complete Chat UI
**What I learned:**
- React state array holds entire conversation
- Each new message = new array with spread operator
- During streaming, repeatedly update last message's content
- useRef + useEffect handles auto-scroll to bottom
- Disabled states prevent sending during stream
- Component separation (ChatMessage) makes code cleaner

**Key React patterns:**
- useState for dynamic data (messages, input, loading state)
- useRef for DOM access (scroll target)
- useEffect for side effects (auto-scroll when messages change)
- map() to render lists of components
- Event handlers (onClick, onChange, onKeyPress)
```

**Checkpoint:** Full working chat interface with streaming responses and conversation history!

---

## Phase 8: Testing & Documentation (30 min)

### Step 8.1: Create test scenarios document
Create `TEST_SCENARIOS.md`:
```markdown
# Test Scenarios

## Basic Functionality
- [ ] Send single message, receive streaming response
- [ ] Send follow-up message, context is remembered
- [ ] Click clear, conversation resets
- [ ] Press Enter to send
- [ ] Send button disabled during streaming

## Edge Cases to Test
- [ ] Send empty message (should do nothing)
- [ ] Send very long message (>1000 characters)
- [ ] Multiple rapid clicks on send
- [ ] Clear chat during streaming
- [ ] Refresh page (conversation lost - expected)

## Error Scenarios
- [ ] Backend not running (shows error)
- [ ] Invalid API key (shows error)
- [ ] Network disconnects mid-stream

## Performance Observations
- [ ] Time to first token (should be <1 second)
- [ ] Tokens per second (smooth typewriter effect)
- [ ] UI remains responsive during streaming
```

### Step 8.2: Test each scenario
Go through test scenarios, check boxes as you verify.

### Step 8.3: Complete README.md
Update `README.md` with full instructions:
```markdown
# LLM Chat Learning POC

Simple streaming chat interface to understand LLM web integration primitives.

## Architecture
- **Frontend**: React (Vite) - handles UI, SSE stream parsing
- **Backend**: Node.js (Express) - proxies API calls, protects key
- **LLM**: OpenRouter (Claude Haiku) - generates responses

## Prerequisites
- Node.js 18+
- OpenRouter API key from https://openrouter.ai/

## Setup

### 1. Clone/Download this project
cd chat-learning-poc

### 2. Backend setup
cd backend
npm install
echo "OPENROUTER_API_KEY=your-key-here" > .env
echo "PORT=3000" >> .env

### 3. Frontend setup
cd ../frontend
npm install

## Running

### Terminal 1: Backend
cd backend
npm start
# Should see: "Backend server running on http://localhost:3000"

### Terminal 2: Frontend
cd frontend
npm run dev
# Should see: "Local: http://localhost:5173"

### Terminal 3: Testing (optional)
# Test backend health
curl http://localhost:3000/health

# Test chat endpoint
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hi"}]}'

## Usage
1. Open http://localhost:5173
2. Type message and press Enter or click Send
3. Watch response stream in word by word
4. Continue conversation - context is maintained
5. Click Clear to start fresh

## File Structure
backend/
  server.js          # Express server with /health and /api/chat endpoints
  .env               # API key (not committed to git)
  package.json

frontend/
  src/
    App.jsx          # Main chat UI with state management
    ChatMessage.jsx  # Individual message bubble component
    main.jsx         # React entry point
  package.json

## Key Learnings
See LEARNING_LOG.md for technical notes captured during development.

## Troubleshooting

**Frontend can't reach backend**
- Ensure backend is running on port 3000
- Check browser console for CORS errors
- Verify backend logs show requests

**No response from LLM**
- Check .env file has valid OPENROUTER_API_KEY
- Verify OpenRouter account has credits
- Check backend logs for API errors

**Streaming looks broken**
- Check backend logs - are chunks being received/forwarded?
- Check browser console - are tokens being parsed?
- Test with curl to isolate frontend vs backend issue
```

### Step 8.4: Document what you learned
Complete `LEARNING_LOG.md` with final reflections:
```markdown
# Learning Log

[Previous sections...]

## Final Reflections

### Core Concepts Mastered
1. **HTTP Request/Response**: fetch(), headers, body, JSON
2. **Server-Sent Events**: text/event-stream, data: format, buffering
3. **React State Management**: useState, updating arrays immutably
4. **Async JavaScript**: async/await, promises, streaming readers
5. **API Integration**: authentication, proxying, error handling

### The Big Picture
The "magic" of LLM chat interfaces is really just:
- Browser sends JSON array of messages over HTTP
- Server forwards to LLM API with API key
- LLM streams back tokens in SSE format
- Browser parses tokens and updates DOM progressively
- Conversation state lives in frontend memory

No complex infrastructure needed. The simplicity is beautiful.

### What I'd Add Next (Learning Extensions)
1. localStorage persistence (30 min)
2. Token counter (15 min)
3. Model selector dropdown (20 min)
4. Better error messages (15 min)
5. Markdown rendering (30 min)

### Production Gaps (Intentionally Skipped)
- User authentication
- Database for conversation history
- Rate limiting
- Token limit handling
- Multiple conversation threads
- Mobile responsiveness
- Accessibility features
- Automated tests
```

**Checkpoint:** Complete documentation exists for this POC.

---

## Phase 9: Optional Extensions (Pick 1-2)

These are independent additions. Choose what interests you most.

### Extension A: LocalStorage Persistence (30 min)

**Goal:** Conversation survives page refresh.

Edit `frontend/src/App.jsx`, add after imports:
```javascript
// Load messages from localStorage on mount
const [messages, setMessages] = useState(() => {
  const saved = localStorage.getItem('chat-messages');
  return saved ? JSON.parse(saved) : [];
});

// Save messages to localStorage whenever they change
useEffect(() => {
  localStorage.setItem('chat-messages', JSON.stringify(messages));
}, [messages]);
```

Update clearChat:
```javascript
const clearChat = () => {
  setMessages([]);
  localStorage.removeItem('chat-messages');
};
```

**Test:** 
- Send messages
- Refresh page
- Messages should still be there
- Clear should remove them

### Extension B: Token Counter (20 min)

**Goal:** Show approximate conversation length.

Add to `frontend/src/App.jsx`:
```javascript
// Rough approximation: 1 token ≈ 4 characters
const estimateTokens = (text) => Math.ceil(text.length / 4);

const totalTokens = messages.reduce((sum, msg) => 
  sum + estimateTokens(msg.content), 0
);
```

Display in header:
```javascript
<div style={{ fontSize: '14px', color: '#6c757d' }}>
  ~{totalTokens} tokens
</div>
```

### Extension C: Model Selector (30 min)

**Goal:** Choose between different LLM models.

Search for OpenRouter models list, then add to `frontend/src/App.jsx`:
```javascript
const [model, setModel] = useState('anthropic/claude-3-haiku');

// In header, add dropdown
<select 
  value={model} 
  onChange={(e) => setModel(e.target.value)}
  style={{ padding: '8px', borderRadius: '4px' }}
>
  <option value="anthropic/claude-3-haiku">Claude 3 Haiku (fast)</option>
  <option value="anthropic/claude-3-sonnet">Claude 3 Sonnet (balanced)</option>
  <option value="openai/gpt-3.5-turbo">GPT-3.5 Turbo</option>
  <option value="openai/gpt-4o-mini">GPT-4o Mini</option>
</select>
```

Update fetch call:
```javascript
body: JSON.stringify({ messages: newMessages, model: model })
```

Update `backend/server.js`:
```javascript
const { messages, model } = req.body;
// ...
body: JSON.stringify({
  model: model || 'anthropic/claude-3-haiku',
  messages: messages,
  stream: true
})
```

---

## Completion Checklist

**Phase completion:**
- [ ] Phase 0: Environment setup
- [ ] Phase 1: Backend hello world
- [ ] Phase 2: Frontend hello world
- [ ] Phase 3: Frontend-Backend connection
- [ ] Phase 4: Backend fake streaming
- [ ] Phase 5: Frontend stream consumer
- [ ] Phase 6: Real LLM integration
- [ ] Phase 7: Full chat UI
- [ ] Phase 8: Testing & documentation

**Understanding verification:**
- [ ] Can explain what fetch() does
- [ ] Can explain SSE format (data: + \n\n)
- [ ] Can explain why conversation history is sent each time
- [ ] Can explain React state update flow
- [ ] Can explain backend's role (proxy + key protection)
- [ ] Can explain streaming parsing (buffer, split, parse)

**Functional verification:**
- [ ] Can send messages and receive responses
- [ ] Responses stream in word by word
- [ ] Follow-up messages have context
- [ ] Clear button resets conversation
- [ ] Error messages display if backend/API fails

---

## Troubleshooting Guide

### "Backend not responding"
1. Check backend terminal - is server running?
2. Try curl health check: `curl http://localhost:3000/health`
3. Check .env file exists in backend/
4. Check no other app using port 3000

### "CORS errors in browser"
1. Ensure backend has `app.use(cors())` before routes
2. Ensure backend is running before frontend requests
3. Check browser console for specific CORS error

### "No streaming, just blank"
1. Check backend logs - are chunks being received?
2. Check browser console - any JavaScript errors?
3. Test backend with curl first to isolate issue
4. Add more console.log() statements to trace flow

### "API key error"
1. Check .env file: `OPENROUTER_API_KEY=sk-or-v1-...`
2. Verify key on OpenRouter dashboard
3. Check account has credits
4. Backend logs should show specific error

### "Stream stops mid-response"
1. Check network - stable connection?
2. Check OpenRouter status page
3. Backend logs should show where it stopped
4. Try different model (some are more stable)

---

## Success Criteria

You've successfully completed this POC when:

1. **It works**: You can have multi-turn conversations with streaming responses
2. **You understand**: You can explain every file, function, and data flow
3. **You can modify**: You can add features like localStorage or model selector
4. **You can debug**: When something breaks, you know where to look

The goal wasn't to build production software - it was to understand the primitives. If you achieved that understanding, congratulations! You now have real product intuition for LLM chat interfaces.
