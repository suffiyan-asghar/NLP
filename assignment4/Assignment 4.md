# Assignment 04: Supervised and Preference Fine-Tuning of a Small Decoder-Only Language Model

**Group size:** Exactly two members

**Objective:** Hands-on experience with instruction tuning and preference fine-tuning of a small base model (e.g., TinyLlama-1.1B, Qwen3-0.6B) for question answering.

---

## 1. Supervised Instruction Fine-Tuning

- Select or create a **prompt-response style dataset** (dialog datasets) *other than* the one used in class demonstrations.
- Use HuggingFace platform to find an appropriate dataset.
- Perform **supervised fine-tuning** on the base model using **LoRA or qLoRA** for efficient adaptation.
- Experiment with different configurations:
  - LoRA/qLoRA: rank, choice of matrices to modify, etc.
  - Training arguments: learning rate, batch size, number of epochs, etc.
- Report results from **only two trials** (experiments) that collectively represent a wider range of configurations.
- Select the best Supervised Fine-tuned model (from the two trials) based on performance evaluation (see Section 3).

---

## 2. Preference Fine-Tuning via DPO

- Select a dataset with **human-preferred response rankings** (different from class demonstrations).
- Perform **Direct Preference Optimization (DPO)** on the Supervised Fine-tuned model from Step 1.
- Experiment with different configurations:
  - LoRA/qLoRA: rank, matrices to modify, etc.
  - DPO configurations: beta, learning rate, batch size, number of epochs, etc.
- Report results from **only two trials**, covering a wide range of configurations.
- Select the best Preference Fine-tuned model (from the two trials) based on performance evaluation (Section 3).

---

## 3. Performance Evaluation

- Use **10 distinct prompts** (not in training data, broad range of questions) along with their correct/preferred responses.
- Correct responses can be obtained using LLM-based tools (e.g., ChatGPT).
- Evaluate the following models:
  - Base model
  - Supervised Fine-tuned model (two versions/trials)
  - Preference Fine-tuned model (two versions/trials)
- **Metrics:**
  - **BLEU score** to compare base vs. supervised models.
  - **Manual evaluation** of preference-tuned models against the best supervised model, focusing on:
    - Helpfulness
    - Harmlessness

---

## Submission Requirements

1. **Clean and well-documented Python notebook(s)** – via GitHub or as a zipped folder.
2. **Well-organized report** (DOCX or PDF)

---

## Report Guidelines

Organize your report into the following sections:

### 1. Platform Details
- Specify platform(s) used (local machine, Kaggle, Colab, etc.)
- Clarify where each stage was executed.

### 2. Data Details
- Sources of datasets, size, number of samples used.
- If subsets were used, justify compute budget choices.
- Describe dataset selection and preprocessing steps.

### 3. Experimentation, Analysis, and Insight
- Model and tokenizer choice
- Evaluation metrics
- Impact of different LoRA/qLoRA and training configurations on responses
- Differences in behavior between:
  - Base model
  - Instruction-tuned model
  - Preference-tuned model (after DPO)
- Parameters of best-performing models (LoRA rank, DPO beta, learning rate, etc.)
- Output quality: examples showing improvement or degradation
- Resource usage and training time
- Strengths and weaknesses of SFT and DPO, hyperparameter impact, scenarios where each excels
- Common failure cases or unexpected behaviors

### 4. Reproducibility
- Provide enough detail to replicate your work:
  - Preprocessing steps
  - System configuration
  - Model fine-tuning techniques

---

## Additional Instructions

- **Optional – Application Development:** If you built a working application, include screenshots and details in an appendix.
- **Figures and Tables:** Number and cite all figures/tables. Use precise citations (e.g., “Table 1 shows…”). Avoid vague references like “the figure below”.
- **References:** Cite all external resources (blogs, GitHub repos, etc.). Include a reference section before the appendix.
- **Submission on LMS:** Single submission per group.
- **File Name Format:** Use group members’ names. Example: `Aamna_Zaid.docx` (do **not** name it `Assignment1` or `Project1`).

---

*End of Instructions*