# PromptLab

PromptLab is an AI-based prompt optimization and image evaluation project developed to compare different prompt engineering strategies for text-to-image generation. The system accepts a user prompt, creates multiple prompt variants, generates images with each variant, and evaluates the outputs using manually defined criteria.

## Project Purpose
The main goal of this project is to investigate whether prompt optimization strategies can improve text-to-image generation quality and prompt adherence. The application compares four methods:

- **Original**: the user’s raw prompt
- **Zero-shot**: a prompt rewritten directly by the language model
- **Few-shot**: a prompt rewritten using example-guided prompting
- **Constraint-aware**: a prompt rewritten with explicit attention to constraints such as object, color, count, and relation

## Main Features
- Takes a user text prompt as input
- Produces four prompt versions
- Applies guarded prompt correction before image generation
- Generates four images using the same seed for fair comparison
- Supports **Random Seed** and **Manual Seed** modes
- Displays the seed used in the interface
- Produces evaluation criteria automatically
- Allows manual CPS-style evaluation of each generated image
- Stores results and metadata in a run folder

## Technologies Used
- **Python**
- **Google Colab**
- **Gradio**
- **PyTorch**
- **Diffusers**
- **Transformers**
- **Accelerate**
- **Stable Diffusion 1.5**
- **Qwen2.5-3B-Instruct**

## How It Works
1. The user enters a prompt.
2. The system generates prompt variants.
3. Candidate prompts are checked and corrected with a guarded chain.
4. Evaluation criteria are generated.
5. A single seed is selected for the run.
6. Four images are generated with the same seed.
7. Results are shown in the Gradio interface.
8. The user can evaluate the outputs manually.
9. Images and metadata are saved in a results folder.

## Installation
### 1. Clone or download the project
```bash
git clone <your-repository-link>
cd PromptLab
