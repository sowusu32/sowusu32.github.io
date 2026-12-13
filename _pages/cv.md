---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D. in Mathematics (Applied and Industrial Mathematics), New Mexico Institute of Mining and Technology, Socorro, NM, 2024 to present
* M.S. in Mathematics (Applied Mathematics concentration), University of New Mexico, Albuquerque, NM, 2023
* B.Sc. in Mathematics, Kwame Nkrumah University of Science and Technology (KNUST), Kumasi, Ghana, 2020

Research experience
======
* **Graduate Researcher**, Applied Mathematics & Data Modeling, New Mexico Institute of Mining and Technology (January 2024 to present)
  * Develop and validate finite-difference and IMEX algorithms in Python and MATLAB for Cahn-Hilliard and phase-field crystal models, comparing accuracy, convergence, numerical stability and computational cost against benchmark methods
  * Co-authored a peer-reviewed *AIMS Mathematics* study comparing a Tri-Harmonic Modified (THM) solver with scalar auxiliary variable (SAV) schemes
  * Build MATLAB workflows for damped wave models, comparing analytical and numerical solutions under different initial and boundary conditions

* **Master's Thesis Researcher**, Computational & Applied Mathematics, University of New Mexico (August 2021 to December 2023)
  * Improved rational approximation of near-to-far propagation kernels for the 3D wave equation using the Alpert-Greengard-Hagstrom algorithm; evaluated approximation accuracy and kernel compression up to multipole order 64

* **Research & Quality Control Intern**, Ghana Cocoa Board (COCOBOD), Ghana (2016 to 2020, seasonal)
  * Analyzed agricultural datasets on hand pollination and pruning in the Quality Control Division, applying mathematical and statistical modeling to crop-yield and resource-allocation questions
  * Supported field-experiment design, standardized data-collection protocols and quality-control procedures

Current research (work in progress)
======
* **Damped Wave Model of the Lightning Return Stroke**, with Dr. Saulo Orizaga, New Mexico Tech, 2026 to present. Ongoing work on an analytical Fourier-series solution of the damped wave (telegrapher's) equation for the lightning channel potential, implemented in MATLAB and checked against exact solutions. Not yet published.

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Projects
======
* **Time-Series Forecasting & Model Validation (R)**, New Mexico Tech, Fall 2026. An AR(1) model of annual changes in the Albuquerque Housing Price Index achieved about 34% lower RMSE than a random-walk baseline on held-out years (2006-2019).
* **Image Processing & Geometric Feature Extraction (MATLAB)**, New Mexico Tech, Fall 2026. Segmentation and rule-based shape classification using Otsu thresholding, morphological filtering and region properties.

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Skills
======
* **Applied statistics & predictive modeling:** regression, classification, hypothesis testing, time-series analysis, autoregressive forecasting, model evaluation (MAE, RMSE)
* **Programming:** Python (pandas, NumPy, SciPy, Matplotlib, scikit-learn, TensorFlow, Keras, py-pde), R, MATLAB, Git/GitHub, Linux/Unix, LaTeX/Overleaf
* **Numerical methods:** numerical optimization, linear algebra, finite-difference and spectral methods, IMEX time stepping, convergence and stability analysis, rational approximation
* **Data preparation & visualization:** data cleaning, feature engineering, image segmentation, geometric feature extraction, technical visualization

Leadership and affiliations
======
* President, Pentecost Students and Associates (PENSA), New Mexico Tech (2024 to present)
* Member, Society for Industrial and Applied Mathematics (SIAM)
* Member, American Mathematical Society (AMS)
* Member, American Institute of Mathematical Sciences (AIMS)
