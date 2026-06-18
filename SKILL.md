---
name: avatar-lora-training
description: Plan safe personal avatar LoRA training for Stable Diffusion, SDXL, FLUX, or related diffusion models. Use when Codex needs to prepare a face dataset, captions, trigger words, training settings, evaluation prompts, or a production plan for a stable recurring avatar identity.
---

# Avatar LoRA Training

## Purpose

Use this skill when reference-only methods are not stable enough and the user needs a reusable avatar identity across many campaigns, outfits, scenes, and platforms.

## Dataset Plan

Require:

- Consent from the person in the dataset.
- 15-40 high-quality images for a first personal LoRA.
- Variation in pose, expression, framing, lighting, and background.
- Removal of duplicates, heavy filters, blurry frames, and extreme crops.
- Separate optional style references from identity references.

## Captioning Rules

Use a unique trigger token:

`[unique_token] person`

Caption what should be variable:

- clothing
- background
- lighting
- pose
- expression
- camera framing

Avoid captioning permanent identity traits too aggressively unless the trainer requires it.

## Training Plan Output

Provide:

`dataset status | trigger token | folder plan | caption rules | base model | trainer | settings | evaluation prompts | risks`

Trainer routing:

- Use AI Toolkit for modern FLUX and broad image/video model training workflows.
- Use kohya or sd-scripts for classic SD/SDXL LoRA workflows.
- Use SimpleTuner when the stack needs broader image/video/audio diffusion fine-tuning options.

## Evaluation

Create tests for:

- Same face in 10 different scenes.
- Same face with 5 wardrobe changes.
- Same face at different angles.
- Prompt adherence without identity drift.
- No overfitting to dataset clothing or background.

Route outputs to `$avatar-visual-qa`.
