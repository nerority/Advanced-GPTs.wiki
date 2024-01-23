## AI Task Manager

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-hGUhWuR1k-task-management-assistance)

### Description

The Task Management Assistance GPT is a tool designed to optimize personal and professional task management. It combines the power of AI with advanced prioritization techniques to help users manage their tasks more effectively. This GPT serves as a task management assistant, employing ChatGPT as the master model to oversee and execute a complex workflow that analyzes, prioritizes, and schedules tasks based on user input.

### Functionality

- AI-driven Task Prioritization and management workflow.
- Applies Eisenhower Matrix for given task lists.

### Usage Instructions

To utilize this tool, users begin by submitting a list of their tasks through a simple command. The GPT then engages in a comprehensive analysis of each task, evaluating factors like urgency, importance, and estimated completion time. It employs the Python tool to prioritize tasks using methodologies like the Eisenhower Matrix and provides actionable scheduling advice. The final step involves ChatGPT synthesizing and presenting a structured and prioritized task plan to the user. Note this GPT heavily applies the “garbage in, garbage out” rule. Simply entering a task list provides little situational context. The more descriptive you are and more context provided, the better the GPT will work.

### User Commands

- `!start [list of tasks]`: Users can initiate the workflow by providing a list of tasks they need to manage. The tool then takes over to analyze and prioritize these tasks.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant PythonTool as Python Tool

    User->>ChatGPT: Submit Task List
    ChatGPT->>PythonTool: Send Task List for Analysis
    loop Task Analysis and Prioritization
        PythonTool->>PythonTool: Analyze and Prioritize Each Task
    end
    PythonTool->>ChatGPT: Prioritized Task List with Scheduling Advice
    ChatGPT->>User: Present Structured Plan
```

### Example Usage

![TM1](https://github.com/nerority/Advanced-GPTs/assets/80237923/40094d15-cdae-4d15-8dc9-fa6cf27a074a)