![ykchang — Agent runtimes and backend systems. A headphone-wearing character and a cat watch the sunset over Shanghai.](./shanghai-dusk.jpg)

<p align="center">
  <a href="#research">🦋 Research</a> &nbsp; ✧ &nbsp;
  <a href="#experience">🌸 Experience</a> &nbsp; ✧ &nbsp;
  <a href="#lab-notes">🐾 Lab notes</a>
</p>

I'm **ykchang**, a master's student in Control Science and Engineering at **Shanghai Jiao Tong University**, where I also studied automation.

I started out building Go services for industrial equipment. Now I build AI agents as a full-stack intern at **ByteDance**. My favorite systems question is what it takes to replay an agent’s decisions reliably.

## Research

<img align="right" width="116" src="./murasame-notes.png" alt="Murasame taking research notes" />

**Can restoring a sandbox change which agent strategy looks better?**

My research focuses on **counterfactual evaluation of tool-using agents**. I branch from a shared decision point and test alternative actions in isolated environments. I compare those outcomes with uninterrupted runs to see when restoring files or process state changes the ranking of strategies.

![Example — identical files, different service states. Reload succeeds for the running service and fails for the stopped one.](./branch.svg)

<details>
<summary><strong>Inside the diagram · Why the same files can lead to different outcomes</strong></summary>

Imagine an agent has just edited a service configuration. Should it reload the service or start it?

Two sandboxes can hold identical files while the service is running in only one of them. A reload can succeed in one and fail in the other. If we restore just the files, we might end up measuring the effect of the restore itself.

</details>

## Experience

| When | Focus | Work |
| :--- | :--- | :--- |
| 🟢 `Now` | **ByteDance** | Full-stack engineering intern building AI agents. |
| `2026` | **Agent infrastructure** · Quant research | Worked on private workspaces for experiments, with incremental checkpoints, diff review, and rollback. |
| `2025–26` | **Industrial AI** | Built Go services for device data collection and implemented bounded concurrency for a multi-agent task scheduler. |

## Lab notes

<p align="center">
  <img width="408" src="./murasame-lab.png" alt="Murasame at a laptop with a sleeping black cat, framed by blossoms and braided cords" />
</p>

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

## Toolbox

![Go · Python · TypeScript · Linux · PostgreSQL · gRPC](./stack.svg)

<p align="center"><sub>✿ &nbsp; ムラサメ · Senren＊Banka fan art &nbsp; ✿</sub></p>
