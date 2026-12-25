---
title: A Single-Camera Multi-Cue Framework for Joint Monitoring of Stress, Micro-Drowsiness, and Cognitive Load
order: 1
showcase: true
result: One ordinary webcam tracks three things at once, in real time.
summary: Each signal has its own model, all three read the same video, and nothing is worn on the body.
figure: multicue.svg
alt: Diagram. One webcam feeds three models. Stress uses the whole face, micro-drowsiness uses closed eyes and yawning, and cognitive load uses eye opening, blinks and gaze.
tools: TensorFlow, LightGBM, MediaPipe Face Mesh, OpenCV
repo: https://github.com/SriniXO/Stressdetector
byline: Research, with Kaushiik V and Dr. M. Ranjani, SRM. Unpublished manuscript.
caption: Pick a signal to see which parts of the face it uses. Drag to turn the face, which is a generic model and not a real person.
tag: vision
---
## Why one camera

Stress, drowsiness and mental effort are often studied one at a time, or with sensors that a person has to wear. This framework watches all three together, using only a webcam.

## How it works

1. **Stress.** A neural network scores each image of the face. Scores are averaged over 15 frames, so one odd frame does not change the result.
2. **Micro-drowsiness.** One network checks whether the eyes are closed and another checks for yawning. The system combines how often each has happened in the last few frames.
3. **Cognitive load.** MediaPipe Face Mesh tracks points around the eye. A LightGBM model uses eye opening, blink rate, and how long the gaze holds still or moves.

The camera and the models run in separate threads, so the video stays smooth while the models work.

## What each signal reports

| Signal | Output |
|---|---|
| Stress | Low, medium or high |
| Micro-drowsiness | Alert or drowsy |
| Cognitive load | Low, medium or high |

## Limits

This is a research prototype, not a medical device or a safety system.
