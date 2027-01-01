---
name: cartoon-cast-studio
description: 2D cartoon video production with a reusable cast of jointed illustrated characters, storyboards, layered backgrounds, sound cues, and deterministic code rendering.
license: Free for making your own videos. Not for resale. See original LICENSE.txt.
---
# Cartoon Cast Studio — CCS Free Edition

## Capabilities
A reusable cartoon cast, jointed rigs, painted backgrounds, lighting, text/charts, joint checker, sound placement, and deterministic renderer.

## Requirements and limits
The original package expects a local computer with Node.js 22+, Chrome or Edge, ffmpeg, and Python 3. Python packages include numpy, Pillow, and scipy for sound and drawing. It is not designed for a chat-only sandbox without a browser and renderer. There is no built-in voice generator, music generator, or transcription. Rendering can be slow; test a short sample first. The free edition must not be resold; follow the original LICENSE.txt.

## Required workflow
1. **Script and beats:** split narration into lines and decide what characters visibly do.
2. **Storyboard:** create a film project using the studio tool; fill every storyboard field. If narration exists, align actions to transcript word timings.
3. **Build and check:** write one scene at a time using the scene API. Generate frame sheets and run the joint/scene gate; inspect frames yourself and fix defects before proceeding.
4. **Sound and render:** place cues, mix audio, render MP4, and watch the complete result.

## Asset rules
Use the included cast or draw new characters with the supplied painter tool. Load only used characters. Keep film projects outside the skill folder. Do not edit shared engine files for one film. Use third-party characters, logos, voices, or music only with permission.

## First test
Start with five seconds, one character, and one clear action.

## Runtime
The original archive contains the engine, cast artwork, sound effects, guides, and references. Those files must be available for the original CLI workflow.
