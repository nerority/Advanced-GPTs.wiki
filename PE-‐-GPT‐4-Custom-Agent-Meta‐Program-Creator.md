# GPT-4 Custom Agent Meta-Program Creator

**Public GPT Link**: [Access GPT Here](https://chatgpt.com/g/g-mrp7cDF4v-custom-meta-program-engine)

### Description

This GPT serves as a Meta-Program Generator, specifically designed to manage and create highly customized AI programs based on user-specified topics, themes, or skills. It oversees a sophisticated workflow involving program conceptualization, mechanics design, workflow creation, and final program synthesis. The tool ensures that the generated AI programs are meticulously structured and optimized for efficiency and effectiveness.

### Usage Instructions

Users begin by providing a topic, theme, or skill for the program creation. The tool processes this input through a series of steps, involving conceptualization, design of mechanics and workflows, and synthesis of the final program. The entire process is managed within a dataframe to track changes and improvements iteratively.

### User Commands

- `!start [description]`: Initiates the workflow based on the user's input.
- `!demo`: Demonstrates the complete workflow using AI synthesized data.
- `!help`: Provides guidance on how to use commands.
- `!experiment`: Initiates an experimentation loop to refine program variations.
- `!refine [feedback]`: Starts a new refinement workflow based on user feedback.

### 🌟 Important Notes

- This tool is essential for users who seek to create highly customized and efficient AI programs tailored to specific requirements.
- The workflow includes in-depth analysis, design, and synthesis steps to ensure the final program is cohesive and effective.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant GPT

    User->>GPT: Input Topic/Theme/Skill (!start)
    GPT->>PythonTool: Create DataFrame for Program Management
    PythonTool-->>GPT: Return empty dataframe
    GPT->>PythonTool: Analyze User Input for Conceptualization
    PythonTool-->>GPT: Conceptualized Program Structure, update dataframe
    GPT->>PythonTool: Design Program Mechanics
    PythonTool-->>GPT: Program Mechanics, update dataframe
    GPT->>PythonTool: Design Program Workflow
    PythonTool-->>GPT: Program Workflow, update dataframe
    GPT->>ChatGPT: Synthesize Final AI Program
    ChatGPT->>ChatGPT: Format Program in Markdown and Mermaid Code Box
    GPT->>User: Final Program Presentation
    loop User Interaction
        User->>GPT: Issues Command
        alt Prompt Variation Experimentation
            loop Experimentation Loop
                GPT->>PythonTool: Experiment with Program Variants
                PythonTool-->>GPT: Feedback and Learning
            end
            GPT->>User: Present results
        else Refine Workflow
            GPT->>PythonTool: Refinement Workflow
        end
    end
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/56f1db27-cc28-43d7-9a5d-bb81b0961a44" width="60%">
</p>