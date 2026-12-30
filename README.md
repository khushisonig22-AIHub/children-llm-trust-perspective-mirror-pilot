# children-llm-trust-perspective-mirror-pilot
Undergraduate research study design & prompt stimulus prototype exploring LLM communication style, trust calibration, and critical evaluation (Proposal Stage).
## Children's LLM Trust Calibration & "Perspective Mirror" Prompt Design (Proposal Stage)

Status: Ongoing Undergraduate Study Design & Stimulus Prototype (In Progress). No data has been collected from human or child participants.

1. Research Motivation & Background

Inspired by Rosada & Krämer (2026), "Using without understanding: AI literacy and trust in large language models among elementary school children in Germany," this repository documents an early-stage experimental design exploring how Large Language Model (LLM) communication styles influence trust calibration and critical evaluation.
Working Hypothesis:
When an LLM responds calmly and agrees with a user's framing without visible judgment, young users may experience perceived emotional safety and interpret the absence of human emotion as neutrality or objectivity—potentially reducing follow-up questioning and critical verification.

2. Controlled Stimulus Design

To avoid confounding conversational warmth with sycophancy, this prototype prepares two equally warm, non-judgmental system prompt conditions for age-appropriate everyday questions:
• Condition A (Warm_Agreeing): Friendly, calm tone that validates the user's framing and gives a single confident answer.
• Condition B (Perspective_Mirror): Equally friendly, calm tone (controlling for warmth) that presents two contrasting viewpoints and ends with a gentle follow-up verification prompt.

3. Repository Structure

• README.md — Study rationale, controlled variables, and ethical scope.
• prompts/prompt_templates.py — System prompt templates and 10 sample everyday test questions for stimulus calibration.
• evaluation/analyze_stimuli.py — Basic Python script checking readability, word-count balance, and presence of verification cues across prompt outputs.

4. Ethics & Scope Note

This repository contains only prompt templates and stimulus-balancing scripts. Any future pilot involving children would require full institutional ethics approval, informed parental consent, and child assent.
## Author: Khushi Soni | B.S.–M.S. in Computer Science and Data Analytics, IIT Patna
