## Automated Career Profile Builder, Resume Optimizer, and Target Position Tailoring

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-GXHtNv7ez-automated-career-profile-analyst-and-resume-tailor)

### Description

In today's highly competitive job market, standing out is more crucial than ever. This GPT, a masterpiece of my creation, tackles this challenge head-on. It's an advanced AI-driven tool that automates the intricate process of building a detailed career profile, optimizing resumes, and tailoring them for specific job roles. Leveraging the latest in AI, it analyzes market trends and job requirements, ensuring that your resume not only shines but also aligns perfectly with current market demands.

I know full well how frustrating applying for jobs can be for the average person in the current day. With the level of expected tailoring and ATS systems to deal with, it can be a full-time job and more on its own. This was intended from the start to shake things up once and for all.

Make me proud 😎

### Usage Instructions

This tool is a godsend for job seekers and professionals looking to give their careers a boost. Simply provide your career-related documents, and watch as the AI transforms them into a polished, market-aligned profile and a tailored resume. It's particularly adept at distilling complex career histories into compelling narratives that resonate with recruiters.

After the first phase is complete, you should enter `C` and allow the workflow to finish the 2nd phase. After the final resume is saved, you can use the next steps for automated quality tailoring for any position. Simply feed the description in and the comprehensive context is pre-framed for high-quality tailoring.

### User Commands

- `!start` - Initiates the advanced workflow using your uploaded career documents.
- `!demo` - Demonstrates the tool's capabilities using synthesized data.
- `C` - Resumes the workflow from the last saved checkpoint, a handy feature considering the depth of analysis involved.
- `G` - Generates the refined resume with elegant markdown formatting.
- `!tailor [job description]` - Performs tailored resume optimization based on a job description you provide. Feed the tool a job description, and it will craft a resume that speaks directly to that role's needs.

### Important Notes

- **ENSURE the uploaded document shows DOCUMENT, and NOT PDF**. This workflow requires RAG to operate correctly and currently only a small amount of PDFs actually work properly with RAG.
- If the workflow starts with a call to the python tool instead of a RAG search, thats how you know that PDF is unable to be vectorized or searched with RAG and this workflow will NOT work in that case. Doc and txt files work perfectly, you can use Adobe Acrobat to covert any pdf to a doc in about 3 seconds total.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant PythonTool as Python Tool
    participant RAG as RAG Search
    participant Browser as Browser Tool

    User->>ChatGPT: Uploads Career Documents
    ChatGPT->>RAG: Initial Comprehensive Profile Analysis
    RAG-->>PythonTool: Extracted Career Information
    PythonTool->>PythonTool: Profile Knowledge Distillation
    PythonTool-->>ChatGPT: High-Level Profile
    ChatGPT->>RAG: Detailed Experience Analysis
    RAG-->>PythonTool: Search Results
    PythonTool->>PythonTool: Detailed Experience Mapping
    PythonTool-->>ChatGPT: Updated Profile
    ChatGPT->>RAG: Comprehensive Skills Analysis
    RAG-->>PythonTool: Search Results
    PythonTool->>PythonTool: Detailed Skill Mapping
    PythonTool->>PythonTool: Final Profile Synthesis, Save File
    PythonTool-->>ChatGPT: Save Link
    ChatGPT->>User: Present Link and Commands
    note over User, ChatGPT: Pause for User Review

    User->>ChatGPT: Resumes with 'C'
    ChatGPT->>Browser: Job Market Research
    Browser-->>PythonTool: Job Listings and Requirements
    PythonTool->>PythonTool: Market Trend Synthesis
    PythonTool-->>ChatGPT: Tailoring Strategy
    ChatGPT->>PythonTool: Resume Crafting
    PythonTool->>PythonTool: Save and Format Resume
    PythonTool-->>ChatGPT: Save File
    ChatGPT->>User: Presents Optimized Resume

    note over User, ChatGPT: Resume Tailoring
    note over User, ChatGPT: Use this step as a Repeatable Input
    User->>ChatGPT: Start Tailoring with "!tailor [job desc]"
```

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/af8554ef-091f-41e3-9abc-2a1659c37efb" width="45%" height="600">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/cb06ee1e-7b9c-4caf-899a-99700ffbb96e" width="45%" height="600">
</p>