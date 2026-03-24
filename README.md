# RESEARCH.md
This repository contains research made concerning HealthComm



1. Comparative Case Study: PULS-E-HF (MIT 2026) vs. HealthComm

The Discovery: Analysis of the MIT paper "PULS-E-HF: Deep Learning for Heart Failure Prognosis" reveals a significant architectural overlap with the HealthComm prototype, particularly in the mission to serve low-resource clinical environments.

The Similarities:

  Resource Constraints: Both systems prioritize efficiency to run on edge devices or in settings with limited infrastructure.
  Predictive Prioritization: Like HealthComm’s Action Router, PULS-E-HF uses sparse data (such as ECGs or basic vitals) to identify patients at risk of rapid worsening, allowing for proactive rather than reactive triage.

  The Differences:

  Scoring vs. Routing: PULS-E-HF focuses on generating a prognostic risk score (diagnostic). HealthComm focuses on functional routing—moving beyond a score to determine the specific next-step clinical logic bridge (operational).
  Methodology: While PULS-E-HF utilizes deep learning for prognosis, HealthComm utilizes high-dimensional vector geometry to map patient urgency proximity, aiming for a more interpretable "Logic Bridge" for clinicians.
