# Business Contract Analysis

**Public GPT Link**: [Access GPT Here](https://chatgpt.com/g/g-UGAw5ZABB-business-contract-analysis)

### Description

This GPT serves as a Business Contract Analyzer, designed to manage and analyze legal contracts thoroughly. It leverages the capabilities of RAG Search for detailed content extraction and the Python tool for strategic planning and data synthesis. The tool ensures that legal professionals receive comprehensive and accurate contract analysis reports.

### Usage Instructions

Users start by uploading a legal contract. The tool processes this document through a series of steps, including initial content extraction, strategic deeper searches, and synthesis of findings into a comprehensive report. The entire process is managed within a dataframe to track changes and improvements iteratively.

### User Commands

- `!start`: Executes the workflow based on the user-uploaded document.
- `!advStart [specific interests]`: Initiates an in-depth analysis for user-defined interests.
- `!demo`: Demonstrates the complete workflow using synthesized data.
- `!help`: Provides guidance on how to use commands.

### 🌟 Important Notes

- This tool is essential for users who need thorough and detailed analysis of legal contracts, ensuring high-quality and well-structured reports.
- The workflow includes steps for initial document understanding, strategic deeper searches, and synthesis of findings to ensure comprehensive analysis.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant GPT
    participant RAG as RAG Search
    participant Python

    User->>GPT: Uploads Document (!start)
    GPT->>Python: Document Management
    Python-->>GPT: Return
    GPT->>RAG: Initial Document Search
    RAG-->>GPT: Initial High-level Document Understanding
    GPT->>Python: Create Strategy for Deeper Searches
    Python-->>GPT: Deeper Search Strategy
    loop Deep Analysis Loop
        GPT->>RAG: Execute Deeper Search (Analyze Contract, Key Clauses, Risk Assessment)
        RAG-->>Python: Search Results
        Python->>Python: Synthesize Results
    end
    Python-->>GPT: Compile Results and Generate Analysis Report
    GPT->>User: Present Report Save and Commands
```

### User Command Hotkeys

**Commands**:
- `!start`: Executes workflow based on user-uploaded document.
- `!advStart [specific interests]`: Initiates an in-depth analysis for user-defined interests.
- `!demo`: Demonstrates the complete workflow with synthesized data.
- `!help`: Explains commands and directs users to [Nerority's GitHub](https://github.com/nerority/Advanced-GPTs) for usage instructions, help, feedback, and other custom GPTs by Nerority.

### Workflow

```mermaid
sequenceDiagram
    participant User
    participant ChatGPT
    participant RAG as RAG Search
    participant Python as Python Tool

    User->>ChatGPT: Uploads Contract Document
    ChatGPT->>RAG: Conducts Initial Full Document Analysis
    RAG-->>Python: Extracts Key Contractual Elements
    Python->>Python: Develops a Strategy for Deep Analysis
    Python-->>ChatGPT: Outlines Detailed Search Strategy
    loop Detailed Analysis Loop
        ChatGPT->>RAG: Executes Targeted Deep Searches Based on Strategy
        RAG-->>Python: Provides In-depth Search Results
        Python->>Python: Synthesizes and Interprets Findings
    end
    Python->>Python: Compiles Comprehensive Analysis Report
    Python-->>ChatGPT: Finalizes and Formats Report
    ChatGPT->>User: Presents Detailed Contract Analysis
```

### Example Usage

<p align="center">
  <img src="https://github.com/nerority/Advanced-GPTs/assets/80237923/44b0537b-9cb0-4f3d-ae66-36abd9a7aa59" width="60%">
</p>