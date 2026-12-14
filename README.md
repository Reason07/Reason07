<div align="center">
  <img src="assets/intro.svg" width="440" alt="Reason07 · AI Agents &amp; Model Inference" />
  <p>I contribute to <strong>Google ADK</strong>, <strong>AgentScope</strong>, <strong>Fast-Agent</strong>, and <strong>Alibaba MNN</strong>.<br/>
  My work focuses on <strong>agent runtime reliability</strong> and <strong>numerical accuracy in model conversion</strong>.</p>
  <p>I use small, reproducible test cases to trace failures across workflow validation, asynchronous execution, and ONNX conversion.</p>
  <p><code>Reason07 · 噜噜</code> &nbsp;·&nbsp; <a href="#selected-contributions">Contributions</a> &nbsp;·&nbsp; <a href="#engineering-notes">Engineering notes</a> &nbsp;·&nbsp; <a href="#personal-projects">Projects</a></p>
</div>

## Selected contributions

| Project | Merged changes |
| --- | --- |
| **[Google ADK](https://github.com/google/adk-go)** | **Workflow validation.** Updated ADK Go’s schema comparison to preserve literal array order and treat property dependencies as unordered sets. [#2465](https://github.com/google/adk-go/pull/2465) · [#2731](https://github.com/google/adk-go/pull/2731) |
| **[AgentScope](https://github.com/agentscope-ai/agentscope)** | **Multimodal tool calls.** Updated the GLM formatter to emit images after consecutive tool results, keeping each group of responses intact. [#4543](https://github.com/agentscope-ai/agentscope/pull/4543) |
| **[Fast-Agent](https://github.com/evalstate/fast-agent)** | **Concurrency.** Enabled the parallel executor to propagate cancellation without waiting for an earlier blocked task. Preserved the caller’s context across worker threads. [#1105](https://github.com/evalstate/fast-agent/pull/1105) · [#1104](https://github.com/evalstate/fast-agent/pull/1104) |
| **[Alibaba MNN](https://github.com/alibaba/MNN)** | **ONNX compatibility.** Corrected the default `epsilon` for batch and instance normalization and fixed conversion of reduction operators with empty axes. [#5193](https://github.com/alibaba/MNN/pull/5193) · [#5192](https://github.com/alibaba/MNN/pull/5192) |

[**12 merged pull requests across 5 upstream repositories**](https://github.com/search?q=author%3AReason07+is%3Apr+is%3Amerged+is%3Apublic+-user%3AReason07&type=pullrequests) · [166 public submissions across 43 repositories](https://github.com/search?q=author%3AReason07+is%3Apr+is%3Apublic+-user%3AReason07&type=pullrequests) · December 14, 2026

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

## Engineering notes

### Schema equivalence in Google ADK

A workflow validator can accept incompatible steps or reject valid ones if it applies the same ordering rule to every JSON array. I addressed both cases in ADK Go.

- **Literal values.** Sorting an array inside `const` can make two distinct values appear identical. The comparison now preserves the original sequence. [Issue #2464](https://github.com/google/adk-go/issues/2464) → [#2465](https://github.com/google/adk-go/pull/2465)
- **Property dependencies.** Reordering the fields in a `dependentRequired` list leaves the validation rule unchanged. ADK now recognizes those schemas as equivalent. [Issue #2728](https://github.com/google/adk-go/issues/2728) → [#2731](https://github.com/google/adk-go/pull/2731)

### Numerical validation in Alibaba MNN

I compared two converter builds against a NumPy reference using six ONNX models and a fixed CPU runtime. Correcting the default `epsilon` resolved both failures on low-variance inputs. All four models with explicit values passed on both builds. [Test design and results](notes/mnn-normalization.md)

## Personal projects

- **[SmartSlide](https://github.com/Reason07/SmartSlide)** generates editable PowerPoint presentations from source documents or topic prompts using multiple model providers.
- **[Finance Academy Agent](https://github.com/Reason07/finance-academy-agent)** combines literature search, empirical analysis, and quantitative finance research in one workspace.
- **[衡鉴智考 · Hengjian AI Exam](https://github.com/Reason07/hengjian-ai-exam)** supports question bank management, exam assembly, grading, and student feedback.

<details>
<summary><strong>Additional pull requests</strong> · MNN · LMDeploy · Qwen-Agent</summary>

- **Alibaba MNN** · Correct average pooling at padded edges on [CPU #5275](https://github.com/alibaba/MNN/pull/5275) and [OpenCL #5278](https://github.com/alibaba/MNN/pull/5278).
- **LMDeploy** · Refresh CUDA graphs after model weights change via IPC. [#5255](https://github.com/InternLM/lmdeploy/pull/5255)
- **Qwen-Agent** · Include the dependencies needed to read Excel files in the RAG pipeline. [#1126](https://github.com/QwenLM/Qwen-Agent/pull/1126)

</details>
