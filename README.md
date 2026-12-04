# PromptLab

PromptLab is an AI-based prompt optimization and image evaluation project developed to compare different prompt engineering strategies for text-to-image generation. The system accepts a user prompt, creates multiple prompt variants, generates images with each variant, and evaluates the outputs using automatically generated and manually evaluated criteria.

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
git clone https://github.com/ekincisoftware/PromptLab
cd PromptLab
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
Open the notebook in **Google Colab** and run all cells in order.

If using Colab:
- Select **GPU runtime**
- Run the installation/model loading cells
- Run the final Gradio launch cell

## Recommended Runtime
- Python 3.10+
- GPU recommended (for example NVIDIA T4 in Google Colab)

## Output Files
Each run creates a result folder containing:
- generated images for all four methods
- prompt information
- evaluation criteria
- seed information
- `run_data.json`
- `evaluation.json` (after evaluation)

## Notes
- The application generally works well for simple prompts involving color, object identity, and basic relations.
- However, like many text-to-image systems, it may occasionally make mistakes in object count, relation accuracy, or fine constraint satisfaction.
- The seed system supports reproducibility when prompts, models, and generation settings remain unchanged.

## Example Test Prompts
- A yellow sunflower in a blue ceramic vase on a wooden table
- a red sports car on road blue sky
- A red rose in a glass vase on a wooden table
- A wooden cabin in a snowy forest
- A wooden cabin beside a lake with pine trees and snow-covered mountains

Selected generated images, run metadata and CPS evaluation results are available in the [examples](examples/) folder.

## Author
**Furkan Ekinci**
- Software Engineering – 4th Year Student
- Course: Mastering Prompt Engineering for Generative AI

## Academic Use
This project was prepared for academic use.
