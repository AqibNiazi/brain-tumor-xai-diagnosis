<div align="center">

# 🧠 NeuraScan

### Explainable Deep Learning for Brain Tumor MRI Classification

*One fine-tuned model, three explanation methods, and a deployable research prototype.*

[![PyTorch](https://img.shields.io/badge/PyTorch-2.3-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[**Live Demo**](https://brain-tumor-xai-diagnosis.vercel.app/) · [**Training Notebook**](https://www.kaggle.com/code/maqibniazi/brain-tumor-detection) · [**Dataset**](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)

</div>

> **Research prototype only.** NeuraScan is not a medical device and must not be used for diagnosis, treatment decisions, or clinical care.

## Overview

NeuraScan is a deep-learning prototype for classifying 2D brain MRI images into four dataset labels: **glioma, meningioma, pituitary tumor, and no tumor**. It uses a fine-tuned ResNet50 and investigates three post-hoc explanation approaches—**Grad-CAM, LIME, and SHAP**—on model predictions.

The project combines model development, qualitative explanation inspection, an initial perturbation-based Grad-CAM evaluation, and a deployed demonstration. It is an educational and exploratory project, not a clinically validated system.

![NeuraScan architecture](assets/research_figures/neurascan_architecture.png)

## Research motivation and questions

High classification performance alone does not establish that a model relies on appropriate image evidence or will generalize to new clinical settings. NeuraScan explores the following questions:

1. How does a fine-tuned ResNet50 classify the four labels in the selected public MRI dataset split?
2. How do gradient-based (Grad-CAM), perturbation-based (LIME), and Shapley-based (SHAP) explanations differ when applied to the same model?
3. How does the model's target-class probability change when pixels ranked highly by Grad-CAM are removed or inserted?
4. What limitations become visible when inspecting class-wise errors, confidence, and explanation maps?

These are exploratory questions. The current experiments do not establish clinical validity, causal explanations, or generalization to independent hospitals or scanners.

## Dataset and samples

The project uses the public [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) by Masoud Nickparvar. The dataset contains four directory labels. The exact sample counts and split used for each reported experiment should be taken from the corresponding notebook run; do not assume that the dataset's published total and the notebook's evaluated split are interchangeable.

![Representative MRI samples](assets/research_figures/dataset_representative_samples.png)

![Dataset class distribution](assets/research_figures/dataset_class_distribution.png)

**Data-splitting caveat:** The public dataset aggregates images from multiple sources and does not provide reliable patient identifiers for a patient-level split. Therefore, patient-level independence cannot be guaranteed, and possible source or patient leakage remains a limitation.

## Method

1. Resize MRI images to 224 × 224.
2. Apply ImageNet normalization.
3. Pass the image through a fine-tuned ImageNet-pretrained ResNet50.
4. Produce four-class logits and softmax probabilities.
5. Generate post-hoc explanations using Grad-CAM, LIME, and SHAP in the research notebook.
6. Serve the prediction and Grad-CAM visualization through the web application.

| Component | Implementation |
|---|---|
| Backbone | ResNet50, ImageNet-pretrained, four-output classification head |
| Optimizer | Adam |
| Learning rate | 1e-4 |
| Training duration | 10 epochs in the documented notebook run |
| Loss | Cross-entropy |
| Augmentation | Random horizontal flip and rotation |
| Grad-CAM | Last convolutional block |
| LIME | Superpixel-based local surrogate explanation |
| SHAP | GradientExplainer |
| Deployment | React frontend and FastAPI inference API |

LIME and SHAP are run offline in the notebook. The deployed demo currently exposes Grad-CAM; it does not provide all three explanation methods in real time.

## Experimental results

### Held-out test-set classification

The confusion matrix below contains 1,600 evaluated examples: 400 per class. It yields **1,528 correct predictions and 72 errors**, corresponding to **95.50% accuracy** for this specific evaluation output.

![Confusion matrices](assets/research_figures/confusion_matrices.png)

The row-normalized matrix shows recall by true class. In this evaluation, glioma has the lowest recall (83.75%); 40 glioma examples were predicted as meningioma and 24 as no tumor. This error pattern deserves investigation rather than being hidden by the overall accuracy.

| True class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Glioma | 1.000 | 0.838 | 0.912 | 400 |
| Meningioma | 0.900 | 0.993 | 0.944 | 400 |
| No tumor | 0.943 | 0.995 | 0.968 | 400 |
| Pituitary | 0.990 | 0.995 | 0.993 | 400 |

Values are calculated from the displayed 4 × 4 confusion matrix. They are rounded to three decimal places. The accuracy and class-wise values should be regenerated together whenever the test predictions or checkpoint change.

![Per-class performance](assets/research_figures/per_class_performance.png)

### Training behavior

The following curves show training loss and training accuracy over the recorded ten epochs. They are training metrics only; no validation curve is shown here.

![Training loss and accuracy](assets/research_figures/training_loss_and_accuracy.webp)

### Prediction confidence and errors

The confidence distribution is a diagnostic view of the maximum softmax probability for correct and incorrect predictions. High softmax confidence should not be interpreted as calibrated certainty. In particular, confident errors motivate future calibration and uncertainty evaluation.

![Prediction confidence](assets/research_figures/prediction_confidence.png)

Representative misclassified examples can help identify confusing cases and guide follow-up analysis. They do not establish why the model made an error.

![Misclassified examples](assets/research_figures/misclassified_examples.png)

## Explainability analysis

### Grad-CAM examples

Each panel shows an input MRI, the Grad-CAM heatmap, and the heatmap overlaid on the original scan. These maps indicate regions that influence the selected model score under Grad-CAM; they are not tumor segmentations or proof that the model attends to clinically meaningful tissue.

![Grad-CAM example 1](assets/research_figures/gradcam_case_01_glioma.webp)

![Grad-CAM example 2](assets/research_figures/gradcam_case_02_glioma.webp)

![Grad-CAM example 3](assets/research_figures/gradcam_case_03_glioma.webp)

### Comparing Grad-CAM, LIME, and SHAP

The notebook applies three explanation methods to the same model and input. The methods have different definitions and output representations, so visual similarity should not be treated as proof of explanation correctness or agreement. Include the generated side-by-side comparison here when the corresponding same-image Grad-CAM, LIME, and SHAP panel is available:

<!-- Add a same-input, three-method comparison image here:
![Grad-CAM, LIME and SHAP comparison](assets/research_figures/xai_gradcam_lime_shap_comparison.png)
-->

### Grad-CAM perturbation probe: deletion and insertion

A small exploratory experiment ranks pixels by Grad-CAM attribution and measures the model's probability for its originally predicted class as highly ranked pixels are progressively removed (deletion) or restored (insertion).

![Grad-CAM deletion and insertion curves](assets/research_figures/gradcam_deletion_insertion.png)

The plotted AUCs are descriptive results for the selected examples and the chosen zero-valued baseline in normalized input space. They are not directly comparable across studies unless preprocessing, baseline, ranking, perturbation schedule, and aggregation are standardized. The current probe uses at most one correctly classified example per class, so it is a small qualitative/diagnostic experiment—not a statistically powered benchmark. A high insertion AUC or low deletion AUC alone does not establish clinical faithfulness.

## Web application

The deployed application demonstrates inference and a Grad-CAM overlay. LIME and SHAP remain notebook-based analyses.

![Live demo prediction](assets/research_figures/live_demo_prediction_gradcam.webp)

[Open the live NeuraScan demo](https://brain-tumor-xai-diagnosis.vercel.app/)

## Contributions and engineering work

1. **Unified XAI workflow:** applying Grad-CAM, LIME, and SHAP to one fine-tuned classifier and input for side-by-side inspection.
2. **Library compatibility debugging:** addressing in-place operations that interfere with gradient hooks, using SHAP GradientExplainer after DeepExplainer compatibility issues, and removing hooks reliably between explanation runs.
3. **Notebook-to-demo deployment:** exposing ResNet50 prediction and Grad-CAM through an API and web interface.
4. **Evaluation transparency:** reporting the confusion matrix, class-wise metrics, representative errors, and an initial perturbation-based explanation probe, alongside limitations.

The backbone, explanation algorithms, and public dataset are established resources. The project contribution is their integration, implementation, evaluation, and deployment—not a claim to have invented ResNet50, Grad-CAM, LIME, or SHAP.

## Limitations and threats to validity

- **No external validation:** performance on independent datasets, institutions, scanners, and acquisition protocols is unknown.
- **Patient-level separation is unverified:** patient identifiers are not available to guarantee independent patients across splits.
- **Potential dataset/source bias:** public images may contain source-specific characteristics or artifacts.
- **2D slice classification:** the system does not model full 3D volume context.
- **Explanations are not ground-truth localization:** no expert tumor masks or reader study are included.
- **Small perturbation probe:** deletion/insertion results use a limited number of examples and a particular baseline; broader evaluation is needed.
- **Confidence is not calibration:** softmax probabilities have not been shown to be calibrated.
- **No clinical validation:** no prospective study, clinical workflow assessment, or radiologist evaluation has been performed.

## Future work

1. Evaluate Grad-CAM, LIME, and SHAP with a consistent quantitative protocol, multiple examples per class, and suitable baselines.
2. Compare model architectures under matched data splits and training protocols.
3. Test robustness to controlled changes in brightness, contrast, noise, and image acquisition.
4. Evaluate on an independent external dataset with documented provenance.
5. Investigate calibration and uncertainty estimation.
6. Where annotations are available, evaluate localization against expert tumor masks.
7. Explore patient-level and volumetric evaluation where suitable metadata and data are available.
8. Conduct a reader study before making claims about usefulness to clinicians.

## Reproducibility

1. Open the [Kaggle training notebook](https://www.kaggle.com/code/maqibniazi/brain-tumor-detection).
2. Attach the dataset from the [dataset page](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset).
3. Run notebook cells in order. Model patches must be applied before model construction; explanation hooks should be removed between methods.
4. Record the checkpoint, split, random seed, package versions, and evaluation outputs when reproducing metrics.
5. The additional research-figure cells use the trained model and saved predictions where available; they do not require retraining if the required runtime objects or saved artifacts are already loaded.

## References

- He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep residual learning for image recognition. *CVPR*.
- Selvaraju, R. R., et al. (2017). Grad-CAM: Visual explanations from deep networks via gradient-based localization. *ICCV*.
- Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). “Why should I trust you?” Explaining the predictions of any classifier. *KDD*.
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *NeurIPS*.
- Nickparvar, M. (2021). Brain Tumor MRI Dataset. Kaggle.

## Citation

```bibtex
@software{javed2026neurascan,
  author = {Javed, Muhammad Aqib},
  title  = {NeuraScan: Explainable Deep Learning for Brain Tumor MRI Classification},
  year   = {2026},
  url    = {https://github.com/AqibNiazi/brain-tumor-xai-diagnosis}
}
```

## License

MIT. See [LICENSE](LICENSE). The dataset remains subject to its original author's terms.

<div align="center">

**Muhammad Aqib Javed** · [GitHub](https://github.com/AqibNiazi)

</div>
