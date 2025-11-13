Target Speaker Diarization and Separation System
Overview

This project demonstrates a modular system for separating and transcribing a target speaker from multi-speaker audio. It is designed to handle:

Audio denoising and restoration
Voice activity detection
Speaker separation
Speaker recognition
Automatic Speech Recognition (ASR)
Post-processing (punctuation and casing)

The system is fully modular and ready to integrate SOTA models for production use.

System Architecture
Pipeline Stages

Endpoint Detection & Overlap Detection
Detects speech boundaries and overlapping speakers
Models: CAM++ Diarization, PyAnnote Diarization

Audio Denoising & Restoration
Removes noise and reverberation
Models: UVR-MDX-Net, Apollo

Voice Activity Detection
Segments active speech regions
Model: FSMN-MonophoneVAD

Speaker Separation
Isolates the target speaker using reference audio
Model: MossFormer2 (fine-tuned)

Speaker Recognition
Matches embeddings to identify target speaker
Model: ERes2NetV2-Large

Automatic Speech Recognition (ASR)
Transcribes speech to text
Models: Paraformer, Whisper, SenseVoice

Post-Processing
Adds punctuation and proper casing
Model: CT-Transformer

Input / Output

Input Files
mixture_audio.wav – multi-speaker recording
target_sample.wav – reference clip of target speaker (3–10s)

Output Files
target_speaker.wav – separated voice of the target speaker
diarization.json – per-speaker transcripts with timestamps and confidence

Example diarization.json

[
    {"speaker": "Target", "start": 0.0, "end": 2.0, "text": "Hello there!", "confidence": 0.95},
    {"speaker": "Speaker_B", "start": 2.1, "end": 4.0, "text": "Hi!", "confidence": 0.92}
]

Placeholder Python Modules

TargetDiarization.py – module for speaker diarization
SpeakerSeparation.py – module for target speaker extraction
ASRModule.py – module for transcription
AudioDenoise.py – module for noise reduction
main.py – orchestrates the entire pipeline

Note: These files are placeholders to demonstrate modular design. Real model integration can be done later.

Usage

Place your multi-speaker audio in mixture_audio.wav

Place your reference target speaker audio in target_sample.wav

Run main.py to generate target_speaker.wav and diarization.json (currently mocked outputs)
