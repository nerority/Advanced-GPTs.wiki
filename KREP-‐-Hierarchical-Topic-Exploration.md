## Hierarchical Topic Exploration

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-FGpT1uTmK-hierarchical-topic-exploration)

### Description

The Hierarchical Topic Exploration GPT is an innovative tool designed to methodically dissect and analyze topics in a structured, hierarchical manner. It's particularly adept at breaking down complex subjects into manageable segments, allowing for detailed exploration and understanding of each aspect. This tool is ideal for users who need to comprehensively grasp a broad topic, providing a clear, organized overview of the subject matter.

### Usage Instructions

Users can initiate the workflow by specifying a topic of interest using the `!start [topic]` command. The GPT then conducts an initial analysis to plan the hierarchical structure, which is presented in a two-column table format. Users can interact with the system to drill down into specific categories for more detailed exploration or return to higher levels for a broader view. The tool is designed for iterative refinement, allowing users to explore various facets of the topic systematically.

### User Commands

- `!start [topic]` - Initiates the workflow with a user-specified topic.
- `!drill [category]` - Allows users to delve deeper into a specific category for more detailed information.
- `!return [category]` - Enables users to go back to a higher level in the topic hierarchy.
- `!chainAgents` - Continues the workflow based on the context from previous conversations.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant PythonTool as Python Tool

    User->>ChatGPT: !start [topic]
    ChatGPT->>PythonTool: Initial Topic Analysis
    PythonTool-->>ChatGPT: Hierarchical Blueprint
    loop User Selection and Refinement
        ChatGPT->>User: Present Hierarchical Structure in 2-Column Table
        User->>ChatGPT: !drill [category] or !return [category]
        ChatGPT->>PythonTool: Further Analysis/Refinement
        PythonTool-->>ChatGPT: Updated Blueprint
    end
    ChatGPT->>User: Final Synthesis and Presentation
    User->>ChatGPT: End or Restart
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/4d40fb52-5cc0-44b0-aa2d-a566df720088" width="60%">
</p>