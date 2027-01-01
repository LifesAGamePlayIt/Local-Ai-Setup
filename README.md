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
![Studio Palette — Electric Lime](download.png)
![2D Studio Concept](studio.png)
![3D Studio Render](download%20(1).jpg)

### Multi-Angle 3D Desk Renders
![Desk Front Close-Up](download%20(2).jpg)
![Desk Overhead](download%20(3).jpg)
![Desk Left Angle](download%20(4).jpg)
![Desk Right Angle](download%20(5).jpg)
![Desk Straight-On](download%20(6).jpg)

### Remote Board & Telemetry
![Lynn Session Stats — Dec 17](Screenshot_20261217_185808_Chrome.jpg)
![AI Board — 160.5 tok/s](Screenshot_20261222_014550_Chrome.jpg)
![AI Board — 110.9 tok/s](Screenshot_20261222_015024_Chrome.jpg)
![Hermes Chat Panel](Screenshot_20261224_160236_Chrome.jpg)
![Board — PC Speed 126 tok/s](Screenshot_20261226_144031_Chrome.jpg)
![Board — Human Approval Gate](Screenshot_20261226_184316_Chrome.jpg)
![Board — Work Line & Memory](Screenshot_20261226_184322_Chrome.jpg)
![Board — Recent Runs & Uptime](Screenshot_20261226_184337_Chrome.jpg)
![Board — Engine & GPU Details](Screenshot_20261226_184352_Chrome.jpg)
![Board — Services & AFK Lock](Screenshot_20261226_184418_Chrome.jpg)
