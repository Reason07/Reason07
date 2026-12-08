<div align="center">
  <h1>Hi, I’m Reason07 · 噜噜</h1>
  <img src="assets/open-source-intro.gif" width="440" height="44" alt="Open-source AI contributor" />
  <p>I build AI tools for research, presentations, and education.<br />
  In open source, I work on what happens when an agent task is interrupted,<br />
  a model registration changes, or an input hits an edge case.</p>
  <p><a href="https://github.com/search?q=author%3AReason07+is%3Apr+is%3Amerged+is%3Apublic+-user%3AReason07&amp;type=pullrequests">Merged PRs</a> &nbsp;·&nbsp; <a href="https://github.com/search?q=author%3AReason07+is%3Apr+is%3Apublic+-user%3AReason07&amp;type=pullrequests">All contributions</a> &nbsp;·&nbsp; <a href="#personal-projects">Personal projects</a></p>
</div>

## Selected merged contributions

| Project | What changed upstream |
| --- | --- |
| **Fast-Agent** · Agent runtime | Parallel execution now propagates a child’s cancellation without waiting for an earlier blocked task. Synchronous work also carries the caller’s context across worker threads. [#1105](https://github.com/evalstate/fast-agent/pull/1105) · [#1104](https://github.com/evalstate/fast-agent/pull/1104) |
| **Google ADK** · Model and workflow tooling | ADK JS refreshes model lookups after registry updates. ADK Go preserves array order inside workflow schema literals. [ADK JS #1402](https://github.com/google/adk-js/pull/1402) · [ADK Go #2465](https://github.com/google/adk-go/pull/2465) |
| **Alibaba MNN** · Inference compatibility | The converter uses the ONNX default `epsilon` when normalization operators omit it, correcting results for low-variance inputs. [#5193](https://github.com/alibaba/MNN/pull/5193) |

As of December 4, 2026, I’ve opened **152 public PRs across 41 upstream repositories**, and **10 have merged**. [Browse the contribution record](https://github.com/search?q=author%3AReason07+is%3Apr+is%3Apublic+-user%3AReason07&type=pullrequests).

## Personal projects

- **SmartSlide** turns a topic or source document into an editable PowerPoint deck using multiple model providers. [Repository](https://github.com/Reason07/SmartSlide)
- **Finance Academy Agent** brings literature search, empirical analysis, and quantitative research into an AI-assisted workspace. [Repository](https://github.com/Reason07/finance-academy-agent)
- **Hengjian AI Exam · 衡鉴智考** connects question bank management, exam assembly, grading, and learning feedback. [Repository](https://github.com/Reason07/hengjian-ai-exam)

<details>
<summary><strong>More upstream work</strong></summary>

**Other merged fixes**

- **Fast-Agent** forwards MCP event-stream errors to the caller. [#1138](https://github.com/evalstate/fast-agent/pull/1138)
- **AgentScope** handles malformed tool-call arguments in the formatter. [#4422](https://github.com/agentscope-ai/agentscope/pull/4422)

**Recent submissions**

- **Qwen-Agent** preserves video attachments when attaching files from dialogue history. [#1124](https://github.com/QwenLM/Qwen-Agent/pull/1124)
- **GLM-OCR** preserves both dimensions of thin images while enforcing the resize budget. [#266](https://github.com/zai-org/GLM-OCR/pull/266)
- **MiMo-Code** passes filenames containing `$` literally to external formatters. [#2897](https://github.com/XiaomiMiMo/MiMo-Code/pull/2897)

</details>
