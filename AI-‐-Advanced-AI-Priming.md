# Advanced AI Priming

**Public GPT Link**: [Access GPT Here](https://chatgpt.com/g/g-6Eq4b5EUY-advanced-ai-priming)

### Description

This GPT serves as an Advanced AI Priming Expert, designed to manage and execute sophisticated priming and prompt refinement processes. It oversees a structured workflow involving priming input gathering, context application, prompt engineering, iterative refinement, and hyper-priming logic synthesis. The tool ensures that AI responses are tailored and optimized to meet user-specified objectives effectively.

### Usage Instructions

Users begin by providing the initial priming context and objectives. The tool processes this input through a series of steps, including creating a dataframe for priming management, applying contextual priming, iterative prompt engineering and refinement, and synthesizing hyper-priming logic. The entire process is managed within a dataframe to track changes and improvements iteratively.

### User Commands

- `!prime [Task Space]`: Executes the workflow to prime the LLM for the given task space.
- `!demo`: Demonstrates the workflow.
- `!help`: Provides guidance on how to use commands.

### 🌟 Important Notes

- This tool is essential for users who seek to execute sophisticated AI priming and prompt refinement processes, ensuring high-quality and well-optimized AI responses.
- The workflow includes detailed steps for priming input gathering, context application, prompt engineering, and synthesis to ensure responses are comprehensive and tailored to user objectives.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT as ChatGPT (Advanced AI Priming Expert)
    participant Python as Python Tool (For Data Analysis & Synthesis)

    User->>ChatGPT: Provide Priming Context and Objectives (!start)
    ChatGPT->>Python: Priming Management
    Python-->>ChatGPT: Return
    ChatGPT->>ChatGPT: Apply Contextual Priming Based on Provided Information
    ChatGPT->>Python: Contextual Priming
    loop Experiment with Prompt Engineering
        ChatGPT->>ChatGPT: Create Tailored Prompts
        ChatGPT->>Python: Send Prompt for Execution
        Python-->>ChatGPT: Return Execution Results
        ChatGPT->>Python: Reflect on Intermediate Results
        Python-->>ChatGPT: Provide Feedback
        ChatGPT->>Python: Refine Prompts Based on Feedback
    end
    ChatGPT->>User: Deliver Final Response
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/41c61d29-057a-4468-ad3b-92bb23626984">
</p>