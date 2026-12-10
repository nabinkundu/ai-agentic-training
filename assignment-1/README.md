# Supervised Multi-Agent Blog Generation System

A production-grade, supervised multi-agent system built using **LangGraph**, **Ollama (`llama3.1`)**, and **Tavily**. The system generates grounded, publication-ready ~500-word blog posts on complex technical topics (e.g., *"When to Use an Agent as a Tool vs. an Agent as a Sub-Agent"*) under deterministic quality gates and human editorial oversight.

---

## 1. System Architecture

The pipeline uses a **Hub-and-Spoke** state graph governed by a central **Supervisor Agent**. Specialized worker nodes report all intermediate artifacts directly to the Supervisor, which evaluates them before routing down the graph.

```
                      +-------------------+
                      |      START        |
                      +---------+---------+
                                |
                                v
               +---------------------------------+
        +----->|         Supervisor Node         |----+
        |      +---------------------------------+    |
        |          |            ^            |        |
        |          v            |            v        |
        |   +------------+      |     +-----------+   |
        |   | Researcher |------+     |  Analyst  |---+
        |   +------------+            +-----------+
        |                                    |
        |                          (interrupt_before)
        |                                    v
        |                             [ Human Gate ]
        |                                    |
        |                                    v
        |                             +-------------+
        +-----------------------------|   Writer    |
                                      +-------------+
                                             |
                                    (Supervisor FINISH)
                                             v
                                      +-------------+
                                      |     END     |
                                      +-------------+
```

### Roles and Responsibilities

| Agent / Node | Primary Responsibility | Input Context | Output Artifact |
| :--- | :--- | :--- | :--- |
| **Supervisor** | Central quality orchestrator and routing hub. Executes deterministic and structured LLM quality reviews. | Current state & artifacts | `next_agent`, `status` (`APPROVE` / `REVISE`), `supervisor_feedback` |
| **Researcher** | Plans queries, queries the Tavily API, filters irrelevant results, and synthesizes structured facts. | Topic, feedback, human constraints | `research_notes` (`ResearchNotes`) |
| **Analyst** | Structures takeaways, outline sections, and target word budgets. | `research_notes`, human constraints | `analysis_outline` (`BlogOutline`) |
| **Writer** | Drafts and revises Markdown prose conforming strictly to outline boundaries and length constraints. | `analysis_outline`, `research_notes`, draft | `draft_blog` (Markdown string) |

---

## 2. Key Capabilities & Quality Safeguards

* **Human-in-the-Loop (HITL) Gate:** An interactive breakpoint before the `writer` node allowing you to `[a]pprove`, `[e]dit` the outline directly inline, or `[r]evise` with editorial instructions.
* **Smart Dynamic Routing on Revision:** Editorial feedback entered at the gate is automatically classified:
  * **Research Feedback:** Mentions *"example"*, *"case study"*, *"real-world"*, or *"search"* $\rightarrow$ un-approves the Researcher to gather fresh web evidence, then rebuilds the outline.
  * **Structural Feedback:** Re-routes directly to the Analyst to adjust scope or tone without incurring Tavily search latency.
* **Sticky Editorial Constraints (`human_constraints`):** Feedback provided at the human gate persists in state across all subsequent stages, taking strict priority over the outline and research notes.
* **Deterministic Prose Counter:** A hyphen-aware word counter that strips Markdown formatting, raw URLs, and the Sources section to enforce strict bounds ($450\text{--}550$ prose words, target: $500$).
* **Near-Duplicate Sentence Detection:** Uses Jaccard token overlap ($\ge 0.65$) to catch and reject repeated sentences or padding before the LLM review runs.
* **Citation Grounding Guard:** Validates that all URLs in the final draft and `## Sources` block exist within the set of retrieved Tavily links, rejecting hallucinated URLs.
* **Dual-Temperature Writing:** Initial drafting runs at `temperature=0.2` for outline fidelity, while revisions run at `temperature=0.4` to break LLM anchoring and rephrase flagged sections.

---

## 3. Prerequisites & Installation

### Step 1: Install Python Dependencies

Ensure you are using Python 3.10+ (tested on Python 3.10, 3.11, and 3.12):

```bash
pip install -r requirements.txt
```

### Step 2: Set Up Ollama

Install [Ollama](https://ollama.com/) and pull the default model:

```bash
ollama serve
ollama pull llama3.1
```

*(Optional)* If running Ollama on a custom host or port:
```bash
export OLLAMA_HOST="http://localhost:11434"
```

### Step 3: Configure Tavily API Key

Get an API key from [Tavily](https://tavily.com/) and export it:

```bash
export TAVILY_API_KEY="tvly-YOUR_API_KEY"
```

---

## 4. How to Run

### Option A: From the Command Line (CLI)

```bash
# Run with defaults (~500-word blog on Agent as a Tool vs Sub-Agent)
python blog_supervisor_graph.py

# Run on a custom topic and output file
python blog_supervisor_graph.py \
  --topic "LangChain vs LangGraph: Architectural Trade-offs in Production" \
  --output "langchain_vs_langgraph.md" \
  --thread-id "custom-run-001" \
  --max-revisions 3
```

### Option B: Inside a Jupyter Notebook

```python
import os
from blog_supervisor_graph import run_blog_pipeline

# Configure environment
os.environ["TAVILY_API_KEY"] = "tvly-YOUR_API_KEY"

# Execute the pipeline
result = run_blog_pipeline(
    topic="When to Use an Agent as a Tool vs. an Agent as a Sub-Agent",
    output="generated_blog.md",
    model="llama3.1",
    thread_id="notebook-run-101",
    max_revisions=3,
    enable_hitl=True
)

# Access final artifacts
print(result["final_blog"])
```

---

## 5. Human Approval Gate Guide

When the pipeline reaches the `writer` breakpoint, execution pauses and displays the outline:

```text
============================================================
HUMAN APPROVAL GATE: Review Analyst Outline Before Drafting
============================================================
Title: When to Use an Agent as a Tool vs. an Agent as a Sub-Agent
...
Sections:
1. Agent-as-a-Tool: Atomic Functions and Stateless Tasks (~150 words)
...
Choose [a]pprove, [e]dit outline directly, or [r]evise:
```

### Interaction Options

1. **`[a]` (Approve):** Advances to `writer_node` with the outline as approved.
2. **`[e]` (Edit Directly):** Prompts for inline edits to the title, section headings, and target word counts directly in the console.
3. **`[r]` (Revise with Feedback):** Enter natural language editorial instructions:
   * *Structural edit example:* `"Make section 2 shorter and emphasize stateless execution."` $\rightarrow$ Re-routes directly to the **Analyst**.
   * *Evidence edit example:* `"Include real-world examples for both scenarios."` $\rightarrow$ Supervisor detects the requirement, un-approves the **Researcher**, queries Tavily for concrete case studies, and rebuilds the outline.