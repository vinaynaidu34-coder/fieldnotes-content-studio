# Architecture

- GitHub is the source of truth for application code, playbooks, templates and history.
- The browser app is a static control plane; it contains no model keys or social account credentials.
- Agent roles are modular prompt contracts. A model provider can be swapped without changing workflow stages.
- Content moves through a controlled state machine.
- Approval is a human decision and is never inferred from successful agent output.

## Free baseline
| Component | Responsibility |
|---|---|
| GitHub + GitHub Pages | Code, prompts, history and static dashboard |
| ChatGPT | Manually invoked reasoning and agent tasks |
| CapCut / Descript | Editing workflows, subject to free-plan limits |
| vidIQ | YouTube discovery and optimization, subject to free-plan limits |
| Metricool | Supported scheduling and analytics, subject to plan/account limits |
| Grok API | Disabled; usage-billed |

State model: Idea → Research → Script → Edit → Quality check → Awaiting approval → Approved → Published. Published is a manual log entry, not a platform API action.
