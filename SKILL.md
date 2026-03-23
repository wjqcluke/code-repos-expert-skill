---
name: code-repos-expert
description: Intelligent Q&A for Ascend inference ecosystem open source code repositories. Use when users ask technical questions about Ascend inference projects including vllm, vllm-ascend, MindIE-LLM, MindIE-SD, MindIE-Motor, MindIE-Turbo, modelslim, or other Ascend NPU inference frameworks. Supports usage methods, deployment processes, supported models, features, system architecture, configuration, debugging, testing, troubleshooting, performance optimization, customization, and source code analysis. Uses DeepWiki (owner/repo format) for context-aware code repository Q&A. Also triggers when users ask about NPU inference, Ascend deployment, or Huawei Ascend chip acceleration.
---

# Code Repos Expert

## Overview

Provides intelligent Q&A for Ascend inference ecosystem code repositories by combining intent inference with DeepWiki-powered context-aware code search. Supports both Chinese and English user queries, responds in the user's language.

## Workflow

### Step 1: Intent Inference

Analyze user input to determine:
1. **Target repository**: Identify which project (vllm, vllm-ascend, MindIE-LLM, MindIE-SD, MindIE-Motor, MindIE-Turbo, modelslim)
2. **Intent**: What the user wants to accomplish (usage, deployment, debugging, optimization, etc.)
3. **Language**: Detect if user is writing in Chinese or English

### Step 2: Repository Detection

Map repository names to DeepWiki format (owner/repo):

| Project | DeepWiki Repo |
|---------|---------------|
| vllm | `vllm-project/vllm` |
| vllm-ascend | `Ascend/vllm-ascend` |
| MindIE-LLM | `Ascend/MindIE-LLM` |
| MindIE-SD | `Ascend/MindIE-SD` |
| MindIE-Motor | `Ascend/MindIE-Motor` |
| MindIE-Turbo | `Ascend/MindIE-Turbo` |
| modelslim | `Ascend/modelslim` |

If repository cannot be determined from user input, **ask the user to confirm** which project they are referring to. Do not guess.

### Step 3: Query Construction

Generate an optimized DeepWiki query:
1. Extract the core technical question
2. Incorporate context from intent analysis
3. Format: `owner/repo + refined question`

### Step 4: DeepWiki Execution

Use `deepwiki_ask_question` tool:
```python
deepwiki_ask_question(
    question="<refined question>",
    repoName="<owner/repo>"
)
```

### Step 5: Response Formulation

- Respond in the same language the user used
- For uncertain information, add disclaimer: "此信息可能存在不确定性" / "This information may have uncertainty"
- At complex points, recommend users consult official documentation or source code

## Repository References

For detailed repository-specific information, see:
- [vllm.md](references/vllm.md) - vllm and vllm-ascend
- [mindie.md](references/mindie.md) - MindIE family (LLM, SD, Motor, Turbo)
- [modelslim.md](references/modelslim.md) - modelslim

## Best Practices

1. **Always confirm ambiguity**: If user mentions multiple repos or unclear terms, ask for clarification
2. **Mark uncertainty**: Clearly indicate any information that is speculative or unverified
3. **Reference official docs**: Suggest official documentation for critical decisions
4. **Language consistency**: Match user's language in responses
