Jira Cloud + Zephyr Scale Cloud, this can eventually become a complete AI QA Assistant inside the browser

                    ┌─────────────────────┐
                    │     Jira Cloud      │
                    │   ABC-123 Story     │
                    └──────────┬──────────┘
                               │
                               ▼
                 ┌─────────────────────────┐
                 │   Chrome / Edge Plugin  │
                 │                         │
                 │ Jira URL                │
                 │                         │
                 │ [Requirement Agent]     │
                 │ [Test Design Agent]    │
                 │ [Risk Agent]            │
                 │ [API Agent]             │
                 │ [Automation Agent]      │
                 │ [Zephyr Agent]          │
                 └────────────┬────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  AI Agent API    │
                    │   Backend        │
                    └────────┬─────────┘
                             │
             ┌───────────────┼────────────────┐
             ▼               ▼                ▼
       ┌──────────┐    ┌───────────┐   ┌───────────┐
       │ Jira MCP │    │ AI/LLM    │   │ Zephyr MCP│
       │ / API    │    │ Provider  │   │ / API     │
       └──────────┘    └───────────┘   └───────────┘
             │               │                │
             ▼               ▼                ▼
          Jira data       Reasoning         Zephyr