# AI engineering portfolio and target roles

These 11 project ideas connect engineering roles to concrete demos. Some extend existing prototypes. The scanner is a proposed build.

[Back to my profile](README.md) · [Jump to the 11 projects](#project-index) · [Four-week plan](#four-week-build-plan)

## TokenGuard AI · LLM efficiency scanner for GitHub

**Pitch** — A developer changes an AI agent. Before merging, the team can see which lines might multiply model calls, what a repeatable test actually measured, and how to fix the regression.

**Target roles** — AI Platform Engineer, LLMOps Engineer, Applied AI Engineer, Python Backend Engineer and Developer Tools Engineer.

**First customer** — A small team maintaining Python agents. The reviewer needs a short answer to one question. Will this change make the same task slower, more expensive or less reliable?

### What the developer sees

Illustrative example using a fake model and five document chunks. These are example outputs, not benchmark results.

> **Review needed** · summarizer.py, line 28<br>
> The same document summary is requested inside a loop over chunks. The request does not use the current chunk.<br>
> **Suggested fix** · If one summary per document is intended, move the request before the loop. If each chunk needs its own summary, include the chunk in the request.<br>
> **Test** · With five chunks, the first design should request one document summary. Verify that all five chunks still appear in the final output.

This example matters because moving a call can silently change what the agent does. Show the reviewer the evidence and let them choose the right fix.

### First release

Build a Python command-line tool in its own repository. Start with one SDK and a small set of known call patterns. Parse Python syntax with the standard library's ast module. Treat repository files as data. Never install dependencies from the scanned project, import its modules or run its scripts during static analysis.

| Check | What the scanner can see | How to avoid a misleading warning |
|---|---|---|
| Repeated request | A model call inside a loop uses the same inputs on each iteration | Check for changing variables, side effects and deliberate sampling. Flag uncertain cases for review. |
| Runaway agent | A loop calls a model with no visible step, time or budget limit | Look for exits and framework limits. Report an unknown limit when a wrapper hides it. |
| Retry amplification | An outer retry loop surrounds a client with retries enabled | Show a maximum attempt count only when both settings are known. Distinguish retries from total attempts. |
| Timeout coverage | No timeout is visible on the call or client | Check inherited defaults. A missing argument alone does not prove unlimited waiting. |
| Growing prompt | Full history or retrieved documents are appended each turn | Check for trimming, summarization or retrieval limits. Measure actual input tokens during replay. |
| Unbounded output | No output cap is visible for a known model request | Account for model defaults and tasks that need long responses. |

Each finding includes rule ID, file, line, evidence, confidence, potential impact and a suggested change. Allow a documented exception with a reason. Start with warnings. Block merging only for reliable, newly introduced regressions after tuning the rules.

### How to prove an optimization works

1. Keep small synthetic tasks with expected answers. Include a legitimate per-chunk call, an intentionally repeated sampling task and a client configured with a shared timeout.
2. Scan the base and proposed revisions with the same scanner version. Report new findings separately from existing ones. On the first scan, create a baseline.
3. Run trusted example applications against a fake client. Record requests, retries, agent steps, elapsed time and task correctness. A fake client verifies control flow. It cannot establish real provider billing.
4. For optional live evaluation, use an approved test dataset and a fixed model version. Collect provider-reported input, output and cached tokens. Keep unknown values blank. Count all attempts. Compare the same tasks and report the sample size.
5. Report tokens per successful task alongside success rate, total calls and latency. Include tokens spent on failed attempts. If no tasks succeed, the ratio is undefined. Reject any claimed improvement that sacrifices required answer quality.
6. Estimate monetary cost only with a dated rate table matching the model and token categories. Show the currency and pricing assumptions. Keep estimates separate from billed spend.

### Delivery and infrastructure

| Stage | Tool | What to build |
|---|---|---|
| Local | Python, unittest, JSON and Markdown | Run on one folder. Add positive and negative fixtures for every rule. Test malformed files and oversized inputs. |
| CI | [GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use) | Scan pull requests and pushes to the main branch. Use a trusted scanner version, read-only repository access and a job time limit. Publish a summary with file and line references. |
| Reporting | [Gmail API](https://developers.google.com/workspace/gmail/api/guides/sending) | Default to an email preview. In a trusted workflow, send one summary per repository and commit to an approved recipient. Include counts and a private report link. Exclude code, prompts, logs, personal information and secrets. |
| Packaging | [Docker](https://docs.docker.com/build/building/best-practices/) | Package the scanner as a non-root image. Mount the source read-only, limit resources and disable network access during scanning. |
| Releases | [JFrog Artifactory](https://jfrog.com/integrations/docker-registry/docker-repository/) | Publish tested scanner images from trusted releases. Record the image digest in each report. Demonstrate rollback to an earlier digest. Use an existing lab account or defer this step. |
| Scale lab | [Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) | Run one Job per scan on a local cluster. Set CPU and memory limits, a deadline, bounded retries and cleanup. Demonstrate recovery after a failed Job without duplicate email. |

Keep the email sender separate from untrusted pull requests. Never give the scanner Gmail or registry write credentials. Validate report fields before rendering or sending them. Use synthetic public fixtures throughout the demo.

### Four-week build plan

| Week | Deliverable | Demo |
|---|---|---|
| 1 | Python scanner, repeat-call and runaway-loop checks, offline tests | Show a bad loop, a corrected version and a valid loop that stays quiet. |
| 2 | GitHub Actions, baseline comparison, Markdown and JSON reports | Open a pull request that introduces a regression. Push the fix and show the warning disappear. |
| 3 | Replay tests, quality checks, timeout and retry checks, Gmail preview | Compare calls and correct outputs before and after. Show a faster but incorrect fix failing the quality check. |
| 4 | Docker image, release workflow, optional Artifactory and local Kubernetes lab | Run the same image locally and as a Job. Explain when GitHub Actions alone is enough. |

**Interview demo** — Start with the pull request. Show the highlighted line, replay the same task, fix the code and prove the output still passes. Finish with one false positive and the test you added to prevent it.

## Project index

| Project | Best-fit roles | Evidence to demonstrate |
|---|---|---|
| 1. LLM efficiency scanner | AI Platform, LLMOps, Developer Tools | A real pull request report, regression tests and a reproducible before-and-after comparison |
| 2. Enterprise knowledge assistant | RAG Engineer, Applied AI Engineer | Extend the legal assistant with hybrid retrieval, source citations, access control and retrieval evaluation |
| 3. Multi-agent customer support | Agent Engineer, Forward Deployed Engineer | Ticket routing, tool calls, escalation to a person and a maximum agent step count |
| 4. Document processing platform | AI Backend Engineer, Document AI Engineer | Extend SmartPDF-MCP with schema validation, review queues and field-level accuracy tests |
| 5. Production incident analyzer | AIOps Engineer, Site Reliability Engineer | Analyze synthetic logs, rank possible causes and cite supporting events |
| 6. Natural-language SQL analytics | Data Engineer, Analytics Engineer | Read-only queries over synthetic data, query limits and expected result tests |
| 7. AI code review agent | Developer Tools Engineer, AI Engineer | Explain code changes and propose missing tests. Keep the efficiency scanner deterministic. |
| 8. Research and report generator | Applied AI Engineer, AI Automation Engineer | Trace claims to sources and flag unsupported statements |
| 9. MCP server and tool marketplace | AI Platform Engineer, Integration Engineer | Tool discovery, scopes, schema compatibility and audit logs |
| 10. Job matching platform | NLP Engineer, Search Engineer | Compare skill matching against a labelled set and explain ranking errors |
| 11. Affiliate marketing automation | Python Automation Engineer, Backend Engineer | Demonstrate eligibility checks, verified claims, disclosure and dry-run publishing with fake providers |

**Recommended portfolio** — Build the scanner first. Use the legal assistant and SmartPDF-MCP as two separate demonstration applications with synthetic inputs. Keep the remaining ideas as a backlog. Three working projects with evidence give you a clear interview story.
