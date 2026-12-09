---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a PhD candidate in the Lyle School of Engineering at Southern Methodist University in Dallas, Texas, advised by Dr. Khaled Abdelghany. I build and test machine learning systems for transportation: cameras that measure traffic, reinforcement learning controllers that time signals, and simulations that check whether either one can be trusted before it reaches a real intersection.

My dissertation, *An Integrated Computer Vision and Machine Learning Framework for Adaptive Signal Control with an Equity Perspective*, connects these pieces into one pipeline. Outside the dissertation, I publish on explainable machine learning for electric vehicles, smart grids, network security, and text mining.

At a Glance
======

- **9 peer-reviewed journal articles**, 7 of them as first or sole author
- Published in *Transportation Research Record*, *Expert Systems with Applications*, *Energy Reports*, and five Springer Nature journals
- **Reviewer** for the IEEE Open Journal of Intelligent Transportation Systems, with more than 18 manuscripts reviewed
- **4 open-source simulation projects** on GitHub, covering traffic signals, warehouse robots, multi-agent racing, and vehicle safety complaints
- Two master's degrees, in Computer Science (Data Science) and in Information Technology

Technical Focus
======

**Reinforcement Learning.** Deep and multi-agent reinforcement learning (DQN, MADDPG, MAPPO, QMIX) for traffic signal control, autonomous driving, robot coordination, and drone fleet routing.

**Computer Vision.** Vehicle detection with YOLOv11 and multi-object tracking with ByteTrack, DeepSORT, StrongSORT, BoT-SORT, Deep OC-SORT, and Hybrid-SORT for traffic monitoring, evaluated under rain, snow, and low light.

**Digital Twin Simulation.** Simulation testbeds in SUMO, CARLA, and Unity for validating vision-based traffic measurements against known ground truth.

**Explainable AI.** SHAP and LIME analysis so that model predictions can be inspected and questioned, applied to electric vehicle range prediction and smart grid fraud detection.

**Natural Language Processing.** Text mining with BERT and related models for product and vehicle defect discovery and for disaster damage assessment from social media.

**Reliable Evaluation.** Held-out group validation, ablation studies, paired comparisons with confidence intervals, and conformal prediction, so that reported gains hold on data the model has not seen.

Selected Work
======

**Computer vision for traffic under adverse conditions.** Compared computer vision models for detecting traffic objects across a range of environmental conditions, to show where camera-based monitoring holds up and where it degrades. Published in *Transportation Research Record* (2026).

**A digital twin for checking camera-based traffic measures.** Built a simulation framework in which the true traffic state is known, so that vision-based performance measures can be validated systematically. Available as a preprint: *Trustworthy AI for Traffic Monitoring: A Digital-Twin Framework for Systematic Validation of Vision-Based Performance Analytics*.

**Vehicle safety complaints at scale.** Built a pipeline that screens about 2.2 million NHTSA consumer complaints down to 14,384 driver-assistance records, with a 2,000-complaint sample labeled by five annotators under a written protocol, and trained classifiers for failure types. Code is public on GitHub.

**Explainable prediction for electric vehicles.** Designed compact feature sets for predicting official EPA range, tested them with ablation and out-of-group validation, and built a second framework that translates range labels between regulatory test standards. Published in the *International Journal of Data Science and Analytics* and *Discover Vehicles* (2026).

**Intrusion detection that knows when it does not know.** Developed an open-world detector for zero-day network attacks that abstains on unfamiliar traffic using conformal prediction, calibrated to operational false-alarm limits. Published in the *Journal of Computer Virology and Hacking Techniques* (2026).

**Rule-based control versus learned control.** A series of open simulations that ask the same question in different settings: when does a learned policy beat a well-tuned rule? Covered so far: emergency vehicle signal corridors in SUMO, warehouse robot coordination, and knowledge sharing between racing agents.

News
======

- **November 2026.** Paper on open-world intrusion detection published in the *Journal of Computer Virology and Hacking Techniques*.
- **October 2026.** Two papers published: electric vehicle range labels in *Discover Vehicles*, and airline passenger forecasting in *Discover Artificial Intelligence*.
- **July 2026.** Paper on explainable electric vehicle range prediction published in the *International Journal of Data Science and Analytics*.
- **June 2026.** Completed the Moody School Leadership Academy at SMU.
- **May 2026.** Paper on traffic object detection published in *Transportation Research Record*.
- **January 2026.** Paper on explainable fraud detection in smart grids published in the *International Journal of Information Technology*.

Recent Publications
======

- Traffic Object Detection Across Diverse Environmental Conditions: Comparative Performance Evaluation of Computer-Vision Models. *Transportation Research Record*, 2026.
- Operationally calibrated open-world zero-day intrusion detection using hybrid conformal abstention. *Journal of Computer Virology and Hacking Techniques*, 2026.
- A protocol-aware learning framework for harmonizing and translating official electric vehicle range labels across regulatory standards. *Discover Vehicles*, 2026.
- Capacity and competition aware machine learning for airline route passenger traffic forecasting and operational decision support. *Discover Artificial Intelligence*, 2026.

The full list is on the [Publications](/publications/) page and on [Google Scholar](https://scholar.google.com/citations?user=l82R68gAAAAJ&hl=en).

Code
======

Open-source code for my simulation projects is on [GitHub](https://github.com/MZeeshan7474). The [Projects](/portfolio/) page describes each one.

Service
======

I review for the IEEE Open Journal of Intelligent Transportation Systems and for Elsevier journals, and hold reviewing certificates from IEEE (2025) and Elsevier (2023).

Contact
======

I welcome research collaborations in machine learning for transportation, reinforcement learning, and trustworthy AI. Email me at [zyounas@smu.edu](mailto:zyounas@smu.edu) with a short outline of what you have in mind.
