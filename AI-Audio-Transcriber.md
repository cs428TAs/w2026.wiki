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

### Deliverable 3: Requirements
First demo (all with demo data):
Command Line Interface
agents: 
1. one agent for communicating between user and agents
- allows you to constrain what you are looking for, output prompt for the next agent
2. one agent that transribes
- takes audio and transcribes everything to text
3. one agent for cleaning the data
- takes the 1st agents raw data and cleans all words like oh, aw, etc
4. one agent for summarizing the data
- takes the 2nd agents cleaned data and summarizes it
5. one agent for quality assurance 
- makes sure words look correct and structure is correct and is parsable in a format like json

how are we passing audio/video files to the agent? 
- ffmpeg for processing

how are we running the agents?
- docker (investigate)

Environment variables
Should transcribe 5 minute videos

Second demo:
GUI ([gradio](https://www.geeksforgeeks.org/artificial-intelligence/python-creating-user-interfaces-for-ai-models-using-gradio/))
- Button for file drop
- button for transcribe
- lookup button
- output

Final demo:
- multiple languages
- voice chooser 
- full transcription
- file download
- fix bugs
- model selector
- logo

## Summary of features
* An end-to-end, multi-agent pipeline that turns raw interview audio into structured qualitative insights. The system:
1. > Generates clean transcripts from audio (multimodal completion).
1. > Produces both short and long summaries.
1. > Extracts 3–6 themed insights with representative quotes.
1. > Suggests clarifying and probing

