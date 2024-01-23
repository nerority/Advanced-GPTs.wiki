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

**Initial Commands**

> **THESE COMMANDS START NEW INFINITE PROGRESSIONS, PICK ONE AND START**

- `!start [description of base image, aspect to progress]` - Easy start for new progression
- `!advStart [base image description, dimension, direction, starting point, rate]` - Initiates the refined progression.
- `!demo` - Demonstrates the tool using an example progression.
- `!commands` - Displays a detailed command menu for user guidance.

**Follow-up Commands**

> **THESE COMMANDS ARE USED TO FINE-TUNE THE ACTIVE PROGRESSION. USE/STACK AS DESIRED OR SIMPLY HIT N AND SIT BACK.**

- `!addDimension [dimension, direction, starting point, progression rate]`: Adds a new dimension to the progression.
- `!removeDimension [dimension]`: Removes an existing dimension.
- `!invertDirection [dimension]`: Inverts the progression direction in a specified dimension.
- `!adjustRate [dimension, new rate]`: Modifies the progression rate.
- `!updateBase [new base context]`: Updates the base image for subsequent progressions.
- `N`: Proceeds to the next set of five progressions.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant DallE as DALL-E

    User->>ChatGPT: Inputs Commands
    ChatGPT->>DallE: Initial Image Generation
    DallE-->>ChatGPT: Initial Image
    loop Progressive Visualization Loops
        ChatGPT->>DallE: Progress Image in Specified Dimensions
        DallE-->>ChatGPT: Progressed Image
    end
    ChatGPT-->>ChatGPT: Compile Progression Status
    ChatGPT->>User: Displays Current Progression Status Menu
    ChatGPT->>User: Presents User Command Menu
    User->>ChatGPT: Inputs Next Commands
    Note over ChatGPT: Resource Management and Continuation Setup
```

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/c4502ac9-e05f-48af-b724-050d7fbdac8c" alt="First" width="30%" height="3000">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/0a8c0673-8018-497c-8c58-e35402c39c95" alt="Second" width="30%" height="3000">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/fcca86b4-183f-408d-85cf-830290422196" alt="Second" width="30%" height="3000">
</p>