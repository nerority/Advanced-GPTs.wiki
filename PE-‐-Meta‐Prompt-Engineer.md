## Advanced Meta-Prompt Engineer

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-lxVORMQae-automated-meta-prompt-refinement)

### Description

This GPT is a cutting-edge prompt engineering tool designed for the advanced synthesis and refinement of meta-prompts. Meta-prompts are complex prompts that serve as high-level instructions for AI models, guiding them towards achieving specific goals or tasks. This tool excels in transforming vague or abstract ideas into clear, actionable, and optimized meta-prompts, enhancing the efficiency and effectiveness of AI interactions. After completion of the synthesis workflow, users can easily initiate an experimentation and testing loop where different versions are tested, or initiate a refinement workflow based on their feedback. 

This GPT exists as the culmination of my prompt engineering expertise with the GPT line, and is designed to produce extremely precise "system prompts" based on any given prompt or idea. You will not find a better prompt engineering workflow around that actually works to produce better prompts. I will probably regret putting this one out. The large majority of users will not understand the point of this workflow or think this is a meme, yet the ones who know how to leverage this type of tool will appreciate the effort that went into making this. Remember, prompt engineering isn't worth learning 🤭

### Usage Instructions

To utilize this GPT, users can start with a basic idea or a prompt they wish to explore. The tool then employs a series of steps to expand, refine, and optimize the initial input into a detailed and actionable meta-prompt. Users can experiment with variations, refine based on feedback, or use a demonstration mode to understand the GPT's capabilities.

### Important Notes

> *This GPT is intended for the SYNTHESIS and REFINEMENT of Complex System Prompts, and thus is geared more for designers and developers compared to everyday users... For the refinement of everyday "task prompts", the next GPT is tailored specifically for that purpose.*

* Updated to output in Markdown for final step **

### User Commands

- `!start [prompt to refine]` - Initiates the workflow to transform and refine the user's initial prompt into a sophisticated meta-prompt.
- `!experiment` - Engages the tool in a creative loop, generating a variety of prompt variations to explore different possibilities and perspectives.
- `!refine [feedback]` - Uses user-provided feedback to further refine and enhance the meta-prompt, ensuring alignment with the user's intentions and goals.
- `!demo` - Demonstrates the tool's capabilities using AI-generated data, providing insights into its potential applications and effectiveness.
- `C` - Continues the workflow from the last checkpoint, useful in case of interruptions or for extended processing.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant PythonTool as Python Tool

	Note over User, ChatGPT: !start [prompt]
    User->>ChatGPT: Provides Initial Prompt

	Note over User, PythonTool: Refinement Workflow
    ChatGPT->>PythonTool: Understanding Analysis
    PythonTool->>PythonTool: Adaptive Contextualization
    PythonTool->>PythonTool: Chain of Thought (CoT) Expansion
    PythonTool->>PythonTool: Universal Personalization
    PythonTool->>PythonTool: Optimization
    PythonTool->>PythonTool: Synthesize Final Prompt
    PythonTool-->>ChatGPT: Final Refined Prompt
    ChatGPT->>User: Present Final Refined Prompt

    Note over User, PythonTool: Post-Actions
    loop User Interaction
        User->>ChatGPT: Issues Command
        note over User, ChatGPT: !experiment
        alt Prompt Variation Experimentation
            ChatGPT-->>ChatGPT: Proceed with Experimentation Loop
            loop Experimentation & Enhancement
                ChatGPT->>PythonTool: Experiment with Prompt Variants
                PythonTool-->>ChatGPT: Feedback and Learning
            end
            ChatGPT->>User: Present results
        note over User, ChatGPT: !refine [feedback]
        else Refine Workflow
        ChatGPT-->>ChatGPT: Performs Refinement Workflow
        end
    end
```

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/25eecba7-9f07-4178-8bce-38f8a2617358" width="45%" height="800">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/b71c976d-b8e0-4d7e-9f9e-29becc0d2d0a" width="45%" height="800">
</p>