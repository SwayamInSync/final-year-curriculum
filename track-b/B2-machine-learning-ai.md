---
title: "B2 · Machine Learning and AI"
parent: "Track B: Engineering and Career Preparation"
nav_order: 3
---

# CRP-B2 · Machine Learning and Artificial Intelligence

| | |
|---|---|
| **Track** | B: Engineering and Career Preparation |
| **Weeks** | 13–24 (12 weeks) |
| **Credits** | 5 (≈ 156 hours) |
| **Weekly load** | 5 h lectures · 6 h laboratory · 2 h project |
| **Prerequisites** | CRP-A1, CRP-B0 |
| **Leads to** | CRP-B3, CRP-B4 |

## 1. Course description

This course takes students from the foundations of machine learning to deployed deep learning and large-language-model systems. It is oriented to industry practice. Most production ML work involves three things, and the course covers all three:

1. Classical models on tabular data.
2. Deep learning with pretrained models.
3. LLM-based systems.

Throughout, the emphasis is on problem framing, evaluation, error analysis, and deployment rather than on memorising algorithms. All laboratory work runs on free compute ([Google Colab](https://colab.research.google.com/) or [Kaggle Notebooks](https://www.kaggle.com/code)).

## 2. Course objectives

1. Build the mathematical and statistical intuition that ML methods rest on.
2. Teach the supervised and unsupervised learning methods used in industry, and how to evaluate them correctly.
3. Teach deep learning from first principles through to transfer learning with pretrained models.
4. Explain how transformer-based language models are built, adapted, and evaluated.
5. Teach the practices for deploying, monitoring, and maintaining models in production.

## 3. Course outcomes

| Code | On completing the course, the student will be able to… | Bloom's level |
|------|--------------------------------------------------------|---------------|
| CO1 | Prepare and explore a real dataset, avoiding data leakage. | Apply (L3) |
| CO2 | Train, tune, and compare classical models with correct validation and metrics. | Analyse (L4) |
| CO3 | Implement backpropagation from scratch and train neural networks in PyTorch. | Apply (L3) |
| CO4 | Explain the transformer architecture, and fine-tune a pretrained language model with LoRA. | Apply (L3) |
| CO5 | Deploy a model as a monitored service with experiment tracking and CI. | Create (L6) |
| CO6 | Justify modelling decisions and trade-offs in an interview setting. | Evaluate (L5) |

## 4. Prescribed resources

| Unit | Purpose | Resource | Coverage required |
|------|---------|----------|-------------------|
| 1 | Mathematics lectures | 3Blue1Brown: [Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra) and [Essence of Calculus](https://www.3blue1brown.com/topics/calculus) | All chapters |
| 1 | Statistics lectures | [StatQuest: Statistics Fundamentals](https://www.youtube.com/playlist?list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9) | Videos on the topics listed in Unit 1 |
| 1 | Data laboratory | [Kaggle Learn](https://www.kaggle.com/learn): Pandas, Data Visualization, Data Cleaning, Feature Engineering | All four courses |
| 2 | ML lectures | [StatQuest: Machine Learning](https://www.youtube.com/playlist?list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF) | Videos on the algorithms listed in Unit 2 |
| 2 | ML laboratory | [Inria: Machine Learning in Python with scikit-learn (MOOC)](https://inria.github.io/scikit-learn-mooc/) | All modules |
| 3 | Deep learning | [fast.ai: Practical Deep Learning for Coders, Part 1](https://course.fast.ai/) | Lessons 1–8 |
| 3 | Backpropagation | Andrej Karpathy: [The spelled-out intro to neural networks and backpropagation: building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) | Whole lecture, coded along |
| 4 | LLM lectures | Andrej Karpathy: [Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY), [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE), [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) | All three, coded along where applicable |
| 4 | LLM laboratory | [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) | Chapters 1–3, 6, and 11 |
| 5 | MLOps | [Made With ML](https://madewithml.com/) | Whole course |

**Optional reading:**
- Deisenroth, Faisal, and Ong, [*Mathematics for Machine Learning*](https://mml-book.github.io/) (free PDF).
- James, Witten, Hastie, Tibshirani, and Taylor, [*An Introduction to Statistical Learning with Python*](https://www.statlearning.com/) (free PDF).
- Zhang et al., [*Dive into Deep Learning*](https://d2l.ai/) (free online).

## 5. Syllabus

### Unit 1: Mathematical foundations and data handling (weeks 13–14, 26 hours)

**Linear algebra**
- Vectors and matrices; matrix multiplication as a linear transformation.
- Dot products and projections; rank; eigenvalues and eigenvectors.

**Calculus**
- Derivatives, the chain rule, partial derivatives, and gradients.

**Probability and statistics**
- Probability distributions (Bernoulli, binomial, Poisson, normal); expectation and variance.
- Bayes' theorem; maximum likelihood estimation.
- Hypothesis testing, p-values, and confidence intervals; A/B testing.
- Correlation vs causation.

**Data handling**
- NumPy vectorisation and broadcasting; pandas indexing, grouping, merging, and reshaping.
- Exploratory data analysis and visualisation.
- Missing values and imputation; outliers.
- Categorical encoding; feature scaling and feature construction.
- Train, validation, and test splits. Data leakage.

*Laboratory:*
- Implement linear regression in NumPy, both by the normal equation and by gradient descent.
- Write an EDA report on a real dataset (for example, from [data.gov.in](https://www.data.gov.in/)) with five written findings.

### Unit 2: Classical machine learning (weeks 15–17, 39 hours)

**Supervised learning**
- Problem framing and baselines.
- Linear regression; gradient descent and its variants.
- Logistic regression and cross-entropy; regularisation (L1, L2).
- The bias–variance trade-off; cross-validation.

**Metrics**
- Regression: MAE, RMSE, R².
- Classification: confusion matrix, precision, recall, F1, ROC-AUC, PR-AUC; choosing thresholds.

**Models**
- k-nearest neighbours; naive Bayes.
- Decision trees; bagging and random forests; gradient boosting (XGBoost, LightGBM).
- Support vector machines (concept).
- Feature importance and SHAP values.

**Unsupervised learning**
- k-means and hierarchical clustering; DBSCAN.
- Principal component analysis.
- Anomaly detection.

**Practice**
- Hyperparameter search.
- scikit-learn pipelines and `ColumnTransformer`.
- Imbalanced data.
- Offline vs online metrics.

*Laboratory:*
- Implement logistic regression, a decision tree, k-means, and PCA from scratch in NumPy.
- Submit to the Kaggle competitions [Titanic](https://www.kaggle.com/competitions/titanic) and [House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques).

*Project 1 (week 17): an end-to-end tabular ML system on a real problem.*
1. EDA.
2. A scikit-learn pipeline.
3. Comparison of at least three models against a baseline, using cross-validation.
4. Error analysis and a model card.
5. A FastAPI inference service (from CRP-B0) in Docker, deployed with a simple web interface.

### Unit 3: Deep learning (weeks 18–20, 39 hours)

**Neural network foundations**
- The perceptron and multilayer networks.
- Backpropagation, built from scratch (micrograd).
- Activation and loss functions.
- PyTorch: tensors, autograd, modules, datasets and data loaders, the training loop.
- Optimisers (SGD, momentum, Adam/AdamW); initialisation.

**Training practice**
- Overfitting a single batch as a sanity check.
- Learning-rate schedules.
- Batch and layer normalisation; dropout and weight decay.
- Data augmentation; mixed precision.

**Convolutional networks and transfer learning**
- Convolution and pooling; residual networks.
- Transfer learning and fine-tuning of pretrained vision models.

**Sequences and attention**
- Embeddings; recurrent networks (concept and limitations).
- The attention mechanism.

| Week | Coverage |
|------|----------|
| 18 | micrograd lecture; fast.ai lessons 1–3 · *mid-course test* |
| 19 | fast.ai lessons 5 and 8 (from-scratch model; convolutions) |
| 20 | fast.ai lessons 4 and 7 (NLP; embeddings); 3Blue1Brown [Neural Networks](https://www.3blue1brown.com/topics/neural-networks) chapters on transformers and attention |

*Laboratory:*
- micrograd, coded along with the lecture.
- A multilayer network on MNIST in plain PyTorch.
- Fine-tune a pretrained image model on a custom dataset (≥ 90% accuracy).

### Unit 4: Transformers and large language models (weeks 21–22, 26 hours)

**Transformer foundations**
- Tokenisation (byte-pair encoding).
- The transformer architecture: self-attention, multi-head attention, positional encoding.
- Encoder, decoder, and encoder–decoder models.

**Pre-training and inference**
- The pre-training objective; scaling (concept).
- Decoding strategies: greedy, temperature, top-k, top-p.
- Context windows and the KV cache.

**Post-training and adaptation**
- Supervised fine-tuning and instruction tuning; preference optimisation (RLHF and DPO, concepts).
- Parameter-efficient fine-tuning (LoRA, QLoRA); quantisation.
- Sentence embeddings and semantic search.

**Evaluation and model choice**
- Evaluating language models: benchmarks vs task-specific evaluation; LLM-as-judge.
- Open-weight vs hosted models: cost, latency, and privacy.

*Laboratory:*
- Build a small GPT, coding along with the lecture.
- Fine-tune a small open model with LoRA on a custom instruction dataset (Hugging Face LLM Course, chapter 11).
- Build semantic search over 1,000 documents.

### Unit 5: Machine learning in production (weeks 23–24, 26 hours)

**Development**
- Experiment tracking (MLflow).
- Data and model versioning; reproducibility.
- Packaging and serving: batch vs online inference; latency vs throughput.

**Operations**
- Testing data and models; CI/CD for ML.
- Monitoring: data drift, concept drift, and performance decay.
- Shadow deployment and A/B testing; model registries.

**Responsibility**
- Fairness, explainability, and privacy.

*Project 2 (week 24): choose one.*
- **(a)** A fine-tuned language model for a specific task, compared against the base model and a prompted hosted model, with an evaluation suite.
- **(b)** A computer-vision service with transfer learning, error analysis, and an optimised inference API.

Both options require experiment tracking, a model card, a containerised API, CI, a drift report, and a public demo.

## 6. Assessment

| Component | Weight | Details |
|-----------|--------|---------|
| Continuous assessment | 20% | Laboratory submissions; Kaggle submissions |
| Mid-course test (week 18) | 15% | Units 1–2: written questions plus a 45-minute from-scratch implementation (for example, logistic regression with gradient descent) |
| Projects 1 and 2 | 30% | 15% each: correctness, evaluation rigour, engineering quality, documentation |
| End-course examination (week 24) | 35% | Part A (60 min, coding): implement two of k-means, softmax with cross-entropy, a single attention head, or a train/evaluate loop with F1. Part B (30-min viva): fifteen concept questions, including bias and variance, metric choice, ensembles, vanishing gradients, normalisation, attention, LoRA, fine-tuning vs retrieval, drift, and leakage. Part C (15 min): defence of Projects 1 and 2. |

## 7. Completion requirements

- Projects 1 and 2 deployed with public demos.
- All from-scratch implementations submitted.
- End-course examination ≥ 40%; overall ≥ 50%.
