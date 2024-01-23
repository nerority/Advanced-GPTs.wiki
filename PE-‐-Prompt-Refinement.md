## Automated Prompt Refinement

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-k0FVYxVdr-automated-prompt-refinement)

### Description

This GPT is designed to elevate the clarity and effectiveness of user (task) prompts for AI interactions. This tool transforms vague or broad initial inputs into precisely structured and optimized prompts. It's particularly adept at handling complex tasks, ensuring that the resulting prompts are highly coherent and tailored for GPT-4's capabilities.

### Usage Instructions

Users begin by inputting an initial, perhaps unpolished, prompt. The GPT then employs a series of steps involving detailed analysis, enhancement, categorization, and optimization. This multistage process distills the essence of the user's request, refining it into a clear, actionable prompt. The tool is ideal for users who wish to transform their ideas into well-defined instructions for AI applications, ensuring maximum comprehension and effectiveness.

### User Commands

- `!start [prompt for refinement]`: Initiates the refinement process based on the user's input. This command sets off the workflow, transforming the user's initial prompt into a more structured form.
- `!refine [feedback]`: Allows users to provide feedback on the refined prompt, initiating a secondary refinement process. This iterative approach ensures that the final prompt aligns perfectly with the user's intent.
- `!demo`: Demonstrates the tool's capabilities using AI-synthesized examples.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant PythonTool as Python Tool

    User->>ChatGPT: Initiates the workflow with !start
    ChatGPT->>PythonTool: Submits the initial prompt for transformation
    PythonTool->>PythonTool: Analyzes the prompt
    PythonTool->>PythonTool: Enhances the prompt's clarity and focus
    PythonTool->>PythonTool: Optimizes the prompt for GPT-4
    PythonTool->>PythonTool: Categorizes the prompt for contextual relevance
    PythonTool-->>ChatGPT: Synthesizes the refined prompt
    ChatGPT->>User: Presents the refined prompt to the user
    loop User Feedback and Iteration
        User->>ChatGPT: Provides feedback or additional commands
        alt Refinement based on Feedback
            ChatGPT->>PythonTool: Applies user feedback for further refinement
        else Demonstration or Restart
            ChatGPT->>User: Executes demonstration or restarts the process
        end
    end

```

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/3faf4c7e-fe9d-419b-aa32-1c012013a556" width="45%" height="1300">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/4799f739-ba0b-48c5-8396-f8c09c0b256f" width="45%" height="1300">
</p>