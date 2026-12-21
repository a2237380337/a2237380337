![ykchang — Agent runtimes and backend systems. Checkpoint, rollback, resume.](./runtime.svg)

### `$ whoami`

I'm **ykchang**, a master's student in Control Science and Engineering at **Shanghai Jiao Tong University**, where I also studied automation.

I started out writing Go services for industrial equipment. These days I build tools for agents that edit files and run commands. Both jobs keep bringing me back to the same question.

**If the process dies halfway through, what can we safely replay?**

### `$ cat experience.md`

| When | Focus | Work |
| :--- | :--- | :--- |
| `next` | **Full-stack development** | Incoming internship building AI agents. |
| `2026` | **Agent infrastructure** · Quant research | Worked on private workspaces for experiments, with incremental checkpoints, diff review, and rollback. |
| `2025–26` | **Industrial AI** | Built Go services for device data collection and implemented bounded concurrency for a multi-agent task scheduler. |

### `$ ls lab-notes/`

<details>
<summary><strong>01 · What survives a rollback?</strong> &nbsp; <code>Go</code> <code>Rust</code></summary>

I used a Go harness to run tools in a private workspace, inspect the changes, and either commit or discard them. A separate Rust probe exercised the underlying file engine.

```text
checkpoint ── tool writes ── inspect diff ──┬── commit  → keep changes
                                           └── abort   → restore files
```

The boundary matters. Restoring a Python script on disk leaves the variables in a running interpreter untouched.

</details>

<details>
<summary><strong>02 · How far does a cancel signal travel?</strong> &nbsp; <code>Go</code> <code>SSE</code></summary>

I measured the gap between recording a cancellation and the last in-flight request observing it. In a local test with simulated model calls, the median was **about 113 ms**.

A worker can see the cancellation signal and still have cleanup left to do. I'd measure time to full shutdown separately.

</details>

<details>
<summary><strong>03 · Can a SQL agent show its work?</strong> &nbsp; <code>Python</code> <code>SQLite</code></summary>

I experimented with multi-turn SQL agents in a read-only SQLite environment. For each answer, I checked whether the query results actually supported the claim.

Suppose March and April both had 42 orders. A query for April can give the right number for March by accident. That's the kind of mistake I want an evaluator to catch.

</details>

---

**Toolbox** &nbsp; `Go` `Python` `TypeScript` `Linux` `PostgreSQL` `gRPC`
