# H&E to IHC Virtual Staining for Breast Cancer

## Overview

Immunohistochemistry (IHC) plays a central role in breast cancer diagnosis by revealing biomarker expression such as HER2. However, IHC staining is time-consuming, costly, and limited by tissue availability. In contrast, Hematoxylin and Eosin (H&E) staining is routinely available but provides only structural information.

This project investigates whether it is possible to **predict IHC images directly from H&E images**, with the goal of generating outputs that are both **structurally faithful** and **visually realistic**.

---

## Approach

We study this problem through a comparative analysis of different generative modelling paradigms:

- **Pix2Pix** — a conditional GAN baseline for paired image translation  
- **ASP** — a contrastive learning-based method designed for histopathology  
- **Rectified Flow Matching (RFM)** — a flow-based approach modelling continuous transformations  
- **RFM + GAN (proposed)** — a hybrid model combining flow-based supervision with adversarial refinement  

The aim is not only to compare performance, but to understand the **strengths and limitations of each approach**, and how they relate to the underlying objectives of the task.

## Model Architecture

### Overview

The proposed model combines **Rectified Flow Matching (RFM)** with **adversarial refinement** to balance structural consistency and visual realism.

The pipeline consists of two main components:

1. **RFM Module**  
   - Takes an H&E image as input  
   - Learns a continuous transformation towards the corresponding IHC image  
   - Provides strong structural alignment and stable training  

2. **Adversarial Refinement (GAN)**  
   - Takes the RFM output as input  
   - Refines texture and staining patterns  
   - Encourages outputs to match the distribution of real IHC images  

---

### Architecture Diagram

![RFM+GAN Architecture](assets/rfmgan.png)

---

### Description

- The RFM module models the transformation as a **deterministic trajectory** between source (H&E) and target (IHC)
- The GAN discriminator is trained to distinguish:
  - real IHC images  
  - generated IHC images (from RFM)

- The final objective combines:
  - **flow matching loss** (structure)
  - **adversarial loss** (realism)
  - **perceptual loss (LPIPS)** (visual similarity)


---

## Key Insight

The experiments reveal a consistent trade-off between:

- **Structural fidelity** (captured well by flow-based models such as RFM)  
- **Perceptual realism** (captured well by adversarial training)  

While RFM provides a stable and structured mapping between H&E and IHC, it lacks the inductive bias required to generate realistic staining patterns. Conversely, GAN-based models improve realism but may compromise structural consistency.

This motivates the proposed hybrid approach which is combining **RFM for structure** with **GAN-based refinement for realism**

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
