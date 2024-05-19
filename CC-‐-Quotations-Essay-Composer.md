## Automated Quotations Essay Composer

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-mVoMlnjwB-automated-quotations-essay-composer)

### Description

The Automated Quotations Essay Composer is an advanced GPT application designed to create insightful essays augmented with relevant quotations. This tool is ideal for academic, professional, or personal use, where the integration of quotes can enhance the depth and authority of written content. Users provide a topic, and the tool expertly curates quotes, constructs an essay, and ensures proper citation and formatting.

The real perk of this GPT is what you can do with it after the essay composition, for creating high-value content. Gathering and creating a coherent essay composed solely of real-world recent quotes is by far a harder task compared to generating text for content. Using that essay as base for further transformations in your image, is a great way to get high-quality content for certain needs. 

### Usage Instructions

1. **Provide Essay Topic**: Start by giving the AI a specific topic or theme for your essay.
2. **Wait for Planning and Compilation**: The AI will plan the essay structure and search for relevant quotes using its integrated tools.
4. **Receive the Final Essay**: The AI will present a well-structured, markdown-formatted essay, complete with citations and a coherent narrative that ties the quotes together.

### User Commands

- `!start [topic]` - Command to initiate workflow based on user-provided topic/s
- `G` - Continue with the essay synthesis after the planning and quote compilation phase.
- `!feedback [suggestions]` - Execute refinement workflow to improve essay based on user feedback.
- `!restart [new topic]` - Begin the process anew with a different topic.

### Workflow

```mermaid
sequenceDiagram
	participant User
	participant ChatGPT
	participant Browser as Browser Tool
	participant Python as Python Tool
	
	User->>ChatGPT: Provide Topic
	ChatGPT->>Python: Plan for Essay and Searches
	ChatGPT->>Browser: Initiate Quote Compilation
	Browser-->>Python: List of Relevant Quotes (synthesize max 12 quotes total)
	Python->>Python: Organize and Structure Quotes and Dataframe
	Python-->>ChatGPT: Structured Quote Dataframe
	ChatGPT->>Python: Orchestrate Coherent Essay from Quotes
	Python->>Python: Form Coherent Essay
	Python-->>ChatGPT: Coherent Essay
	ChatGPT->>User: Synthesize Final Coherent Essay in Markdown
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/88a7369a-cd44-42a7-886b-5b6ff4e5caf6" width="60%">
</p>