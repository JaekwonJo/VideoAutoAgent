# Lumière Project: Cue Agent

## Overview
The "Lumière" project is dedicated to creating an intelligent AI agent, "Cue," which specializes in transforming user-provided Korean scripts into highly optimized English prompts for Google Veo 3.1. The goal is to eliminate common physical errors and inconsistencies often encountered with video generation AIs, ensuring perfect alignment between the script's intent and the generated video.

## Key Features
*   **Automated Prompt Generation**: Converts natural language Korean scripts into precise, Veo 3.1-compatible English prompts.
*   **Error-Free Output**: Leverages a curated dataset of "golden ratio prompts" to avoid common pitfalls and generate physically accurate video scenes.
*   **On-Device Operation**: Ensures privacy, security, and cost-efficiency by running the AI locally on user hardware.

## Technical Architecture
*   **Hybrid Hardware**: Utilizes a powerful home server (AMD Ryzen 7 7700, 32GB RAM, NVIDIA RTX 5060 Ti 16GB) for fine-tuning and intensive computation, complemented by a portable lab setup (Intel Core Ultra 7 258V, 32GB RAM, Arc 140V 16GB Shared) for development and lightweight inference.
*   **Software Stack**: Built on Windows 11 with WSL 2 (Ubuntu 24.04) for a robust Linux development environment. Employs Ollama as the LLM runtime with `gemma3:12b` as the base model, chosen for its Google ecosystem compatibility and performance efficiency on target hardware.

## Getting Started
More detailed instructions on setting up the development environment, preparing data, and running the "Cue" agent will be provided as the project progresses.

## Contribution
(To be defined later)

## License
(To be defined later)