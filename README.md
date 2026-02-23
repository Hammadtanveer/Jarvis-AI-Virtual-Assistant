# Jarvis Voice Assistant (Python)

A simple Windows voice assistant built with Python using:

- **SpeechRecognition** (voice input)
- **Google Speech-to-Text API** (speech recognition backend)
- **pyttsx3** (offline text-to-speech)

It listens for a wake word like **"Jarvis"**, then accepts a command.

---

## Features

- Wake word detection:
  - `jarvis`
  - `hey jarvis`
  - `hello jarvis`
- Voice responses using `pyttsx3`
- Basic commands:
  - Tell time
  - Tell date
  - Open Notepad
  - Exit/Stop assistant
- Microphone calibration for ambient noise
- Fuzzy wake-word matching for better detection

---

## Project Structure

- `jarvis.py` → Main assistant script
- `README.md` → Project documentation

---

## Requirements

- Python **3.9+** (recommended)
- Windows OS
- Working microphone
- Internet connection (for Google speech recognition)

Install dependencies:

```bash
pip install SpeechRecognition pyttsx3 pyaudio
```

> If `pyaudio` fails to install, use:
>
> ```bash
> pip install pipwin
> pipwin install pyaudio
> ```

---

## Run the Assistant

From project folder:

```bash
python jarvis.py
```

You should see calibration logs, then:

`Jarvis is online. Say Jarvis to wake me.`

---

## Default Voice Flow

1. Assistant passively listens.
2. You say: **"Hey Jarvis"**
3. Assistant replies: **"Yes?"**
4. You say a command, for example:
   - `"what is the time"`
   - `"open notepad"`
   - `"stop"`

---

## Tuning Wake Word Detection

If wake word is missed or detected too often, adjust these in `jarvis.py`:

- `energy_threshold` (150–400 typical)
- `pause_threshold` (0.6–1.0)
- `phrase_time_limit` for wake listening
- Fuzzy match ratio in `is_wake_word(..., min_ratio=0.78)`

Also:
- Use correct microphone in Windows Sound settings
- Reduce background noise
- Keep mic close to your mouth

---

## Troubleshooting

### 1) “Could not understand audio”
- Speak clearly
- Increase `phrase_time_limit`
- Recalibrate ambient noise

### 2) “Speech API error”
- Check internet connection
- Retry after a few seconds

### 3) Repeated wake triggers
- Increase `wake_cooldown_sec`
- Raise fuzzy match threshold (`min_ratio`)

### 4) No voice output
- Check Windows audio output device
- Verify `pyttsx3` installed correctly

---

## Future Improvements

- Offline wake-word engine (Porcupine/Vosk)
- More commands (browser, apps, reminders)
- Better command parser (intent-based)
- GUI status indicator

---
