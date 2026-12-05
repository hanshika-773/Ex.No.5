# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

**DATE: 5-12-26**
**REGISTER NUMBER / TEAM: 212223240046**

---

## Aim

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems, using a problem selected from a student's 3rd-year or final-year project work.

## AI Tools Required

- ChatGPT (primary tool)
- Optional for comparison: Google Gemini, Claude, Microsoft Copilot

---

## Experiment Overview

Each student or team selects a genuine problem from an ongoing or completed 3rd-year or final-year engineering project. The same problem is given to an AI system using different prompting techniques. The responses are compared on **relevance, accuracy, completeness, clarity, feasibility and usefulness**.

The purpose is not simply to obtain an AI-generated answer, but to analyse how changing the prompting technique changes the quality of the solution.

---

## Experiment Procedure

1. **Select the engineering problem** from the 3rd-year or final-year project.
2. **Write the base prompt**: a simple prompt describing the problem without advanced techniques.
3. **Apply at least four different prompting techniques** to the same problem.
4. **Run the experiments with ChatGPT**: enter the naïve prompt and the basic (improved) prompt for each scenario and record every response.
5. **Evaluate the responses**: compare naïve vs basic prompts on quality, accuracy and depth.
6. **Analyse**: does ChatGPT consistently give better results with basic prompts? Are there scenarios where naïve prompts work equally well?
7. **Select the final technique**, write a refined prompt, and validate the result from an engineering point of view.

---

## Student Submission

### 1. Project Title and Problem Statement

> *Replace with your own project details. The example below follows the sample problem given in the experiment.*

**Project Title:** AI-Based Crop Disease Detection Using Computer Vision

**Problem Statement:** Farmers often identify leaf diseases late and manually, which reduces yield. The project needs a computer vision system that detects crop diseases from leaf images and runs reliably on a low-cost device in field conditions.

### 2. Selected Engineering Scenarios

| Scenario | Description |
|---|---|
| S1 | Choosing a method/model to detect crop diseases from leaf images |
| S2 | Handling a small and imbalanced dataset |
| S3 | Deploying the model on a low-power edge device (e.g., Raspberry Pi) |

### 3. Base (Naïve) Prompt

```
Suggest a method to detect crop diseases using computer vision.
```

### 4. Improved Prompts Using Different Techniques

#### Technique 1 – Straightforward (Basic) Prompt with Clear Details
```
Suggest a computer vision method to detect tomato leaf diseases (early blight, late
blight, leaf mold) from smartphone images. Recommend a model, the dataset needed,
preprocessing steps and the evaluation metrics.
```

#### Technique 2 – Role / Persona Prompt
```
Act as a senior computer vision engineer with experience in agricultural AI. Design
a system to detect tomato leaf diseases from smartphone images for small-scale
farmers. Explain your choice of model, dataset, preprocessing, and deployment.
```

#### Technique 3 – Few-Shot Prompt
```
Give engineering recommendations in the format below.

Problem: Detecting defects in printed circuit boards
Recommendation: Use a CNN (e.g., ResNet-18) trained on labelled PCB images with
augmentation. Metric: F1-score. Deployment: GPU server.

Problem: Detecting tomato leaf diseases from smartphone images
Recommendation:
```

#### Technique 4 – Chain-of-Thought Prompt
```
I need to detect tomato leaf diseases from smartphone images with only 2,000 labelled
images. Think step by step: (1) identify the main constraints, (2) compare 3
candidate models, (3) choose the best one with reasons, (4) list the training steps,
(5) state how I should validate the result.
```

#### Technique 5 – Structured / Constraint-Based Prompt
```
Context: Final-year project, tomato leaf disease detection, 2,000 images, 3 classes,
deployment on Raspberry Pi 4 (4 GB RAM).
Task: Recommend the model and training plan.
Constraints: Inference under 1 second per image, accuracy above 90%, use only
open-source tools.
Output format: A table of model options, then a step-by-step plan, then risks and
mitigation.
```

### 5. AI-Generated Outputs (Summary)

> *Paste your actual ChatGPT responses here. Short sample summaries are shown below.*

| Prompt | Summary of ChatGPT Output |
|---|---|
| Base | Suggested a general CNN-based pipeline: collect images, preprocess, train a CNN, classify. Generic, no dataset, metrics, or deployment details. |
| Technique 1 | Recommended transfer learning (e.g., MobileNetV2), PlantVillage dataset, resizing/normalisation, and accuracy/F1 as metrics. |
| Technique 2 | Gave a more practical design including field-image variation, lighting issues, augmentation and a mobile deployment path. |
| Technique 3 | Followed the example format closely with a concise recommendation, metric and deployment line. |
| Technique 4 | Compared ResNet50, MobileNetV2 and EfficientNet-B0, chose MobileNetV2 for the constraints, and gave a stepwise training and validation plan. |
| Technique 5 | Produced a model comparison table, a numbered plan, TFLite conversion for the Raspberry Pi, and a risk table. |

---

## Evaluation

### Rubric (score 1 to 5 for each criterion)

| Criteria | Meaning |
|---|---|
| Relevance | Addresses the actual project problem |
| Accuracy | Technically correct |
| Completeness | Covers model, data, metrics, deployment, risks |
| Clarity | Well organised and easy to follow |
| Feasibility | Realistic for the student's resources |
| Usefulness | Can be directly applied in the project |

### Comparison Table (sample scores)

> The scores below are illustrative sample values. Replace them with your own evaluation.

| Prompt | Relevance | Accuracy | Completeness | Clarity | Feasibility | Usefulness | Total /30 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Base (naïve) | 3 | 3 | 2 | 3 | 3 | 2 | 16 |
| Technique 1 – Basic detailed | 4 | 4 | 3 | 4 | 4 | 4 | 23 |
| Technique 2 – Persona | 4 | 4 | 4 | 4 | 4 | 4 | 24 |
| Technique 3 – Few-shot | 4 | 4 | 3 | 5 | 4 | 4 | 24 |
| Technique 4 – Chain of Thought | 5 | 5 | 4 | 4 | 5 | 5 | 28 |
| Technique 5 – Structured | 5 | 5 | 5 | 5 | 5 | 5 | 30 |

### Naïve vs Basic Prompts Across Scenarios (sample)

| Scenario | Naïve Prompt | Basic Prompt | Quality | Accuracy | Depth |
|---|---|---|---|---|---|
| S1 – Choosing a method | "Suggest a method to detect crop diseases using computer vision." | "Suggest a CNN-based method to detect tomato leaf diseases from smartphone images, with dataset, preprocessing and metrics." | Basic better | Basic better | Basic much deeper |
| S2 – Small, imbalanced dataset | "How to handle less data?" | "I have 2,000 tomato leaf images across 3 imbalanced classes. Suggest augmentation, class-weighting and transfer-learning techniques." | Basic better | Basic better | Basic much deeper |
| S3 – Edge deployment | "How to run the model on Raspberry Pi?" | "How do I convert a MobileNetV2 Keras model to TensorFlow Lite and run it on a Raspberry Pi 4 with under 1 s inference?" | Basic better | Basic better | Basic much deeper |
| Simple factual query (control) | "What is a CNN?" | "Explain what a CNN is in 3 sentences." | Similar | Similar | Similar |

---

## Analysis and Observations

- **Prompt clarity improves quality:** Prompts with context (crop, image source, dataset size, hardware) gave far more useful answers than the naïve prompt.
- **Accuracy:** Specific constraints (e.g., Raspberry Pi, under 1 second) pushed ChatGPT to recommend lightweight models instead of heavy ones.
- **Depth:** Chain-of-thought and structured prompts produced comparisons, reasons and risks, while the base prompt gave only a general pipeline.
- **Persona prompts** added practical, field-oriented advice but sometimes made answers longer without being more precise.
- **Few-shot prompts** controlled the output format very well but depended on the quality of the example given.
- **Does ChatGPT consistently do better with basic prompts?** In most engineering scenarios, yes. The improvement was largest where the problem had constraints.
- **Where naïve prompts work equally well:** simple definitions and general factual questions (e.g., "What is a CNN?"), where no context is needed.
- **Limitations:** Even the best responses can contain outdated library names, optimistic accuracy figures, or untested steps, so every output must be verified.

---

## Final Selected Prompting Technique

**Structured / Constraint-Based Prompting combined with Chain of Thought.**

Reason: it gave the highest scores for completeness, feasibility and usefulness, because the problem context, constraints and output format were all stated, and the model was asked to reason step by step.

### Refined / Final Prompt

```
Act as a senior computer vision engineer.

Context: Final-year project on tomato leaf disease detection (3 classes: early
blight, late blight, healthy), 2,000 labelled smartphone images, class imbalance,
deployment on a Raspberry Pi 4 (4 GB RAM).

Task: Recommend the best model and a complete training and deployment plan.

Constraints: Inference under 1 second per image, accuracy above 90%, open-source
tools only.

Think step by step: list constraints, compare 3 candidate models, choose one with
reasons, then give the training steps, validation method and deployment steps.

Output format: (1) comparison table, (2) numbered plan, (3) risks and mitigation,
(4) metrics to report.
```

---

## Engineering Validation

The AI output must be verified before it is used in the project.

| Check | Method |
|---|---|
| Model suitability | Train the recommended model (e.g., MobileNetV2) and compare it with at least one alternative on the same data |
| Accuracy claim | Measure accuracy, precision, recall and F1 on a held-out test set (e.g., 70/15/15 split) |
| Class imbalance | Check the confusion matrix and per-class recall |
| Real-world performance | Test with new field images under different lighting |
| Deployment feasibility | Convert to TensorFlow Lite and measure the inference time and memory on the Raspberry Pi |
| Tools and references | Confirm libraries, versions and dataset sources from official documentation |

---

## Conclusion

The experiment showed that the quality of an AI-generated engineering solution depends strongly on how the prompt is written. Clear, specific prompts with context, constraints and a defined output format gave more accurate, complete and feasible answers than the naïve prompt. Chain-of-thought and structured prompting performed best for project-level problems, while naïve prompts were adequate only for simple factual questions. AI responses should always be validated through testing before being used in an engineering project.

---

## OUTPUT

Responses for the base prompt and the five improved prompts were generated in ChatGPT, recorded, and scored using the rubric. The comparison tables above summarise the results.

## RESULT

The prompts for the above problem were executed successfully, and the prompting techniques were compared and evaluated.
