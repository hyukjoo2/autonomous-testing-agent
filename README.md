# Autonomous Testing Agent - Architecture Blueprint V3.1

## Table of Contents

- [Part 1: High-Level Overview](#part-1-high-level-overview)
  - [1.1 Project Goal](#11-project-goal)
  - [1.2 Evolution: AI-Assisted → Operationally Autonomous](#12-evolution-ai-assisted--operationally-autonomous)
  - [1.3 Overall Architecture](#13-overall-architecture)
  - [1.4 Core Components](#14-core-components)
- [Part 2: Workflow Details](#part-2-workflow-details)
  - [2.1 LangGraph Workflow Structure](#21-langgraph-workflow-structure)
  - [2.2 State Schema](#22-state-schema)
  - [2.3 Routing Logic](#23-routing-logic)
- [Part 3: Agent Details](#part-3-agent-details)
  - [3.1 Explorer Agent (NEW)](#31-explorer-agent-new)
    - [3.1.1 LLM Autonomous RAG Search Details](#311-llm-autonomous-rag-search-details)
  - [3.2 Planner Agent](#32-planner-agent)
  - [3.3 Coder Agent](#33-coder-agent)
  - [3.4 Self-Correction Agent](#34-self-correction-agent)
- [Part 4: Tools Details](#part-4-tools-details)
  - [4.1 test_tracker.py (Enhanced)](#41-test_trackerpy-enhanced)
  - [4.2 file_manager.py](#42-file_managerpy)
  - [4.3 dom_parser.py](#43-dom_parserpy)
  - [4.4 failure_analyzer.py](#44-failure_analyzerpy)
  - [4.5 rag_search.py](#45-rag_searchpy)
  - [4.6 experience_store.py](#46-experience_storepy)
  - [4.7 mcp_client.py](#47-mcp_clientpy)
  - [4.8 selector_lookup.py](#48-selector_lookuppy)
- [Part 5: Autonomous Mode](#part-5-autonomous-mode)
  - [5.1 CLI Entry Point](#51-cli-entry-point)
  - [5.2 Feature Discovery Flow](#52-feature-discovery-flow)
  - [5.3 Dynamic DOM Discovery](#53-dynamic-dom-discovery)
  - [5.4 Skip List Management](#54-skip-list-management)
- [Part 6: Design Decision History](#part-6-design-decision-history)
  - [6.1 V3.1 Changes (Enhanced LLM Autonomy)](#61-v31-changes-enhanced-llm-autonomy)
  - [6.2 V2 → V3 Key Decisions](#62-v2--v3-key-decisions)
  - [6.3 Existing Decisions (Carried Over from V2)](#63-existing-decisions-carried-over-from-v2)
- [Part 7: LLM Reliability and Hallucination Constraints](#part-7-llm-reliability-and-hallucination-constraints)
  - [7.1 Hallucination Is Inevitable](#71-hallucination-is-inevitable)
  - [7.2 The Agent Is Not a Source of Truth](#72-the-agent-is-not-a-source-of-truth)
  - [7.3 Agent Output Is a Suggestion](#73-agent-output-is-a-suggestion)
  - [7.4 No Autonomous Modification of Code and Tests](#74-no-autonomous-modification-of-code-and-tests)
  - [7.5 Tests Represent Specifications](#75-tests-represent-specifications)
  - [7.6 Human-in-the-Loop Requirements](#76-human-in-the-loop-requirements)
  - [7.7 Design Principle](#77-design-principle)
  - [7.8 Architectural Principle](#78-architectural-principle)
- [Part 8: API and UI](#part-8-api-and-ui)
  - [8.1 FastAPI Endpoints](#81-fastapi-endpoints)
  - [8.2 Next.js Dashboard](#82-nextjs-dashboard)
  - [8.3 CLI](#83-cli)
- [Part 9: Execution and Operations](#part-9-execution-and-operations)
  - [9.1 Getting Started](#91-getting-started)
  - [9.2 Authentication Setup](#92-authentication-setup)
  - [9.3 Monitoring](#93-monitoring)
- [Part 10: Current Limitations and Improvement Directions](#part-10-current-limitations-and-improvement-directions)
  - [10.1 Issues Resolved in V3](#101-issues-resolved-in-v3)
  - [10.2 Remaining Limitations](#102-remaining-limitations)
  - [10.3 Improvement Roadmap](#103-improvement-roadmap)
- [Part 11: Experiment Results and Key Findings](#part-11-experiment-results-and-key-findings)
  - [11.1 V3 Experiment Results](#111-v3-experiment-results)
  - [11.2 Key Findings](#112-key-findings)
  - [11.3 V2 vs V3 Comparison](#113-v2-vs-v3-comparison)
- [Appendix A: Glossary](#appendix-a-glossary)
- [Appendix B: Troubleshooting](#appendix-b-troubleshooting)
  - [B.1 "All features already tested"](#b1-all-features-already-tested)
  - [B.2 Infinite Feature Expansion](#b2-infinite-feature-expansion)
  - [B.3 Mass Skip Due to Environment Errors](#b3-mass-skip-due-to-environment-errors)
  - [B.4 "Element not found" Error](#b4-element-not-found-error)

---

## Part 1: High-Level Overview

### 1.1 Project Goal

An AI agent system that **autonomously discovers test targets and generates/executes tests** for SAP Analytics Cloud (SAC) applications.

**V3 Core Change: AI also decides "what to test"**

| Version | User Input                    | AI Role                                            |
| ------- | ----------------------------- | -------------------------------------------------- |
| V2      | "Test the Job Monitor filter" | Test generation/execution                          |
| **V3**  | **None (or optional scope)**  | **Test target discovery + generation + execution** |

### 1.2 Evolution: AI-Assisted → Operationally Autonomous

```mermaid
flowchart LR
    subgraph V2["V2: AI-Assisted"]
        Human1[Human] -->|What to test| Planner1[Planner]
        Planner1 --> Coder1[Coder]
        Coder1 --> Executor1[Executor]
    end

    subgraph V3["V3: Autonomous"]
        RAG[Help Documents] --> Explorer
        Explorer -->|Discovered features| Planner2[Planner]
        Planner2 --> Coder2[Coder]
        Coder2 --> Executor2[Executor]
        Executor2 -->|DOM analysis| Explorer
    end
```

**Autonomy added in V3:**

| Item                       | V2               | V3                                                |
| -------------------------- | ---------------- | ------------------------------------------------- |
| Test target selection      | User-specified   | Explorer Agent auto-discovers from Help documents |
| Feature expansion          | Fixed list       | Dynamic expansion via DOM analysis                |
| Test completion check      | None             | `is_feature_tested()` similarity matching         |
| Environment error handling | Infinite retries | Auto-exclusion via Skip List                      |
| Execution mode             | API/UI dependent | Headless execution via CLI                        |

### 1.3 Overall Architecture

```mermaid
flowchart TB
    subgraph Input["Input Sources"]
        RAG[(RAG Knowledge Base)]
        DOM[DOM Snapshots]
        User["User (optional)"]
    end

    subgraph Agents["Multi-Agent System"]
        Explorer[Explorer Agent]
        Planner["Planner Agent"]
        Coder["Coder Agent"]
        Executor["Executor Agent"]
        SelfCorrection["Self-Correction Agent"]
    end

    subgraph Tracking["State Tracking"]
        Tracker[(test_tracker.json)]
        SkipList[(skip_list.json)]
    end

    subgraph Output["Output"]
        TestFiles["Test Files (.spec.ts)"]
        Results["Test Results"]
        Experience[(RAG Experiences)]
    end

    RAG -->|SAC Help docs| Explorer
    DOM -->|Dynamic discovery| Explorer
    User -.->|Optional scope| Explorer

    Explorer -->|Feature list| Planner
    Planner --> Coder
    Coder --> Executor

    Executor -->|Pass| Tracker
    Executor -->|Fail| SelfCorrection
    SelfCorrection --> Tracker
    SelfCorrection --> SkipList

    Tracker -->|Tested features| Explorer
    SkipList -->|Features to skip| Explorer

    Executor --> TestFiles
    Executor --> Results
    SelfCorrection --> Experience
```

### 1.4 Core Components

| Component          | File                        | Role                                         |
| ------------------ | --------------------------- | -------------------------------------------- |
| **Explorer Agent** | `agents/explorer.py`        | Auto-discovers test targets, tracks progress |
| Planner Agent      | `agents/planner.py`         | Checks existing tests, designs scenarios     |
| Coder Agent        | `agents/coder.py`           | Generates Playwright test code               |
| Executor           | `agents/executor.py`        | Executes tests                               |
| Self-Correction    | `agents/self_correction.py` | Failure analysis and code fixes              |
| **Test Tracker**   | `tools/test_tracker.py`     | Test status + feature tracking               |
| **CLI**            | `run_autonomous.py`         | Headless autonomous execution                |

---

## Part 2: Workflow Details

### 2.1 LangGraph Workflow Structure

The workflow is defined in `workflow/graph.py`:

```python
def create_testing_workflow():
    graph = StateGraph(TestingState)

    # Add nodes
    graph.add_node("planner", planner_node)
    graph.add_node("coder", coder_node)
    graph.add_node("executor", executor_node)
    graph.add_node("self_correction", self_correction_node)

    # Conditional routing
    graph.add_conditional_edges("planner", after_planner, {...})
    graph.add_edge("coder", "executor")
    graph.add_conditional_edges("executor", should_retry, {...})
    graph.add_edge("self_correction", END)

    return graph.compile()
```

**Full System Flow (Including Explorer):**

```mermaid
flowchart TD
    subgraph Explorer["Explorer Agent (Autonomous Driver)"]
        E1[discover_screens]
        E2[discover_features_for_screen]
        E3[get_untested_features]
        E4[get_next_target]
        E1 --> E2 --> E3 --> E4
    end

    subgraph Workflow["LangGraph Workflow"]
        START((Start)) --> Planner

        Planner --> |mode=use_existing| Executor
        Planner --> |mode=generate_new| Coder
        Planner --> |failed| END1((End))

        Coder --> Executor

        Executor --> |passed| END2((End))
        Executor --> |failed| SelfCorrection[Self-Correction]

        SelfCorrection --> END3((End))
    end

    E4 -->|requirement| START
    END2 -->|mark_verified| E4
    END3 -->|pending/skip| E4
```

**Design Decision: Separation of Explorer and Workflow**

The Explorer Agent serves an orchestration role **outside** the LangGraph workflow.

**Rationale**:

- LangGraph nodes are optimized for single task execution
- Explorer traverses multiple tasks and manages overall progress
- Separation minimizes modifications to the existing workflow

### 2.2 State Schema

State defined in `workflow/state.py`:

```python
class TestingState(TypedDict):
    # Input
    requirement: str

    # Mode (determined by Planner)
    mode: Optional[str]  # "generate_new" | "use_existing" | "run_all"

    # Planner output
    scenarios: Optional[str]

    # Coder output
    generated_code: Optional[str]
    test_file_path: Optional[str]

    # Additional test files (pending + failed)
    additional_test_files: Optional[List[str]]

    # Results
    test_result: Optional[str]
    review_analysis: Optional[str]
    passed_count: int
    failed_count: int
    duration_ms: int
    test_cases: Optional[List[Dict]]

    # Control (uses Annotated[..., add] reducer)
    retry_count: Annotated[int, add]
    status: str
    messages: Annotated[List[str], add]
    agent_logs: Annotated[List[Dict[str, Any]], add]
```

> **Note**: `retry_count`, `messages`, `agent_logs` use the `Annotated[..., add]` reducer to accumulate values across LangGraph nodes.

### 2.3 Routing Logic

```python
def after_planner(state: TestingState) -> str:
    if state.get("status") == "failed":
        return "end"
    if state.get("mode") == "use_existing":
        return "executor"  # Skip Coder
    return "coder"

def should_retry(state: TestingState) -> str:
    if state["status"] == "completed":
        return "end"
    if state["status"] == "needs_retry":
        return "analyze"  # Route to Self-Correction
    return "end"
```

**after_planner routing:**

```mermaid
flowchart TD
    AP_Start[Planner Complete] --> AP_Check1{status == failed?}
    AP_Check1 --> |Yes| AP_End1[end]
    AP_Check1 --> |No| AP_Check2{mode == use_existing?}
    AP_Check2 --> |Yes| AP_Executor[executor]
    AP_Check2 --> |No| AP_Coder[coder]
```

**should_retry routing:**

```mermaid
flowchart TD
    SR_Start[Executor Complete] --> SR_Check1{status == completed?}
    SR_Check1 --> |Yes| SR_End1[end]
    SR_Check1 --> |No| SR_Check2{status == needs_retry?}
    SR_Check2 --> |Yes| SR_Analyze[analyze - Self-Correction]
    SR_Check2 --> |No| SR_End2[end]
```

---

## Part 3: Agent Details

### 3.1 Explorer Agent (NEW)

**Location**: `agents/explorer.py`

**Role**: Automatically discovers test targets from SAC Help documents and orchestrates test execution

**Core Functions:**

| Function          | Method                           | Description                                              |
| ----------------- | -------------------------------- | -------------------------------------------------------- |
| Screen discovery  | `discover_screens()`             | Extracts SAC menu/screen list from RAG                   |
| Feature discovery | `discover_features_for_screen()` | Extracts testable features for each screen               |
| Duplicate check   | `get_untested_features()`        | Excludes already tested features via similarity matching |
| Target selection  | `get_next_target()`              | Returns next test target by priority                     |
| Dynamic expansion | `_discover_features_from_dom()`  | Discovers new features via DOM analysis                  |
| Execution loop    | `run()`                          | Runs autonomous testing loop                             |

**Configuration:**

```python
@dataclass
class ExplorerConfig:
    max_iterations: int = 10      # Maximum iteration count (0 = infinite)
    max_screens: int = 10         # Maximum number of screens to explore
    max_features: int = 500       # Maximum feature count (prevents infinite growth)
    similarity_threshold: float = 0.6  # Feature similarity threshold
    enable_dynamic_discovery: bool = True  # Enable DOM-based discovery
    # Note: priority_screens removed - LLM decides priority
```

**LLM Autonomous RAG Search:**

Starting from V3.1, the LLM directly decides when and what to search in RAG.

| Item              | V3.0                 | V3.1                        |
| ----------------- | -------------------- | --------------------------- |
| RAG search timing | Fixed timing in code | LLM decides when needed     |
| Search query      | Hard-coded queries   | LLM composes queries        |
| Additional search | Not possible         | LLM decides and re-searches |

```python
# LLM with RAG tool bound
self.llm_with_tools = llm.bind_tools([rag_search])

def _run_llm_with_rag(self, prompt: str, max_rounds: int = 3) -> str:
    """LLM decides RAG search timing"""
    messages = [HumanMessage(content=prompt)]

    while round_count < max_rounds:
        response = self.llm_with_tools.invoke(messages)

        if not response.tool_calls:
            return response.content  # LLM complete

        # LLM requests RAG search
        for tool_call in response.tool_calls:
            result = rag_search.invoke(tool_call["args"])
            messages.append(ToolMessage(content=result, ...))

    return final_response.content
```

**Full Flow:**

```mermaid
flowchart TD
    Start[run] --> Discover[discover_all_features]

    Discover --> RAG1[RAG: discover_screens]
    RAG1 --> RAG2[RAG: discover_features_for_screen]
    RAG2 --> Features[Feature List]

    Features --> Loop{iteration count check}

    Loop -->|continue| NextTarget[get_next_target]
    NextTarget --> Priority{Priority?}

    Priority -->|pending| Verify[Re-run pending verification]
    Priority -->|failed| Retry[Retry failed test]
    Priority -->|new| New[Generate new test]
    Priority -->|done| Complete[All features tested]

    Verify --> Workflow[run_workflow]
    Retry --> Workflow
    New --> Workflow

    Workflow -->|success| MarkPassed[mark_verified with feature]
    Workflow -->|env error| AddSkip[add_to_skip_list]
    Workflow --> DynamicCheck{dynamic discovery?}

    DynamicCheck -->|enabled| DOM[_discover_features_from_dom]
    DynamicCheck -->|disabled| Loop
    DOM --> Loop

    MarkPassed --> Loop
    AddSkip --> Loop
    Complete --> Summary[Print Summary]
```

**get_next_target priority:**

```mermaid
flowchart TD
    Start[get_next_target] --> Check1{pending_verification?}
    Check1 -->|Yes| Pending["return (file, 'verify')"]
    Check1 -->|No| Check2{failed tests?}
    Check2 -->|Yes| Failed["return (file, 'retry')"]
    Check2 -->|No| Check3{untested features?}
    Check3 -->|Yes| Untested["return (feature, 'new')"]
    Check3 -->|No| Done["return (None, 'done')"]
```

**Feature Discovery from RAG (LLM Autonomous Search):**

```python
def discover_screens(self) -> List[str]:
    """LLM decides RAG search timing"""
    prompt = """You are discovering testable SAC screens.

You have access to a RAG tool (rag_search) containing SAC Help documents.
Use it to find information about SAC screens and menus.

TASK:
1. Search for SAC navigation, menus, and screen information
2. Based on search results, identify all testable UI screens
3. If you need more information, search again with different queries

REQUIREMENTS:
- Extract ONLY screens found in documents, do not invent screens
- ORDER by testing priority: frequently used > admin features
- Stop searching when you have enough screens (target: 5-15 screens)

Return JSON: {"screens": ["MostImportantScreen", "SecondPriority", ...]}
"""

    # LLM calls RAG tool as needed
    response_content = self._run_llm_with_rag(prompt, max_rounds=3)
    return parse_json(response_content)["screens"]
```

**Design Decision: RAG-Based Discovery**

The LLM does not "guess" SAC features but extracts them from actual Help documents.

**Rationale**:

- SAC is a specialized domain that the LLM does not know precisely
- Help documents are the official list of supported features
- RAG search extracts only relevant documents, reducing costs

This design also mitigates hallucination risk. It forces the LLM to discover features grounded in actual SAC Help documents rather than relying on pre-trained knowledge (see Part 7).

#### 3.1.1 LLM Autonomous RAG Search Details

**Overview**: The previous approach had Python code search RAG with hard-coded queries, but starting from V3.1, the LLM directly decides RAG search timing and queries.

**Comparison: Previous Approach vs LLM Autonomous Approach**

```mermaid
flowchart LR
    subgraph Before["Previous Approach (V3.0)"]
        B1[Python Code] -->|Hard-coded query| B2[search_pinecone]
        B2 -->|Result| B3[LLM]
        B3 -->|JSON parsing| B4[screens/features]
    end

    subgraph After["LLM Autonomous Approach (V3.1)"]
        A1[LLM + rag_search tool] -->|LLM writes query| A2[rag_search]
        A2 -->|Result| A1
        A1 -->|Insufficient info?| A2
        A1 -->|Sufficient| A3[screens/features]
    end
```

**Key Differences:**

| Item                          | Previous (V3.0)                                  | LLM Autonomous (V3.1)                  |
| ----------------------------- | ------------------------------------------------ | -------------------------------------- |
| Search query                  | `"SAC navigation menu all screens"` (hard-coded) | LLM writes context-appropriate queries |
| Search count                  | Fixed at 1                                       | Multiple times as needed by LLM        |
| Search timing                 | Decided in code                                  | Decided by LLM                         |
| When results are insufficient | Proceeds as-is (may fail)                        | Re-searches with different queries     |
| LLM call count                | 1 per screen                                     | 2-4 per screen                         |

**Architecture Diagram:**

```mermaid
flowchart TB
    subgraph ExplorerAgent["Explorer Agent"]
        Init[Initialization] --> BindTools["llm.bind_tools([rag_search])"]
        BindTools --> LLMTools["llm_with_tools"]
    end

    subgraph RunLLMWithRAG["_run_llm_with_rag()"]
        Prompt[Prompt] --> Loop{round < max_rounds?}
        Loop -->|Yes| Invoke["llm_with_tools.invoke(messages)"]
        Invoke --> CheckTools{tool_calls present?}
        CheckTools -->|No| Return[Return response.content]
        CheckTools -->|Yes| Execute["Execute all tool_calls"]
        Execute --> AddResults["Add ToolMessage"]
        AddResults --> Loop
        Loop -->|No| FinalPrompt["Request final response"]
        FinalPrompt --> FinalReturn[Return final content]
    end

    subgraph RAGTool["rag_search Tool"]
        Search[Pinecone Search] --> Format[Format results]
    end

    LLMTools --> RunLLMWithRAG
    Execute --> RAGTool
    RAGTool --> AddResults
```

**Sequence Diagram: discover_screens() Call Flow**

```mermaid
sequenceDiagram
    participant E as Explorer Agent
    participant L as LLM (Claude)
    participant R as rag_search Tool
    participant P as Pinecone

    E->>L: Prompt + rag_search tool provided
    Note over E,L: "Find SAC screens. RAG tool available"

    L->>L: Determines "need info"
    L-->>E: tool_call: rag_search("SAC navigation menu")

    E->>R: rag_search.invoke({"query": "SAC navigation menu"})
    R->>P: search_pinecone()
    P-->>R: Search results
    R-->>E: Formatted results

    E->>L: Add ToolMessage(result), re-invoke

    L->>L: Determines "need more info"
    L-->>E: tool_call: rag_search("SAC Files Catalog")

    E->>R: rag_search.invoke({"query": "SAC Files Catalog"})
    R->>P: search_pinecone()
    P-->>R: Search results
    R-->>E: Formatted results

    E->>L: Add ToolMessage(result), re-invoke

    L->>L: Determines "sufficient info"
    L-->>E: {"screens": ["Home", "Files", "Stories", ...]}

    E->>E: Parse JSON and return
```

**Code Details: `_run_llm_with_rag()` Method**

```python
def _run_llm_with_rag(self, prompt: str, max_rounds: int = 3) -> str:
    """Core method where LLM decides RAG search timing

    Args:
        prompt: Prompt to send to LLM (task description + tool usage guide)
        max_rounds: Maximum LLM-Tool round trips (prevents infinite loops)

    Returns:
        LLM's final response (JSON string)
    """
    messages = [HumanMessage(content=prompt)]
    round_count = 0

    while round_count < max_rounds:
        # 1. Invoke LLM (with tools bound)
        response = self.llm_with_tools.invoke(messages)
        messages.append(response)

        # 2. Check for tool_calls
        if not response.tool_calls:
            # LLM did not call tools = sufficient info = final response
            return response.content

        round_count += 1
        logger.info(f"RAG search round {round_count}/{max_rounds}")

        # 3. Execute all tool_calls (required by Claude API)
        for tool_call in response.tool_calls:
            query = tool_call['args'].get('query', '')
            logger.info(f"  -> Searching: {query[:50]}...")

            # Execute rag_search tool
            result = rag_search.invoke(tool_call["args"])

            # Add result as ToolMessage
            messages.append(ToolMessage(
                content=result,
                tool_call_id=tool_call["id"]
            ))

    # 4. Request final response when max_rounds reached
    messages.append(HumanMessage(content="""
You have reached the maximum number of search rounds.
Based on ALL the information gathered, provide your final JSON response now.
"""))

    final_response = llm.invoke(messages)
    return final_response.content
```

**Messages Flow Example:**

```mermaid
flowchart TD
    subgraph Round1["Round 1"]
        M1["[HumanMessage] Prompt"]
        M2["[AIMessage] tool_calls: 2"]
        M3["[ToolMessage] Search result 1"]
        M4["[ToolMessage] Search result 2"]
    end

    subgraph Round2["Round 2"]
        M5["[AIMessage] tool_calls: 2"]
        M6["[ToolMessage] Search result 3"]
        M7["[ToolMessage] Search result 4"]
    end

    subgraph Round3["Round 3"]
        M8["[AIMessage] tool_calls: 1"]
        M9["[ToolMessage] Search result 5"]
    end

    subgraph Final["Final"]
        M10["[HumanMessage] Request final response"]
        M11["[AIMessage] JSON response"]
    end

    M1 --> M2 --> M3 --> M4 --> M5 --> M6 --> M7 --> M8 --> M9 --> M10 --> M11
```

**Actual Log Example:**

```
INFO:agents.explorer:Discovering SAC screens from Help documents...
INFO:llm.sap_ai_core:Sending request to Claude (1 messages, 1 tools)...
INFO:llm.sap_ai_core:Response with 2 tool calls
INFO:agents.explorer:RAG search round 1/3 (2 queries)
INFO:agents.explorer:  -> Searching: SAC navigation menu main screens...
INFO:agents.explorer:  -> Searching: SAC home page dashboard stories...
INFO:llm.sap_ai_core:Sending request to Claude (4 messages, 1 tools)...
INFO:llm.sap_ai_core:Response with 2 tool calls
INFO:agents.explorer:RAG search round 2/3 (2 queries)
INFO:agents.explorer:  -> Searching: SAC Files Folders Catalog...
INFO:agents.explorer:  -> Searching: SAC administration settings security...
INFO:llm.sap_ai_core:Sending request to Claude (7 messages, 1 tools)...
INFO:llm.sap_ai_core:Response with 2 tool calls
INFO:agents.explorer:RAG search round 3/3 (2 queries)
INFO:agents.explorer:  -> Searching: SAC Data Analyzer models...
INFO:agents.explorer:  -> Searching: SAC Calendar planning tasks...
INFO:llm.sap_ai_core:Sending request to Claude (11 messages, 0 tools)...
INFO:llm.sap_ai_core:Response received (308 chars)
INFO:agents.explorer:Discovered 10 testable screens: ['Home', 'Stories', 'Files', ...]
```

**Cost Analysis:**

| Step                                | LLM Calls (Previous) | LLM Calls (Autonomous) |
| ----------------------------------- | -------------------- | ---------------------- |
| discover_screens()                  | 1                    | 4 (3 rounds + final)   |
| discover_features_for_screen() × 10 | 10                   | 30 (3 × 10)            |
| **Total Feature Discovery**         | **11**               | **34**                 |

**Trade-off:**

- Cost: ~3x increase
- Quality: LLM writes context-appropriate queries → more accurate results
- Autonomy: No code changes needed when queries change

**Safeguards:**

| Safeguard              | Description                                |
| ---------------------- | ------------------------------------------ |
| `max_rounds`           | Limits LLM-Tool round trips (default: 3)   |
| Execute all tool_calls | Complies with Claude API requirements      |
| Final response request | Forces response when max_rounds is reached |
| JSON parsing           | Returns empty list on parse failure        |

### 3.2 Planner Agent

**Location**: `agents/planner.py`

**Role**: Analyzes requirements and designs test scenarios, or selects existing tests

**Tools Used**:

- `find_existing_test`: Duplicate test check (must be called first)
- `rag_search`: Search existing patterns
- `list_test_files`: Current test file list
- `list_all_pages`: Page Object list

**Workflow**:

```
1. Call find_existing_test(requirement) (required!)
2. Similar test exists (score >= 5, same TC description)?
   → Yes: Return mode="use_existing"
   → No: Generate new scenarios, return mode="generate_new"
```

**Output Format**:

When using existing test:

```json
{
  "mode": "use_existing",
  "existing_test": {
    "file": "jobMonitor-statusFiltering.spec.ts",
    "path": "tests/e2e/jobMonitor-statusFiltering.spec.ts"
  }
}
```

When generating new test:

```json
{
  "mode": "generate_new",
  "feature": "Status Filtering",
  "target_page": "Job Monitor",
  "scenarios": [
    {
      "id": "TC001",
      "name": "Filter by Failed status",
      "steps": ["..."],
      "expected": "Table shows only failed jobs"
    }
  ]
}
```

### 3.3 Coder Agent

**Location**: `agents/coder.py`

**Role**: Converts scenarios into executable Playwright TypeScript code

**Structure**: Simple LLM call without tools (`llm.invoke(messages)`)

The Coder does not bind tools. Instead, `coder_node()` in `workflow/nodes.py` pre-collects necessary context and includes it in the prompt:

```
[coder_node flow]
1. get_next_tc_number() → Obtain TC number
2. list_all_pages() → Query Page Object list
3. _summarize_scenarios() → Summarize scenarios
4. generate_code(input_text) → LLM call (llm.invoke)
5. extract_code_blocks(output) → Extract code blocks
6. save_code_files(code_blocks) → Save with write_test_file
```

**Retry** (retry_count > 0):

```
1. read_test_file() → Read existing code
2. generate_code(error_feedback + existing_code) → LLM call
3. extract_code_blocks → save_code_files
```

**Design Decision: Pre-collected Context Pattern**

Rationale for pre-collecting context in the node rather than binding tools directly to the Coder:

- Prevents LLM from misjudging tool call order
- Ensures reliable collection of required information (TC number, page list)
- Simple structure makes debugging easy

### 3.4 Self-Correction Agent

**Location**: `agents/self_correction.py`

**Role**: Analyzes test failure causes and generates fix suggestions. When necessary, updates test code. However, such changes are treated as hypotheses subject to review, not confirmed answers.

```mermaid
flowchart TD
    subgraph Executor["Executor - Test Execution"]
        E1[Run test]
        E2{Result?}
        E1 --> E2
    end

    subgraph Success["Success Handling"]
        S1[save_success_experience]
        S2[mark_verified with feature]
        S3[END]
        S1 --> S2 --> S3
    end

    subgraph SelfCorrection["Self-Correction (Agent: 14 tools)"]
        SC1[get_similar_failures *]
        SC2[diagnose / analyze_failure]
        SC3[parse_dom / verify_selector]
        SC4[read_test_file]
        SC5[write_test_file]
        SC6[save_failure_experience *]
        SC7[add_pending_verification *]
        SC8[END]

        SC1 --> SC2 --> SC3 --> SC4 --> SC5 --> SC6 --> SC7 --> SC8
    end

    E2 -->|success| S1
    E2 -->|failure| SC1
```

> **Note**: Tools marked with `*` are called directly in `self_correction_node` (at the node level, not the agent level).

**Tools Used (14)**:

Analysis:

- `diagnose_navigation_failure`: Classify failure patterns
- `analyze_failure_artifacts`: Analyze screenshots and traces
- `check_auth_state`: Check authentication state
- `read_error_context`: Read error context file
- `get_latest_test_result`: Get latest test result

DOM/Selectors:

- `parse_page_dom`: Parse page DOM
- `find_selector_for_element`: Find element selector
- `get_table_structure`: Analyze table structure
- `verify_selector`: Verify single selector
- `find_and_verify_selector`: Find and verify element (recommended)
- `verify_selector_batch`: Batch verify multiple selectors

Fixes:

- `read_test_file`: Read failed test code
- `write_test_file`: Save modified code
- `rag_search`: Search similar patterns

> **Note**: The current implementation can update test code files, but by design principle, such changes are treated as suggestions subject to review, not confirmed truths.

---

## Part 4: Tools Details

### 4.1 test_tracker.py (Enhanced)

**Location**: `tools/test_tracker.py`

**V3 Key Changes:**

| Feature              | V2                 | V3                             |
| -------------------- | ------------------ | ------------------------------ |
| Test status tracking | ✅ pending, failed | ✅ pending, failed, **passed** |
| Feature tracking     | ❌                 | ✅ `mark_verified(feature=)`   |
| Similarity matching  | ❌                 | ✅ `is_feature_tested()`       |
| Skip List            | ❌                 | ✅ `add_to_skip_list()`        |

**Data Structure (`test-results/test_tracker.json`):**

```json
{
  "pending_verification": [
    {
      "file": "tests/e2e/jobMonitor-filter.spec.ts",
      "corrected_at": "2026-02-26T10:30:00",
      "error": "Original error..."
    }
  ],
  "failed": [
    {
      "file": "tests/e2e/calendar-view.spec.ts",
      "failed_at": "2026-02-26T09:00:00",
      "error": "Element not found..."
    }
  ],
  "passed": [
    {
      "file": "tests/e2e/jobMonitor-statusFiltering.spec.ts",
      "feature": "Job Monitor - status filtering",
      "passed_at": "2026-02-26T11:00:00"
    }
  ]
}
```

**Key Functions:**

| Function                                 | Purpose                           |
| ---------------------------------------- | --------------------------------- |
| `add_pending_verification(file, error)`  | Register after Self-Correction    |
| `add_failed_test(file, error)`           | Register failed test              |
| `mark_verified(file, success, feature=)` | Mark as verified + record feature |
| `get_tested_features()`                  | Return tested feature list        |
| `is_feature_tested(feature, threshold)`  | Similarity-based duplicate check  |
| `add_to_skip_list(feature, reason)`      | Exclude features with env errors  |
| `should_skip_feature(feature)`           | Check if should be skipped        |

**Feature Similarity Matching:**

```python
def is_feature_tested(feature: str, threshold: float = 0.6) -> tuple:
    """Check feature duplicates using Jaccard similarity

    Returns:
        (is_tested: bool, matched_feature: str, similarity: float)
    """
    tested_features = get_tested_features()
    feature_words = set(feature.lower().split())

    for tested in tested_features:
        tested_words = set(tested.lower().split())

        # Jaccard similarity
        intersection = feature_words & tested_words
        union = feature_words | tested_words
        similarity = len(intersection) / len(union)

        if similarity >= threshold:
            return True, tested, similarity

    return False, None, 0.0
```

**Example:**

```python
# "Job Monitor - status filtering" already tested
is_feature_tested("Job Monitor - filter by status")
# → (True, "Job Monitor - status filtering", 0.71)

is_feature_tested("Calendar - view events")
# → (False, None, 0.0)
```

### 4.2 file_manager.py

**Location**: `tools/file_manager.py`

**Key Tools:**

- `write_test_file(file_name, content)`: Create/modify files
- `read_test_file(file_name)`: Read files
- `list_test_files()`: Return current test file list
- `get_next_tc_number()`: Centralized TC number management
- `find_existing_test(requirement)`: Search for similar tests

### 4.3 dom_parser.py

**Location**: `tools/dom_parser.py`

**Role**: Parses actual browser DOM to extract and verify interactive elements and selectors

**MCP Integration**: Internally uses `@playwright/mcp` preferentially to improve browser automation performance. Automatically falls back to direct Playwright API in environments where MCP is unavailable.

```python
# MCP preferred, falls back to direct Playwright
USE_MCP_DEFAULT = True

if MCP_AVAILABLE and USE_MCP_DEFAULT:
    # Via @playwright/mcp → fast DOM parsing
    async with mcp_browser() as client:
        dom_info = await parse_dom_with_mcp(url, client)
else:
    # Direct Playwright async API (fallback)
    async with async_playwright() as p:
        ...
```

**Key Tools:**

- `parse_page_dom(url)`: Extract all interactive elements
- `find_selector_for_element(url, description)`: Find specific element selector
- `get_table_structure(url)`: Analyze table structure (headers, row count, etc.)
- `verify_selector(url, selector)`: Verify selector works
- `find_and_verify_selector(url, description)`: Find + verify
- `verify_selector_batch(url, selectors)`: Batch verify multiple selectors

**DOM Cache**: Cached in `dom_cache/` directory with URL-based hash keys (TTL: 1 hour)

### 4.4 failure_analyzer.py

**Location**: `tools/failure_analyzer.py`

**Key Tools:**

- `diagnose_navigation_failure(error)`: Classify failure types
- `analyze_failure_artifacts()`: Analyze screenshots/traces
- `check_auth_state()`: Check authentication state
- `read_error_context()`: Read error context file
- `get_latest_test_result()`: Get latest test result

### 4.5 rag_search.py

**Location**: `tools/rag_search.py`

**Role**: Search for relevant code/documents from Pinecone vector DB

```python
# Used by Explorer Agent for SAC feature discovery
search_pinecone("SAC navigation menu all screens", top_k=15)

# Used by Self-Correction Agent for similar pattern search
rag_search("Job Monitor navigation pattern")
```

### 4.6 experience_store.py

**Location**: `tools/experience_store.py`

**Role**: Store test success/failure experiences in RAG

| Function                     | Purpose                            |
| ---------------------------- | ---------------------------------- |
| `save_failure_experience()`  | Store failure + fix details        |
| `save_success_experience()`  | Store success patterns             |
| `save_verified_correction()` | Store verified corrections         |
| `get_similar_failures()`     | Search similar failure experiences |
| `get_success_patterns()`     | Search similar success patterns    |
| `categorize_error()`         | Classify error types               |

### 4.7 mcp_client.py

**Location**: `tools/mcp_client.py`

**Role**: Browser automation client via `@playwright/mcp` server (Model Context Protocol)

This is the MCP communication layer used internally by `dom_parser.py`. It runs the `@playwright/mcp` npm package as a child process and controls the browser via JSON-RPC 2.0 protocol.

**Core Class: `MCPPlaywrightClient`**

| Method        | Description                                     |
| ------------- | ----------------------------------------------- |
| `start()`     | Start MCP server (`npx @playwright/mcp@latest`) |
| `navigate()`  | Navigate to URL                                 |
| `snapshot()`  | Accessibility tree snapshot (for DOM structure) |
| `click()`     | Click element                                   |
| `type_text()` | Text input                                      |
| `evaluate()`  | Execute JavaScript                              |
| `close()`     | Shut down server and browser                    |

**Helper Functions:**

| Function                     | Purpose                            |
| ---------------------------- | ---------------------------------- |
| `get_mcp_client()`           | Return singleton client            |
| `close_mcp_client()`         | Close global client                |
| `mcp_browser()`              | Context manager (auto start/close) |
| `parse_dom_with_mcp()`       | DOM parsing via MCP                |
| `verify_selector_with_mcp()` | Selector verification via MCP      |

**Usage Pattern:**

```python
async with mcp_browser(headless=False) as client:
    await client.navigate("https://example.com")
    snapshot = await client.snapshot()  # Accessibility tree
    dom_info = await parse_dom_with_mcp(url, client)
```

**Authentication Integration**: Passes Playwright storage state (`.auth/user.json`) via the `PLAYWRIGHT_STORAGE_STATE` environment variable to maintain sessions.

### 4.8 selector_lookup.py

**Location**: `tools/selector_lookup.py`

**Role**: Looks up selectors from Page Objects for use during test code generation

**Key Tools:**

- `lookup_selector(page_name, element_name)`: Look up a specific element's selector from Page Objects
- `list_all_pages()`: Return list of all available Page Objects

---

## Part 5: Autonomous Mode

### 5.1 CLI Entry Point

**Location**: `run_autonomous.py`

**Usage:**

```bash
# Default execution (10 iterations)
python run_autonomous.py

# Specify maximum iteration count
python run_autonomous.py --max 5

# Infinite mode (until all features are tested)
python run_autonomous.py --max 0

# Run feature discovery only (no testing)
python run_autonomous.py --discover-only

# Disable dynamic DOM discovery
python run_autonomous.py --no-dynamic

# Adjust similarity threshold
python run_autonomous.py --threshold 0.7
```

> **Note**: The `--screens` option has been removed. The LLM autonomously decides screen priorities based on RAG search results.

**CLI Options:**

| Option            | Short | Default | Description                        |
| ----------------- | ----- | ------- | ---------------------------------- |
| `--max`           | `-m`  | 10      | Max iteration count (0 = infinite) |
| `--discover-only` | `-d`  | false   | Run feature discovery only         |
| `--verbose`       | `-v`  | false   | Verbose log output                 |
| `--threshold`     | `-t`  | 0.6     | Feature similarity threshold       |
| `--no-dynamic`    |       | false   | Disable DOM-based discovery        |

> **V3.1 Change**: `--screens` option removed. LLM decides test priorities.

**Execution Example:**

```
Autonomous Testing Agent
   Max iterations: INF (infinite)
   Screen order: LLM decides
   Similarity threshold: 0.6
   Dynamic discovery: enabled
   Started at: 2026-02-26 10:30:00
   Progress report: reports/autonomous_progress.md

============================================================
[START] Autonomous Testing (infinite mode)
============================================================

[*] Discovering features from SAC Help documents...
   [RAG] LLM requested search: "SAC navigation menu screens..."
   [RAG] LLM requested search: "SAC main features overview..."
   Found 119 testable features

--- Iteration 1/INF ---
[TARGET] Job Monitor - status filtering
   Action: new
      [PLAN] Generating new test...
      [CODE] Creating test file...
      [TEST] Running test...
   [PASS] PASSED

--- Iteration 2/INF ---
[TARGET] Job Monitor - refresh functionality
   Action: new
      [PLAN] Generating new test...
      [CODE] Creating test file...
      [TEST] Running test...
      [FIX] Self-Correction: Analyzing failure...
   [FAIL] FAILED
      [DISCOVER] Found 3 new features from DOM
         + Job Monitor - schedule column sorting
         + Job Monitor - run now button
         + Job Monitor - export to CSV
```

> **Progress Report**: The `reports/autonomous_progress.md` file is updated every iteration during execution.

### 5.2 Feature Discovery Flow (LLM Autonomous RAG)

```mermaid
flowchart TD
    Start[discover_all_features] --> Screens[discover_screens]

    Screens --> Prompt1[LLM Prompt:<br/>Find SAC screens using RAG tool]
    Prompt1 --> Decision1{LLM: Need info?}

    Decision1 -->|Yes| RAG1[LLM calls rag_search]
    RAG1 --> Decision1
    Decision1 -->|No, enough info| ScreenList["screens = ['Job Monitor', 'Files', ...]"]

    ScreenList --> Loop{for each screen}

    ScreenList --> Loop{for each screen}
    Loop --> Features[discover_features_for_screen]

    Features --> Prompt2[LLM Prompt:<br/>Find screen features using RAG tool]
    Prompt2 --> Decision2{LLM: Need more?}

    Decision2 -->|Yes| RAG2[LLM calls rag_search]
    RAG2 --> Decision2
    Decision2 -->|No| FeatureList["features.extend(['Job Monitor - filter', ...])"]

    FeatureList --> Loop
    Loop --> |done| Dedupe[Remove duplicates]
    Dedupe --> Return[Return all features]
```

**LLM Autonomous Search Advantages:**

| Previous (V3.0)                 | New Approach (V3.1)                   |
| ------------------------------- | ------------------------------------- |
| Hard-coded query, 1 time        | LLM searches multiple times as needed |
| Fails when results insufficient | LLM retries with different queries    |
| Requires code changes           | Adjustable via LLM prompt             |

**max_rounds Protection:**

- `discover_screens()`: max_rounds=3
- `discover_features_for_screen()`: max_rounds=2
- Prevents infinite loops

**Discovery Prompt Example:**

```python
prompt = f"""Below is SAC Help document about "{screen}" screen.
Extract testable features.

IMPORTANT:
- Focus on user interactions: clicking, filtering, sorting, form submission
- Be specific (e.g., "Job Monitor status filtering" not just "filtering")
- Format: "[Screen] - [Feature]"

Return JSON: {{"features": ["{screen} - Feature1", ...]}}
"""
```

### 5.3 Dynamic DOM Discovery

During test execution, DOM snapshots stored in `error-context.md` files are analyzed to dynamically discover new features.

**How It Works:**

```mermaid
flowchart TD
    Test[Test execution] --> DOM[error-context.md created]
    DOM --> Check{screen already analyzed?}

    Check -->|Yes| Skip[Skip DOM analysis]
    Check -->|No| Read[Read DOM content]

    Read --> LLM[LLM: Find NEW features<br/>not in existing list]

    LLM --> Parse[Parse JSON response]
    Parse --> Add[Add to discovered_features]
    Add --> Mark[Mark screen as analyzed]

    Mark --> Continue[Continue testing loop]
```

**DOM Analysis Prompt:**

```python
prompt = f"""Analyze this DOM snapshot from SAC "{screen}" screen.
Extract NEW testable features NOT already in the list below.

EXISTING FEATURES (do not repeat):
{chr(10).join(self.discovered_features[-30:])}

DOM SNAPSHOT:
{dom_content[:15000]}

Return JSON: {{"new_features": ["{screen} - Feature1", ...]}}
If no new features: {{"new_features": []}}
"""
```

**Safeguards:**

| Protection               | Description                                |
| ------------------------ | ------------------------------------------ |
| `max_features: 500`      | Prevents infinite feature growth           |
| `analyzed_screens` cache | Prevents duplicate analysis of same screen |
| DOM size limit           | Truncated to 15,000 characters             |
| `--no-dynamic` option    | Can be fully disabled                      |

### 5.4 Skip List Management

Automatically excludes features that repeatedly fail due to environment/configuration issues.

**Skip List File (`test-results/skip_list.json`):**

```json
{
  "skipped": [
    {
      "feature": "Files - upload large file",
      "reason": "Environment/config issue: ECONNRESET connection refused",
      "error_type": "environment",
      "added_at": "2026-02-26T10:00:00"
    }
  ]
}
```

**Auto-Skip Conditions:**

```python
env_errors = [
    "connection refused",
    "ECONNRESET",
    "auth",
    "certificate",
    "network",
    "timeout",
    "ENOTFOUND"
]

if result.status == "failed":
    error = result.review_analysis
    if any(e.lower() in error.lower() for e in env_errors):
        add_to_skip_list(
            feature=target,
            reason=f"Environment/config issue: {error[:200]}",
            error_type="environment"
        )
```

**Skip List Management:**

```python
# Auto-add (on test failure)
add_to_skip_list("Files - upload", "Connection refused", "environment")

# Manual removal (after environment issue is resolved)
remove_from_skip_list("Files - upload")

# Check
should_skip, reason = should_skip_feature("Files - upload large file")
# → (True, "Environment/config issue: Connection refused")
```

---

## Part 6: Design Decision History

### 6.1 V3.1 Changes (Enhanced LLM Autonomy)

| Issue                        | V3.0                               | V3.1 Solution                                      |
| ---------------------------- | ---------------------------------- | -------------------------------------------------- |
| Hard-coded RAG search query  | `search_pinecone("fixed query")`   | LLM searches directly with `rag_search` tool       |
| Fixed search timing          | Code determines when to search     | LLM decides to re-search when info is insufficient |
| Hard-coded screen priority   | `--screens` CLI option             | LLM determines priority from search results        |
| Hard-coded non_testable      | `{"authorization", ...}` exclusion | Filtering directed by LLM prompt                   |
| Difficulty tracking progress | Console output only                | Real-time save to `reports/autonomous_progress.md` |

### 6.2 V2 → V3 Key Decisions

| Issue                        | V2 Approach      | V3 Solution                                     |
| ---------------------------- | ---------------- | ----------------------------------------------- |
| Don't know "what to test"    | User specifies   | Explorer Agent + RAG discovery                  |
| Test completion check        | None             | `mark_verified(feature=)` + similarity matching |
| Infinite retry on env errors | Keep trying      | Skip List auto-exclusion                        |
| Fixed feature list           | RAG results only | Dynamic expansion via DOM analysis              |
| API/UI dependency            | Required         | CLI headless execution                          |

### 6.3 Existing Decisions (Carried Over from V2)

| #   | Issue                         | Solution                                       |
| --- | ----------------------------- | ---------------------------------------------- |
| 1   | LLM guesses selectors         | Mandatory `parse_page_dom` + `verify_selector` |
| 2   | about:blank error             | Prohibit direct URL navigation                 |
| 3   | Self-Correction infinite loop | Fix once then terminate, verify in next run    |
| 4   | Duplicate test generation     | Mandatory `find_existing_test` call            |
| 5   | TC number duplicates          | Centralized `get_next_tc_number` management    |
| 6   | Modified tests not re-run     | `pending_verification` status tracking         |

---

## Part 7: LLM Reliability and Hallucination Constraints

An autonomous testing agent based on Large Language Models (LLMs) provides powerful assistance in test failure analysis and fix suggestions. However, it is important to recognize that LLMs are probabilistic models and are inherently susceptible to hallucination.

Due to these limitations, LLM-based agents should not be treated as a **trusted source of truth** within the system.

### 7.1 Hallucination Is Inevitable

LLMs generate outputs based on statistical patterns, not deterministic reasoning.
Therefore, hallucination cannot be completely eliminated and must be assumed as an inherent property of the system.

Agent outputs should always be treated as **hypotheses, not facts**.

In practice, hallucination can occur across all pipeline stages including Feature Discovery, Root Cause Analysis, Selector Inference, and Code Generation.

### 7.2 The Agent Is Not a Source of Truth

The LLM agent does not define system behavior or correctness.
The only sources of truth are:

- The codebase
- Test specifications
- Explicit documentation

The agent can help interpret these artifacts, but should never replace them.

### 7.3 Agent Output Is a Suggestion

All outputs generated by the autonomous testing agent should be treated as **suggestions**.

Typical output examples:

- Root cause analysis
- Debugging hints
- Patch suggestions
- Test failure cause explanations

These outputs should not be automatically applied without verification.

In other words, diagnoses, explanations, and code changes generated by the agent are best understood as **working hypotheses** derived under uncertainty.

### 7.4 No Autonomous Modification of Code and Tests

Due to hallucination risk, the agent must not autonomously modify:

- Production code
- Test specifications
- System configuration

All changes suggested by the agent require explicit human review and approval.

Even if the agent can technically write files, such actions should be interpreted as **provisional output**, not authoritative modifications.

### 7.5 Tests Represent Specifications

Tests represent the intended behavior of the system and serve as specifications.

An autonomous agent must **never weaken, rewrite, or bypass tests** to make them pass.

### 7.6 Human-in-the-Loop Requirements

The autonomous testing agent is designed to assist developers, not replace them.

All proposed fixes must go through a human verification step before being applied.

Human review is not an optional safeguard but a **required control point** for maintaining system reliability.

### 7.7 Design Principle

> LLM-based agents are inherently susceptible to hallucination.
> Agent outputs should always be treated as hypotheses, not authoritative facts.

### 7.8 Architectural Principle

The autonomous testing system is designed under the premise that **LLM reasoning is probabilistic and error-prone**.

Accordingly, the architecture applies three core constraints:

1. **Grounding** — LLM outputs must be grounded in external sources (RAG, DOM, artifacts).
2. **Verification** — Actions such as selector usage or test execution must be verified through tools.
3. **Human Control** — Final authority on correctness rests with human review.

These constraints ensure that autonomous exploration does not lead to **uncontrolled system modifications**.

---

## Part 8: API and UI

### 8.1 FastAPI Endpoints

**Location**: `api/main.py`

| Endpoint            | Method | Description                   |
| ------------------- | ------ | ----------------------------- |
| `/jobs`             | POST   | Start new test generation job |
| `/jobs`             | GET    | List all jobs                 |
| `/jobs/{id}`        | GET    | Query job status              |
| `/jobs/{id}/stream` | GET    | SSE real-time progress stream |
| `/jobs/{id}`        | DELETE | Delete job                    |
| `/run-all-tests`    | POST   | Run all existing tests        |
| `/health`           | GET    | Server health check           |

### 8.2 Next.js Dashboard

**Location**: `frontend/`

**Tech Stack**: Next.js + Tailwind CSS

**Features:**

1. Requirement input and test generation request
2. SSE-based real-time progress display
3. Job history management
4. "Run All Tests" button

### 8.3 CLI

**Location**: `run_autonomous.py`

Fully autonomous execution without API/UI:

```bash
# Background autonomous testing
python run_autonomous.py --max 0 > autonomous.log 2>&1 &
```

---

## Part 9: Execution and Operations

### 9.1 Getting Started

**Method 1: CLI Autonomous Mode (Recommended)**

```bash
# Run autonomous testing
python run_autonomous.py --max 0

# Run feature discovery only (no testing)
python run_autonomous.py --discover-only
```

**Method 2: API + UI**

```bash
# Start API server
uvicorn api.main:app --reload --port 6431

# Start UI dashboard (development mode)
cd frontend && npm run dev
```

### 9.2 Authentication Setup

```bash
# Playwright authentication setup
npx playwright test --project=setup
```

### 9.3 Monitoring

**Log Locations:**

- `test-results/test_tracker.json`: Test status
- `test-results/skip_list.json`: Skip list
- `test-results/results.json`: Execution results
- `playwright-report/`: HTML report

---

## Part 10: Current Limitations and Improvement Directions

### 10.1 Issues Resolved in V3

| Issue                                  | Solution                                        |
| -------------------------------------- | ----------------------------------------------- |
| "Don't know what to test"              | Auto-discovery from Help docs via RAG           |
| "Don't know what's been tested"        | `mark_verified(feature=)` + similarity matching |
| "Fixed 119 features"                   | Dynamic expansion via DOM analysis              |
| "Infinite retry on environment errors" | Auto-exclusion via Skip List                    |
| "API-dependent execution"              | CLI headless mode                               |

### 10.2 Remaining Limitations

| #   | Limitation             | Description                                                         |
| --- | ---------------------- | ------------------------------------------------------------------- |
| 1   | LLM response speed     | Several seconds to tens of seconds wait per step                    |
| 2   | Cost                   | Explorer + Planner + Coder + SC = many LLM calls                    |
| 3   | Similarity accuracy    | Jaccard similarity is simple (embedding-based improvement possible) |
| 4   | Environment dependency | Mass Skip on network/auth issues                                    |
| 5   | Test quality           | Need to verify assertion quality of generated tests                 |

### 10.3 Improvement Roadmap

```
Current (V3)
  │
  ├─ Short-term: Embedding-based similarity matching (Jaccard → Cosine)
  │
  ├─ Mid-term: Parallel test execution (test multiple features simultaneously)
  │
  └─ Long-term: Automated test quality evaluation (assertion verification)
```

---

## Part 11: Experiment Results and Key Findings

### 11.1 V3 Experiment Results

| Metric                           | Result                |
| -------------------------------- | --------------------- |
| Auto-discovered features         | 119 (10 screens)      |
| Dynamically discovered features  | +15~30 (DOM analysis) |
| Duplicate feature detection rate | ~90% (threshold 0.6)  |
| Auto-exclusion of env errors     | 100%                  |

### 11.2 Key Findings

**1. "What to test" can also be automated**

```
RAG (Help docs) + LLM (extraction) = Feature Discovery
```

**2. Duplicate prevention via similarity matching**

```python
"Job Monitor - status filtering"
≈ "Job Monitor - filter by status" (0.71)
→ Recognized as same feature, prevents re-testing
```

**3. Infinite loop prevention via Skip List**

```
Environment error → Auto Skip → Continue testing other features
```

**4. Discovery expansion via DOM analysis**

```
Initial 119 → After DOM analysis ~140
(New features continuously discovered during execution)
```

### 11.3 V2 vs V3 Comparison

| Item                  | V2              | V3                                        |
| --------------------- | --------------- | ----------------------------------------- |
| Test target selection | Manual          | Automatic (RAG)                           |
| Completion check      | None            | Similarity matching                       |
| Feature expansion     | Fixed           | Dynamic (DOM)                             |
| Environment errors    | Infinite retry  | Skip List                                 |
| Execution method      | API/UI          | CLI headless                              |
| Autonomy level        | Semi-autonomous | **Autonomous in discovery and execution** |

---

## Appendix A: Glossary

| Term                     | Description                                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| **Explorer Agent**       | Feature discovery and orchestration agent added in V3                                                                          |
| **Feature**              | A testable feature (e.g., "Job Monitor - status filtering")                                                                    |
| **Feature Tracking**     | Tracking completed tested features (`mark_verified(feature=)`)                                                                 |
| **Skip List**            | List of features excluded due to environment issues                                                                            |
| **Dynamic Discovery**    | Discovering new features via DOM analysis                                                                                      |
| **Similarity Threshold** | Threshold for determining feature duplicates (default 0.6)                                                                     |
| **pending_verification** | Tests awaiting verification after Self-Correction                                                                              |
| **LangGraph**            | Workflow framework based on LangChain                                                                                          |
| **MCP**                  | Model Context Protocol — Standard communication spec between LLMs and external tools. Browser automation via `@playwright/mcp` |
| **RAG**                  | Retrieval Augmented Generation                                                                                                 |

---

## Appendix B: Troubleshooting

### B.1 "All features already tested"

**Cause**: Similarity threshold is too low

**Solution**:

```bash
python run_autonomous.py --threshold 0.8  # Raise threshold
```

### B.2 Infinite Feature Expansion

**Cause**: DOM analysis keeps discovering new features

**Solution**:

```bash
python run_autonomous.py --no-dynamic  # Disable dynamic discovery
```

Or verify `ExplorerConfig.max_features = 500`

### B.3 Mass Skip Due to Environment Errors

**Cause**: Network/authentication issues

**Solution**:

1. Re-run `npx playwright test --project=setup`
2. Check and clean `test-results/skip_list.json`
3. Call `remove_from_skip_list(feature)`

### B.4 "Element not found" Error

**Cause**: Incorrect selector

**Automated Resolution (Self-Correction Agent)**:

1. Parse actual DOM via Playwright MCP (`parse_page_dom`)
2. Find and verify correct selector with `find_and_verify_selector(url, "element")`
3. Update test code with verified selector

**Manual Debugging**:

1. Check error context under `test-results/`
2. Batch verify selectors with `verify_selector_batch(url, selectors)`

---

_Last Updated: 2026-03-11_
_Version: 3.1_
