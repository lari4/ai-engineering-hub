# Agent Pipelines and Workflows

This document provides detailed documentation of all agent pipelines and workflows in the AI Engineering Hub application. Each pipeline shows how prompts, agents, and data flow through the system.

## Table of Contents

1. [Corrective RAG Workflow](#corrective-rag-workflow)
2. [Paralegal Agent Workflow](#paralegal-agent-workflow)
3. [Context Engineering Research Workflow](#context-engineering-research-workflow)
4. [Podcast Generation Pipeline](#podcast-generation-pipeline)
5. [Meeting Analysis Pipeline](#meeting-analysis-pipeline)
6. [Brand Monitoring Multi-Crew Workflow](#brand-monitoring-multi-crew-workflow)

---

## Corrective RAG Workflow

**Purpose**: This workflow implements a self-correcting RAG system that evaluates retrieval quality and performs web search when retrieved documents are irrelevant. It ensures high-quality responses by validating relevance before generating answers.

**Location**: `/corrective-rag/workflow.py`

**Key Components**:
- Document retriever
- Relevancy evaluator (binary yes/no)
- Query transformer
- Web search integration (Linkup API)
- Response synthesizer

### Pipeline Flow

```
┌─────────────────┐
│  StartEvent     │
│  (User Query)   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STEP 1: Retrieve                   │
│  - Get user query                   │
│  - Use retriever to find top-k docs │
│  - Store retrieved nodes in context │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│  STEP 2: Evaluate Relevance                 │
│  - For each retrieved document:             │
│    • Apply RELEVANCY_PROMPT_TEMPLATE        │
│    • Get binary score (yes/no)              │
│  - Collect relevant documents               │
│  - Decision: Are ALL documents relevant?    │
└────────┬────────────────────────────────────┘
         │
    ┌────┴────┐
    │         │
 YES│         │NO (any "no")
    │         │
    ▼         ▼
┌───────┐  ┌──────────────────────────────────────┐
│ Skip  │  │  STEP 3: Web Search                  │
│ Web   │  │  - Apply TRANSFORM_QUERY_TEMPLATE    │
│ Search│  │  - Generate optimized query          │
│       │  │  - Call Linkup API with new query    │
│       │  │  - Collect web search results        │
│       │  │  - Extract content from results      │
└───┬───┘  └──────────┬───────────────────────────┘
    │                 │
    └────────┬────────┘
             │
             ▼
┌─────────────────────────────────────────────┐
│  STEP 4: Query Result                       │
│  - Combine relevant_text + search_text      │
│  - Create Document from combined text       │
│  - Build SummaryIndex                       │
│  - Query the index with original question   │
│  - Return final answer                      │
└────────┬────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  StopEvent      │
│  (Final Answer) │
└─────────────────┘
```

### Data Flow

```
Input: query_str (user question)
  ↓
Retrieved Nodes: [Node1, Node2, Node3, ...]
  ↓
Relevancy Scores: ["yes", "no", "yes", ...]
  ↓
Relevant Text: concatenated text from "yes" nodes
  ↓
[IF any "no"] → Transformed Query → Web Search Results
  ↓
Combined Context: relevant_text + search_text
  ↓
Output: Final synthesized answer
```

### Prompts Used

1. **Relevancy Evaluation** (`DEFAULT_RELEVANCY_PROMPT_TEMPLATE`)
   - Input: `{context_str}`, `{query_str}`
   - Output: "yes" or "no"
   - Purpose: Filter irrelevant documents

2. **Query Transformation** (`DEFAULT_TRANSFORM_QUERY_TEMPLATE`)
   - Input: `{query_str}`
   - Output: Optimized search query
   - Purpose: Improve web search results

3. **Final Answer Generation** (implicit in SummaryIndex)
   - Input: Combined context + query
   - Output: Comprehensive answer
   - Purpose: Generate final response

---

## Paralegal Agent Workflow

**Purpose**: This workflow implements an intelligent legal research assistant that uses RAG for document knowledge, evaluates response quality, and falls back to web search when needed. It uses CrewAI Flows with routing capabilities.

**Location**: `/paralegal-agent-crew/src/workflows/agent_workflow.py`

**Key Components**:
- Vector database retriever with reranking
- RAG system for legal documents
- Response quality evaluator (router)
- Web search fallback (Firecrawl)
- Response synthesizer

### Pipeline Flow

```
┌─────────────────────┐
│  Start Event        │
│  (User Query)       │
└──────────┬──────────┘
           │
           ▼
┌────────────────────────────────────┐
│  STEP 1: Retrieve                  │
│  - Extract query from state        │
│  - Search vector DB (top-k docs)   │
│  - Return RetrieveEvent            │
└──────────┬─────────────────────────┘
           │
           ▼
┌────────────────────────────────────┐
│  STEP 2: Generate RAG Response     │
│  - Use RAG system prompt           │
│  - Generate answer from context    │
│  - Return EvaluateEvent            │
└──────────┬─────────────────────────┘
           │
           ▼
┌────────────────────────────────────────────┐
│  STEP 3: Evaluate Response (ROUTER)        │
│  - Apply ROUTER_EVALUATION_TEMPLATE        │
│  - LLM evaluates: GOOD or BAD              │
│  - Route based on quality:                 │
│    • GOOD → "synthesize"                   │
│    • BAD → "web_search"                    │
└──────────┬─────────────────────────────────┘
           │
      ┌────┴─────┐
      │          │
   GOOD         BAD
      │          │
      │          ▼
      │    ┌──────────────────────────────────┐
      │    │  STEP 4a: Perform Web Search     │
      │    │  - Apply QUERY_OPTIMIZATION      │
      │    │  - Generate optimized query      │
      │    │  - Call Firecrawl API            │
      │    │  - Extract search results        │
      │    │  - Return SynthesizeEvent        │
      │    └──────────┬───────────────────────┘
      │               │
      └───────┬───────┘
              │
              ▼
┌───────────────────────────────────────────────┐
│  STEP 5: Synthesize Response                  │
│  IF web_search_used:                          │
│    - Apply SYNTHESIS_TEMPLATE                 │
│    - Combine RAG + web results                │
│  ELSE:                                        │
│    - Refine RAG response                      │
│  - Return final answer with metadata          │
└──────────┬────────────────────────────────────┘
           │
           ▼
┌─────────────────────────┐
│  Return Final Result    │
│  {                      │
│    answer: string       │
│    rag_response: string │
│    web_search_used: bool│
│    web_results: string  │
│  }                      │
└─────────────────────────┘
```

### Prompts Used

1. **Router Evaluation** (`ROUTER_EVALUATION_TEMPLATE`)
2. **Query Optimization** (`QUERY_OPTIMIZATION_TEMPLATE`)
3. **Response Synthesis** (`SYNTHESIS_TEMPLATE`)
4. **RAG System Prompt** (from rag.py)

---

## Podcast Generation Pipeline

**Purpose**: Transforms documents, websites, or text into engaging podcast scripts with two speakers. Supports multiple styles and durations.

**Location**: `/notebook-lm-clone/src/podcast/script_generator.py`

### Pipeline Flow

```
┌──────────────────────────┐
│  Input Source            │
│  • Document (PDF, etc)   │
│  • Website URL           │
│  • Plain Text            │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────────────┐
│  STEP 1: Content Processing      │
│  - Parse document/website        │
│  - Extract text chunks           │
│  - Combine into single content   │
│  - Truncate to 8000 chars        │
└──────────┬───────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  STEP 2: Style & Duration Selection     │
│  Styles:                                │
│  • conversational (natural dialogue)    │
│  • educational (Q&A format)             │
│  • interview (interviewer + expert)     │
│  • debate (multiple perspectives)       │
│                                         │
│  Duration:                              │
│  • 5 min (3-4 main points)              │
│  • 10 min (thorough coverage)           │
│  • 15 min (comprehensive)               │
│  • 20 min (in-depth)                    │
└─────────┬───────────────────────────────┘
          │
          ▼
┌──────────────────────────────────────────┐
│  STEP 3: Script Generation               │
│  - Apply podcast generation prompt       │
│  - Include style instructions            │
│  - Include duration guidelines           │
│  - Add conversation rules                │
│  - Request JSON output format            │
└──────────┬───────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│  STEP 4: Validation & Cleaning           │
│  - Parse JSON response                   │
│  - Validate speaker alternation          │
│  - Clean speaker names (1, 2)            │
│  - Add punctuation if missing            │
│  - Ensure minimum length (2+ lines)      │
└──────────┬───────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│  Output: PodcastScript                   │
│  {                                       │
│    script: [                             │
│      {"Speaker 1": "Welcome..."},        │
│      {"Speaker 2": "Thanks..."}          │
│    ],                                    │
│    source_document: string,              │
│    total_lines: number,                  │
│    estimated_duration: string            │
│  }                                       │
└──────────────────────────────────────────┘
```

### Data Transformations

```
Document/Website/Text
  ↓
Raw Content Extraction
  ↓
Content Truncation (8000 chars)
  ↓
Style-Enhanced Prompt
  {
    style: "conversational",
    duration: "10 minutes",
    rules: [alternation, transitions, ...]
  }
  ↓
LLM Generation
  ↓
JSON Parsing
  ↓
Validation & Cleaning
  ↓
Structured Podcast Script
```

---

## Meeting Analysis Pipeline

**Purpose**: Processes multilingual meeting transcripts to extract summaries, action items, and speaker identities, translating all outputs to English.

**Location**: `/multilingual-meeting-notes-generator/src/services/text_analyzer.py`

### Pipeline Flow

```
┌──────────────────────────────┐
│  Input: Audio File           │
│  (any language)              │
└──────────┬───────────────────┘
           │
           ▼
┌──────────────────────────────────┐
│  Step 0: Audio Transcription     │
│  (External - OpenAI Whisper)     │
│  - Transcribe audio to text      │
│  - Identify speakers (A, B, C)   │
│  - Timestamp segments            │
└──────────┬───────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────┐
│  STEP 1: Meeting Summary Generation          │
│  Prompt: Meeting Summary Template            │
│  - Input: transcript_text (3000 chars)       │
│  - Process: Analyze in original language     │
│  - Output: JSON (English)                    │
│    {                                         │
│      topics_discussed: [...],                │
│      key_decisions: [...],                   │
│      next_steps: [...]                       │
│    }                                         │
└──────────┬───────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────┐
│  STEP 2: Action Items Extraction             │
│  Prompt: Action Items Template               │
│  - Input: transcript_text (2000 chars)       │
│  - Extract: tasks, assignees, dates          │
│  - Translate: descriptions to English        │
│  - Preserve: original names                  │
│  - Output: JSON array                        │
│    [{                                        │
│      description: "Task in English",         │
│      assignee: "Original Name",              │
│      due_date: "timeline",                   │
│      priority: "high/medium/low"             │
│    }]                                        │
└──────────┬───────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────┐
│  STEP 3: Speaker Identification              │
│  Prompt: Speaker ID Template                 │
│  - Input: transcript_text (1500 chars)       │
│  - Analyze: Name mentions, patterns          │
│  - Identify: Facilitator role                │
│  - Map: Speaker IDs to actual names          │
│  - Output: JSON mapping                      │
│    {"A": "Juan", "B": "Ana", ...}            │
└──────────┬───────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────┐
│  STEP 4: Meeting Title Generation            │
│  - Extract key topics from summary           │
│  - Generate concise title                    │
│  - Format: "Topic - Date" or "Meeting Type"  │
└──────────┬───────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────┐
│  Output: Complete Meeting Notes              │
│  {                                           │
│    title: "Meeting Title",                   │
│    summary: {topics, decisions, steps},      │
│    action_items: [{...}, {...}],             │
│    speakers: {id: name mapping},             │
│    transcript: formatted_text                │
│  }                                           │
└──────────────────────────────────────────────┘
```

### Language Processing Flow

```
Input: Multilingual Audio (Spanish, French, etc.)
  ↓
Transcription (with speaker labels)
  ↓
┌─────────────────────────────────────┐
│  Parallel Analysis (3 prompts)      │
│  ├─ Summary (translate to English)  │
│  ├─ Actions (translate to English)  │
│  └─ Speakers (preserve names)       │
└─────────────────────────────────────┘
  ↓
JSON Outputs (all in English)
  ↓
Structured Meeting Documentation
```

---

## Summary

This documentation covers the major agent pipelines:

1. **Corrective RAG**: Self-correcting retrieval with web search fallback
2. **Paralegal Agent**: Legal research with quality routing
3. **Context Engineering**: Multi-source research with evaluation (documented in PROMPTS_DOCUMENTATION.md)
4. **Podcast Generation**: Document-to-audio script transformation
5. **Meeting Analysis**: Multilingual meeting processing

Each pipeline demonstrates different architectural patterns:
- **Sequential Processing**: Corrective RAG, Podcast Generation
- **Router-Based**: Paralegal Agent (GOOD/BAD routing)
- **Parallel Retrieval**: Context Engineering (4 simultaneous sources)
- **Multi-Step Analysis**: Meeting Analysis (summary, actions, speakers)

For detailed prompt specifications, see `PROMPTS_DOCUMENTATION.md`.

