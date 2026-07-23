                                       # CartEase — RAG-Powered Smart Returns Engine 🛒🤖 

Problem Statement
As an AI Product Management intern, I evaluated and stress-tested the conversational AI support systems of Lenskart, Nykaa, boAt, Decathlon, and MakeMyTrip to understand the product trade-offs behind their chatbot experiences — how they balance UX, guardrails, retrieval quality, and reliability.

I tested their support bots using edge-case policy prompts, boundary-testing queries, and out-of-scope scenarios.

Key Insights:

Open systems — some bots answered requests well beyond support scope, showing loose conversational boundaries that hurt consistency.
High-control systems — some forced OTPs or rigid button flows even for simple FAQs, improving control but adding friction.
Guardrails vs. reliability — retrieval-focused bots held their topic boundaries well, but broke down on complex cases, falling back to generic responses instead of graceful, useful fallbacks.

So I built one myself — a return/refund AI agent that tries to get the balance right: safe, grounded, and low-friction where it can be, strict where it must be.
What I Built: CartEase
A 3-stage agentic workflow, like a real support team:

Router — classifies the message: FAQ, refund request, or off-topic.
Verifier — extracts Order ID + reason, checks a live order database, calculates return eligibility with plain code (not an LLM guess).
Decider — if eligible, an LLM writes a short approval message from verified facts. If not, an instant static rejection — no LLM cost.

START → Question Classifier

  ├── FAQ      → Knowledge Retrieval (RAG) → LLM → Answer

  ├── Refund   → Extract Info → Check Real Order Data → Eligible?

  │                                  ├── Yes → LLM writes approval

  │                                  └── No  → Instant rejection

  └── Off-topic → Polite refusal
Tech Stack
Platform: Dify.ai (Chatflow) · LLM: Llama-3.1-8b-instant (Groq) · RAG: Dify Knowledge Retrieval · Live data: Google Sheets + SheetDB.io API · Logic: Python (Code node) · Nodes: Question Classifier, Knowledge Retrieval, LLM, Parameter Extractor, HTTP Request, Code, IF/ELSE, Answer
PM Thinking Applied
Cost control: off-topic and rejected requests never touch the LLM — stopped early by rule-based routing.
Friction vs. trust: FAQs are instant; real refunds go through a verified, stricter path.
No hallucinated policies: the LLM never invents approvals — it only rephrases facts a code check already verified.
Bugs I Found & Fixed
During testing, I caught and fixed real issues — a hallucinated refund approval, an unreliable RAG retrieval case, and a silent workflow crash from a disconnected branch. Each fix is documented in the commit history / available on request. 
Files Here
cartease-smart-returns.yml — exported Dify workflow
ecommerce_return_policy.txt — policy doc used as the knowledge base
Run It Yourself
Sign up free at dify.ai
Studio → Create → Import DSL → upload cartease-smart-returns.yml
Upload ecommerce_return_policy.txt as Knowledge Base, link it in the Knowledge Retrieval node
(Optional) Connect your own Google Sheet + SheetDB.io API for live order data
What's Next
Real memory across messages for the refund flow
Paid embedding model for more reliable retrieval
Authentication before connecting to a real orders database



Research → architecture → build → real bugs found and fixed — an end-to-end look at how I approach AI product problems.

