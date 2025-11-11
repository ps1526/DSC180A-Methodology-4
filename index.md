# Methodology Assignment 4

**Name:** Pranav Singh 
**Email:** prs007@ucsd.edu

**Section:** A12  
**Mentor:** Professor Yian Ma

---

## Reflection Questions

### **1. What is the most interesting topic covered in your domain this quarter?**

The most interesting topic has been understanding how uncertainty quantification can be integrated directly into model parameters through Bayesian methods, specifically BLoB (Bayesian Low-Rank Adaptation). Rather than treating model weights as fixed point estimates, BLoB treats adapter matrices as probability distributions, enabling the model to express uncertainty about its own predictions. This is particularly fascinating because it makes Bayesian neural networks tractable for large language models by only applying Bayesian principles to the small adapter matrices rather than the entire model, reducing what would normally be computationally prohibitive to just 3-13% memory overhead.

### **2. Describe a potential investigation you would like to pursue for your Quarter 2 Project.**

I would like to extend our investigation of noise distributions to open-ended question-answering tasks, where we hypothesize Laplace noise will demonstrate clearer advantages. Our Q1 results showed that for close-ended multiple-choice questions, the performance differences between Gaussian and Laplace noise were relatively small and dataset-dependent. However, open-ended generation tasks may benefit more from Laplace's heavier tails, which could better capture the uncertainty in long-form text generation. This would involve testing on datasets like TruthfulQA or BioASQ, measuring uncertainty through metrics like semantic entropy across multiple generated responses, and analyzing whether Laplace noise helps models abstain from answering when they lack knowledge rather than producing confident but incorrect responses.

### **3. What is a potential change you'd make to the approach taken in your current Quarter 1 Project?**

One significant improvement would be to investigate adaptive noise distributions that vary based on the uncertainty characteristics of different layers or task types. Currently, we apply either Gaussian or Laplace noise uniformly across all adapter parameters, but different parts of the model may have different uncertainty profiles. We could implement a learned gating mechanism that selects between noise distributions (or even mixtures) based on the input characteristics or layer position. Additionally, we could explore other heavy-tailed distributions beyond Laplace, such as Student-t distributions with learnable degrees of freedom, which would allow the model to adaptively choose how heavy the tails should be during training.

### **4. What other techniques would you be interested in using in your project?**

I'm interested in exploring several complementary approaches:
- **Ensemble methods**: Combining multiple BLoB adapters trained with different noise distributions or random seeds to see if ensembling improves both accuracy and calibration beyond single-model approaches
- **Conformal prediction**: Integrating our probabilistic predictions with conformal inference to provide distribution-free uncertainty guarantees, which would give us rigorous coverage guarantees without assuming specific noise distributions
- **Active learning**: Using our uncertainty estimates to identify which examples would be most valuable for additional fine-tuning, potentially creating a curriculum where the model learns from examples where it's most uncertain
- **Uncertainty decomposition**: Distinguishing between epistemic uncertainty (reducible through more data/training) and aleatoric uncertainty (inherent ambiguity), which would help us understand when model uncertainty reflects knowledge gaps versus genuinely ambiguous questions