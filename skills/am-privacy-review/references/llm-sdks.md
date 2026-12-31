# LLM providers and frameworks

- **Leaks:** personal or sensitive fields in `messages`, system prompts, tool results, retrieved documents; files for retrieval, batch or fine-tuning; embeddings in a hosted vector store; stored requests; `user` or `metadata.user_id` set to an email; tracing tools (LangSmith, Langfuse, Helicone, provider dashboards) storing full prompts and completions; local prompt logging (a log sink).
- **Control:** only the fields the task needs; placeholders for names and contact details; opaque ids; `store=false`; tracing off or masked (`LANGCHAIN_TRACING_V2`, Langfuse `mask`); a recorded decision for sensitive data. A zero-retention agreement is a contract, not code: it can make a flow INTENDED, never REFUTED.
- **Grep:** `openai\|anthropic\|messages\.create\|chat\.completions\|responses\.create\|embeddings\|generate_content\|mistral\|langchain\|LANGCHAIN_TRACING\|langsmith\|langfuse\|helicone\|store=\|metadata=`
