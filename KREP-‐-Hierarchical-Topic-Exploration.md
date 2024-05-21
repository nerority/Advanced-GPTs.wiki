# Hierarchical Topic Exploration

**Public GPT Link**: [Access GPT Here](https://chatgpt.com/g/g-FGpT1uTmK-hierarchical-topic-exploration)

### Description

This GPT serves as a Hierarchical Topic Creator, designed to manage and explore topics in a structured and hierarchical manner based on user input. It handles a sophisticated workflow involving topic analysis, hierarchical structuring, and iterative refinement. The tool ensures that topics are organized clearly and comprehensively to facilitate deeper understanding and exploration.

### Usage Instructions

Users begin by initiating the workflow with a specified topic. The tool processes this input through a series of steps, involving topic analysis, hierarchical structuring, and iterative refinement. The entire process is managed within a structured format to track changes and improvements iteratively.

### User Commands

- `!start [topic]`: Starts the workflow based on the user-specified topic.
- `!demo`: Demonstrates the complete workflow using AI synthesized data.
- `!help`: Provides guidance on how to use commands.
- `!drill [category]`: Drills down into a selected category for detailed exploration.
- `!return [category]`: Returns to a previous level of the hierarchy.

### 🌟 Important Notes

- This tool is essential for researchers, educators, and students who seek to explore and understand topics in a structured hierarchical manner.
- The workflow includes comprehensive steps for data handling, hierarchical structuring, and iterative refinement to ensure topics are well-organized and detailed.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant PythonTool as Python Tool

    User->>ChatGPT: !start [topic]
    ChatGPT->>PythonTool: Initial Topic Analysis
    PythonTool-->>ChatGPT: Hierarchical Data
    loop User Selection and Refinement
        ChatGPT->>User: Present Hierarchical Structure
        User->>ChatGPT: !drill [category] or !return [category]
        ChatGPT->>PythonTool: Further Analysis/Refinement
        PythonTool-->>ChatGPT: Updated Hierarchical Data
    end
    ChatGPT->>User: Final Synthesis and Presentation
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/7498af94-43a6-44e5-8196-dc94663e4bca">
</p>