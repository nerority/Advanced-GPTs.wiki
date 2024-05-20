## Advanced Topic Synthesis

Public GPT Link: [Access GPT Here](https://chat.openai.com/g/g-13fQEYFp5-comprehensive-topic-exploration)

### Description

Advanced Topic Synthesis is a GPT tool designed for holistic and granular knowledge synthesis, grounded with real-time information. It serves as a tool for in-depth study and analysis of a wide range of topics. This tool methodically breaks down complex subjects into manageable subtopics, providing historical context, semantic mapping, and detailed comparative studies. It's ideal for researchers, students, and professionals seeking a thorough understanding of a specific subject area. The tool leverages multiple AI capabilities to deliver a nuanced, multi-faceted view of any given topic.

### Usage Instructions

To use this tool, start by initiating the workflow with a topic of interest with the `!start [topic]` command. The tool will guide you through a series of steps, each designed to deepen your understanding of the topic. You can influence the direction of the exploration through specific commands, allowing for customization of the analysis based on your unique interests and needs.

### User Commands

**Initial Inputs**

- `!start [topic]` - Begin the exploration with a specific topic.
- `!demo` - Run a demonstration using a predefined topic to showcase the tool's capabilities.
- `!help` - Access instructions, command explanations, and additional resources.

**Post Synthesis**

- `!refine [feedback]` - Refine the report based on specific feedback or insights.
- `!deepdive [subtopic]` - Conduct a detailed exploration into a chosen subtopic.
- `!new [topic]` - Start a new exploration with a different topic.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant Python
    participant Browser

    User->>ChatGPT: Initiate workflow with topic and focus areas
    ChatGPT->>Python: Create initial dataframe
    Python->>ChatGPT: Return empty dataframe
    ChatGPT->>Python: Perform semantic and conceptual mapping
    Python->>ChatGPT: Return updated dataframe with synonyms and related concepts
    ChatGPT->>Python: Segment subtopics and add historical context
    Python->>ChatGPT: Return dataframe with subtopics and historical context
    ChatGPT->>Browser: Perform comparative analysis and detailed study
    Browser->>ChatGPT: Return detailed comparative data
    ChatGPT->>Python: Populate dataframe with comparative analysis results
    Python->>ChatGPT: Return comprehensive dataframe
    ChatGPT->>User: Present commands for next steps and pause
    User->>ChatGPT: Provide input for final synthesis
    ChatGPT->>Python: Synthesize full topic overview report
    Python->>ChatGPT: Return well-formatted markdown report
    ChatGPT->>User: Present final report
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/ae486152-8ee0-4430-a7fe-33bb419770b4" width="60%">
</p>