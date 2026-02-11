# PROJECT_STATE.md

## 1. What is this Project? (프로젝트 설명)
### Project Name: Lumière (루미에르)
### Agent Name: Cue (큐)

The "Lumière" project aims to develop an AI agent named "Cue" that automatically transforms simple Korean scripts (대본) provided by the user into optimized English prompts that the Google Veo 3.1 video generation AI can perfectly understand without physical errors. The core objective is to ensure that Veo 3.1 generates video content exactly as intended by the script, leveraging a proprietary set of "golden ratio prompts" discovered through extensive trial and error.

## 2. Stack (기술 스택)
### Hardware Infrastructure (Hybrid Setup)
*   **Node A (Main Server - Home)**
    *   CPU: AMD Ryzen 7 7700
    *   RAM: 32GB (DDR5)
    *   GPU: NVIDIA RTX 5060 Ti (16GB) → Primary for AI Fine-tuning and High-speed Computation
*   **Node B (Mobile Lab - Cafe/Office)**
    *   CPU: Intel Core Ultra 7 258V (Lunar Lake)
    *   RAM: 32GB
    *   GPU: Arc 140V (16GB Shared) → For Code Development, Data Curation, and Lightweight Inference

### Software Stack (Dev Stack)
*   **OS**: Windows 11 + WSL 2 (Ubuntu 24.04)
    *   Reason: Adherence to AI standard development environment (Linux) and scalability for automation.
*   **LLM Runtime**: Ollama (Linux Version)
*   **Base Model**: gemma3:12b
    *   Reason: Optimal compatibility with Google ecosystem, best performance-to-spec ratio for 32GB/16GB VRAM.
*   **Editor**: VS Code (Remote - WSL Mode)

## 3. Decisions (주요 결정 사항)
*   **Local AI Development**: Chosen for complete data security and zero operational cost, distinguishing it from cloud-based solutions.
*   **Fine-tuning Approach**: Will utilize existing "golden ratio prompts" data to fine-tune a base LLM (e.g., gemma3:12b) to act as a specialized prompt generator for Google Veo 3.1.
*   **Hybrid Hardware Strategy**: Utilizing a powerful home server for intensive tasks and a portable lab setup for flexible development and lightweight operations.

## 4. Current Stage (현재 단계)
*   GitHub repository `VideoAutoAgent` has been created and cloned locally.
*   Initial project documentation (`PROJECT_STATE.md`, `BUILDLOG.md`, `README.md`) is being established.
*   The core dataset of "golden ratio prompts" from `설탕세 논란_성공프롬프트모음.csv` has been analyzed.

## 5. Next 3 Steps (다음 3단계)
1.  **Prepare Fine-tuning Dataset (JSONL)**: Convert the `설탕세 논란_성공프롬프트모음.csv` data into a structured JSONL format suitable for LLM fine-tuning. (Priority: High - essential for learning)
2.  **Develop Ollama Modelfile (System Prompt)**: Create an initial Ollama Modelfile with a powerful system prompt based on the analyzed "golden ratio prompts" for immediate testing and prototyping, demonstrating the 'Cue' agent's persona. (Priority: Medium - quick win & validation)
3.  **Setup Fine-tuning Environment**: Prepare the local development environment for LLM fine-tuning using tools like Unsloth, ensuring all dependencies are met for the RTX 5060 Ti 16GB GPU. (Priority: Medium - foundational for core feature)

## 6. Resolved (금일 해결/수정 내용)
*   **Project Initialization**: The `Lumière` project has been officially initialized. The `VideoAutoAgent` GitHub repository has been cloned locally.
*   **Initial Documentation**: Core project files (`PROJECT_STATE.md`, `BUILDLOG.md`, `README.md`) have been created and populated with initial project definitions, technical stack, key decisions, current status, and next steps.

## Known Issues
*   None yet. All initial setup is complete.