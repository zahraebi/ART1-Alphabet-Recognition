# Unsupervised Alphabet Recognition using ART1 Neural Networks

## 1. Project Overview
This project implements an **Adaptive Resonance Theory (ART1)** network to solve the **Stability-Plasticity Dilemma** in pattern recognition. The network acts as a self-organizing vector classifier, designed to learn and cluster binary representations of the alphabet (A-T) in an $8 \times 8$ grid.

The study evaluates the network's ability to create stable categories and its resilience when presented with noisy inputs (10% and 25% noise).

## 2. Technical Methodology
### Core Architecture
* **Comparison Layer (F1) & Recognition Layer (F2):** The network utilizes a winner-take-all interaction to identify the best-matching prototype.
* **The 2/3 Rule:** Ensures stability by requiring at least two of three inputs (vector X, top-down feedback, and gain control) to be active for neuron firing.

### Key Parameter: Vigilance ($\rho$)
The **Vigilance Parameter** controls the grain of clustering:
* **Low Vigilance ($\rho=0.3$):** Leads to coarse categories and higher generalization (grouping many letters into few clusters).
* **Medium Vigilance ($\rho=0.5$):** Leads to make more categories with less generalization.
* **High Vigilance ($\rho=0.95$):** Leads to fine distinction, often treating even minor noise as a reason to create a new category.

## 3. Performance Analysis
* **Clean Pattern Recall:** High vigilance ($\rho=0.95$) successfully separated individual patterns, while low vigilance caused significant pattern erosion due to excessive "AND" operations.
* **Noise Robustness:** At $\rho=0.5$ and 10% noise, the network maintained stability for several letters but created hybrid "noisy clusters" as noise increased to 25%.
* **Stability-Plasticity Balance:** The experiments demonstrated that moderate vigilance ($\rho=0.5$) offers the best balance between recognizing familiar patterns and adapting to new ones.

## 4. Visualizations

### Input Dataset (Letters A-T)
*Binary 8 x 8  pixel grids used for training the ART1 network.*
<img width="929" height="779" alt="image" src="https://github.com/user-attachments/assets/bcfe0822-6f50-4768-bf9b-c4ff0b976c1b" />


### Impact of Vigilance Tuning
*Comparison of cluster formation at different vigilance levels (0.3%, 0.5%, 0.95%).*

  o	ART1 Network | Vigilance = 0.3 |Noise = 0%
  <img width="1020" height="473" alt="image" src="https://github.com/user-attachments/assets/334517be-1174-4342-8bd8-e84238412840" />
   <img width="1028" height="141" alt="image" src="https://github.com/user-attachments/assets/f226454d-47ce-4106-8a61-2f30e938e91c" />
<img width="1026" height="293" alt="image" src="https://github.com/user-attachments/assets/17b5f24b-ce93-45d4-bd95-2e6ce1a8b5e2" />
<img width="1022" height="288" alt="image" src="https://github.com/user-attachments/assets/82529bda-01b0-4335-9936-1152f7d175d8" />
<img width="1018" height="290" alt="image" src="https://github.com/user-attachments/assets/0be9b231-8146-4131-b5f9-2d7ba9d5a024" />
<img width="1020" height="288" alt="image" src="https://github.com/user-attachments/assets/e739fdd8-246e-42e0-b782-fb26c404a4c6" />
<img width="1010" height="287" alt="image" src="https://github.com/user-attachments/assets/1639acf7-e9e2-437e-8c40-3f9c114e308a" />
<img width="1010" height="284" alt="image" src="https://github.com/user-attachments/assets/53d7e4a1-66a6-4e6c-9edf-00688cfae2d8" />
<img width="1009" height="286" alt="image" src="https://github.com/user-attachments/assets/2256c042-e3c2-4af4-9b34-bf993bf554c3" />
<img width="1026" height="291" alt="image" src="https://github.com/user-attachments/assets/218b2f29-cd0e-4bb1-8787-3a9144a4b673" />

<img width="1007" height="319" alt="image" src="https://github.com/user-attachments/assets/3f7afbc8-7df3-4848-9db6-38511b7ec674" />


---
> **Academic Integrity Note:** The original source code is maintained in a private repository to comply with university policies. This public repository showcases analytical methodologies, parametric studies, and experimental outcomes.
