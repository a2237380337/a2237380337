![ykchang — Agent runtimes and backend systems. Checkpoint, rollback, resume.](./runtime.svg)

I build tools for agents that edit files, run commands, and sometimes get interrupted halfway through.

The question I keep coming back to is **what can we safely replay after a crash?**

### `$ cat interests.md`

- **Workspaces** · Save what changed, inspect the diff, and roll back a failed experiment.
- **Orchestration** · Run independent steps in parallel and make cancellation reach the last worker.
- **Data pipelines** · Handle the awkward moment when a write succeeds but the acknowledgement never arrives.

### `$ ls projects/`

[**anna-mini-notes ↗**](https://github.com/a2237380337/anna-mini-notes) · A lightweight notes app with a TypeScript interface and a Go summarizer.

---

`Go`  `Python`  `TypeScript`  `Linux`  `PostgreSQL`
