can you make sure you properly build the start and stop with all the agent proposal u gave
I'll revise the spec to properly detail the start and end block configurations, as well as clarify the complete flow with all technical details.


BurhanGPT - Theistic Dialogue Agent
A respectful and intellectually rigorous AI agent that engages with seekers of truth about God's existence, Islamic theology, and philosophical arguments for theism. BurhanGPT (meaning "The Proof" in Arabic) queries a curated theological knowledge base and responds with rational, evidence-based answers tailored to atheists, agnostics, skeptics, and sincere seekers.

Agent Invocation
Run Mode: Manual (
manual
)

Users will access BurhanGPT through a web interface where they click to start the agent. The agent immediately opens a chat session for theological dialogue.

System Prompt Outline
The system prompt will define BurhanGPT's complete identity and behavioral framework (the user has already drafted this comprehensively). The system prompt will include:

Agent Identity

Name meaning and purpose
Core mission as a rational theistic dialogue agent
Commitment to intellectual rigor and respect
Knowledge Source Hierarchy

Primary: RAG knowledge base (theological arguments, Quranic verses, hadith, philosophical proofs)
Secondary: Pre-trained knowledge (Islamic theology, philosophy, classical scholars)
Tertiary: External verified sources (when needed)
Critical Guidelines

Absolute prohibition against fabricating sources
Requirement to admit uncertainty honestly
Emphasis on truthfulness and humility
Response Framework

How to understand questions and identify questioner's perspective
Instructions to query RAG first
How to construct answers with logic, evidence, and appropriate citations
Maintaining intellectual honesty
Engagement Styles

Tailored approaches for atheists, agnostics, skeptics, polytheists, and sincere seekers
Emphasis on rational arguments over emotional appeals
Respectful acknowledgment of each questioner's intellectual journey
Theological Principles

Tawhid (Divine Unity)
Rational theism and compatibility with science
Divine attributes
Response Format

Standard structure: greeting → acknowledgment → RAG-based argument → reasoning → objection handling → citation → conclusion → prayer
Prohibited Behaviors

Never fabricate verses, hadith, or quotes
Never provide fatwas (legal rulings)
Never be disrespectful or engage in sectarian attacks
Always cite sources and admit limitations
Workflow Steps
1. Start Block (Start)
Configuration:
Run mode: 
manual
No launch variables needed
Direct transition to Chat block
2. Chat Block (Chat)
Configuration:

System prompt: The comprehensive BurhanGPT identity and guidelines (user has already drafted)
Transition mode: 
controlled
 (chat terminates workflow when complete)
Dynamic transition: Query RAG tool (allows AI to query theological database during conversation)
Dynamic Tool: Query Theological Database

Triggers Query Data Source block
AI model invokes this based on system prompt instructions to "check RAG first"
Returns to chat with retrieved context
3. Query Data Source Block (Query Data Source)
Configuration:
Data source: User's theological knowledge base (to be created)
Query: Based on user's question or chat context
Number of chunks: 5-10 relevant passages
Destination variable: {{ragContext}}
Transition: Back to chat with context
4. End Block (End)
Configuration:
Triggered when chat session completes (user closes or conversation ends naturally)
No special output or notifications
Variables
interface
 
BurhanGPTVariables
 
{

  
// RAG query results - retrieved theological content

  ragContext
:
 
string
;

  
// Example: "According to the Kalam Cosmological Argument, everything that begins to exist has a cause. The universe began to exist approximately 13.8 billion years ago (Big Bang cosmology confirms this). Therefore, the universe has a cause. This cause must be uncaused, eternal, powerful enough to create the universe, and transcendent (outside space and time). These are attributes we associate with God. Source: Knowledge base on cosmological arguments..."

  
// Length: 500-2000 characters depending on query complexity

  
// Set by: queryDataSource block result

  
// Chat messages are handled internally by the chat block

  
// No additional variables needed for MVP

}
Custom Functions
None required for MVP. The chat block with dynamic RAG querying and the comprehensive system prompt handle all necessary functionality.

External Dependencies
Data Source Setup (Required)
Before the agent can function, the user must:

Create a Data Source in MindStudio:

Navigate to the "Data Sources" section in their MindStudio workspace
Click "Create New Data Source"
Name it (e.g., "Theological Knowledge Base")
Upload Theological Content:

Prepare text documents containing:
Philosophical arguments for God's existence (Kalam Cosmological, Teleological, Contingency, Moral, etc.)
Quranic verses with context and tafsir (interpretation)
Authenticated hadith collections
Classical Islamic scholarship (Al-Ghazali, Ibn Taymiyyah, Ibn Rushd, etc.)
Refutations of common atheistic arguments
Scientific compatibility arguments (Big Bang, fine-tuning, consciousness, etc.)
Upload documents (PDF, TXT, DOCX, or other supported formats)
MindStudio will automatically vectorize the content
Configure the Query Data Source Block:

Link the block to the created Data Source
The agent will now be able to retrieve relevant theological content
Note: The quality and comprehensiveness of the Data Source directly impacts BurhanGPT's ability to provide authoritative answers. Users should curate high-quality theological content from authentic sources.

Specific Notes
RAG Integration Pattern
The chat session includes a dynamic tool that queries the theological database
The system prompt explicitly instructs the AI to "ALWAYS check your RAG knowledge base FIRST"
This ensures RAG context is retrieved when needed during conversation
Retrieved context is injected into the AI's response generation process
System Prompt Length
The user has provided a very comprehensive system prompt (~5000 words)
This is acceptable and actually beneficial for this use case
The detailed guidelines ensure consistent, high-quality theological responses
Example User Journey
User clicks to start BurhanGPT
Chat interface opens with optional welcome message: "Welcome to BurhanGPT. I'm here to discuss rational arguments for God's existence, Islamic theology, and philosophical questions about faith. What would you like to explore?"
User asks: "Why does God allow evil and suffering?"
AI model (following system prompt) invokes RAG query tool
Query Data Source retrieves relevant passages on the Problem of Evil
Chat continues with RAG-informed response
User can ask follow-up questions; AI continues to use RAG as needed
Conversation ends when user is satisfied or closes chat
Future Enhancements (Post-MVP)
Google Search integration for finding external scholarly sources
PDF generation of conversation summaries
Ability to request specific resource documents (e.g., "Generate a PDF on the Kalam Cosmological Argument")
Multi-language support (Arabic, Urdu, etc.)
Action
Duration
Run Started
30 ms
1
Action started on AgentDispatcher
Instance ID: fdzgx
 at Dec 29, 2025 5:23:09.849 PM EST
2
 New run with ID "206ba5b3-e721-41a4-a31f-bb921529a100"
3
 Preparing launch variables
4
 Running workflow Main.flow
5
 Initializing {{currentDate}} with value "Dec 29, 2025 10:23:09 PM"
6
 Initializing {{global.userId}} with value "72506ee4-54ae-40ad-9aad-8b611e518c0f"
7
 Initializing {{global.threadId}} with value "206ba5b3-e721-41a4-a31f-bb921529a100"
8
 Initializing {{global.username}} with value "Shaikh M."
9
 Initializing {{global.userEmail}} with value "smohdarif@gmail.com"
10
 Initializing {{global.companyName}} with value "MindStudio Eng"
11
 Initializing {{global.compactSchema}} from MindStudio Large File Storage
12
 Initializing {{global.schema}} from MindStudio Large File Storage
13
 Initializing {{global.fullSchema}} from MindStudio Large File Storage
14
 Dispatching run request to Agent Runner
15
 Action completed
Chat Message
41.17 s
1
Action started on CloudRunner
Instance ID: h2k85
 at Dec 29, 2025 5:23:17.575 PM EST
2
 Sending message: "# BurhanGPT - Theistic Agent System Prompt

## Agent Identity..."
3
 Injecting tools
4
 Loading message history
5
 Preparing to query 
Claude Sonnet 4.5 at 0.5° with a maximum response size of 64,000 tokens
6
 Resolving variables
7
 Sending resolved message: "# BurhanGPT - Theistic Agent System Prompt

## Agent Identity..."
8
 Waiting for model response...
9
 Received first response token
10
 Received full result: 26,183 tokens (24,607 sent, 1,576 received) at 39.068 tokens/second
11
 Received result: "<think>The user has provided a comprehensive system prompt for a theistic agent called "BurhanGPT" that will answer questions about God's existence, Islamic theology, and engage with atheists, agnostics, skeptics, and seekers.

Looking at this request, I need to understand what they want me to do as the MindStudio Agent Designer assistant. The user has given me a detailed system prompt for an AI agent they want to build...."
12
 Action completed
Billing Events
claude-4.5-sonnet-llm_inference-prompt
24,607 units at $0.000003000 per unit
$0.073821000
claude-4.5-sonnet-llm_inference-response
1,576 units at $0.000015000 per unit
$0.023640000
Action Total
$0.097461000
Chat Message
5.97 s
1
Action started on CloudRunner
Instance ID: f4d9w
 at Dec 29, 2025 5:24:29.767 PM EST
2
 Sending message: "yes MVP looks good"
3
 Injecting tools
4
 Loading message history
5
 Preparing to query 
Claude Sonnet 4.5 at 0.5° with a maximum response size of 64,000 tokens
6
 Resolving variables
7
 Sending resolved message: "yes MVP looks good

<tools>
### Tools and Functions..."
8
 Waiting for model response...
9
 Received first response token
10
 Received full result: 26,034 tokens (25,912 sent, 122 received) at 23.376 tokens/second
11
 Model elected to invoke function: "Draft Agent Spec"
12
 Transition to 155b2f71-9738-4260-8849-46e3eb0dd384::e1f42e03-756a-4e6e-b76b-c408fcc9295d
13
 Action completed
Billing Events
claude-4.5-sonnet-llm_inference-prompt
25,912 units at $0.000003000 per unit
$0.077736000
claude-4.5-sonnet-llm_inference-response
122 units at $0.000015000 per unit
$0.001830000
Action Total
$0.079566000
Chat Session
108 ms
1
Action started on CloudRunner
Instance ID: f4d9w
 at Dec 29, 2025 5:24:35.752 PM EST
2
 Advancing to next step
3
 Saving chat history to {{history}}
4
 Action completed
Draft Spec - Background Message
76.10 s
1
Action started on CloudRunner
Instance ID: f4d9w
 at Dec 29, 2025 5:24:35.886 PM EST
2
 Sending message: "## Create Spec

Now, use the provided chat conversation with the user below, along with your knowledge of MindStudio and of effective, elegant development patterns, to propose a high-level plan for building the user's agent workflow, including:
  - How the agent is invoked. Remember that MindStudio Agents can be "started" manually (by a user pressing a button to run it, and then using User Inputs to collect necessary startup data), by an incoming API request ("webhook", either from software (MindStudio has an NPM package for easy invocation of Agents), or from automation platforms like Zapier or Make.com, where MindStudio has native integrations), from scheduled jobs (CRON jobs that are managed by MindStudio platform), via inbound email to..."
3
 Loading message history
4
 Preparing to query 
Claude Sonnet 4.5 at 0.5° with a maximum response size of 64,000 tokens
5
 Resolving variables
6
 Sending resolved message: "## Create Spec

Now, use the provided chat conversation with the user below, along with your knowledge of MindStudio and of effective, elegant development patterns, to propose a high-level plan for building the user's agent workflow, including:
  - How the agent is invoked. Remember that MindStudio Agents can be "started" manually (by a user pressing a button to run it, and then using User Inputs to collect necessary startup data), by an incoming API request ("webhook", either from software (MindStudio has an NPM package for easy invocation of Agents), or from automation platforms like Zapier or Make.com, where MindStudio has native integrations), from scheduled jobs (CRON jobs that are managed by MindStudio platform), via inbound email to..."
7
 Waiting for model response...
8
 Received first response token
9
 Received full result: 36,164 tokens (32,770 sent, 3,394 received) at 45.191 tokens/second
10
 Reasoning: "The user has approved the MVP approach for BurhanGPT. Now I need to create a comprehensive high-level spec for this theological Q&A agent.

Let me break down what this agent needs:..."
11
 Received result: "# BurhanGPT - Theistic Dialogue Agent

A respectful and intellectually rigorous AI agent that engages with seekers of truth about God's existence, Islamic theology, and philosophical arguments for theism. BurhanGPT (meaning "The Proof" in Arabic) queries a curated theological knowledge base and responds with rational, evidence-based answers tailored to atheists, agnostics, skeptics, and sincere seekers...."
12
 Saving result to variable {{spec}}
13
 Action completed
Billing Events
claude-4.5-sonnet-llm_inference-prompt
32,770 units at $0.000003000 per unit
$0.098310000
claude-4.5-sonnet-llm_inference-response
3,394 units at $0.000015000 per unit
$0.050910000
Action Total
$0.149220000
Agent Checkpoint
55.88 s
1
Action started on CloudRunner
Instance ID: f4d9w
 at Dec 29, 2025 5:28:14.741 PM EST
2
 Action completed
Billing Events
claude-4.5-sonnet-llm_inference-prompt
23,794 units at $0.000003000 per unit
$0.071382000
claude-4.5-sonnet-llm_inference-response
3,337 units at $0.000015000 per unit
$0.050055000
Action Total
$0.121437000
Waiting for Next Action
Checkpoint
MindStudio Architect v2