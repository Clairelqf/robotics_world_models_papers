# Robotics & World Models Reading Club 08  
## Embodied Human Data as the “Internet of Motion and Behavior”

**Date:** May 16, 2026  
**Location:** San Francisco, CA
**Hosts:** Junfan Zhu & Aurora Feng  
**Keynote:** Ryan Punamiya (NVIDIA Gear, Georgia Tech)

---

# Overview

This repository contains detailed reading notes for the Robotics & World Models Reading Club 08 focused on:

> Embodied Human Data as the “Internet of Motion and Behavior”

The reading group explored a major paradigm shift in embodied AI and robotics:

- from teleoperation-centric robotics,
- toward internet-scale human behavioral pretraining.

The central thesis discussed throughout the event:

\[
\text{Human Experience} \approx \text{Internet Data for Robotics}
\]

Similar to how:
- LLMs scale on internet text,
- VLMs scale on image-text data,

robotics may scale through:
- egocentric videos,
- human motion data,
- latent action representations,
- world models,
- and behavior foundation models.

---

# Core Themes

## 1. Embodied Human Data

Human behavioral data:
- is scalable,
- semantically rich,
- diverse,
- and internet-scale.

However:
- humans and robots have different embodiments,
- causing severe transfer challenges.

---

## 2. Cross-Embodiment Alignment

A central challenge:
> How can robots learn from human behavior despite different bodies and action spaces?

The discussed solutions include:
- latent action alignment,
- contrastive representation learning,
- cycle consistency,
- motion tokenization.

---

## 3. Motion Slots and the “GPT-3 Moment”

One major idea from the reading club:

> Robotics may require an equivalent of language tokens.

Possible equivalents:
- motion slots,
- latent actions,
- behavior primitives,
- action tokens.

This could become:
- the scaling abstraction for embodied AI,
similar to:
- tokens in LLMs.

---

## 4. World Models from Human Experience

Several papers explored:
- predictive latent dynamics,
- imagination-based planning,
- human experience as simulation substrate.

Goal:
- allow robots to internally simulate futures before acting.

---

# Included Notes

The repository contains detailed reading notes for all eight papers:

1. Learning Dexterous Manipulation from Egocentric Human Videos  
2. Scaling Robot Learning with Human Behavior Priors  
3. Cross-Embodiment Policy Learning via Representation Alignment  
4. Human-Robot Co-Design for Scalable Data Collection  
5. World Models from Human Experience  
6. Ego-Exo Transfer  
7. Internet-Scale Human Motion Pretraining for Robotics  
8. Learning Generalist Robot Policies from Human Demonstrations  

---

# Main Takeaway

> Robotics is transitioning from control-centric engineering toward data-centric foundation-model-style behavior learning powered by scalable human experience.

---

# Open Questions

- What is the robotics equivalent of tokenization?
- Can robotics exhibit scaling laws similar to LLMs?
- How should latent action spaces be constructed?
- Can world models truly generalize across embodiments?
- Is embodiment mismatch the fundamental bottleneck?

---

# Repository Structure

```text
.
├── README.md
└── reading_notes.tex
```

---

# Suggested Audience

These notes are intended for:
- robotics researchers,
- embodied AI engineers,
- ML researchers,
- world model researchers,
- humanoid robotics practitioners,
- foundation model researchers.

---

# References

All paper citations and links are included inside `reading_notes.tex`.