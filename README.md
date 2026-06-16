# AI Skills Repository

This repository contains a collection of AI agent skills formatted according to the [Agent Skills Open Standard](https://github.com/skills-sh). These skills provide structured context, instructions, and references for AI agents to perform specific, complex tasks.

## 📂 Repository Structure

Skills in this repository follow a standardized "progressive disclosure" directory structure:

- **`SKILL.md`**: The core instructions and YAML metadata used by the agent for discovery and execution.
- **`references/`**: Detailed documentation and deep-dives that the agent can read on-demand.
- **`scripts/`**: Executable code or scripts for deterministic operations.
- **`templates/`**: Boilerplate templates for code generation.
- **`assets/`**: Static resources like configurations or images.

## 🛠️ Available Skills

### 1. `nexflux-mcu-emulation`
**Description:** Architecture and implementation guidelines for NexFluX — a browser-based electronics & microcontroller simulation platform (competitor to Wokwi/Cirkit Designer).
- Emulates AVR (ATmega328P/Arduino) and ESP32 using WebAssembly.
- Contains references for the simulation engine, event queue, NetList algorithms, and Web Workers integration.

## 🚀 How to Use

To use these skills with a compatible AI agent (e.g., using `skills.sh` or any Agent SDK supporting this standard):

1. Clone this repository locally.
2. Point your agent's skill loader to the specific skill directory (e.g., `nexflux-mcu-emulation/`).
3. The agent will read the YAML frontmatter in `SKILL.md` to discover its capabilities.
4. When you prompt the agent about relevant topics, it will automatically load the detailed instructions and reference files as needed.
