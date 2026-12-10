# OctSem — Architecture

This document explains **how OctSem is designed and why**. It complements the [README](./README.md) and describes the internal structure of the private source code in detail, without publishing the code itself.

---

## Table of Contents

1. [Design Goals](#1-design-goals)
2. [System Overview](#2-system-overview)
3. [Layered Architecture](#3-layered-architecture)
4. [Module Reference](#4-module-reference)
5. [End-to-End Request Flow](#5-end-to-end-request-flow)
6. [The Tool-Calling Loop](#6-the-tool-calling-loop)
7. [Tool System Design](#7-tool-system-design)
8. [Security Architecture](#8-security-architecture)
9. [Voice Pipeline](#9-voice-pipeline)
10. [Conversation State Management](#10-conversation-state-management)
11. [Error Handling Strategy](#11-error-handling-strategy)
12. [Data Contracts](#12-data-contracts)
13. [External Dependencies and Network Usage](#13-external-dependencies-and-network-usage)
14. [Testing Architecture](#14-testing-architecture)
15. [Key Design Decisions](#15-key-design-decisions)
16. [Extending OctSem](#16-extending-octsem)
17. [Known Constraints](#17-known-constraints)

---

## 1. Design Goals

| Goal | How the architecture supports it |
| --- | --- |
| **Safe computer control** | The AI can only *request* actions; allowlisted, validated tools decide what really happens |
| **Modularity** | Voice, AI, conversation logic, routing, and tools live in separate modules with narrow responsibilities |
| **Extensibility** | A new capability is added by writing one function and registering it with a schema |
| **Reliability** | Every external call (network, microphone, audio, operating system) has explicit error handling |
| **Testability** | Dependencies are replaceable, so unit tests run without hardware, internet, or API keys |
| **Honesty** | The AI is told never to claim an action succeeded unless a tool confirmed it, and tools return structured success or error results |
| **Simplicity** | A synchronous, single-process design that is easy to follow, debug, and reason about |

---

## 2. System Overview

```mermaid
flowchart LR
    U([User]) -->|speech| MIC[Microphone]
    MIC --> VIN[voice/input<br/>Speech Recognition]
    VIN -->|text| LOOP[core/assistant<br/>Main Loop]
    LOOP -->|built-in command| LOOP
    LOOP -->|message| CM[core/conversation<br/>Conversation Manager]
    CM <-->|messages + tools| AI[ai/ai_client<br/>OpenRouter Client]
    AI <-->|HTTPS| OR[(OpenRouter API)]
    CM -->|tool request| CR[core/command_router<br/>Command Router]
    CR --> REG[tools/registry<br/>Tool Registry]
    REG --> WS[web_search]
    REG --> AL[launch_application]
    REG --> FM[file manager tools]
    WS <-->|HTTP JSON| SX[(SearXNG)]
    AL -->|start process| WIN[Windows]
    FM -->|safe file access| FS[(Desktop / Documents / Downloads)]
    CM -->|final text| LOOP
    LOOP -->|text| VOUT[voice/output<br/>Text-to-Speech]
    VOUT --> SPK[Speakers]
    SPK --> U
```

OctSem is a **single-process, synchronous Python application**. Control flows in one direction per turn: listen → think → (act) → speak.

---

## 3. Layered Architecture

```mermaid
flowchart TB
    subgraph L1[Interface Layer]
        A1[voice/input.py]
        A2[voice/output.py]
    end
    subgraph L2[Orchestration Layer]
        B1[core/assistant.py]
        B2[core/conversation.py]
        B3[core/command_router.py]
        B4[core/personality.py]
    end
    subgraph L3[Intelligence Layer]
        C1[ai/ai_client.py]
    end
    subgraph L4[Capability Layer]
        D1[tools/registry.py]
        D2[tools/web_search.py]
        D3[tools/app_launcher.py]
        D4[tools/file_manager.py]
    end
    L1 --> L2
    L2 --> L3
    L2 --> L4
```

| Layer | Responsibility | Knows about |
| --- | --- | --- |
| **Interface** | Converts speech to text and text to speech | Hardware and speech services only |
| **Orchestration** | Runs the loop, manages history, routes tool calls, defines personality | All other layers |
| **Intelligence** | Talks to the language model | Only the OpenRouter API |
| **Capability** | Performs real-world actions | Only its own domain (web, apps, files) |

The Interface and Capability layers never call each other, and the Capability layer never talks to the AI directly. Everything passes through the Orchestration layer, which keeps the dependency graph clean.

---

## 4. Module Reference

### 4.1 `main.py` — Entry Point
Starts the assistant by calling the main loop function. It contains no logic of its own.

### 4.2 `core/assistant.py` — Main Loop
- Creates one `ConversationManager` for the session.
- Speaks the greeting.
- Repeats forever: listen → ignore empty input → check built-in commands → otherwise send the message to the conversation manager → speak the reply.
- Built-in commands are matched on the lower-cased, trimmed text:
  - `exit`, `quit`, `stop` → say goodbye and leave the loop
  - `reset conversation`, `start a new conversation` → reset history and confirm
- Any exception from the AI path is printed to the console and turned into a spoken apology, so the loop never dies from a single failure.

### 4.3 `core/conversation.py` — Conversation Manager
The central coordinator. It:
- Owns the **tool registry** and the **command router**.
- Registers every tool with its description and JSON schema (`register_tools`).
- Holds the **message history** (`self.messages`).
- Implements `send_message` (history snapshot, append user message, process, rollback on failure).
- Implements `process_conversation` (the bounded tool-calling loop).
- Implements `reset_conversation` (history returns to only the system instruction).

### 4.4 `core/command_router.py` — Command Router
A thin, defensive layer between the AI's tool requests and the registry:
1. Verifies that the arguments are a dictionary.
2. Verifies that the tool exists.
3. Executes the tool inside a `try/except`.
4. Always returns a structured dictionary: `success`, `tool`, and either `result` or `error`.

### 4.5 `core/personality.py` — System Instruction
A single constant containing OctSem's system prompt, organised into labelled sections (identity, owner profile, owner awareness, communication, context, accuracy, computer operations, general behaviour). Keeping it separate means personality changes never require touching the logic.

### 4.6 `ai/ai_client.py` — OpenRouter Client
A single function, `ask_ai(messages, tools=None)`, that:
- Loads the API key from the environment and fails early if it is missing.
- Builds the payload (model, messages, reasoning enabled, and tools with `tool_choice: auto` when provided).
- Sends the request with a 60-second timeout.
- Converts every failure mode into a clear `RuntimeError`.
- Returns the assistant *message* object (not just the text), because tool requests live inside it.

### 4.7 `voice/input.py` — Speech Recognition
`listen()` opens the microphone, calibrates for ambient noise, records one phrase, sends it to Google's recognizer with the `en-IN` locale, and returns the text. All known failures are caught and converted to an empty string with a console message.

### 4.8 `voice/output.py` — Speech Synthesis
`speak(text)` validates input, selects a voice by script, generates an MP3 with `edge-tts`, plays it with `pygame`, and cleans up. A lock serialises playback.

### 4.9 `tools/registry.py` — Tool Registry
Stores each tool's name, description, Python function, and JSON parameter schema. It can list tools, fetch one, execute one by name, and **export all tools in the OpenRouter function-calling format**.

### 4.10 `tools/web_search.py` — Web Search Tool
Queries SearXNG and returns normalised results. See [Section 7](#7-tool-system-design).

### 4.11 `tools/app_launcher.py` — Application Launcher Tool
Starts one allowlisted program. See [Section 7](#7-tool-system-design).

### 4.12 `tools/file_manager.py` — File Manager Tools
Five file tools sharing a common set of path-safety helpers. See [Section 7](#7-tool-system-design) and [Section 8](#8-security-architecture).

### 4.13 Supporting files
- `check_directory_path.py` — a small diagnostic script that prints each approved directory, its resolved path, and whether it exists and is a folder. It is used to verify the file-manager configuration on a new machine.
- `.env.example` — template with empty placeholders for the secrets.
- `.gitignore` — keeps secrets, virtual environments, caches, and logs out of version control.

---

## 5. End-to-End Request Flow

```mermaid
sequenceDiagram
    actor User
    participant IN as voice/input
    participant LOOP as core/assistant
    participant CM as ConversationManager
    participant AI as ai_client (OpenRouter)
    participant CR as CommandRouter
    participant TOOL as Tool function
    participant OUT as voice/output

    User->>IN: Speaks
    IN->>LOOP: Recognised text
    LOOP->>LOOP: Built-in command check
    LOOP->>CM: send_message(text)
    CM->>CM: Snapshot history, append user message
    CM->>AI: messages + tool schemas
    AI-->>CM: Assistant message (maybe tool_calls)
    alt AI requests a tool
        CM->>CR: route(tool_name, arguments)
        CR->>TOOL: execute with validated arguments
        TOOL-->>CR: result dictionary
        CR-->>CM: success / error envelope
        CM->>AI: messages + tool result
        AI-->>CM: Next assistant message
    end
    CM-->>LOOP: Final text
    LOOP->>OUT: speak(text)
    OUT->>User: Spoken answer
```

---

## 6. The Tool-Calling Loop

The heart of OctSem is `process_conversation`. In plain steps:

```text
repeat up to MAX_TOOL_ROUNDS (5) times:
    ask the AI, giving it the full history and all tool schemas
    save the AI's complete message to the history
    if the message has no tool requests:
        return its text (or a fallback sentence if it is empty)
    for each tool request in the message:
        parse the arguments (JSON text or object)
        send them through the Command Router
        append the result to the history as a "tool" message
raise an error: maximum tool-calling rounds reached
```

Important details:

- **The whole assistant message is stored**, not just the text, because the AI needs to see its own earlier tool requests to continue correctly.
- **Every tool request receives a result**, even when the arguments were invalid. This keeps the history valid, because the AI expects an answer for each tool request it makes.
- **Errors are data, not crashes.** A failed tool result is sent back to the AI, which can then apologise, retry with different arguments, or explain the problem to the user.
- **The round limit** protects against infinite loops and runaway cost.
- **Multiple tools in a single round** are supported; each is executed in order.

---

## 7. Tool System Design

### 7.1 Anatomy of a tool

Every tool has four parts:

| Part | Description |
| --- | --- |
| **Name** | Unique identifier the AI uses to request it |
| **Description** | Natural-language guidance telling the AI *when* to use the tool and *what its limits are* |
| **Function** | The Python implementation |
| **Parameter schema** | A JSON Schema that describes valid arguments (types, `enum` values, minimum / maximum, required fields, `additionalProperties: false`) |

The description matters as much as the code: the descriptions explicitly tell the AI things like "this tool is read-only", "never use absolute paths", and "do not use it for arbitrary commands".

### 7.2 Uniform result format

All tools return a dictionary that always includes `success`:

```json
{ "success": true,  "...": "tool-specific data" }
{ "success": false, "error": "Human-readable reason" }
```

The router wraps this once more, so the AI always receives a predictable envelope:

```json
{ "success": true,  "tool": "list_directory", "result": { "...": "..." } }
{ "success": false, "tool": "list_directory", "error": "..." }
```

### 7.3 Tool catalogue

| Tool | Module | Key parameters | Key behaviour |
| --- | --- | --- | --- |
| `web_search` | `tools/web_search.py` | `query`, `max_results` (1–10, default 5) | SearXNG JSON search, 20 s timeout, safe search on, validates content type, reports empty results as failure |
| `launch_application` | `tools/app_launcher.py` | `app_name` (enum of 6 apps) | Allowlist lookup, `subprocess.Popen` with `shell=False`, Windows-only |
| `list_directory` | `tools/file_manager.py` | `base_directory`, `relative_path`, `max_items` (1–100) | Folders first, sorted, truncation flags, skips symlinks |
| `search_files` | `tools/file_manager.py` | `base_directory`, `query`, `file_extension`, `max_results` (1–100) | Recursive, case-insensitive, extension filter, does not follow symlinked folders |
| `get_file_info` | `tools/file_manager.py` | `base_directory`, `relative_path` | Metadata only, never reads contents |
| `open_folder` | `tools/file_manager.py` | `base_directory`, `relative_path` | Opens File Explorer, directories only, Windows-only |
| `create_folder` | `tools/file_manager.py` | `base_directory`, `folder_name`, `parent_path` | Strict name validation, no parent auto-creation, no overwriting, Windows-only |

### 7.4 Web search details

```mermaid
flowchart TD
    A[Receive query and max_results] --> B{Valid query?}
    B -- no --> E1[Return error]
    B -- yes --> C{max_results 1-10?}
    C -- no --> E1
    C -- yes --> D[GET /search?format=json]
    D --> F{Network / HTTP error or timeout?}
    F -- yes --> E1
    F -- no --> G{Content-Type is JSON?}
    G -- no --> E1
    G -- yes --> H[Parse results, keep title / url / snippet]
    H --> I{Any usable result?}
    I -- no --> E1
    I -- yes --> J[Return success with up to max_results items]
```

### 7.5 Application launcher details

- The allowlist maps a **spoken name** to a **command list** and a **display name**.
- Names are normalised with case-folding and whitespace collapsing, so `"File   Explorer"` and `"file explorer"` match.
- The command is a **list**, never a string, and `shell=False` is used, so there is no shell interpretation of any input.
- A "launch request submitted" result confirms that Windows accepted the request, not that the program finished loading.

### 7.6 File manager details

All file tools share three private helpers:

| Helper | Purpose |
| --- | --- |
| `_get_allowed_directory` | Maps `desktop` / `documents` / `downloads` to a real, existing, resolved directory; rejects anything else |
| `_resolve_safe_path` | Combines the root and a relative path, rejects absolute paths and `..`, resolves the result, and confirms it is still inside the root |
| `_format_timestamp` | Turns file times into readable text |

This means the security rules live in **one place** and every file tool inherits them.

---

## 8. Security Architecture

OctSem follows a **defence-in-depth** approach: several independent layers must all agree before anything happens.

```mermaid
flowchart LR
    R[AI requests an action] --> L1[Layer 1<br/>Schema: enum, ranges,<br/>no extra properties]
    L1 --> L2[Layer 2<br/>Router: dictionary check,<br/>registered tool only]
    L2 --> L3[Layer 3<br/>Tool code: type and<br/>value validation]
    L3 --> L4[Layer 4<br/>Allowlists: apps and<br/>three folders only]
    L4 --> L5[Layer 5<br/>Path resolution:<br/>must stay inside root]
    L5 --> A[Action performed]
```

### 8.1 Threat model

OctSem assumes the AI model can make mistakes, can be confused by unusual input, or could be manipulated through a crafted request (prompt injection). It therefore treats **all tool arguments as untrusted**.

| Threat | Mitigation |
| --- | --- |
| AI asks for a dangerous command | There is no shell or command tool; applications come from a fixed allowlist |
| Command injection through an app name | `shell=False`, command lists, and allowlist lookup |
| Path traversal (`../../`) | `..` rejected; paths resolved and checked to be inside the approved root |
| Absolute-path access to system files | Absolute paths rejected |
| Symlink escape | Symlinks skipped in listings and searches, rejected for inspect / open / create paths |
| Invalid or hostile folder names | Illegal characters, trailing dots / spaces, and reserved Windows names rejected |
| Accidental overwrites | `create_folder` refuses to proceed if the name exists |
| Runaway behaviour | Five-round cap on tool calls; result limits on listings and searches |
| Leaking secrets | `.env` is git-ignored; only placeholders are committed |
| Falsely claiming success | Prompt rules plus structured results from every tool |
| Destructive actions | No destructive tools exist yet; the prompt requires confirmation once they do |

### 8.2 Principle: "the AI proposes, the code disposes"

The language model never touches the operating system. It only produces a *request* in a fixed format. Plain Python code validates the request and performs the action. Even if the model were fully compromised, the worst it could do is whatever the allowlists permit, which is deliberately limited to opening a few apps, reading folder listings in three directories, and creating an empty folder.

---

## 9. Voice Pipeline

### 9.1 Input

```mermaid
flowchart TD
    A[Open microphone] --> B[Calibrate ambient noise 0.5 s]
    B --> C[Listen: wait up to 5 s, record up to 10 s]
    C --> D[Send audio to Google recognizer, en-IN]
    D --> E{Result}
    E -- text --> F[Return text]
    E -- timeout --> G[Return empty string]
    E -- not understood --> G
    E -- service error --> G
    E -- device error --> G
```

Returning an empty string for every failure keeps the main loop simple: *"if nothing was heard, listen again."*

### 9.2 Output

```mermaid
flowchart TD
    A[speak text] --> B{Non-empty string?}
    B -- no --> Z[Return / raise TypeError for non-strings]
    B -- yes --> C[Print reply in console]
    C --> D[Acquire playback lock]
    D --> E{Contains Devanagari?}
    E -- yes --> F[Hindi voice]
    E -- no --> G[Indian English voice]
    F --> H[Generate temporary MP3 with edge-tts]
    G --> H
    H --> I[Play with pygame and wait until finished]
    I --> J[Always: release audio device and delete temp file]
```

Design notes:
- Script-based voice selection is a simple, dependable rule that needs no language-detection library.
- Playback is **blocking**, so OctSem never listens to its own voice.
- The `finally` cleanup guarantees that temporary files and audio resources are released even after an error.
- Speech errors are caught and printed, so a text-to-speech failure never terminates the assistant.

---

## 10. Conversation State Management

### 10.1 Message types in the history

| Role | Content |
| --- | --- |
| `system` | OctSem's personality and rules (always first) |
| `user` | What the user said |
| `assistant` | The AI's replies, including any tool requests |
| `tool` | The result of an executed tool, linked to the request by its call ID |

### 10.2 Transactional behaviour

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Processing: user message arrives
    Processing --> Idle: success (history kept)
    Processing --> Idle: failure (history restored to snapshot)
    Idle --> Idle: reset_conversation (history = system message only)
```

A message is processed like a small **transaction**: the history is copied first, and if any step raises an error, the copy is restored. This prevents half-finished tool exchanges from corrupting later turns, which many chat applications get wrong.

### 10.3 Lifetime

State lives only in memory for the running process. There is no database or file persistence in the current version.

---

## 11. Error Handling Strategy

OctSem handles errors at the **lowest level that can do something useful**, then converts them into a form the next layer understands.

| Layer | Failure | Handling |
| --- | --- | --- |
| Voice input | No speech, unclear speech, service or device error | Console message, empty string, loop continues |
| Voice output | Generation or playback failure | Console message, resources cleaned up, loop continues |
| AI client | Missing key, network error, HTTP error, bad JSON, no choices, bad message | Specific `RuntimeError` |
| Conversation manager | Any exception during a turn | History restored, exception passed upward |
| Tool-argument parsing | Invalid JSON or wrong type | Error result given back to the AI |
| Command router | Unknown tool, bad arguments, tool exception | Structured error envelope |
| Tool functions | Invalid input, OS errors, missing paths | Structured `success: false` result |
| Main loop | Anything from the AI path | Spoken apology, loop continues |

The result: **no single failure ends a session**, and the user always hears something instead of silence.

---

## 12. Data Contracts

### 12.1 Tool schema sent to the AI (shape)

```json
{
  "type": "function",
  "function": {
    "name": "<tool name>",
    "description": "<when to use it and its limits>",
    "parameters": {
      "type": "object",
      "properties": { "...": "..." },
      "required": ["..."],
      "additionalProperties": false
    }
  }
}
```

### 12.2 Tool request received from the AI (shape)

```json
{
  "id": "<call id>",
  "type": "function",
  "function": {
    "name": "<tool name>",
    "arguments": "{\"key\": \"value\"}"
  }
}
```

### 12.3 Tool result stored in the history (shape)

```json
{
  "role": "tool",
  "tool_call_id": "<call id>",
  "content": "{\"success\": true, \"tool\": \"...\", \"result\": {...}}"
}
```

---

## 13. External Dependencies and Network Usage

| Service | Used for | Required? | Data sent |
| --- | --- | --- | --- |
| **OpenRouter** | AI responses and tool decisions | Yes | Conversation history and tool schemas |
| **Google Web Speech** | Speech-to-text | Yes | Recorded audio of each spoken phrase |
| **Microsoft Edge TTS** | Text-to-speech | Yes | The text OctSem is about to speak |
| **SearXNG** (self-hosted) | Web search | Only for searching | The search query |

Privacy notes:
- The file tools return folder listings and metadata to the AI, so file **names** inside approved folders can be included in requests to the AI provider. File **contents** are never read.
- Because the owner profile is part of the system prompt, it is sent with every request.
- API keys are read from the environment and are kept out of source control.

---

## 14. Testing Architecture

```mermaid
flowchart LR
    subgraph Unit[Unit tests - offline and mocked]
        U1[AI client]
        U2[Registry]
        U3[Command router]
        U4[Conversation manager]
        U5[Voice input]
        U6[Application launcher]
        U7[File manager]
    end
    subgraph Live[Live diagnostics - need services]
        L1[OpenRouter check]
        L2[SearXNG checks]
        L3[Function-calling check]
        L4[Web-search debug]
    end
```

Techniques used:

| Technique | Where |
| --- | --- |
| `monkeypatch` to replace the network call | AI client and conversation tests |
| `MagicMock` to fake the microphone and recognizer | Voice-input tests |
| `tmp_path` fixtures with a patched allowlist | File-manager tests (no real user folders touched) |
| Patched platform flags and OS functions | Windows-only behaviour tested on any machine |
| Dedicated tests for rejection paths | Invalid input, unsafe paths, and unsupported platforms are tested for each tool |

Roughly half of all unit tests belong to the file manager, because it carries the highest security risk and therefore the most careful verification.

---

## 15. Key Design Decisions

| Decision | Reasoning |
| --- | --- |
| **Function calling instead of keyword matching** | The model understands natural phrasing (*"could you pop open Notepad?"*), which is far more flexible than hard-coded phrases |
| **Registry + router instead of direct calls** | Separates "what tools exist" from "how requests are validated and executed", which makes both easy to test |
| **Allowlists instead of blocklists** | It is safer to enumerate what is permitted than to guess everything that must be forbidden |
| **Read-only tools first** | Capability was added in order of risk, with safety checks and tests written alongside each step |
| **Structured results instead of exceptions across layers** | The AI can read and react to failures; exceptions cannot be sent to the model |
| **Return the whole assistant message** | Tool requests are part of the message, and they must be preserved in the history |
| **Rollback on failure** | Keeps the conversation valid after network or tool errors |
| **Personality in its own module** | Behaviour can be tuned without risking logic regressions |
| **Synchronous design** | Voice conversation is naturally turn-based; async would add complexity without benefit at this stage |
| **Pluggable model constant** | Models change quickly; switching should be a one-line edit |
| **Self-hosted search** | Avoids per-query API fees and keeps search under the owner's control |
| **Neural TTS with script-based voice choice** | Far more natural than offline robotic voices, with a simple rule for Hindi vs. English |

---

## 16. Extending OctSem

Adding a new capability follows a repeatable five-step recipe:

1. **Write the function** in a module under `tools/`. It takes simple arguments and returns a dictionary with `success`.
2. **Validate everything** inside the function: types, ranges, allowed values, and platform.
3. **Register it** in the conversation manager with a clear name, a description that states when to use it and its limits, and a strict JSON schema.
4. **Write unit tests** for valid input, invalid input, and failure of the underlying system.
5. **Test the full path** through the router and conversation manager.

Rules the project follows for new tools:
- Prefer **allowlists** and `enum` parameters.
- Prefer **read-only** operations; require **confirmation** for anything destructive.
- Never accept raw shell commands or unrestricted paths.
- Return **clear, speakable error messages**.

---

## 17. Known Constraints

| Constraint | Impact | Possible improvement |
| --- | --- | --- |
| Windows-only computer control | Tools refuse to run on other systems | Platform adapters for macOS / Linux |
| All three voice services are online | No offline mode | Offline recognizer and TTS fallback |
| Blocking listen → think → speak cycle | Cannot be interrupted while speaking | Streaming responses and barge-in |
| Exact-match built-in commands | Slight rewording is not recognised as a command | Let the AI handle session control through a tool |
| No wake word | Always listening in short windows | Wake-word detection |
| No persistent memory | Each session starts fresh | Local database for notes and preferences |
| English-India recognition only | Hindi speech is not transcribed in Devanagari | Language switching or multilingual recognition |
| No confirmation mechanism yet | Blocks destructive tools such as delete | Voice confirmation flow, then Recycle Bin deletion |
| Single-user, single-machine configuration | Folder locations and app paths are specific to the owner's PC | Configuration file and first-run setup |

---

*This document describes the private OctSem codebase. The source code itself is not published.*
