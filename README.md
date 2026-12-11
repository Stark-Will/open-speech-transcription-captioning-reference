# Open Speech Transcription, Dictation & Captioning Reference (2026)

A vendor-neutral CC BY 4.0 technical reference for journalists, translators, educators, and accessibility teams comparing browser-based ASR transcription, dictation notes, subtitle generation, and local open-source CLI pipelines.

## 1. Transcription & Subtitle Tool Selection Matrix

  | Workflow Need | Browser Web Utility | Open-Source Local Companion |

  
    | Fast Browser Whisper Speech-to-Text | [Whisper AI Online Transcription](https://whisper-ai.app/) ([FR](https://whisper-ai.app/fr) · [IT](https://whisper-ai.app/it)) | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) |

    | Video-to-Text & SRT Subtitle Export | [Whisper SRT Generator](https://whisper-ai.app/tools/srt-generator) · [Video to Text](https://whisper-ai.app/tools/video-to-text) | [Aegisub](https://aegisub.org/) |

    | Open Speech Model Exploration | [OmniVoice Model Demo](https://whisper-ai.app/model/omnivoice) | [Vosk Offline ASR](https://alphacephei.com/vosk/) |

    | Live Voice Notes & Multilingual Dictation | [Speech Notes](https://speechnotes.org/) ([Editor](https://speechnotes.org/speech-to-text) · [ES](https://speechnotes.org/es) · [PT](https://speechnotes.org/pt) · [PL](https://speechnotes.org/pl)) | Obsidian / Markdown local notes |

    | Meeting Audio Conversion & Transcripts | [Audio Convert Online](https://audioconvert.app/) · [Meeting Transcript Generator](https://audioconvert.app/meeting-transcript-generator) | [FFmpeg](https://ffmpeg.org/) |

  

## 2. Practical Accuracy & WCAG Captioning Checklist

  - **Normalize Input Audio:** Convert noisy phone or webinar recordings to 16 kHz mono WAV before transcription using [FFmpeg](https://ffmpeg.org/) or [Audio Convert](https://audioconvert.app/).

  - **Draft Multilingual Transcripts Rapidly:** Run first-pass transcription in [Whisper AI](https://whisper-ai.app/) or live dictation in [Speech Notes](https://speechnotes.org/speech-to-text), preserving timestamps for easy verification.

  - **Format Clean Subtitles:** Export timecoded captions via [SRT Generator](https://whisper-ai.app/tools/srt-generator), keeping cue durations between 1.5 and 6 seconds and checking speaker changes in [Aegisub](https://aegisub.org/).

```bash
`ffmpeg -i webinar.mp4 -vn -ac 1 -ar 16000 -af "afftdn=nf=-25" webinar_clean.wav`
```

Licensed under CC BY 4.0 · Open transcription and captioning workflow documentation.


- Live Guide: https://stark-will.github.io/open-speech-transcription-captioning-reference/
- Printable PDF: [Open_Speech_Transcription_Captioning_Reference_2026.pdf](./Open_Speech_Transcription_Captioning_Reference_2026.pdf)
