# AI Audio Transcriber
## Pitch

An AI audio transcriber that transcribes any audio content (especially interviews, podcasts, and talks) into text files. The transcriber will transcribe the audio context into both the raw output and a more refined state, which cleans the content by refining it to remove any filler words or repeated hesitations while retaining the speakers tone, intent, and nuance. 

## Team Members

- Kyle Agren
- Kennion Black
- James Chen
- Livy Leavitt
- Solo Pobee

## Deliverables

### Deliverable 1
If you're seeing this, the wiki page exists.

### Deliverable 2
[Org chart](https://github.com/cs428TAs/w2026/wiki/AI-Transcriber-Roles-&-Responsibilities)

## Summary of features
* An end-to-end, multi-agent pipeline that turns raw interview audio into structured qualitative insights. The system:
1. > Generates clean transcripts from audio (multimodal completion).
1. > Produces both short and long summaries.
1. > Extracts 3–6 themed insights with representative quotes.
1. > Suggests clarifying and probing

## Notes — 02.02.26
- Python script that can be run as an executable
- Launched from the command line with a simple CLI interface
- Use a lightweight framework as the foundation
  - Clearly explains how LLMs can be plugged in and swapped out
  - Designed for “plug-and-play” experimentation and extension
- Have first command line gui for 1st demo
- This week: everyone should get their own agents running using the framework shared in Discord
