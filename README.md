<div align="center">
  <img src="assets/intro.svg" width="440" alt="Hi, I'm Reason07. AI Agents &amp; Inference" />
  <p>Contributor to <strong>Google ADK</strong>, <strong>AgentScope</strong>, <strong>Fast-Agent</strong>, and <strong>Alibaba MNN</strong>.<br/>
  I work on how agents handle tool results, how workflows compare data, and how models behave after conversion.</p>
  <p>I’m especially interested in <strong>inference reliability</strong>. When a converted model gives a different answer, how small a test case can explain why?</p>
  <p><code>Reason07 · 噜噜</code> &nbsp;·&nbsp; <a href="#tools-i-build">Projects</a> &nbsp;·&nbsp; <a href="https://github.com/search?q=author%3AReason07+is%3Apr+is%3Amerged+is%3Apublic+-user%3AReason07&amp;type=pullrequests">Merged PRs</a></p>
</div>

## Three areas of open source work

| Project and role | What changed upstream |
| --- | --- |
| **[Google ADK](https://github.com/google/adk-go)** · Contributor | **Workflow validation.** I fixed two ways ADK Go compared arrays. It now preserves the order of literal values and ignores the order of property dependencies. [PR #2465](https://github.com/google/adk-go/pull/2465) · [PR #2731](https://github.com/google/adk-go/pull/2731) |
| **[AgentScope](https://github.com/agentscope-ai/agentscope)** and **[Fast-Agent](https://github.com/evalstate/fast-agent)** · Contributor | **Agent execution.** I kept GLM tool replies together when one contains an image. In Fast-Agent, I made cancellation reach the caller even when an earlier task is blocked. [PR #4543](https://github.com/agentscope-ai/agentscope/pull/4543) · [PR #1105](https://github.com/evalstate/fast-agent/pull/1105) |
| **[Alibaba MNN](https://github.com/alibaba/MNN)** · Contributor | **Model conversion.** I corrected the default `epsilon` for two ONNX normalization operators so nearly constant inputs no longer produce exaggerated outputs. [PR #5193](https://github.com/alibaba/MNN/pull/5193) · [Test results](notes/mnn-normalization.md) |

As of December 14, 2026, **12 of my PRs have merged across 5 upstream repositories**. [View all 166 public PRs across 43 repositories](https://github.com/search?q=author%3AReason07+is%3Apr+is%3Apublic+-user%3AReason07&type=pullrequests).

## From issue to fix

In Google ADK, should `["a", "b"]` and `["b", "a"]` count as the same value? It depends on what the array represents.

- **An exact value.** If a workflow requires a specific sequence, sorting it can let incompatible steps connect. [Issue #2464](https://github.com/google/adk-go/issues/2464) → [PR #2465](https://github.com/google/adk-go/pull/2465)
- **A list of required properties.** If both fields must be present, their order makes no difference. I reported the mismatch and updated the comparison. [Issue #2728](https://github.com/google/adk-go/issues/2728) → [PR #2731](https://github.com/google/adk-go/pull/2731)

<details>
<summary><strong>View all 12 merged PRs</strong> · Google ADK 3 · AgentScope 3 · Fast-Agent 3 · MNN 3</summary>

**Google ADK**

- [PR #2731](https://github.com/google/adk-go/pull/2731) · Compare property dependencies as sets
- [PR #2465](https://github.com/google/adk-go/pull/2465) · Preserve array order in workflow schema literals
- [PR #1402](https://github.com/google/adk-js/pull/1402) · Refresh cached model lookups after registry changes in ADK JS

**AgentScope**

- [PR #4565](https://github.com/agentscope-ai/agentscope/pull/4565) · Tighten read-only checks for find and pager commands
- [PR #4543](https://github.com/agentscope-ai/agentscope/pull/4543) · Keep consecutive GLM tool responses together
- [PR #4422](https://github.com/agentscope-ai/agentscope/pull/4422) · Handle malformed tool arguments when JSON repair fails

**Fast-Agent**

- [PR #1138](https://github.com/evalstate/fast-agent/pull/1138) · Forward MCP errors from event streams
- [PR #1105](https://github.com/evalstate/fast-agent/pull/1105) · Propagate cancellation promptly across parallel tasks
- [PR #1104](https://github.com/evalstate/fast-agent/pull/1104) · Carry caller context into worker threads

**Alibaba MNN**

- [PR #5194](https://github.com/alibaba/MNN/pull/5194) · Default missing ConstantOfShape values to zero
- [PR #5193](https://github.com/alibaba/MNN/pull/5193) · Use the ONNX default for normalization epsilon
- [PR #5192](https://github.com/alibaba/MNN/pull/5192) · Handle empty reduction axes in ONNX models

</details>

## Inference reliability

A nearly constant input helped me isolate a conversion bug in MNN. I ran **six ONNX models** against two converter builds. The two failing cases shared one detail. Neither model supplied `epsilon`. [See the before-and-after results](notes/mnn-normalization.md).

## Tools I build

- **[SmartSlide](https://github.com/Reason07/SmartSlide)** · Turn a topic or document into an editable PowerPoint deck.
- **[Finance Academy Agent](https://github.com/Reason07/finance-academy-agent)** · Search literature, run empirical analyses, and explore quantitative finance in one workspace.
- **[衡鉴智考 · Hengjian AI Exam](https://github.com/Reason07/hengjian-ai-exam)** · Manage question banks, assemble exams, grade answers, and give students feedback.

<details>
<summary><strong>More recent submissions</strong> · MNN · LMDeploy · Qwen-Agent</summary>

- **Alibaba MNN** · Correct average pooling at padded edges on [CPU #5275](https://github.com/alibaba/MNN/pull/5275) and [OpenCL #5278](https://github.com/alibaba/MNN/pull/5278).
- **LMDeploy** · Refresh CUDA graphs after model weights change via IPC. [#5255](https://github.com/InternLM/lmdeploy/pull/5255)
- **Qwen-Agent** · Include the dependencies needed to read Excel files in the RAG pipeline. [#1126](https://github.com/QwenLM/Qwen-Agent/pull/1126)

</details>
