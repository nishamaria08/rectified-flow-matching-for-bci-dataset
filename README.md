# H&E to IHC Virtual Staining for Breast Cancer

## Overview

Immunohistochemistry (IHC) plays a central role in breast cancer diagnosis by revealing biomarker expression such as HER2. However, IHC staining is time-consuming, costly, and limited by tissue availability. In contrast, Hematoxylin and Eosin (H&E) staining is routinely available but provides only structural information.

This project investigates whether it is possible to **predict IHC images directly from H&E images**, with the goal of generating outputs that are both **structurally faithful** and **visually realistic**.

---

## Approach

We study this problem through a comparative analysis of different generative modelling paradigms:

| Method | Description |
|--------|-------------|
| **Pix2Pix** | Conditional GAN baseline for paired image-to-image translation |
| **ASP** | Contrastive learning-based method designed for histopathology |
| **Rectified Flow Matching (RFM)** | Flow-based approach modelling continuous transformations |
| **RFM + GAN (proposed)** | Hybrid model combining flow-based supervision with adversarial refinement |

The aim is not only to compare performance, but to understand the **strengths and limitations of each approach**, and how they relate to the underlying objectives of the task.

## Model Architecture
![RFM+GAN Architecture](assets/rfmgan.png)

The proposed model integrates **Rectified Flow Matching (RFM)** with an adversarial refinement stage in order to jointly model structural consistency and visual realism.

The architecture is composed of two sequential components.

First, the **RFM module** takes an H&E image as input and learns a continuous mapping towards the corresponding IHC image. This mapping is formulated as a deterministic trajectory between the source and target domains, which encourages stable training and preserves the underlying tissue morphology.

Second, the output of the RFM module is passed to an **adversarial refinement stage**. A discriminator is trained to distinguish between real IHC images and generated outputs, while the generator refines the RFM predictions to produce more realistic staining patterns and textures.

The overall training objective combines complementary losses:
- a **flow matching loss**, which enforces structural alignment between H&E and IHC  
- an **adversarial loss**, which promotes distributional realism  
- a **perceptual loss (LPIPS)**, which improves visual similarity at a feature level  

This design allows the model to leverage the stability and structure of flow-based learning while compensating for its lack of realism through adversarial supervision.


## Key Insight

The experiments highlight a consistent trade-off between **structural fidelity** and **perceptual realism**. Flow-based models such as RFM are effective at preserving global morphology and maintaining structural consistency, whereas adversarial approaches are better suited to modelling realistic texture and staining patterns.

Although RFM provides a stable and well-structured mapping between H&E and IHC domains, it lacks the inductive bias necessary to reproduce realistic staining distributions. In contrast, GAN-based models improve visual realism but may introduce inconsistencies in the underlying tissue structure.

These observations motivate a hybrid approach that combines the strengths of both paradigms, using RFM to enforce structural alignment and adversarial refinement to enhance realism.


---

## Repository Structure
```text
he2ihc-breast-cancer/
├── RFM/
│   ├── RFM.ipynb
│   └── RFM_proxyexp.ipynb
├── RFMandGAN/
│   └── RFMandGAN.ipynb
├── assets/
│   └── rfmgan.png
├── baseline/
│   ├── ASP_Baseline.ipynb
│   └── Pix2pix GAN.ipynb
├── .gitignore
└── README.md
```

## Results Summary

The results show that no single modelling paradigm is sufficient on its own:

- Pix2Pix achieves strong reconstruction but produces overly smooth outputs  
- ASP improves perceptual features but lacks consistency  
- RFM preserves structure but fails to model realistic staining  
- **RFM + GAN provides the most balanced performance**, improving realism while maintaining structural alignment  

---
