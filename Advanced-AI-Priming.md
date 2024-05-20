# Advanced AI Priming

**Public GPT Link**: [Access GPT Here](https://chatgpt.com/g/g-6Eq4b5EUY-advanced-ai-priming)

### Description

This GPT serves as an Advanced AI Priming Expert, designed to gather and synthesize user-specific context and objectives to prime GPT-4 for tailored responses. It oversees a sophisticated workflow involving context gathering, prompt engineering, iterative refinement, and final response delivery. The tool ensures that responses are highly optimized and aligned with user intent.

### Usage Instructions

Users begin by providing the initial priming context and objectives. The tool processes this input through a series of steps, including creating a dataframe for priming management, applying contextual priming, and iteratively refining prompts based on user feedback. The entire process is managed within a dataframe to track changes and improvements iteratively.

### User Commands

- `!start [Input]`: Initiates the workflow based on the user's input.
- `!advStart [Input]`: Immediately executes the complete advanced priming workflow based on the user's input without additional inputs.
- `!demo`: Demonstrates the complete workflow using AI synthesized data.
- `!help`: Provides guidance on how to use commands.

Follow-Up:
- `!continue`: Continues the workflow from where it left off.
- `!refine [feedback]`: Executes a refinement workflow based on user feedback.

### 🌟 Important Notes

- This tool is essential for users who seek to prime AI with specific contexts and objectives, ensuring highly tailored and optimized responses.
- The workflow includes detailed steps for context gathering, prompt engineering, and iterative refinement to ensure responses are comprehensive and aligned with user intent.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT as ChatGPT (Advanced AI Priming Expert)
    participant Python as Python Tool (For Data Analysis & Synthesis)

    User->>ChatGPT: Provide Priming Context and Objectives (!start)
    ChatGPT->>Python: Create DataFrame for Priming Management
    Python-->>ChatGPT: Return empty dataframe
    loop Collect Priming Context
        ChatGPT->>User: Prompt for Additional Context (If Necessary)
        User-->>ChatGPT: Provide Additional Context
        ChatGPT->>Python: Update DataFrame with Context
        Python-->>ChatGPT: DataFrame updated
    end
    ChatGPT->>ChatGPT: Apply Contextual Priming Based on Provided Information
    ChatGPT->>Python: Update DataFrame with Contextual Priming
    Python-->>ChatGPT: DataFrame updated
    loop Experiment with Prompt Engineering
        ChatGPT->>ChatGPT: Create Tailored Prompts
        ChatGPT->>Python: Send Prompt for Execution
        Python-->>ChatGPT: Return Execution Results, update dataframe
        ChatGPT->>User: Present Intermediate Results
        User-->>ChatGPT: Provide Feedback
        ChatGPT->>Python: Refine Prompts Based on Feedback, update dataframe
    end
    ChatGPT->>User: Deliver Final Tailored and Optimized Response
    ChatGPT->>Python: Update DataFrame with Final Response
    Python-->>ChatGPT: DataFrame updated
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/6ba5cce4-4907-4c40-b067-dd9955f5894b">
</p>