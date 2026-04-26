# RAG AI Agent

A simple, student-friendly Retrieval-Augmented Generation (RAG) project built with **LangGraph**, **ChromaDB**, **Pydantic**, and **local HuggingFace embeddings**.

The current version is designed as a **health and fitness learning project**. It uses documents about health, gym tips, and fitness guides to teach students how an agentic LangGraph workflow can search a vector database, run parallel specialist nodes, and produce grounded answers.

## What This Project Teaches

This project is split into four clear parts:

1. `ingestion.py`
   Turns PDF files into a searchable vector database.
2. `rag_agent.py`
   Shows the core teaching workflow with retrieval, parallel specialists, and routing.
3. `main.py`
   Runs the unified guardrailed and evaluated CLI so users can ask questions.
4. `guardrails_rag_graph.py`
   Wraps the RAG workflow with input guardrails, output guardrails, and in-pipeline evaluation.

## Architecture

```text
PDF files
  -> ingestion.py
  -> chunks + embeddings
  -> Chroma vector database

User question
  -> input guardrails scan, redact, or block
  -> LangGraph RAG workflow
  -> search_index retrieves relevant chunks
  -> health, gym, and fitness specialists run in parallel
  -> planner chooses quick or detailed response
  -> output guardrails review and redact
  -> evaluation node records automatic RAG quality checks
  -> final response with sources, safety notes, and evaluation summary
```

## Project Flow

### 1. Ingestion Phase

`ingestion.py` prepares the knowledge base.

It does four things:

1. Load PDF files from `data/`
2. Split PDF pages into smaller chunks
3. Create embeddings for those chunks using a local HuggingFace model
4. Save the chunks and embeddings in `chroma_db/`

Important idea for students:

Ingestion is like preparing a library before the assistant can answer questions.

### 2. Health Fitness Agent Phase

`rag_agent.py` now defines a more agentic LangGraph workflow that matches a classroom-friendly pattern:

```text
START
  -> understand_question
  -> search_index
  -> health_specialist
  -> gym_specialist
  -> fitness_specialist
  -> pick_response_mode
  -> quick_answer OR detailed_answer
  -> END
```

This graph teaches several LangGraph ideas clearly:

1. `understand_question`
   Interprets what the user is asking before retrieval
2. `search_index`
   Explicitly searches the Chroma vector database
3. `health_specialist`, `gym_specialist`, `fitness_specialist`
   Three parallel nodes that each interpret the same retrieved context from a different angle
4. `pick_response_mode`
   A fan-in decision node that chooses whether the final answer should be quick or detailed
5. `quick_answer` / `detailed_answer`
   Conditional routes that show students how LangGraph can branch based on state

### 3. Application Phase

`main.py` is the interactive command-line app. By default it uses the unified guardrailed and evaluated graph from `guardrails_rag_graph.py`.

It:

1. Checks whether the vector database exists
2. Starts a question-answer loop
3. Sends each user question through guardrails, the LangGraph RAG workflow, output checks, and evaluation

## Project Structure

```text
RAG_AI_Agent/
|-- main.py            # Interactive CLI app
|-- ingestion.py       # PDF loading, chunking, embeddings, Chroma storage
|-- rag_agent.py       # Health fitness LangGraph workflow with parallel nodes
|-- guardrails_rag_graph.py # Unified guardrails + RAG + evaluation graph
|-- rag_evaluator/     # Search, answer, and LLM-judge evaluation module
|-- requirements.txt   # Python dependencies
|-- .env.example       # Environment variable template
|-- data/              # Put your PDF files here
`-- chroma_db/         # Local vector database created after ingestion
```

## Setup

### 1. Create and activate a virtual environment

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
pip install -r requirements.txt
```

### 3. Create your `.env` file

On Windows PowerShell:

```powershell
copy .env.example .env
```

Then open `.env` and add your `OPENAI_API_KEY`.

Note:

- The LLM answer generation uses OpenAI.
- The embedding model is local HuggingFace, so embeddings do not need an OpenAI embedding API call.

### 4. Add PDFs

Put your PDF files into the `data/` folder.

## How To Run

### Step 1: Build the vector database

```powershell
python ingestion.py
```

This reads PDFs from `data/` and creates the local Chroma vector database in `chroma_db/`.

### Step 2: Start the RAG app

```powershell
python main.py
```

Then ask questions such as:

```text
What do these documents say about beginner workout routines?
What health advice is mentioned for staying consistent with exercise?
What gym tips do these documents give for strength training?
Create a detailed answer about building a simple weekly fitness routine from these documents.
```

### Optional: Run the agent file directly

If you want to test only the LangGraph agent without the chat loop:

```powershell
python rag_agent.py
```

To exit:

```text
quit
```

## Rebuilding the Vector Database

If you change the PDFs or change chunking settings in `ingestion.py`, rebuild the vector database.

On Windows PowerShell:

```powershell
Remove-Item -Recurse -Force .\chroma_db
python ingestion.py
```

Then run:

```powershell
python main.py
```

## Student-Friendly Customization Points

Students can safely experiment with these values first:

In `ingestion.py`:

- `CHUNK_SIZE`
- `CHUNK_OVERLAP`
- `EMBEDDING_MODEL`

In `rag_agent.py`:

- `TOP_K`
- `LLM_MODEL`
- `TEMPERATURE`
- prompts inside `understand_question`
- prompts inside the specialist nodes
- routing logic in `pick_response_mode`

These are good starting points for assignments because they let students see how retrieval and generation behavior changes without needing to redesign the whole project.

## Suggested Learning Path

1. Read `ingestion.py` to understand how documents become searchable.
2. Read `rag_agent.py` to understand the core LangGraph workflow.
3. Read `guardrails_rag_graph.py` to see guardrails and evaluation wrapped around that workflow.
4. Run `python ingestion.py`
5. Run `python rag_agent.py` if you want to test only the core teaching graph.
6. Run `python main.py` for the full guardrails + RAG + evaluation pipeline.
7. Change one setting at a time and observe the result.

## Current LangGraph Design

This project now uses LangGraph in a more agentic but still teachable way.

The core teaching graph in `rag_agent.py` is:

```text
START
  -> understand_question
  -> search_index
  -> health_specialist
  -> gym_specialist
  -> fitness_specialist
  -> pick_response_mode
  -> quick_answer OR detailed_answer
  -> END
```

That makes it a strong base for future student extensions such as:

- adding a router node
- adding query rewriting
- adding answer checking
- adding conversation memory
- switching retrieval strategies
- adding more specialist branches
- using different routing rules for beginner vs advanced fitness users

The default CLI uses this unified production-style graph from `guardrails_rag_graph.py`:

```text
START
  -> regex_input_guard
  -> nlp_input_guard
  -> understand_question
  -> search_index
  -> health_specialist / gym_specialist / fitness_specialist
  -> pick_response_mode
  -> quick_answer OR detailed_answer
  -> guardrail_agent
  -> regex_output_guard
  -> nlp_output_guard
  -> evaluate_response
  -> deliver_response
  -> END
```

## RAG Evaluator Module

This repository also includes a production-oriented `rag_evaluator` package for measuring retrieval quality, generated-answer quality, and LLM-as-a-judge hallucination risk.

### Installation

For editable local development:

```powershell
pip install -e .
```

To include the optional LLM judge dependency:

```powershell
pip install -e ".[llm]"
```

### Quick Start

```python
from datetime import UTC, datetime

from rag_evaluator import (
    AnswerEvalInput,
    AnswerEvaluator,
    LLMJudge,
    RAGEvaluationReport,
    RetrievedDocument,
    SearchEvaluator,
    SearchResult,
)
from rag_evaluator.utils import format_report

query = "What is Apple's Q3 2024 revenue?"
sources = [
    "Apple Q3 2024 earnings report: revenue was $85.5 Billion, up 5% year-over-year.",
    "Apple stock price today.",
]

search_result = SearchResult(
    query=query,
    total_relevant_in_db=1,
    retrieved_docs=[
        RetrievedDocument(doc_id="1", content=sources[0], is_relevant=True, relevance_score=1.0),
        RetrievedDocument(doc_id="2", content=sources[1], is_relevant=False),
    ],
)

search_metrics = SearchEvaluator().evaluate([search_result])
answer_metrics = AnswerEvaluator().evaluate(
    AnswerEvalInput(
        query=query,
        generated_answer="Apple's Q3 2024 revenue was $85.5 billion, up 5%.",
        reference_answer="Apple reported Q3 2024 revenue of $85.5 Billion, up 5% year-over-year.",
        source_documents=sources,
    )
)

# Optional: requires OPENAI_API_KEY or an OpenAI-compatible internal endpoint.
# judge = LLMJudge(model="gpt-4o", base_url="https://your-internal-llm-endpoint")
# judge_metrics = judge.evaluate(query, generated_answer, sources)

report = RAGEvaluationReport(
    query=query,
    search_metrics=search_metrics,
    answer_metrics=answer_metrics,
    llm_judge_metrics=None,
    timestamp=datetime.now(UTC).isoformat(),
)
print(format_report(report))
```

Run the full example:

```powershell
python examples/run_evaluation.py
```

### Metrics Reference

| Metric | Type | Question | Range | Good Value |
| --- | --- | --- | --- | --- |
| MRR | Search | How fast to first relevant doc? | 0-1 | >0.8 |
| MAP | Search | Overall ranking quality? | 0-1 | >0.7 |
| Precision | Search | What % retrieved are relevant? | 0-1 | >0.8 |
| Recall | Search | What % of relevant docs found? | 0-1 | >0.7 |
| F1 | Search | Balance of precision & recall? | 0-1 | >0.7 |
| NDCG | Search | Ranking quality with position weighting? | 0-1 | >0.8 |
| ROUGE-1 | Answer | Word overlap (unigram)? | 0-1 | >0.5 |
| ROUGE-2 | Answer | Phrase overlap (bigram)? | 0-1 | >0.3 |
| ROUGE-L | Answer | Longest common subsequence? | 0-1 | >0.4 |
| Fuzzy | Answer | String similarity with typo tolerance? | 0-100 | >70 |
| Grounding% | LLM | What % of sources support answer? | 0-100 | >80% |
| TP% | LLM | What % of claims are supported? | 0-100 | >90% |
| FP% | LLM | What % of claims are hallucinated? | 0-100 | <10% |
| Relevancy | LLM | Is answer direct and not evasive? | 0-1 | 1 |

## Quick Start Commands

If you just want the minimum commands on Windows PowerShell:

```powershell
cd "c:\Users\nisar\Documents\AI Builder 3\Projects\RAG_AI_Agent"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
python ingestion.py
python main.py
```
