## Automated Knowledge Distillation

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-HwiNmcMGm-automated-knowledge-distillation)

### Description

This GPT represents a significant leap in efficiently handling complex, information-dense documents. Designed for those who need to quickly grasp the essence of lengthy materials, it serves as a powerful assistant in distilling key knowledge from extensive texts. Whether you're navigating academic research, sifting through business reports, or delving into technical papers, this tool condenses volumes of information into clear, concise summaries, saving valuable time and effort.

### Usage Instructions

**Required Input**: User-Uploaded Document

To harness the full potential of this GPT, simply upload the document you need to analyze. The tool then engages in a sophisticated process to extract the most pertinent information, synthesizing it into an easily digestible summary. This functionality is particularly useful for those who need to assimilate large amounts of data rapidly, whether for study, professional analysis, or personal interest.

### User Commands

- `!start`: Initiates the analysis process using the user-uploaded document.
- `!refine [keywords]`: Focuses the distillation process on specific topics or key terms provided by the user.

### Important Notes

- **ENSURE the uploaded document shows DOCUMENT, and NOT PDF**. This workflow requires RAG to operate correctly and currently only a small amount of PDFs actually work properly with RAG.
- If the workflow starts with a call to the python tool instead of a RAG search, thats how you know that PDF is unable to be vectorized or searched with RAG and this workflow will NOT work in that case. Doc and txt files work perfectly, you can use Adobe Acrobat to covert any pdf to a doc in about 3 seconds total.
- This workflow just barely finishes around the same time of the response hard timeout currently. Sometimes it will reach that hard timeout. When this happens, simply refresh the window, and use !continue to finish up the workflow and continue. See the below images for example.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant RAG as RAG Search
    participant PythonTool as Python Tool

    User->>ChatGPT: Uploads Document
    ChatGPT->>RAG: Conducts Initial Document Search
    RAG-->>PythonTool: Transfers Document Understanding
    PythonTool->>PythonTool: Engages in Strategic Planning
    PythonTool-->>ChatGPT: Outlines Document Analysis Strategy
    loop RAG Search Loop for Key Concepts
        ChatGPT->>RAG: Performs Focused Searches
        RAG-->>PythonTool: Delivers Search Results
        PythonTool->>PythonTool: Synthesizes Key Information
    end
    PythonTool->>PythonTool: Compiles a Comprehensive Knowledge Summary
    PythonTool-->>ChatGPT: Presents the Synthesized Summary
    ChatGPT->>User: Displays Knowledge Summary
```

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/9dc5eb38-f8a4-434e-865c-88f938b8a352" width="40%" height="1500">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/c2b75637-4058-4b6d-929a-0833c1c31cb3" width="40%" height="1500">
</p>