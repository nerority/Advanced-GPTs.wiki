## AI Task Decomposer

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-2rA0NAP6f-ai-task-decomposer)

### Description

The AI Task Decomposer is a tool designed to streamline complex tasks into manageable subtasks. It uses an AI workflow, spearheaded by ChatGPT as the master model, to analyze, break down, and organize user-defined tasks. This tool is particularly useful for project management, software development, and research, where breaking down large tasks into smaller, more manageable components is crucial for efficiency and clarity.

### Key Functionality

- Consistent decomposition for any kind of task
- Granular control of subtask decomposition to any degree of depth.

### Usage Instructions

To use the AI Task Decomposer, start by providing a detailed description of your main task using the `!start [task description]` command. The system will then analyze your input and decompose it into a series of logical subtasks. You can review these subtasks, provide feedback for refinement, or drill down further into specific subtasks for more detailed decomposition. For a demonstration of the tool's capabilities, use the `!demo` command. Following a breakdown, you can use the `drill [subtask]` command to complete new levels of decomposition for any prior task. This can be chained and juggled however desired.

### User Commands

- `!start [task description]` - Initiates the task decomposition workflow with the provided task description.
- `!drill [subtask]` - Initiates a new decomposition workflow

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant PythonTool as Python Tool

    User->>ChatGPT: Initial Prompt (Input Task)
    ChatGPT->>PythonTool: Task Analysis and Subtask Identification
    PythonTool->>PythonTool: Subtask Generation
    PythonTool->>PythonTool: Organize Subtasks Sequentially
    PythonTool-->>ChatGPT: Compiled Subtask List
    loop Feedback Loop
        ChatGPT->>User: Present Subtask List & Ask for Feedback
        User->>ChatGPT: Provide Feedback (if any)
        ChatGPT->>PythonTool: Refine Breakdown
    end
    ChatGPT->>User: Final Organized Subtask List
```

### Example Usage

![Dec1](https://github.com/nerority/Advanced-GPTs/assets/80237923/1f6fe793-9987-49e2-88f6-2268982110a3)
