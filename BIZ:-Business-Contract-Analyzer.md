## Business Contract Analyzer

**GPT Public Link**: [Access GPT Here](https://chat.openai.com/g/g-UGAw5ZABB-business-contract-analysis)

### Description

The Business Contract Analyzer is a sophisticated tool designed to provide a comprehensive analysis of legal contracts. Strategically leveraging RAG Search for in-depth content extraction and the Python tool for planning and data synthesis, it offers a granular review of contractual documents. This tool is especially beneficial for legal professionals and businesses who require a thorough understanding and interpretation of contract terms, conditions, and implications.

### Usage Instructions

To utilize the Business Contract Analyzer, users should upload the legal document they wish to analyze. The tool then proceeds on a multi-faceted analysis process, dissecting the contract's content to provide insights on key clauses, potential legal implications, and areas of concern or interest. The advanced start can be used to refine the analysis based on user preferences.

### User Commands

- `!start` - Initiates the analysis process based on the user-uploaded contract.
- `!advStart [specific interests]` - Launches an in-depth analysis focusing on areas specified by the user, such as particular clauses, legal risks, or obligations.
- `!demo` - Demonstrates the tool's capabilities using synthesized data for a better understanding of its functionality.

### Important Notes

- **ENSURE the uploaded document shows DOCUMENT, and NOT PDF**. This workflow requires RAG to operate correctly and currently only a small amount of PDFs actually work properly with RAG.
- If the workflow starts with a call to the python tool instead of a RAG search, thats how you know that PDF is unable to be vectorized or searched with RAG and this workflow will NOT work in that case. Doc and txt files work perfectly, you can use Adobe Acrobat to covert any pdf to a doc in about 3 seconds total.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant RAG as RAG Search
    participant PythonTool as Python Tool

    User->>ChatGPT: Uploads Contract Document
    ChatGPT->>RAG: Conducts Initial Full Document Analysis
    RAG-->>PythonTool: Extracts Key Contractual Elements
    PythonTool->>PythonTool: Develops a Strategy for Deep Analysis
    PythonTool-->>ChatGPT: Outlines Detailed Search Strategy
    loop Detailed Analysis Loop
        ChatGPT->>RAG: Executes Targeted Deep Searches Based on Strategy
        RAG-->>PythonTool: Provides In-depth Search Results
        PythonTool->>PythonTool: Synthesizes and Interprets Findings
    end
    PythonTool->>PythonTool: Compiles Comprehensive Analysis Report
    PythonTool-->>ChatGPT: Finalizes and Formats Report
    ChatGPT->>User: Presents Detailed Contract Analysis
```

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/611bbc2b-b5cc-4cf5-be02-10f89563b052" width="40%" height="100%">
</p>