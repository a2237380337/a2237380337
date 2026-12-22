![tomotake · 千恋＊万花 — Murasame in a mountain village at dusk](./tomotake.jpg)

![Welcome to my little corner · Petals on the evening breeze · Lanterns along the river](./welcome.svg)

<p align="center">
  <a href="#research"><b>Research</b></a> &nbsp; ✿ &nbsp;
  <a href="#experience"><b>Experience</b></a> &nbsp; ✿ &nbsp;
  <a href="#lab-notes"><b>Lab notes</b></a> &nbsp; ✿ &nbsp;
  <a href="#toolbox"><b>Toolbox</b></a>
</p>

I'm **tomotake**, a master's student in Control Science and Engineering at <img src="./sjtu.svg" height="23" align="absmiddle" alt="Shanghai Jiao Tong University" />, where I also studied automation.

I started out building Go services for industrial equipment. Now I build AI agents as a full-stack intern at <img src="./bytedance.svg" height="23" align="absmiddle" alt="ByteDance" />.

<a name="research"></a>

<h2><img src="./chapter-1.svg" width="224" alt="Research" /></h2>

> I study **counterfactual evaluation of tool-using agents**.

<a name="experience"></a>

<h2><img src="./chapter-2.svg" width="224" alt="Experience" /></h2>

![Experience timeline — ByteDance, agent infrastructure, industrial AI](./chapters.svg)

<details>
<summary>View experience as text</summary>

- **Now · ByteDance**  
  Full-stack engineering intern building AI agents.
- **2026 · Agent infrastructure · Quant research**  
  Worked on private workspaces for experiments, with incremental checkpoints, diff review, and rollback.
- **2025–26 · Industrial AI**  
  Built Go services for device data collection and implemented bounded concurrency for a multi-agent task scheduler.

</details>

<a name="lab-notes"></a>

<h2><img src="./chapter-3.svg" width="224" alt="Lab notes" /></h2>

<p align="center">
  <img width="366" src="./murasame-lab.png" alt="Murasame at a laptop with a sleeping cat" />
</p>

<details>
<summary><strong>01 · Testing workspace rollback</strong> &nbsp; <img src="./go.svg" height="23" align="absmiddle" alt="Go" /> <img src="./rust.svg" height="23" align="absmiddle" alt="Rust" /></summary>

I used Go and Rust to test how a workspace handles file changes when a tool run is committed or rolled back.

</details>

<details>
<summary><strong>02 · How far does a cancel signal travel?</strong> &nbsp; <img src="./go.svg" height="23" align="absmiddle" alt="Go" /> <img src="./sse.svg" height="23" align="absmiddle" alt="SSE" /></summary>

I measured the gap between recording a cancellation and the last in-flight request observing it. In a local test with simulated model calls, the median was **about 113 ms**.

A worker can see the cancellation signal and still have cleanup left to do. I'd measure time to full shutdown separately.

</details>

<a name="toolbox"></a>

<h2><img src="./chapter-4.svg" width="224" alt="Toolbox" /></h2>

![Go · Python · TypeScript · Linux · PostgreSQL · gRPC](./charms.svg)

![Fireflies and lanterns at the riverside](./twilight.svg)

<p align="center"><sub>千恋＊万花 &nbsp; · &nbsp; Murasame fan art &nbsp; ❀ &nbsp; <a href="#experience">Back to experience</a></sub></p>
