---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---

My research focuses on developing trustworthy, interpretable, and robust artificial intelligence systems for intelligent transportation, autonomous mobility, and real-world decision-making. I work at the intersection of machine learning, deep learning, reinforcement learning, computer vision, natural language processing, digital twins, and explainable AI. A central objective of my research is to understand not only how well AI models perform, but also how reliably they generalize to unseen conditions, how their decisions can be explained, and how they can support safe and equitable outcomes.

At Southern Methodist University (SMU), I am currently working as a Graduate Research Assistant on PANORAMA, a **$1.2 million research project funded by the Federal Highway Administration (FHWA)**. Our research integrates computer vision, multi-object tracking, simulation-based digital twins, and deep reinforcement learning to develop and evaluate adaptive traffic signal control systems. We investigate the full process, from vehicle detection and traffic performance measurement to intelligent signal control, with particular attention to changing traffic demand, adverse weather, illumination, perception uncertainty, and fairness in traffic signal decisions.

Beyond transportation, my research includes explainable machine learning for electric vehicle range prediction and smart grid fraud detection, open-world cybersecurity and zero-day intrusion detection, natural language processing for product defects and vehicle safety complaints, and airline passenger traffic forecasting. Across these applications, I emphasize rigorous experimental validation, model interpretability, uncertainty assessment, and reproducible computational methods. My broader goal is to bridge AI methodology and practical engineering applications by developing data-driven systems that are accurate, transparent, and reliable under real-world operating conditions.

Learn more about our [FHWA-funded research project](/portfolio/#panorama), explore my [research publications](/publications/), or view my [open-source projects on GitHub](https://github.com/MZeeshan7474).

Vision-Based Traffic Monitoring
------
Cameras are an inexpensive way to count vehicles and measure queues, but detection accuracy changes with weather, lighting, and congestion. I compare computer vision models across these conditions and measure how detection errors carry through to the traffic statistics that agencies use.

Reinforcement Learning for Signal Control
------
I train deep reinforcement learning controllers for traffic signals and study how they behave when their inputs come from imperfect camera observations instead of perfect simulator data. This includes multi-agent methods for coordinating several intersections.

Digital Twins for Validation
------
Field testing of traffic systems is slow and costly. I build simulation testbeds in SUMO, CARLA, and Unity in which the true state of traffic is known, so that a vision system or a controller can be scored against ground truth under conditions that are hard to capture in the field.

Explainable Machine Learning
------
I use explainability methods such as SHAP and LIME to show why a model produced a result. I have applied this to electric vehicle range prediction and to fraud detection in smart grids, with attention to validation on vehicle groups and conditions the model has not seen.

Text Mining and Applied Machine Learning
------
My earlier and ongoing work includes defect discovery from consumer reviews and complaints, disaster damage assessment from social media posts, open-world intrusion detection with conformal prediction, and passenger demand forecasting for airline routes.

Selected Work
------
**Computer vision for traffic under adverse conditions.** Compared computer vision models for detecting traffic objects across a range of environmental conditions, to show where camera-based monitoring holds up and where it degrades. Published in *Transportation Research Record* (2026).

**A digital twin for checking camera-based traffic measures.** Built a simulation framework in which the true traffic state is known, so that vision-based performance measures can be validated systematically. Available as a preprint: *Trustworthy AI for Traffic Monitoring: A Digital-Twin Framework for Systematic Validation of Vision-Based Performance Analytics*.

**Vehicle safety complaints at scale.** Built a pipeline that screens about 2.2 million NHTSA consumer complaints down to 14,384 driver-assistance records, with a 2,000-complaint sample labeled by five annotators under a written protocol, and trained classifiers for failure types. Code is public on GitHub.

**Explainable prediction for electric vehicles.** Designed compact feature sets for predicting official EPA range, tested them with ablation and out-of-group validation, and built a second framework that translates range labels between regulatory test standards. Published in the *International Journal of Data Science and Analytics* and *Discover Vehicles* (2026).

**Intrusion detection that knows when it does not know.** Developed an open-world detector for zero-day network attacks that abstains on unfamiliar traffic using conformal prediction, calibrated to operational false-alarm limits. Published in the *Journal of Computer Virology and Hacking Techniques* (2026).

**Rule-based control versus learned control.** A series of open simulations that ask the same question in different settings: when does a learned policy beat a well-tuned rule? Covered so far: emergency vehicle signal corridors in SUMO, warehouse robot coordination, and knowledge sharing between racing agents.

Ongoing Work
------
**Research Assistant and Teaching Assistant**, Southern Methodist University, Dallas, TX (January 2024 to present)

*FHWA-funded project: Interpretable Context-Aware AI for Real-Time Intersection Detection and Signal Optimization*

* Lead technical development of a federally funded FHWA research project integrating computer vision, multi-object tracking, digital twins, and reinforcement learning.
* Engineer reusable Python workflows for model inference, object tracking, data processing, simulation control, experiment management, and interval-level validation.
* Design experiments across changing demand and adverse-weather conditions; translate results into peer-reviewed publications, presentations, reproducible code, and student demonstrations.

Preprint
------
* Z. Younas and K. Abdelghany, "Trustworthy AI for Traffic Monitoring: A Digital-Twin Framework for Systematic Validation of Vision-Based Performance Analytics," SSRN, 2026. [doi.org/10.2139/ssrn.7454776](https://doi.org/10.2139/ssrn.7454776)
