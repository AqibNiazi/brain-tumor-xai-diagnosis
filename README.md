<div align="center">

# 🧠 NeuraScan

### Explainable Deep Learning for Brain Tumor MRI Classification

*One model, three explanation methods, one deployable system.*

![PyTorch](https://img.shields.io/badge/PyTorch-2.3-EE4C2C?logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

[**Live Demo**](https://brain-tumor-xai-diagnosis.vercel.app/) · [**Training Notebook**](https://www.kaggle.com/code/maqibniazi/brain-tumor-detection) · [**Dataset**](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)

</div>

> **Research use only.** NeuraScan is an academic prototype. It is not a medical device and must not inform clinical decisions.

---

## Summary

NeuraScan classifies brain MRI slices into four categories (glioma, meningioma, pituitary tumor, no tumor) using a fine-tuned ResNet50, and explains each prediction with **Grad-CAM, LIME, and SHAP** applied to the same model and the same input. The explanations are served through a public web demo, so the model's reasoning can be inspected without writing code.

## Motivation

Classification accuracy on public brain-MRI benchmarks is already high. The harder open question is **trust**: a clinician or researcher cannot act on a prediction without knowing which image evidence produced it. Saliency methods address this, but each makes different assumptions (gradients, local perturbation, Shapley attribution) and can disagree. Studying them side by side on one model is more informative than reporting any single method.

## Existing Work vs. This Project

| | Existing (used, not claimed) | Contribution of this project |
|---|---|---|
| **Backbone** | ResNet50 architecture and ImageNet weights (He et al., 2016) | Fine-tuning for 4-class MRI classification |
| **Explanation methods** | Grad-CAM, LIME, SHAP algorithms (original authors; LIME and SHAP via their libraries) | Applying all three to one model and input for direct comparison |
| **Data** | Public Kaggle dataset by M. Nickparvar | Not modified or redistributed |
| **Tooling** | Each XAI library works in isolation | Making them work together on ResNet50 (see below) |
| **Delivery** | Typically notebook-only | Real-time Grad-CAM served through an API and web interface |

## My Contributions

1. **Unified three-method XAI pipeline.** Grad-CAM, LIME, and SHAP run on a single fine-tuned ResNet50, enabling qualitative comparison of *where* each method says the evidence lies.
2. **Diagnosis and resolution of library incompatibilities.** Gradient-based explainers failed on stock ResNet50 for three separate reasons, each of which I traced and fixed:
   - In-place operations (`ReLU(inplace=True)` and the residual `out += identity`) broke backward hooks. Fixed by switching to out-of-place equivalents before model construction.
   - SHAP `DeepExplainer` raised BatchNorm tensor-size errors. Fixed by using `GradientExplainer`.
   - Stale hooks from earlier explainers corrupted later ones. Fixed by guaranteed hook removal and a documented execution order (Grad-CAM → LIME → SHAP).
3. **From notebook to usable system.** Grad-CAM is exposed through a REST API with a web front end, deployed on free-tier CPU hosting, so results can be reproduced and shown without a GPU.
4. **Open and reproducible.** Code, trained pipeline notebook, and live demo are public.

## Method

```
MRI slice ─► Resize 224×224 ─► ImageNet normalisation ─► ResNet50 (fine-tuned) ─► class probabilities
                                                              │
                                  ┌───────────────────────────┼───────────────────────────┐
                               Grad-CAM                      LIME                        SHAP
                          (gradient heatmap)        (superpixel surrogate)        (Shapley attribution)
```

| Component | Setting |
|---|---|
| Backbone | ResNet50, ImageNet-pretrained, final layer replaced with 4-way linear head, all layers fine-tuned |
| Optimisation | Adam, learning rate 1e-4, 10 epochs, cross-entropy loss |
| Augmentation | Random horizontal flip and rotation |
| Grad-CAM | Last convolutional block; $L^c = \mathrm{ReLU}\big(\sum_k \alpha_k^c A^k\big)$, with $\alpha_k^c = \frac{1}{Z}\sum_{i,j}\frac{\partial y^c}{\partial A^k_{ij}}$ |
| LIME / SHAP | Run in the training notebook (offline). Only Grad-CAM is served in the live demo for latency reasons |

**Data:** 7,023 MRI images (glioma 1,621 · meningioma 1,645 · pituitary 1,757 · no tumor 2,000) from the public [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) by Masoud Nickparvar (Kaggle, 2021), compiled from public sources listed on the dataset page.

## Results

Evaluated on the held-out test split of the dataset above.

| Metric | Value |
|---|---|
| **Overall accuracy** | **96.4%** |
| F1: Glioma / Meningioma / Pituitary / No tumor | 97.1% / 94.2% / 98.3% / 96.8% |

Meningioma has the lowest F1, plausibly due to its morphological variability and visual overlap with other classes.

![Confusion matrix](screenshots/confusion_matrix.png)

### Explanation comparison

![Grad-CAM vs LIME vs SHAP on the same scan](screenshots/xai_comparison.png)

### Web demo

![Prediction with Grad-CAM overlay](screenshots/gradcam_result.png)

## Limitations

- **Single dataset, no external validation.** Performance on other scanners, sites, or protocols is unknown.
- **Possible optimistic estimates.** The public dataset aggregates several sources and does not expose patient identifiers, so a patient-level train/test split cannot be guaranteed.
- **Qualitative explanation analysis.** Explanations are compared visually; no quantitative faithfulness metrics are reported yet.
- **2D slices only.** No volumetric context.
- **Not clinically validated.**

## Future Work

- Quantitative XAI evaluation (deletion/insertion curves, localisation against tumor annotations where available)
- Cross-dataset and patient-level evaluation
- Predictive uncertainty (e.g., Monte Carlo Dropout)
- Reader study with radiologists on explanation usefulness
- 3D / volumetric models

## Reproducing

1. Open the [training notebook](https://www.kaggle.com/code/maqibniazi/brain-tumor-detection) on Kaggle and attach the dataset linked above.
2. Run cells **in order**. The in-place patches must precede model creation, and SHAP must run after Grad-CAM hooks are removed.

Full source, including the API and web interface: this repository.

## Citation

```bibtex
@software{javed2026neurascan,
  author = {Javed, Muhammad Aqib},
  title  = {NeuraScan: Explainable Deep Learning for Brain Tumor MRI Classification},
  year   = {2026},
  url    = {https://github.com/AqibNiazi/brain-tumor-xai-diagnosis}
}
```

## References

- He, K., Zhang, X., Ren, S., Sun, J. (2016). Deep residual learning for image recognition. *CVPR*.
- Selvaraju, R. R., et al. (2017). Grad-CAM: Visual explanations from deep networks via gradient-based localization. *ICCV*.
- Ribeiro, M. T., Singh, S., Guestrin, C. (2016). "Why should I trust you?": Explaining the predictions of any classifier. *KDD*.
- Lundberg, S. M., Lee, S.-I. (2017). A unified approach to interpreting model predictions. *NeurIPS*.
- Nickparvar, M. (2021). Brain Tumor MRI Dataset. Kaggle.

## License

MIT. See [LICENSE](LICENSE). The dataset remains under its original author's terms.

<div align="center">

**Muhammad Aqib Javed** · [GitHub](https://github.com/AqibNiazi)

</div>
