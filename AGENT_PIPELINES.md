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

