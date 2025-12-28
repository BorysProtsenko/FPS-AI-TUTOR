# FPS AI Tutor

An AI-powered tutoring system specialized in analyzing First Person Shooter gameplay. This system processes gameplay footage to extract meaningful moments, assess player performance, and generate personalized feedback to help players improve their skills. The AI Tutor acts as a video game specialist, providing insights on aim accuracy, positioning, decision-making, and other critical FPS gameplay elements.

## Project Structure

- `data/raw/` - Raw gameplay video files
- `data/frames/` - Extracted video frames
- `data/outputs/` - Processed outputs and analysis results
- `src/` - Source code modules
  - `src/__init__.py` - Package initialization
  - `src/extract_frames.py` - Frame extraction from videos
  - `src/segment_moments.py` - Gameplay moment segmentation
  - `src/score_moments.py` - Moment scoring and evaluation
  - `src/generate_critique.py` - Feedback generation
  - `src/app.py` - Main application entry point

## Current Status

Skeleton only — no functionality yet

