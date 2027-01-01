# Forge / Lynn — Local Multi-Agent AI Research & Workbench

An independent, self-taught engineering project documenting what happens when local AI models run real tasks, fail, or try to grade their own homework. Built on consumer hardware with strict human-in-the-loop approval gates, encrypted local storage, and an isolated telemetry ledger so the model cannot inflate its own numbers.

## Hardware & Local Performance

| Metric | Value |
| :--- | :--- |
| **CPU** | AMD Ryzen 7 7700X |
| **GPU** | NVIDIA GeForce RTX 4060 Ti (16 GB VRAM) |
| **RAM** | 32 GB |
| **Model** | 35B MoE (3B active) with speculative decoding |
| **Coding Speed** | 132–137 tok/s (up from ~22–36 tok/s) |
| **Prompt Reading** | 2,600–2,900 tok/s |
| **Context Window** | Up to 256K tokens (up from 32K) |

## Verification & Safety Architecture

* **Decoupled Audit Ledger:** Separates the model's self-reported metrics from an external, human-maintained log to prevent stat drift.
* **Three-Pass Quality Gate:** Every task runs through a bug sweep, a brief check, and an adversarial break-it pass (bad input, empty input, oversized input, concurrent runs).
* **Human-in-the-Loop Gates:** Destructive actions (deletes outside project root, git history changes), publishing, and financial actions are hard-blocked until approved from a Tailscale-gated remote board.
* **Privacy-First Synthetic Testing:** Uses synthetic reference cases and a local vision-scrubbing workflow with encrypted local folders and post-job deletion.

## Logged Progress & Asset Base

* **450+** archived sessions
* **370** task/delegation reports
* **94** reusable skill files
* **18** logged engineering lessons
* **148** 3D assets (`.blend` / `.gltf` / `.glb`)
* **1,231** offline Roblox classes/enums (**8,809** members)

## Visual Showcase

### Brand & Concept-to-3D Pipeline
<p align="left">
  <img src="download.png" width="320" alt="Studio Palette — Electric Lime" />
  <img src="download%20(1).png" width="320" alt="3D Studio Render" />
</p>

### Multi-Angle 3D Desk Renders
<p align="left">
  <img src="download%20(2).png" width="260" alt="Desk Front Close-Up" />
  <img src="download%20(3).png" width="260" alt="Desk Overhead" />
  <img src="download%20(4).png" width="260" alt="Desk Left Angle" />
  <img src="download%20(5).png" width="260" alt="Desk Right Angle" />
  <img src="download%20(6).png" width="260" alt="Desk Straight-On" />
</p>

### Remote Board & Telemetry
<p align="left">
  <img src="Screenshot_20261222_014550_Chrome.jpg" width="220" alt="AI Board — 160.5 tok/s" />
  <img src="Screenshot_20261222_015024_Chrome.jpg" width="220" alt="AI Board — 110.9 tok/s" />
  <img src="Screenshot_20261224_160236_Chrome.jpg" width="220" alt="Hermes Chat Panel" />
  <img src="Screenshot_20261226_144031_Chrome.jpg" width="220" alt="Board — PC Speed 126 tok/s" />
  <img src="Screenshot_20261226_184316_Chrome.jpg" width="220" alt="Board — Human Approval Gate" />
  <img src="Screenshot_20261226_184322_Chrome.jpg" width="220" alt="Board — Work Line & Memory" />
  <img src="Screenshot_20261226_184337_Chrome.jpg" width="220" alt="Board — Recent Runs & Uptime" />
  <img src="Screenshot_20261226_184352_Chrome.jpg" width="220" alt="Board — Engine & GPU Details" />
  <img src="Screenshot_20261226_184418_Chrome.jpg" width="220" alt="Board — Services & AFK Lock" />
  <img src="Screenshot_20261226_184421_Chrome.jpg" width="220" alt="Board — Extra View" />
  <img src="Screenshot_20261226_211145_Chrome.jpg" width="220" alt="Board — Session Update 1" />
  <img src="Screenshot_20261226_211639_Chrome.jpg" width="220" alt="Board — Session Update 2" />
</p>
