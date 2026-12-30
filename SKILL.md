---
name: voice-to-reel-hindi
description: Prepare a user's voice sample (30s to 5min), clean it with ffmpeg, clone it via F5-TTS or XTTS v2 (locally or via Google Colab), and generate Hindi/Hinglish voiceovers ready for Instagram Reels and YouTube Shorts. Use when the user asks to clone their voice or build a reel with their own voiceover.
---

# Voice-to-Reel Hindi Skill

Follow this exact workflow when helping a user create a reel in their own voice:

1. **Collect the Voice Sample (30s–5min):**
   - Ask the user for a clean recording (`.wav`, `.mp3`, or `.m4a`) recorded in a quiet room, OR guide them to run:
     ```bash
     python scripts/record_sample.py --seconds 60 --out samples/my_voice_raw.wav
     ```
   - Never claim Antigravity's built-in voice chat automatically exports raw audio to disk unless the user explicitly provides the audio file.

2. **Clean & Normalize Audio:**
   - Run:
     ```bash
     python scripts/prepare_sample.py --input samples/my_voice_raw.wav --output samples/my_voice_clean.wav
     ```
   - Verify the cleaned file exists and is mono, 24 kHz WAV.

3. **Write the Reel Script (Hook → Problem → Twist → CTA):**
   - Keep sentences punchy, natural spoken Hindi/Hinglish, optimized for 30–60 seconds (~70–130 words).

4. **Generate Cloned Voiceover:**
   - If the user has a capable local GPU and `f5-tts` or `TTS` installed, run `scripts/clone_and_speak.py`.
   - Otherwise, direct them to `colab/Voice_Clone_Hindi_Colab.ipynb` on Google Colab (free T4 GPU) to produce `output/voiceover.wav`.

5. **Hand Off to Video Rendering:**
   - Pair `output/voiceover.wav` with word-by-word captions, BGM, and Remotion/FFmpeg 9:16 (1080x1920) rendering.
   - Always confirm the speaker has given consent before cloning any voice.
