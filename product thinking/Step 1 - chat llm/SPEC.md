# LLM Chat Interface POC - Build Specification

## Project Context & Learning Goals

**Primary Goal:** Build a working proof-of-concept LLM chat interface to deeply understand how ChatGPT/Claude-style interfaces work at the primitive level.

**Learning Philosophy:** "Build to learn, not build to last." This is an educational exercise to internalize technical concepts through hands-on implementation. Success means understanding every line of code and how each primitive works together.

**Key Concepts to Internalize Through Building:**
- HTTP request/response cycle between browser, backend, and LLM API
- JSON message formatting and conversation history management
- Server-Sent Events (SSE) for streaming responses
- The stateless nature of LLMs (why full history must be sent each time)
- Frontend/backend separation and the role of each
- Token-by-token streaming and DOM manipulation

**User Background:**
- Comfortable reading and understanding code
- Goal: Build product intuition for what's possible with LLM technology
- Not aiming to become a professional engineer, but needs hands-on understanding
- Plans to use this knowledge for innovative product work

## Success Criteria

You will know this POC is successful when:

1. **It Actually Works:** You can type a message, see it appear instantly, watch the AI response stream in word-by-word, and continue a multi-turn conversation
2. **You Understand Every Piece:** You can explain what each file does and trace the exact path of a message from button click to screen display
3. **You Can Modify It:** You can make simple changes (adjust styling, change prompts, switch models) and predict what will happen
4. **It Demonstrates the Fundamentals:** It shows conversation history management, streaming, and the request/response cycle clearly

## What to Build: Minimum Viable Product

### Core Features (MUST HAVE)

1. **Basic Chat Interface**
   - Text input box at the bottom
   - Send button
   - Scrollable message area showing conversation
   - User messages appear immediately on send
   - AI messages stream in word-by-word (typewriter effect)

2. **Backend API Proxy**
   - Receives messages from frontend
   - Maintains conversation history in the request
   - Calls OpenAI or Anthropic API with full context
   - Streams response back to frontend

3. **Conversation History Management**
   - Each request includes all previous messages
   - Messages stored in simple JavaScript array
   - Clear demonstration that history is sent every time

4. **Observable Behavior**
   - Terminal logging that shows every key event
   - Clear console output when messages are sent/received
   - Ability to see the JSON being sent to the API
   - Easy to understand what's happening at each step

### Technical Stack (Choose Simple, Well-Documented Tools)

**Backend: Node.js + Express**
- Simple, well-documented, AI agents understand it well
- Easy to add logging and see what's happening
- `fetch` API built-in for HTTP requests

**Frontend: Pure HTML + Vanilla JavaScript**
- No React, Vue, or other frameworks
- Simple to understand and debug
- AI agent can easily modify without complex build steps
- Just one HTML file, one CSS file, one JS file

**LLM API: OpenAI (GPT-4o-mini recommended)**
- Well-documented, straightforward API
- Streaming is clear and simple
- Fallback option: Anthropic Claude if preferred
- Use whichever API key you have available

### File Structure
```
llm-chat-poc/
├── backend/
│   ├── server.js          # Express server, API proxy logic
│   ├── .env               # API key storage (git-ignored)
│   ├── package.json       # Dependencies
│   └── README.md          # How to run the backend
├── frontend/
│   ├── index.html         # Chat interface structure
│   ├── style.css          # Styling (keep simple)
│   ├── chat.js            # All chat logic and SSE handling
│   └── README.md          # How to open the frontend
└── PROJECT-NOTES.md       # Your learning notes as you build
```

## What's IN SCOPE

✅ **Must Include:**
- Working text input → API → streaming response flow
- Visual demonstration of the typewriter effect
- Conversation history clearly maintained and sent each request
- Terminal logs showing: message received, API request made, tokens streaming back
- Clear error messages when things go wrong
- Basic styling (readable, but doesn't need to be beautiful)
- Comments in code explaining what each section does
- README files explaining how to run it

✅ **Nice to Have (If Time Permits):**
- "New conversation" button that clears history
- Display of token count or message count
- Ability to see the full JSON payload being sent (debug panel)
- Simple system message customization

## What's OUT OF SCOPE

❌ **Explicitly Skip (Don't Waste Time On):**

**No Authentication/Users:**
- No login system
- No user accounts
- API key just lives in `.env` file
- This only runs locally on your machine

**No Persistence:**
- Conversations disappear on page refresh (that's fine!)
- No database
- No localStorage/sessionStorage
- History only lives in memory while page is open

**No Production Concerns:**
- No deployment configuration
- No scaling considerations
- No rate limiting or abuse prevention
- No CORS configuration (everything runs on localhost)
- No HTTPS (HTTP is fine for local)

**No Advanced Features:**
- No message editing or regeneration
- No conversation branching
- No file uploads or image support
- No markdown rendering (plain text is fine)
- No syntax highlighting for code
- No "stop generation" button
- No conversation export/import

**No Complex Error Handling:**
- Basic try-catch is fine
- Don't need retry logic with exponential backoff
- Don't need to handle every edge case
- Just catch and log errors clearly

**No Testing Infrastructure:**
- No unit tests
- No integration tests
- Manual testing by using it is sufficient

**No Build Tools:**
- No webpack, vite, or bundlers
- No transpilation
- Just plain JavaScript that runs directly

**No Frameworks:**
- No React, Vue, Angular, Svelte
- No Tailwind, Bootstrap, or CSS frameworks
- No ORMs or database libraries

## Implementation Approach for AI Agent Self-Sufficiency

### Design for Observable Behavior

**Terminal-Based Feedback:**
The backend should log everything meaningful to the terminal in a clear format:

```javascript
// Example logging approach
console.log('\n=== NEW MESSAGE RECEIVED ===');
console.log('User message:', userMessage);
console.log('Conversation length:', messages.length, 'messages');
console.log('Sending to OpenAI...\n');

// During streaming:
process.stdout.write(token); // Shows tokens as they arrive

console.log('\n=== STREAM COMPLETE ===\n');
```

This allows the AI agent to:
- Run the server and immediately see what's happening
- Test by sending requests and watching terminal output
- Debug issues by seeing exact error messages
- Understand the flow without screenshots

**Browser Console Logging:**
The frontend JavaScript should log key events:

```javascript
console.log('Sending message:', message);
console.log('Received token:', token);
console.log('Stream complete, final message:', fullMessage);
console.log('Error:', error);
```

The AI agent can:
- Open the browser dev tools programmatically if needed
- Read console output to understand state
- See exactly what data is being sent/received

**Simple Testing Script:**
Include a `test.sh` script that the AI can run to verify everything works:

```bash
#!/bin/bash
# Start backend in background
cd backend && npm start &
BACKEND_PID=$!

# Wait for server to start
sleep 2

# Open frontend in browser
open ../frontend/index.html

# Keep backend running
wait $BACKEND_PID
```

### Clear Error Messages

Every error should print:
1. What was being attempted
2. What went wrong
3. What to check/fix

Example:
```javascript
catch (error) {
  console.error('❌ API REQUEST FAILED');
  console.error('Attempted:', 'POST to OpenAI /chat/completions');
  console.error('Error:', error.message);
  console.error('Check:', '1) Is API key in .env? 2) Is key valid? 3) Internet connected?');
}
```

### File Structure for Easy Navigation

Each file should:
- Start with a comment explaining its purpose
- Have clear section headers
- Be under 200 lines (split if longer)
- Use descriptive function and variable names

Example file header:
```javascript
/**
 * chat.js - Frontend Chat Logic
 * 
 * Responsibilities:
 * 1. Capture user input from form
 * 2. Display messages in the UI
 * 3. Send messages to backend API
 * 4. Receive and parse SSE stream
 * 5. Update UI as tokens arrive
 */
```

### Debugging-Friendly Defaults

- Use port 3000 for backend (standard, easy to remember)
- Use file:// for frontend or simple Python server on 8000
- Log the full API request body before sending (so you can see exact JSON)
- Have a "debug mode" flag that enables verbose logging

## Detailed Technical Requirements

### Backend Server (server.js)

**Responsibilities:**
1. Serve a single POST endpoint: `/api/chat`
2. Receive messages array from frontend
3. Add API configuration (model, stream: true, etc.)
4. Make POST request to OpenAI/Anthropic
5. Stream the response back to frontend
6. Log everything clearly

**Environment Variables (.env):**
```
OPENAI_API_KEY=sk-proj-...
MODEL_NAME=gpt-4o-mini
```

**Request Format (from frontend):**
```json
{
  "messages": [
    {"role": "user", "content": "Hello"},
    {"role": "assistant", "content": "Hi there!"},
    {"role": "user", "content": "How are you?"}
  ]
}
```

**Response Format (to frontend):**
Stream SSE events in the format:
```
data: {"token": "Hello"}

data: {"token": " there"}

data: {"done": true}
```

Simplify OpenAI's complex format to just what you need.

**Error Handling:**
- Catch fetch errors (network issues)
- Catch API errors (invalid key, rate limits)
- Send error back to frontend as: `data: {"error": "message"}`

### Frontend Files

**index.html:**
- Basic HTML5 structure
- A `<div id="messages">` for conversation display
- An `<input id="message-input">` and `<button id="send-btn">`
- Load style.css and chat.js

**style.css:**
- Simple, clean styling
- User messages aligned right, AI messages left
- Different background colors for each (blue for user, gray for AI)
- Scrollable message container
- Fixed input at bottom

**chat.js:**

Core functions needed:
1. `sendMessage()` - Get input value, display user message, call API
2. `displayMessage(role, content)` - Create and append message div
3. `streamResponse()` - Handle SSE stream from backend
4. `appendToLastMessage(token)` - Add token to streaming message
5. Event listeners for send button and Enter key

Key implementation details:
```javascript
// Conversation history lives here
let conversationHistory = [];

// When user sends message
function sendMessage() {
  const message = input.value;
  
  // Add to display immediately
  displayMessage('user', message);
  
  // Add to history
  conversationHistory.push({role: 'user', content: message});
  
  // Send to backend
  fetch('http://localhost:3000/api/chat', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({messages: conversationHistory})
  })
  .then(response => streamResponse(response))
  .catch(error => console.error('Error:', error));
}

// Handle SSE stream
async function streamResponse(response) {
  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  let buffer = '';
  
  // Create empty AI message div
  const messageDiv = displayMessage('assistant', '');
  let fullMessage = '';
  
  while (true) {
    const {done, value} = await reader.read();
    if (done) break;
    
    // Decode chunk
    buffer += decoder.decode(value, {stream: true});
    
    // Parse complete SSE events
    const lines = buffer.split('\n\n');
    buffer = lines.pop(); // Keep incomplete event
    
    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = JSON.parse(line.slice(6));
        if (data.token) {
          fullMessage += data.token;
          messageDiv.textContent = fullMessage;
        }
      }
    }
  }
  
  // Add complete message to history
  conversationHistory.push({role: 'assistant', content: fullMessage});
}
```

## Development Workflow

### Step 1: Setup (AI Agent Should Do This)
1. Create directory structure
2. Initialize package.json: `npm init -y`
3. Install dependencies: `npm install express dotenv node-fetch`
4. Create .env with API key placeholder
5. Create basic files with structure comments

### Step 2: Backend First
1. Build Express server with POST endpoint
2. Test with curl or Postman to verify it receives data
3. Add OpenAI API integration (without streaming first)
4. Get one complete response working
5. Add streaming support
6. Test streaming in terminal (see tokens appear one by one)

### Step 3: Frontend Next
1. Create HTML structure
2. Add CSS styling
3. Build message display function
4. Add send message function (without streaming)
5. Test: Can I send a message and see something happen?
6. Add SSE streaming support
7. Test: Does the typewriter effect work?

### Step 4: Integration
1. Connect frontend to backend
2. Test full flow: type → send → stream → display
3. Test multi-turn conversation (history working?)
4. Fix any issues

### Step 5: Polish
1. Add logging
2. Clean up code
3. Add comments
4. Write README files
5. Test everything one more time

## Testing Checklist

The AI agent should verify:

- [ ] Backend starts without errors (`node server.js`)
- [ ] Backend logs "Server running on port 3000"
- [ ] Frontend opens in browser
- [ ] Sending "Hello" shows the message immediately
- [ ] AI response starts appearing within 1-2 seconds
- [ ] AI response appears word-by-word (not all at once)
- [ ] Can send a follow-up message
- [ ] Second response references first message (history working)
- [ ] Terminal shows clear logs of what's happening
- [ ] Browser console shows no errors
- [ ] Error case: Invalid API key shows clear error message
- [ ] Error case: Network disconnect shows error (can test by stopping server)

## Common Pitfalls to Avoid

**CORS Issues:**
If frontend is file:// and backend is localhost:3000, CORS might block requests.
Solution: Either:
- Serve frontend from backend (add `app.use(express.static('../frontend'))`)
- Or use a simple HTTP server for frontend: `python3 -m http.server 8000`

**SSE Parsing:**
Chunks don't align with events. Must buffer and split on `\n\n`.

**History Not Working:**
Remember to push assistant message to conversationHistory after stream completes.

**API Key Issues:**
Make sure .env is loaded: `require('dotenv').config()`
Check key is actually set: `console.log('API Key loaded:', process.env.OPENAI_API_KEY ? 'YES' : 'NO')`

**Stream Never Ends:**
Make sure to send a final event when stream completes.

## What Good Looks Like

When this POC is done, you should be able to:

1. **Run it easily:** Two commands: `node server.js` and `open index.html`
2. **See it working:** Type "Hello" → see immediate echo → see AI response stream in
3. **Understand the flow:** Watch terminal logs and see exactly when each step happens
4. **Modify it confidently:** Change the system prompt, swap APIs, adjust styling
5. **Explain it to someone:** Walk through each file and explain its role

## README Templates

**backend/README.md:**
```markdown
# Backend Server

## Setup
1. Install dependencies: `npm install`
2. Create `.env` file with: `OPENAI_API_KEY=your-key-here`
3. Run: `node server.js`

Server will start on http://localhost:3000

## What it does
- Receives messages from frontend at POST /api/chat
- Adds conversation history to each API request
- Calls OpenAI API with stream=true
- Forwards streaming response back to frontend

## Logs
Watch the terminal to see:
- When messages are received
- The full conversation history being sent
- Tokens arriving from OpenAI
- When streams complete
```

**frontend/README.md:**
```markdown
# Frontend Chat Interface

## Setup
1. Option A: Open `index.html` directly in browser
2. Option B: Run `python3 -m http.server 8000` and visit http://localhost:8000

## What it does
- Shows messages in a scrollable area
- Captures user input
- Sends messages to backend
- Displays streaming AI responses word-by-word

## Files
- `index.html` - Structure of the page
- `style.css` - Styling (colors, layout)
- `chat.js` - All the logic
```

## AI Agent Guidance

**To the AI coding agent building this:**

You're helping someone learn how LLM chat interfaces work by building one from scratch. Your goal is not just working code, but **understandable** code that teaches.

**Prioritize:**
1. Clarity over cleverness (simple, readable code)
2. Observability (log everything meaningful)
3. Comments explaining the "why" not just the "what"
4. Working first, polish later
5. Manual testing over automated tests

**When you encounter issues:**
1. Check terminal logs first - what do they show?
2. Check browser console - any errors?
3. Verify the basics: Is server running? Is API key set? Is endpoint correct?
4. Add more logging if needed to understand what's happening
5. Test one piece at a time (backend alone, then frontend alone, then together)

**Communication style:**
- Explain what you're building and why before writing code
- Point out the key learning moments ("This is where we handle the stateless nature...")
- If you make a tradeoff (skip feature X to keep it simple), explain why
- Surface insights: "Notice how we send the full history every time? That's because..."

**Code style:**
- Use descriptive names: `conversationHistory` not `msgs`
- Keep functions short (one clear purpose each)
- Add comments at decision points
- Group related code with comment headers
- Show intermediate steps in logs (don't skip straight to the end)

**Success means:**
The builder can read every line of code and understand what it does and why it's there. They can trace a message from input box all the way to AI response streaming back. They internalize that the frontend is simple display logic, the backend is a simple proxy, and the magic is in the LLM API.

## Final Notes

This spec is intentionally detailed to set clear boundaries. Build exactly what's specified, nothing more. Every line of code should serve the learning goal.

When complete, you'll have a working chat interface that demonstrates all the core concepts: HTTP flow, JSON formatting, SSE streaming, conversation history, and the stateless API design. That's the foundation for understanding every LLM product out there.

**Remember:** This is build-to-learn. If you understand how this simple version works, you understand how the complex versions work—they're just adding features on top of these same primitives.
