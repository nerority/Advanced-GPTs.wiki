# Quotations Essay Composer

**Public GPT Link**: [Access GPT Here](https://chatgpt.com/g/g-mVoMlnjwB-automated-quotations-essay-composer)

### Description

This GPT serves as a Quotations Essay Composer Agent, designed to help users create essays based on a collection of relevant quotes. It manages the entire process from planning the essay structure, compiling and curating quotes, to orchestrating the final coherent essay. The tool ensures that the essay is well-structured, logically flowing, and enriched with meaningful quotations.

### Usage Instructions

Users begin by providing a topic or theme for their essay. The tool processes this input through a series of steps, including essay planning, quote compilation, and essay orchestration. The entire process is managed within a dataframe to track changes and ensure iterative improvements.

### User Commands

- `!start [topic]`: Initiates the workflow based on the user-provided topic.
- `!demo`: Demonstrates the complete workflow using AI synthesized data.
- `!help`: Provides guidance on how to use commands and directs users to [Nerority's GitHub](https://github.com/nerority/Advanced-GPTs) for more detailed information.

**Post-Actions**:

- `!refine [feedback]`: Executes a refinement workflow based on user feedback.
- `!expand [new topic]`: Adds a new dimension to the existing essay to increase its complexity and coherence.

### 🌟 Important Notes

- This tool is essential for writers, students, and researchers who seek to compose well-structured essays enriched with relevant quotes.
- The workflow includes comprehensive steps for planning, quote compilation, and the creation of a coherent essay to assist in effective writing.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant Python
    participant Browser

    User->>ChatGPT: Provide Topic (!start)
    ChatGPT->>Python: Plan for Essay and Searches
    Python-->>ChatGPT: Planned Structure and Search Queries
    ChatGPT->>Browser: Initiate Quote Compilation
    Browser-->>Python: List of Relevant Quotes
    Python->>Python: Organize and Structure Quotes
    Python-->>ChatGPT: Structured Quotes
    ChatGPT->>Python: Orchestrate Coherent Essay from Quotes
    Python->>Python: Form Coherent Essay
    Python-->>ChatGPT: Coherent Essay
    ChatGPT->>User: Synthesize Final Coherent Essay
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/88a7369a-cd44-42a7-886b-5b6ff4e5caf6" width="60%">
</p>