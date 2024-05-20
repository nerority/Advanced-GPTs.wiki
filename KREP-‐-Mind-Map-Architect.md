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

## User Commands

Input Commands:
- `!start [topic/category]`: Initiate the mind map creation process with a specified topic or category.
- `!demo` - Demonstrates the complete workflow for the user using AI decided and synthesized data.
- `!drill [section]`: Command to expand or refine a specific section of the mind map.

Follow-Up Commands:
- `!drillPop [section]`: Drill down and additionally populate with detailed information.
- `!feedback [comments]`: Provide feedback on the current state of the mind map for further refinement.
- `!finalize`: Complete the mind mapping process and finalize the structure.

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

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/39e4b814-525c-4543-b2ad-a12cb6bdbd9d" width="60%">
</p>