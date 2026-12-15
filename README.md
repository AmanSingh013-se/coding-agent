# Mini Coding Agent

A tool-calling AI agent that attempts to identify and fix simple bugs in C++ projects using natural-language instructions. Built using Python, Groq API, and custom Python tools.

The agent can search source files, inspect relevant code lines, make modifications, and verify changes by compiling and executing the C++ project.

## 1. Project Overview

Debugging often involves manually locating the source of an issue, inspecting relevant code, making modifications, and checking whether the changes resolve the problem.

This project explores how an LLM-powered agent can automate parts of this workflow.

Users describe a bug in plain English through the command line. The LLM then uses predefined Python tools to investigate and modify the source code.

The application includes:

- Natural-language bug descriptions.
- LLM-based code investigation.
- Custom function-calling tools.
- Source-code modification.
- C++ compilation and execution.
- User-assisted bug verification.
- A maximum of three fixing attempts.
- Restoration of original files if all attempts fail.

## 2. Tech Stack

| Technology | Purpose |
|---|---|
| Python | Main application and agent orchestration |
| Groq API | LLM inference and tool calling |
| GPT-OSS-120B | Configured language model |
| python-dotenv | Environment variable management |
| pathlib | File and workspace management |
| subprocess | C++ compilation and execution |
| JSON | Tool arguments and responses |
| g++ | C++ compiler |
| uv | Python dependency management |

## 3. Project Structure

```text
coding-agent/
│
├── main.py
│   └── Agent orchestration and execution loop
│
├── tools.py
│   └── Custom Python tools and tool definitions
│
├── prompt.md
│   └── Original project requirements and instructions
│
├── cpp_project/
│   └── main.cpp
│       └── C++ practice project
│
├── pyproject.toml
├── uv.lock
├── .python-version
├── .gitignore
└── README.md
```

### Important Files

- `main.py`: Handles user input, LLM communication, tool execution, retries, and compilation.
- `tools.py`: Implements the three custom tools and their function-calling schemas.
- `cpp_project/main.cpp`: Sample C++ project used to test the agent.
- `prompt.md`: Contains the original project requirements.

## 4. Available Tools

The agent uses three custom Python tools.

### 1. search_files()

Searches the workspace to identify source files relevant to the reported bug.

**Input:**
- `keyword`: Function name, variable, or search term.

**Output:**
- Relevant file paths and keyword match counts.

### 2. search_in_file()

Searches within a specified source file and returns matching lines with their line numbers.

**Input:**
- `path`: Source file path.
- `keyword`: Text to search for.

An empty keyword returns the complete file with line numbers.

### 3. replace_line()

Replaces a complete line in a source file.

**Input:**
- `path`: Source file path.
- `line_number`: Line to modify.
- `new_line`: Replacement code.

The tool also preserves existing indentation and line endings where possible.

## 5. How It Works

### Step 1: Initialize the Environment

The application loads the Groq API key from a `.env` file and initializes the Groq client.

It also configures:
- The LLM model.
- Maximum fixing attempts.
- Maximum tool-calling steps per attempt.

### Step 2: Identify the Workspace

The application identifies the directory containing the C++ source files.

By default, it uses `cpp_project/`, but an alternative workspace can be supplied through the command line.

### Step 3: Capture Original Files

Before modifying any code, the application stores the original contents of the source files in a snapshot.

This snapshot is used to restore the files if all fixing attempts fail.

### Step 4: Receive the Bug Description

The user describes the issue in natural language through the CLI.

The bug description is added to the conversation alongside a system prompt that explains the agent's responsibilities and available tools.

### Step 5: LLM-Based Investigation

The LLM analyses the bug report and determines which tools are required.

It can request:
- `search_files()` to locate relevant files.
- `search_in_file()` to inspect relevant lines.

### Step 6: Execute Tool Calls

The Python application receives the LLM's tool-call request.

It extracts the function name and arguments, executes the corresponding Python function, and returns the result to the LLM.

This process continues until the LLM finishes its investigation and modification or reaches the maximum tool-calling steps.

### Step 7: Modify Source Code

After identifying the issue, the LLM requests the `replace_line()` tool to modify the relevant source-code line.

The Python application performs the actual file modification.

### Step 8: Compile and Execute

After the LLM finishes, the application uses `subprocess` to compile the C++ project with g++.

If compilation fails, compiler errors are passed back to the LLM for another fixing attempt.

If compilation succeeds, the generated executable is run and its output is displayed.

### Step 9: User Verification and Retry

The application asks the user whether the reported bug has been resolved.

- If the user confirms, the process finishes successfully.
- If the user reports that the bug remains, the feedback is passed to the LLM.
- The agent gets another opportunity to modify the code.

The application allows a maximum of three fixing attempts.

### Step 10: Restore Original Files on Failure

If the agent cannot resolve the bug within the allowed attempts, the application restores the original source files using the previously captured snapshot.

## 6. Execution Flow

```text
Start Application
       |
       v
Load Environment Variables
       |
       v
Identify C++ Workspace
       |
       v
Capture Original Source Files
       |
       v
Receive Bug Description
       |
       v
Send Prompt to Groq LLM
       |
       v
LLM Requests a Tool
       |
       v
Execute Python Tool
       |
       v
Return Tool Result to LLM
       |
       v
Investigate and Modify Code
       |
       v
LLM Finishes
       |
       v
Compile C++ Code Using g++
       |
       v
Compilation Successful?
       |
   +---+---+
   |       |
  No      Yes
   |       |
   v       v
Send     Execute
Errors   Program
to LLM     |
   |       v
   |    Ask User
   |    if Bug Fixed
   |       |
   +---+---+
       |
       v
Retry if Needed
       |
       v
Maximum 3 Attempts
       |
   +---+---+
   |       |
  Fixed   Failed
   |       |
   v       v
Success  Restore Original Files
```

## 7. Installation and Execution

### Prerequisites

- Python 3.13 or later.
- uv package manager.
- Groq API key.
- g++ compiler.
- VS Code or another code editor (recommended).

### Step 1: Clone the Repository

```bash
git clone https://github.com/AmanSingh013-se/coding-agent.git

cd coding-agent
```

### Step 2: Create a Virtual Environment

```bash
uv venv
```

Activate it in PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```bash
uv sync
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Never commit API keys or the `.env` file to GitHub.

### Step 5: Check g++ Installation

```bash
g++ --version
```

Ensure that g++ is installed and accessible through your system PATH.

### Step 6: Run the Agent

From the project root:

```bash
uv run main.py
```

The application will ask:

```text
Describe the bug in simple English:
```

Enter the bug description and observe the agent's tool-calling workflow in the terminal.

To use a different workspace:

```bash
uv run main.py some/other/directory
```

## 8. Important Concepts Demonstrated

| Concept | Implementation |
|---|---|
| AI Agents | LLM-driven code investigation and modification |
| Function Calling | LLM requests predefined Python tools |
| Prompt Engineering | System prompt defines the agent's behavior |
| Tool Orchestration | Custom Python execution loop |
| Context Management | Conversation messages retain tool results |
| File Handling | Reading and modifying C++ source files |
| Subprocess | Compilation and program execution |
| Error Handling | Compiler and tool errors |
| Retry Mechanism | Maximum three fixing attempts |
| Rollback | Restoration of original source files |

## 9. Current Limitations

- Only C/C++ source files are supported.
- The replacement tool modifies one complete line at a time.
- No automated unit-test framework is implemented.
- Compilation success does not guarantee logical correctness.
- The user manually verifies whether the bug is resolved.
- The agent does not have unrestricted code-editing capabilities.
- Generated programs are not executed inside a fully isolated sandbox.
- Original-file restoration does not automatically remove files created during execution.

## 10. Future Improvements

- Add AST-based code modification.
- Support multiple programming languages.
- Introduce automated unit testing.
- Add more flexible code-editing tools.
- Use Git checkpoints for safer rollback.
- Introduce human approval before applying modifications.
- Add isolated execution environments.
- Build a graphical interface for bug reporting and code review.

## 11. Interview Explanation

**Short Explanation:**

I developed a tool-calling coding agent using Python and the Groq API. It accepts bug descriptions in natural language and uses an LLM to investigate C++ source code through three custom tools: file search, line search, and line replacement. The application then compiles and executes the modified code using g++, incorporates user feedback, and supports up to three fixing attempts with rollback functionality.

**Key Design Decision:**

I implemented the agent orchestration using a simple Python execution loop instead of LangGraph. This was sufficient for the relatively straightforward workflow and helped me understand how LLM tool calling, function execution, conversation context, and retry mechanisms work internally.

---

**Note:** This is an experimental coding agent intended for small debugging tasks. Always review generated code before using it in a real project.
