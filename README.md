# German A1 Speaking Buddy

A Python/Tkinter desktop prototype for rehearsing short German A1 speaking tasks. The learner picks an exercise, responds aloud, and sees the recognised text alongside an English translation. Keeping the two outputs visible makes it possible to spot a transcription mismatch before interpreting the translation.

**This repository is a showcase, not the desktop app installer.** It contains the public page, demo media and documentation. No private application code is included. The showcase does not open a microphone or send a recording.

<table>
  <tr>
    <td><img src="assets/teil-2-demo.jpg" width="270" alt="The Teil 2 app window showing a German question, a recognised German response, and its English translation"></td>
    <td><strong>From the recorded prototype:</strong> “Wo ist der Supermarkt?”<br><br>
    The learner records a reply. The app displays the German transcript and its English translation. That display shows what the system recognised, not how well the learner pronounced it.<br><br>
    <a href="docs/demo-walkthrough.md">Read the demo walkthrough</a> · <a href="assets/teil-2-demo.mp4">Watch the 12-second app-window clip</a></td>
  </tr>
</table>

## What the recording demonstrates

| Exercise | Practice task |
| --- | --- |
| **Teil 1: Introduce yourself** | Respond to prompts about your name, age, city, languages and interests. |
| **Teil 2: Answer questions** | Answer a short thematic question, such as giving directions to a supermarket. |
| **Teil 3: Respond to a request** | Respond to a practical request, such as someone asking for a lamp. |

The full recording shows the three options in the desktop menu. It also shows Start/Stop Recording, a typed-answer control, the recognised text, an English translation and a submission confirmation. The typed-answer control is visible; the published excerpt demonstrates the spoken path.

## How the prototype is organised

The documented architecture separates the Tkinter practice interface from prompt playback, speech recognition and translation. The transcript is the boundary between recognition and translation: a recognition error can carry through even when the translation service behaves as expected. The [architecture notes](docs/architecture.md) describe what the recording confirms, what the original project documentation reports and what could not be verified without the private source.

**Not demonstrated:** pronunciation, fluency or grammar scoring; adaptive conversation; and progress tracking. These are potential extensions, not working features. The exercises are inspired by A1 speaking tasks and are not an official exam or scoring tool.

## Open the showcase locally

```bash
python -m http.server 8000
```

Open `http://localhost:8000` from the directory containing `index.html`. The page uses local assets and does not require the desktop application or a Python package install.

| Path | Contents |
| --- | --- |
| `index.html` | Public showcase page |
| `assets/` | Showcase stylesheet, authentic still and app-window-only demo clip |
| `docs/` | Demo walkthrough and architecture notes |
| `demo.mp4` | Original screen recording, preserved unchanged |

**Gokul Kanna**
