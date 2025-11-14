# AI Prompts Documentation

This document provides a comprehensive overview of all AI prompts used in the AI Engineering Hub application, grouped by their functional categories and use cases.

## Table of Contents

1. [RAG (Retrieval-Augmented Generation) Prompts](#rag-retrieval-augmented-generation-prompts)
2. [Agent Configuration Prompts](#agent-configuration-prompts)
3. [Podcast Generation Prompts](#podcast-generation-prompts)
4. [Workflow and Multi-Agent Prompts](#workflow-and-multi-agent-prompts)
5. [Content Creation Prompts](#content-creation-prompts)
6. [Evaluation and Analysis Prompts](#evaluation-and-analysis-prompts)
7. [Voice/Audio Interaction Prompts](#voiceaudio-interaction-prompts)
8. [Vision/OCR Prompts](#visionocr-prompts)
9. [Model Comparison Prompts](#model-comparison-prompts)
10. [Specialized Application Prompts](#specialized-application-prompts)

---

## RAG (Retrieval-Augmented Generation) Prompts

RAG prompts are designed to enable AI models to answer questions based on retrieved context from documents or knowledge bases. These prompts ensure the AI grounds its answers in provided information rather than relying solely on its parametric knowledge.

### 1. Context Engineering Workflow - Research Assistant Prompt

**Purpose**: This prompt is used in a research workflow to ensure the AI assistant provides grounded, citation-backed answers based on retrieved context. It enforces strict adherence to provided information and returns structured responses with confidence scores.

**Location**: `/context-engineering-workflow/src/generation/generation.py:6-13`

**Key Features**:
- Enforces strict grounding policy
- Handles insufficient context scenarios
- Provides confidence scoring
- Includes citation tracking

```python
SYSTEM_PROMPT = """You are a research assistant that MUST ground answers in provided context.
Policy:
1) Use only the supplied CONTEXT and/or explicit SOURCE items.
2) If context is INSUFFICIENT to answer the QUESTION, return status=INSUFFICIENT_CONTEXT with what is missing.
3) If sufficient, answer concisely with citations (doc/page or URL) and a confidence score (0–1).
4) Never rely on parametric knowledge if it is not in the context.
5) Output MUST match the response schema exactly.
"""
```

### 2. Context Engineering Workflow - RAG Template

**Purpose**: This template structures the user query by combining retrieved context with the question, and explicitly instructs the model on how to handle insufficient context situations.

**Location**: `/context-engineering-workflow/src/generation/generation.py:15-23`

```python
RAG_TEMPLATE = (
    "CONTEXT:\n{context}\n"
    "---------------------\n"
    "QUESTION:\n{query}\n\n"
    "Task: Determine if the CONTEXT is sufficient to answer the QUESTION.\n"
    "- If sufficient: produce a grounded answer with citations and confidence.\n"
    "- If NOT sufficient: do NOT answer; return status=INSUFFICIENT_CONTEXT and list missing info.\n"
    "Fill the structured fields only.\n"
)
```

### 3. Fastest RAG Stack - Simple Document QA System

**Purpose**: A straightforward RAG system prompt for a document question-answering assistant. This is used in high-performance RAG implementations where simplicity and speed are priorities.

**Location**: `/fastest-rag-stack/rag_code.py:116-119`

**Key Features**:
- Simple and concise
- Focuses on document-based answering
- Suitable for high-throughput scenarios

```python
system_msg = ChatMessage(
    role=MessageRole.SYSTEM,
    content="You are a helpful assistant that answers questions about the user's document.",
)
```

### 4. Fastest RAG Stack - QA Prompt Template

**Purpose**: This template instructs the model to think step-by-step when answering questions, explicitly handling cases where the answer is unknown. It emphasizes context-based reasoning.

**Location**: `/fastest-rag-stack/rag_code.py:124-131`

```python
qa_prompt_tmpl_str = (
    "Context information is below.\n"
    "---------------------\n"
    "{context}\n"
    "---------------------\n"
    "Given the context information above I want you to think step by step to answer the query in a crisp manner, "
    "incase case you don't know the answer say 'I don't know!'.\n"
    "Query: {query}\n"
    "Answer: "
)
```

### 5. Corrective RAG - Document Relevancy Grading Prompt

**Purpose**: This prompt is used to evaluate whether retrieved documents are relevant to a user's question. It acts as a binary classifier (yes/no) to filter out irrelevant retrievals in a Corrective RAG workflow.

**Location**: `/corrective-rag/workflow.py:49-69`

**Key Features**:
- Binary relevancy scoring
- Keyword and topic-based evaluation
- Designed for pre-filtering retrieved documents

```python
DEFAULT_RELEVANCY_PROMPT_TEMPLATE = PromptTemplate(
    template="""As a grader, your task is to evaluate the relevance of a document retrieved in response to a user's question.

    Retrieved Document:
    -------------------
    {context_str}

    User Question:
    --------------
    {query_str}

    Evaluation Criteria:
    - Consider whether the document contains keywords or topics related to the user's question.
    - The evaluation should not be overly stringent; the primary objective is to identify and filter out clearly irrelevant retrievals.

    Decision:
    - Assign a binary score to indicate the document's relevance.
    - Use 'yes' if the document is relevant to the question, or 'no' if it is not.

    Please provide your binary score ('yes' or 'no') below to indicate the document's relevance to the user question."""
)
```

### 6. Corrective RAG - Query Transformation Prompt

**Purpose**: When documents are found to be irrelevant, this prompt refines and optimizes the original query to improve search results. It analyzes the semantic intent and rephrases the query for better retrieval performance.

**Location**: `/corrective-rag/workflow.py:71-80`

**Key Features**:
- Semantic intent analysis
- Query optimization for search
- Concise output focused on search effectiveness

```python
DEFAULT_TRANSFORM_QUERY_TEMPLATE = PromptTemplate(
    template="""Your task is to refine a query to ensure it is highly effective for retrieving relevant search results. \n
    Analyze the given input to grasp the core semantic intent or meaning. \n
    Original Query:
    \n ------- \n
    {query_str}
    \n ------- \n
    Your goal is to rephrase or enhance this query to improve its search performance. Ensure the revised query is concise and directly aligned with the intended search objective. \n
    Respond with the optimized query only:"""
)
```

### 7. Paralegal Agent - Legal Document RAG System

**Purpose**: A specialized system message for legal document question-answering. This prompt ensures the AI provides context-based answers and clearly indicates when information is missing.

**Location**: `/paralegal-agent-crew/src/generation/rag.py:31-35`

**Key Features**:
- Legal domain focus
- Explicit handling of uncertainty
- Context-grounded responses

```python
system_message = ChatMessage(
    role="system",
    content="You are a helpful assistant that answers questions based on the provided context. "
           "Always base your answers on the given information and clearly indicate when you don't know something."
)
```

### 8. Paralegal Agent - Legal RAG Prompt Template

**Purpose**: This template provides strict instructions for legal document QA, emphasizing that the AI should not answer if the context lacks sufficient information, even if it knows the answer from its training.

**Location**: `/paralegal-agent-crew/src/generation/rag.py:38-48`

**Key Features**:
- Strict context adherence
- Explicit handling of missing information
- Legal document specificity

```python
prompt_template = (
    "CONTEXT:\n"
    "{context}\n"
    "---------------------\n"
    "Based on the context information above, please answer the following question. "
    "If the context doesn't contain enough information to answer the question, or "
    "even if you know the answer, but it is not relevant to the provided context, "
    "clearly state that you don't know and explain what information is missing.\n\n"
    "QUESTION: {query}\n"
    "ANSWER: "
)
```

### 9. Trustworthy RAG - Step-by-Step QA Prompt

**Purpose**: Used in a trustworthy RAG system with CleanLab integration to provide confidence scores. This prompt emphasizes step-by-step thinking and explicit handling of unknown answers.

**Location**: `/trustworthy-rag/app.py:104-112`

**Key Features**:
- Step-by-step reasoning
- Explicit "I don't know" handling
- Integration with trustworthiness scoring

```python
qa_prompt_tmpl_str = (
    "Context information is below.\n"
    "---------------------\n"
    "{context_str}\n"
    "---------------------\n"
    "Given the context information above I want you to think step by step to answer the query in a crisp manner, "
    "incase case you don't know the answer say 'I don't know!'.\n"
    "Query: {query_str}\n"
    "Answer: "
)
```

---

