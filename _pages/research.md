---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---

My research asks a practical question: when a city relies on machine learning to see and control traffic, how do we know the system is right? I work on the full chain, from the camera to the controller to the evidence that both behave as intended.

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

Ongoing Work
------
* **Multi-agent reinforcement learning for autonomous driving.** A comparison of MADDPG, MAPPO, and QMIX in the CARLA simulator under adversarial scenarios, with explainability analysis of the learned policies.
* **Hybrid rule and reinforcement learning control for delivery drone fleets.** A fleet simulator with wind, battery limits, and no-fly zones in which a learned policy works alongside a rule-based dispatcher. The manuscript is under review, and the code will be released after publication.
* **Driver-assistance failures in consumer complaints.** Classification of failure types from NHTSA complaint text. The manuscript is in revision, and the code is public.

Preprint
------
* Z. Younas and K. Abdelghany, "Trustworthy AI for Traffic Monitoring: A Digital-Twin Framework for Systematic Validation of Vision-Based Performance Analytics," SSRN, 2026. [doi.org/10.2139/ssrn.7454776](https://doi.org/10.2139/ssrn.7454776)
