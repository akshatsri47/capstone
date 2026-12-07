# HealthBot

HealthBot is a health education assistant built with **LangGraph** and **OpenAI**. A patient names a health topic, HealthBot searches reputable medical sources, writes a patient-friendly **cited** summary using only what it found, then quizzes the patient with one question and grades the answer, quoting the summary as evidence.

> **Disclaimer:** HealthBot is an educational tool. It is not a substitute for professional medical advice, diagnosis, or treatment.

---

## Features

- **Topic screening:** every request is classified as `education`, `ambiguous`, `unrelated`, `personal`, or `current_symptom`. Only general health education proceeds. Symptom and personal-advice requests are redirected to a healthcare professional.
- **Trusted-source search:** Tavily searches are restricted to an allowlist of authoritative domains (MedlinePlus, NHS, CDC, WHO, NIH, Mayo Clinic, and Indian health bodies such as MoHFW, NHM and NIN). Returned URLs are checked again in code (HTTPS and domain match) before use.
- **Grounded, cited summaries:** the model writes 3 to 4 short paragraphs using *only* the retrieved excerpts. Each paragraph carries source numbers like `[1]`, which are validated against the sources actually retrieved.
- **Read-again option:** after the summary, the patient can choose `ready` for the quiz, `reread` to see the summary again, or `exit`.
- **Verified quiz question:** the model returns a question plus an exact supporting quote. The question is rejected unless that quote really appears in the summary.
- **Cited grading:** the answer is graded A to F against a rubric, with an explanation and the supporting summary paragraph quoted back. Citations are verified before any grade is shown.
- **Graceful error handling:** missing sources, invalid citations, and API failures produce a clear message and let the patient start a new topic or exit.
- **Fresh state per topic:** every topic starts with a new graph run and an empty message history, so nothing carries over between topics.

---

## Screenshots

<!-- Replace the paths below with your own screenshot files -->

| Normal session: summary with sources | Quiz question and graded answer |
| --- | --- |
| ![Summary](screenshots/summary.png) | ![Quiz and grade](screenshots/quiz_grade.png) |

| Tool request and response IDs | Guardrails (unrelated / personal / symptom) |
| --- | --- |
| ![Tool IDs](screenshots/tool_ids.png) | ![Guardrails](screenshots/guardrails.png) |

---

## Workflow

HealthBot is a LangGraph state machine made of a main graph and two **subgraphs**.

| Stage | What happens | Node |
| --- | --- | --- |
| 1 | Ask for a health topic (or `exit`) | `collect_topic` |
| 2 | Classify the request and extract the topic | `validate_topic` |
| 3 | Ask the model to produce a single Tavily search query (tool call) | `request_search` *(research subgraph)* |
| 4 | Run the search, filter results to allowed domains, number the excerpts | `execute_search` *(research subgraph)* |
| 5 | Write a 3 to 4 paragraph cited summary | `summarize` *(research subgraph)* |
| 6 | Display the summary and its source URLs | `display_summary` |
| 7 | Ask `ready`, `reread` or `exit` | `check_readiness` |
| 8 | Generate one question with a supporting quote, then verify the quote | `generate_question` *(quiz subgraph)* |
| 9 | Show the question | `display_question` *(quiz subgraph)* |
| 10 | Collect the patient's answer | `collect_answer` *(quiz subgraph)* |
| 11 | Grade with explanation and cited paragraph | `grade_answer` *(quiz subgraph)* |
| 12 | Show the grade and feedback | `display_feedback` |
| 13 | Ask whether to start a new topic or exit | `next_topic` |

### Graph structure

The workflow uses two **subgraphs** inside a main graph:

- **`research` subgraph:** search, filter sources, summarize.
- **`quiz` subgraph:** generate, show, answer, grade.

```mermaid
flowchart TD
    START([START]) --> collect_topic[collect_topic]
    collect_topic -- exit --> END([END])
    collect_topic -- classify --> validate_topic[validate_topic]
    validate_topic -- retry --> collect_topic
    validate_topic -- research --> research

    subgraph research [research subgraph]
        direction TB
        request_search --> execute_search --> summarize
    end

    research -- ok --> display_summary[display_summary]
    research -- error --> display_error[display_error]

    display_summary --> check_readiness{check_readiness}
    check_readiness -- reread --> display_summary
    check_readiness -- exit --> END
    check_readiness -- ready --> quiz

    subgraph quiz [quiz subgraph]
        direction TB
        generate_question --> display_question --> collect_answer --> grade_answer
    end

    quiz -- feedback --> display_feedback[display_feedback]
    quiz -- error --> display_error
    quiz -- exit --> END

    display_feedback --> next_topic[next_topic]
    display_error --> next_topic
    next_topic --> END
```

`run_session()` wraps the compiled graph in a loop: if the patient chooses `new`, the graph runs again from scratch with an empty state.

---

## Project structure

```
.
├── capstone.ipynb     # the full application (state, prompts, nodes, subgraphs, main graph)
├── config.env         # API keys (you create this; do NOT commit it)
├── screenshots/       # screenshots used in this README
└── README.md
```

### Notebook layout

| Section | Contents |
| --- | --- |
| Install | `pip install` of LangChain, LangGraph, Tavily and pinned `requests` |
| Imports and config | Loads `config.env`, validates keys, defines `DOMAINS`, the OpenAI model and the Tavily tool |
| State and schemas | `HealthBotState` plus Pydantic models: `Topic`, `Paragraph`, `Lesson`, `Question`, `Grade` |
| Prompts | `TOPIC`, `SEARCH`, `SUMMARY`, `QUIZ`, `GRADE` |
| Helpers | `ask()`, `allowed_url()` and the routing functions |
| Research subgraph | `request_search`, `execute_search`, `summarize` |
| Quiz subgraph | `generate_question`, `display_question`, `collect_answer`, `grade_answer` |
| Main graph | Topic handling, display and routing nodes, compiled as `workflow` |
| Run | `run_session()` starts the chat |

---

## Setup

### Prerequisites

- Python 3.11 or newer
- Jupyter (JupyterLab, VS Code, or Google Colab)
- A **Tavily** API key ([https://tavily.com](https://tavily.com))
- An **OpenAI** API key ([https://platform.openai.com/api-keys](https://platform.openai.com/api-keys))

### 1. Add your API keys

Create a file named `config.env` in the same folder as the notebook:

```
OPENAI_API_KEY=your_openai_key_here
TAVILY_API_KEY=your_tavily_key_here
```

The notebook loads this file with `python-dotenv` and raises a clear error if either key is missing.

Add this to `.gitignore` so your keys are never committed:

```
config.env
```

### 2. Install dependencies

The first cell of the notebook installs everything:

```
%pip install -q --upgrade --force-reinstall --no-cache-dir langchain-core langchain-openai langchain-community langgraph tavily-python "requests==2.32.4"
```

### 3. Run

Open `capstone.ipynb` and run all cells in order. The last cell calls `run_session()`, and the chat appears in that cell's output. Type `exit` at any prompt to leave.

---

## Example session

```
Welcome to HealthBot. General health education only; not personalized medical advice.

What health topic would you like to learn about? (or exit): type 2 diabetes
OpenAI requested tavily_search_results_json (ID: call_...)
Tavily returned 5 accepted sources (ID: call_...).

Health information:
(3-4 short paragraphs, each ending with source numbers such as [1] [3])
[1] https://...
[2] https://...

Ready for one question? (ready/reread/exit): ready

Quiz: (one question answerable from the summary)
Your answer (or exit): ...

Grade: B
(explanation)
From your summary: "(the supporting paragraph)"

Start a new topic or exit? (new/exit): exit
HealthBot session ended.
```

---

## Design decisions

**State (`HealthBotState`).** A `TypedDict` holding `topic`, `messages`, `sources`, `summary`, `question`, `answer`, `grade`, `feedback`, `action` and `error`. Nodes read what earlier nodes stored. For example, `grade_answer` uses `summary`, `question` and `answer`.

**Conversation history.** The `messages` list uses LangGraph's `add_messages` reducer. It records the search prompt, the model's tool call, the matching tool result, the summary, the quiz question and the answer, so the model sees a valid tool-call sequence. Each run starts with `{"messages": []}`.

**Structured outputs.** Classification, summary, quiz and grading all use `with_structured_output` and Pydantic models, so responses are machine-checkable rather than free text.

**Validation in code, not just prompts.** Prompts ask for citations, but the code enforces them: summaries must have 3 or 4 non-empty paragraphs with valid source IDs, the quiz quote must appear verbatim in the summary, and the grade's paragraph ID must exist. If a check fails, no output is shown and an error is displayed instead.

**Tool-call matching.** `request_search` forces exactly one Tavily tool call (`tool_choice`, `parallel_tool_calls=False`) and checks its name and ID. `execute_search` returns a `ToolMessage` with the same ID, and prints the request and response IDs so they can be compared.

**Routing and errors.** Conditional edges only read state (`action` or `error`) and never call `input()`. Dedicated nodes collect input and store the choice in state. Any error routes to `display_error`, then `next_topic`.

**Safety and scope.** The `TOPIC` prompt treats user input as data, strips personal identifiers, and refuses symptom assessment and personalized advice. The summary prompt tells the model to ignore instructions found inside retrieved excerpts.

**Prompt calibration for grading.** The `GRADE` prompt includes a fictional worked example (mulch and soil moisture) so the rubric is calibrated without leaking medical content.

---

## Limitations

- Summary quality depends on what the allowed domains return. Rare conditions may produce no usable sources.
- Citation checks verify source IDs and quotations, not the medical accuracy or logical entailment of every claim.
- The topic classifier is a model judgment, not a clinically validated safety mechanism.
- The domain allowlist is a safety measure, not a guarantee of correctness. Always verify medical information with a healthcare professional.
- It is a single-user, text-based tool that asks one quiz question per topic.

---

## Possible improvements

- Support multi-question quizzes and score tracking.
- Add retry logic for transient API and search failures.
- Add a simple web or chat interface.
- Add automated tests for the validation helpers and routers.

---

## Link to public GitHub repository

[https://github.com/gopalsomasundaram/healthbot_capstone](https://github.com/gopalsomasundaram/healthbot_capstone)
