![Reason07 · 噜噜 — AI agents and model inference](assets/profile.svg)

I work on **agent runtimes and model inference**. I like bugs that hide in ordinary inputs, like two tool replies arriving back to back or an image with almost no contrast.

I also build AI tools for research, presentations, and education.

[**12 merged PRs**](https://github.com/search?q=author%3AReason07+is%3Apr+is%3Amerged+is%3Apublic+-user%3AReason07&type=pullrequests) &nbsp;·&nbsp; [**166 public PRs across 43 upstream repositories**](https://github.com/search?q=author%3AReason07+is%3Apr+is%3Apublic+-user%3AReason07&type=pullrequests) &nbsp;·&nbsp; <sub>14 Dec 2026</sub>

## Selected merged fixes

| Project | What I fixed |
| :--- | :--- |
| **AgentScope** | Kept consecutive GLM tool replies together when the first reply includes an image. [#4543](https://github.com/agentscope-ai/agentscope/pull/4543) |
| **Fast-Agent** | Made cancellation reach the caller even when an earlier parallel task is blocked. [#1105](https://github.com/evalstate/fast-agent/pull/1105) |
| **Google ADK** | Fixed stale model lookups after re-registration in [JavaScript #1402](https://github.com/google/adk-js/pull/1402) and preserved array order in workflow schema literals in [Go #2465](https://github.com/google/adk-go/pull/2465). |
| **Alibaba MNN** | Restored the ONNX default for two normalization operators when the model omits `epsilon`. [#5193](https://github.com/alibaba/MNN/pull/5193) |

<details>
<summary><strong>Inside MNN #5193</strong> · How I tested a one-number fix</summary>

The converter used `1e-10` where ONNX specifies `1e-5`. On nearly constant inputs, that difference can amplify tiny variations.

I ran **six ONNX models** through both converter builds using the same CPU runtime and checked the outputs against NumPy. Both cases with an omitted `epsilon` went from failing to passing. All four cases with explicit values passed on both builds. [Test results](https://github.com/alibaba/MNN/pull/5193)

</details>

## Recent submissions

- **Alibaba MNN** · Correct average pooling at padded edges on [CPU #5275](https://github.com/alibaba/MNN/pull/5275) and [OpenCL #5278](https://github.com/alibaba/MNN/pull/5278).
- **LMDeploy** · Refresh CUDA graphs after model weights change via IPC. [#5255](https://github.com/InternLM/lmdeploy/pull/5255)
- **Qwen-Agent** · Include the dependencies needed to read Excel files in the RAG pipeline. [#1126](https://github.com/QwenLM/Qwen-Agent/pull/1126)

## Personal projects

**[SmartSlide](https://github.com/Reason07/SmartSlide)** · Turn a topic or document into an editable PowerPoint deck.

**[Finance Academy Agent](https://github.com/Reason07/finance-academy-agent)** · Search literature, run empirical analyses, and explore quantitative finance in one workspace.

**[衡鉴智考 · Hengjian AI Exam](https://github.com/Reason07/hengjian-ai-exam)** · Manage question banks, assemble exams, grade answers, and give students feedback.
