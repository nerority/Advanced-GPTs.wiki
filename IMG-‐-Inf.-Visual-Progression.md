## Automated Infinite Visual Progression with Fine-Grain Control

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-2mCqBoLHD-infinite-chain-of-visualization-progression)

### Description

This GPT is an exciting innovation in the world of AI-driven visual creativity. Originally born as a slight meme, it has evolved into a robust tool that allows users to embark on an endless journey of visual progression. This GPT facilitates the generation of a series of images, each evolving based on user-defined parameters, such as the aspect to progress, direction, and progression rate.

### Usage Instructions

Utilize this GPT to explore the realms of endless visual possibilities. Start by defining the base image and the desired progression parameters. The GPT will generate a series of images, each iterating on the previous one according to your specifications. This tool is perfect for artists, redditors, designers, or anyone looking to explore a dynamic visual narrative.

### User Commands

**Input Explanations**

- **Base Image Description**: This should be a description of whatever aspects of the image you want to remain static. (E.g. normal image descriptions here)
- **Dimension**: The aspect of the image that you want to progress over time. (E.g. Size, Gradually Taking over the World, Woman holding an increasing amount of bags, etc.)
- **Direction**: The direction of the progression. (E.g. increasing, decreasing, etc. You can be creative here or keep it simple.)
- **Starting Point**: This allows you to control the exact starting point of the progression. (E.g. If your base description is a man, your dimension is strength increasing, for the starting point you could set something like weak, or even strong to begin from that point)
- **Rate**: This allows you to control the speed of the progression. (E.g. Slow, medium, fast, etc. Can be creative.)

## User Commands

> **THESE COMMANDS START NEW INFINITE PROGRESSIONS, PICK ONE AND START**

**Input**

- `!start [description of base image, dimension to progress]` - Start the progression by adding your details with this command
- `!advStart [description of base image, dimension to progress, direction, starting point, rate]` - Enter this command with any degree of detail filled out to begin a more controlled progression
- `!demo` - Executes the workflow for AI synthesized data to demonstrate and test the workflow (random progression)
- `!help` - Explain commands, directing users to https://discord.gg/jBKjsqA6pb for usage instructions, help, feedback, and other custom GPTs by Nerority

**Control**

- `!addDimension [dimension, direction, starting point, progression rate]`
- `!removeDimension [dimension]`
- `!invertDirection [dimension]`
- `!adjustRate [dimension, new progression rate]`
- `!updateBase [context]`
- `N` - Proceed with the next set of 5 progressions.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant Python
    participant DALL-E

    User->>ChatGPT: Inputs Commands (e.g., !start)
    ChatGPT->>DALL-E: Initial Image Generation
    DALL-E-->>ChatGPT: Initial Image
    ChatGPT->>Python: Create dataframe for image progression
    Python->>ChatGPT: Return empty dataframe
    loop Progressive Visualization Loops
        ChatGPT->>DALL-E: Progress image in specified dimensions
        DALL-E-->>ChatGPT: Progressed image
        ChatGPT->>Python: Update dataframe with progressed image
        Python->>ChatGPT: Return updated dataframe
    end
    ChatGPT-->>ChatGPT: Compile progression status
    ChatGPT->>User: Displays current progression status menu
    ChatGPT->>User: Presents user command menu
    User->>ChatGPT: Inputs next commands
    Note over ChatGPT: Resource management and continuation setup
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/b04fe5d8-f0b1-4d9c-8214-205b7ed776df" alt="First" width="60%">
</p>