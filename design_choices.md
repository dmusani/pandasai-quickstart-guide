Design choices and why

1) Slack as the only interface: users ask in plain English where they already work. The gateway acknowledges within Slack's 3-second limit and replies in a thread, so there are no new tools to learn.

2) Intake (gateway + guardrails) before any reasoning: out-of-scope questions, PII requests and prompt injection get stopped before the LLM or database sees them.

3) Orchestrator decides first: it picks the data source and tables from a schema and metric catalog, then chooses to answer, ask one clarifying question, or refuse. PandasAI only sees the few tables it needs, which means fewer made-up columns and lower cost.

4) PandasAI as the reasoner: it writes and runs the SQL or pandas code, checks the result, and self-repairs up to two times. A hard retry cap stops loops.

5) Locked-down data access: a read-only Postgres role, allow-listed views without PII, a timeout and a row cap. Even a bad generated query can't change or leak data.

6) Output formatter for trust: every reply leads with the answer, then shows "how I got this" (tables, filters, date range, SQL, assumptions) and thumbs up/down.

7) Supporting pieces: cache for speed (labelled "as of <time>"), memory for follow-up questions, logging for audit, and a golden test set run on every change.

How it meets user needs

a) Speed without SQL or dashboards: a question in Slack gets an answer in one thread, and repeated questions come from cache.

b) Trust: users can see how an answer was built. Empty results say "no data" instead of guessing, and ambiguous questions get a clarifying question instead of a plausible wrong answer.

c) Safety for the company: read-only, allow-listed access and PII scrubbing mean people can ask freely without exposing anything sensitive.

d) Improvement over time: logs and feedback feed the test set, so failures turn into regression tests.

Trade-off: the orchestrator adds one extra step to each question, and the catalog needs upkeep. 


Potential risks or challenges

1. Confident but wrong answers

Risk: vague terms like "active user" or "revenue" lead the bot to write valid SQL that answers a different question than the user meant. Non-technical users can't spot this.

Mitigation: a metric catalog with agreed definitions, "how I got this" on every reply, a clarifying question when the term is ambiguous, and golden test questions run on every change.

For discussion: who owns the metric definitions, and how do we keep the catalog from going stale?

2. Unsafe code execution and data exposure

Risk: PandasAI runs LLM-generated code. A prompt injection, a badly generated query, or a user asking for data they shouldn't see could leak PII or hit the database too hard.

Mitigation: sandboxed execution, a read-only DB role, allow-listed views with no PII, a SELECT-only check, timeouts and row caps, per-role table access, and an output PII scrub.

For discussion: how much access should each Slack user or channel get, and where does the sandbox run? Separately, where should access permissions reside (Orchestrator vs Database) ?

3. Latency, cost and reliability in Slack

Risk: the LLM plus query can exceed Slack's acknowledgement window, large schemas bloat prompts, and retries add cost. Slow or flaky replies make people stop using the bot.

Mitigation: acknowledge immediately and reply asynchronously with a "thinking" status, prune the schema sent to the model, cache repeated questions, cap retries at two, and log latency and cost per question.

For discussion: what response time and cost per question are acceptable?