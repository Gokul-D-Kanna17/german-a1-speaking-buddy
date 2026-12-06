# Prototype architecture

The app is presented as a Tkinter desktop prototype. The public repository contains the showcase, not the implementation. This description combines visible behaviour in the recording with components named in the original project documentation; it is not a private source-code audit.

```mermaid
flowchart LR
    A["Select exercise in Tkinter"] --> B["Display German prompt"]
    B --> C["Record a spoken answer"]
    C --> D["Speech recognition"]
    D --> E["Show German transcript"]
    E --> F["Translate transcript"]
    F --> G["Show English interpretation"]
```

| Responsibility | Documented component | Evidence and scope |
| --- | --- | --- |
| Exercise selection and prompts | Python / Tkinter | The recording shows the menu and the prompt screens for all three tasks. |
| Prompt playback | `pyttsx3` | Named in the original project notes. The public excerpt is silent and does not independently verify which voice or speech engine was used. |
| Spoken-answer recognition | `SpeechRecognition` | The recording shows a listening state followed by a populated answer field. The package is documented; provider configuration, latency, and error handling are not verified here. |
| English translation | `googletrans` | The recording displays an English interpretation alongside the recognised German response. Translation correctness across other prompts was not evaluated. |
| Public presentation | Static HTML, CSS and local media | The public page shows a recorded example. It has no microphone permission request, backend, or assessment code. |

## Design implications

Showing the transcript and translation separately makes errors easier to localise. If the German transcript is wrong, the translation is downstream of that error. If the transcript is right but the English output is odd, the translation deserves a separate check. Neither output on its own tells the learner whether their pronunciation, grammar or fluency meets an exam standard.

The live desktop flow and its service behaviour cannot be reproduced from this repository alone. Microphone and network requirements were documented for the desktop prototype but are not requirements for opening the static showcase. No claims are made here about offline recognition, provider privacy, answer retention, cross-platform support, or score validity.
