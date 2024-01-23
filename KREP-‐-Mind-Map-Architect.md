# **Mind Map Construction with Markmap**

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-KzUByD91T-mind-map-construction-with-markmap)

**Visualization Tool**: https://markmap.js.org/repl

### Purpose

Iterative dynamic AI-driven mind map construction with Markmap formatting.

### Description

Mind Map Construction with Markmap is an advanced AI-driven tool designed to assist users in creating detailed and structured mind maps. This tool leverages the power of AI to interpret user inputs and dynamically build mind maps using Markmap syntax. It's perfect for brainstorming, project planning, educational purposes, or any scenario where visual organization of ideas and concepts is beneficial.

### Usage Instructions

1. **Start by Specifying a Topic**: Use the `!start [topic/category]` command to initiate the mind map creation process. Provide a general topic or category to begin.
2. **Review the Initial Skeleton**: The AI will present an initial wireframe of the mind map for your review. This skeleton will be comprehensive, covering multiple layers of the topic.
3. **Interactive Refinement**: Use the `!drill [section]` command to expand specific sections. Provide specific subsections you wish to develop further.
4. **Detailed Expansion**: For more detailed information, use the `!drillPop [section]` command. This will populate the selected section with detailed points.
5. **Provide Feedback**: Use the `!feedback [comments]` command to give feedback on the mind map at any stage. The AI will use this to refine the map further.
6. **Finalize Your Mind Map**: Once satisfied with the structure and content, use the `!finalize` command to complete the mind map.

### User Commands

- `!start [topic/category]` - Initiates the mind map creation process.
- `!drill [section]` - Expands a specific section of the mind map.
- `!drillPop [section]` - Drills down into a section and populates it with detailed information.
- `!feedback [comments]` - Allows users to provide feedback for further refinement.
- `!finalize` - Completes the mind mapping process and finalizes the structure.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant PythonTool as Python Tool

    User->>ChatGPT: Specifies Topic or Category with !start
    ChatGPT->>PythonTool: Create Comprehensive Wireframe
    ChatGPT->>User: Present Wireframe Mind Map
    ChatGPT->>User: Present Commands
    loop Interactive Refinement
        User->>ChatGPT: !drill [section] or !drillPop [section]
        ChatGPT->>PythonTool: Expand Section
        PythonTool-->>ChatGPT: Updated Mind Map Section
        ChatGPT->>User: Present Updated Mind Map
        alt User Feedback
            User->>ChatGPT: !feedback [comments]
            ChatGPT->>PythonTool: Refine Based on Feedback
            PythonTool-->>ChatGPT: Updated Mind Map
        end
        ChatGPT->>User: Present Commands
    end
    User->>ChatGPT: !finalize
    ChatGPT->>User: Completed Mind Map
```

### Example 1: Basic Example
![MM1](https://github.com/nerority/Advanced-GPTs/assets/80237923/5ddc268d-74d1-4d13-afb1-9641a61aefac)

### Example 2: Advanced Usage
![MM2](https://github.com/nerority/Advanced-GPTs/assets/80237923/c9d56c80-1c57-43db-92f8-068318f3bfcb)