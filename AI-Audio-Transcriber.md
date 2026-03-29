# AI Audio Transcriber
## Pitch

An AI audio transcriber that transcribes any audio content (especially interviews, podcasts, and talks) into text files. The transcriber will transcribe the audio context into both the raw output and a more refined state, which cleans the content by refining it to remove any filler words or repeated hesitations while retaining the speakers tone, intent, and nuance. 

## UI Mockup
<img width="959" height="719" alt="image" src="https://github.com/user-attachments/assets/cf00d57f-582e-41aa-9eca-03749f76d06f" />

---

## Team Members

- Kyle Agren
- Kennion Black
- James Chen
- Livy Leavitt
- Solo Pobee

---

## Status Report
- [Status report #2](https://docs.google.com/spreadsheets/d/14U8lCjLv0eCER-NlhhltSZeXFl0G2PjsT_HlN9vaVnk/edit?gid=0#gid=0)
- [Status report #3](https://docs.google.com/spreadsheets/d/1sfexAHO1aw2ff7JIZAwq1n0jN_oDaJFYY5lVH0cMZps/edit?usp=drive_link)
- [Status report #4](https://docs.google.com/spreadsheets/d/1Ddft0835oqHSmF_zW84n3bq2hkSUVGPpr7zX96NBIYE/edit?usp=drive_link)
- [Status report #5](https://docs.google.com/spreadsheets/d/1v4syLFoX34lGiBAdQH0Zo-u5u8P7WsWbiTfDCAHLitc/edit?gid=0#gid=0)
- [Status report #6](https://docs.google.com/spreadsheets/d/1Q7-95ZNOFEBezeMG8o35sg-7GNTWubY6coZyx7WzDFc/edit?usp=drive_link)
- [Status report #7](https://docs.google.com/spreadsheets/d/1d17wVXRA1vHi8ZHXP9OcJIWoSmcpcIY1kJP9b8qAUXY/edit?usp=drive_link)
- [Status report #8](https://docs.google.com/spreadsheets/d/1Kum7WqLcMUT7_WFRhsRvkS-JcVfsGK9GplSbxPusJp8/edit?usp=drive_link)
- [Status report #9](https://docs.google.com/spreadsheets/d/1JGp3oi8mo6kfHVXXQ1IurQE1TQzfPPMWY7SsRIyuPfc/edit?usp=drive_link)
- [Status report #10](https://docs.google.com/spreadsheets/d/1wqagXTq_WVFEeUj5kAALIpSEGRn7ck0WJnHGKUTn6MI/edit?usp=drive_link)

---

## Deliverables

### **Deliverable 1**
If you're seeing this, the wiki page exists.

### **Deliverable 2**
[Org chart](https://github.com/cs428TAs/w2026/wiki/AI-Transcriber-Roles-&-Responsibilities)

### **Deliverable 3**: Requirements
#### First demo:
**Command-Line Interface (CLI)** with a multi-agent architecture.
##### Agents

1. **Coordinator Agent**
   - Acts as the main point of contact between the user and the system
   - Allows users to constrain what they are looking for
   - Passes along the output prompt to the next agent in the flow

2. **Transcription Agent**
   - Takes audio and transcribes everything to text

3. **Cleaning Agent**
   - Takes the raw transcript produced by the Transcription Agent
   - Removes filler words, verbal pauses, and repeated hesitations (e.g., “um,” “uh,” “oh”)
   - Improves readability while preserving the original meaning, tone, and nuance of the speaker

4. **Summarization Agent**
   - Uses the cleaned transcript as input
   - Generates a concise summary that captures the main ideas and key points
   - Reduces long-form content into an easier-to-digest overview

5. **Quality Assurance Agent**
   - Reviews the cleaned transcript and summary for accuracy and consistency
   - Checks grammar, structure, and formatting
   - Ensures the final output is well-formed and machine-readable (e.g., valid JSON)

##### Technical Considerations
- Audio/video preprocessing: `ffmpeg`
- Agent execution: Docker (to be investigated)
- Environment variables (to be investigated)
- Should support transcription of videos up to **5 minutes**

#### Second Demo

**Graphical User Interface (GUI)** using [Gradio](https://www.geeksforgeeks.org/artificial-intelligence/python-creating-user-interfaces-for-ai-models-using-gradio/):

- File upload button
- Transcribe button
- Lookup button
- Output display

#### Final Demo

- Multiple language support
- Voice selection
- Full transcription output
- File download capability
- Bug fixes and stability improvements
- Model selector
- Branding/logo

#### What this project is NOT

- Hosted in the cloud
- No public interface (meant as a local tool)
- No website
- Not training a custom model
- No database storage (using local file system)
- No RTT for broadcasts, livestreams, etc.

### **Deliverable 4**: Gantt and PERT Charts
- [Gantt Chart](https://docs.google.com/spreadsheets/d/12LHmNlMh5b9k2xwcaUqb0BXNw0GeFkLYLl_KTtNrGAk/edit?usp=drive_link)
- [PERT Chart](https://drive.google.com/file/d/1jieKf4IsfhZ8HHvFwg40Jexaf4Wgd-ML/view?usp=sharing)

### **Deliverable 5**: Architecture & Design
- [Architecture & Design](https://docs.google.com/document/d/1Cg75FC4MFroJL1dr26E7An1w6ZllArlPxJj24Yp3rjA/edit?tab=t.0)

### **Deliverable 6**: SQA
- [SQA Plan](https://docs.google.com/document/d/1qTCueJyI0xao6QIX-A3p9r_kVPz4L2xFe9QW95yVofQ/edit?tab=t.0)

---

## Summary of features
* An end-to-end, multi-agent pipeline that turns raw interview audio into structured qualitative insights. The system:
1. > Generates clean transcripts from audio (multimodal completion).
1. > Produces both short and long summaries.
1. > Extracts 3–6 themed insights with representative quotes.
1. > Suggests clarifying and probing

