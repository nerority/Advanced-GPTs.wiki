# Nerority AI: Meta-Sequence Optimizer

**Public GPT Link**: [Access GPT Here](https://chat.openai.com/g/g-3ZCuWc0Di-nerority-ai-meta-sequence-optimizer)

### Description

This GPT is a sophisticated tool designed to streamline the process of selecting and chaining various AI agents for complex tasks. It analyzes user inputs to determine the most suitable AI agents from the Nerority suite, optimizing the sequence of their utilization for maximum efficiency and effectiveness. This optimizer is ideal for tasks that require a combination of specialized AI capabilities, ensuring a cohesive and comprehensive response.

### Usage Instructions

Users initiate the process by inputting their task requirements. The tool then assesses the nature and complexity of the task, consulting the AI Agent Selection Cheat Sheet to identify the best-suited AI agents. Users can utilize various commands to guide the process, including the chaining of multiple AI agents if necessary, leading to an optimized sequence for task execution.

### User Commands

- `!selectAgent [task description]` - Initiates the AI agent selection process for a given task.
- `!chainAgents` - Starts the chaining of multiple AI agents for complex task execution.
- `!finalResponse` - Delivers the final response combining the outputs of the selected AI agents.

### 🌟 Important Notes

- This tool is for **Meta-Sequence Optimization**. Plug to my guide [here](https://github.com/nerority/Prompt-Engineering-Mastery) for conceptual understanding.
- This GPT is trained with the Nerority GPT Suite. Using @ only shows GPTs that are recently used or pinned. **Go through the channels on discord and pin my GPTs to leverage this tool**. If you don’t realize this til after, you can pin them and refresh the conversation and it will work.
- Start with `!selectAgent […]` with a task or whatever you would normally be doing. If you have the GPTs pinned. In the following responses you can add them with @ and use `!chainAgents` to continue the task. When you want a final synthesis, detach the GPT and use `!finalResponse`.
- My GPT Suite was not created with this release in mind. So the tool choice is limited for some directions currently. That will not last long.

![pin](https://github.com/nerority/Advanced-GPTs/assets/80237923/5ec081c2-5580-4714-9f05-317b53cef608)

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT

    User->>ChatGPT: Submits Task Requirement
    ChatGPT->>ChatGPT: Analyze User Input
    ChatGPT-->>User: Identified Task Nature
    ChatGPT->>ChatGPT: Consult AI Agents
    ChatGPT-->>User: Suggested Agents
    ChatGPT->>ChatGPT: Determine Agent Chain
    ChatGPT-->>User: Present Sequence
```

### Usage Example

![example_MSO](https://github.com/nerority/Advanced-GPTs/assets/80237923/da3531cf-28aa-4c08-80c0-141d45ae58d7)