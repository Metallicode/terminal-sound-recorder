

# 🎙️ Terminal Sound Recorder (Linux)

A sleek, native, terminal-based audio recorder built specifically for Linux. 

This tool captures audio directly from your PulseAudio/PipeWire daemon, guaranteeing accurate separation between your microphone and your system's audio output (loopback). It features a live volume meter, an automatic timer, and real-time audio mixing if you want to record your microphone and your computer's audio at the exact same time.

## ✨ Features
* **Native Linux Audio:** Uses `parec` and `pactl` for bulletproof device capture.
* **System Loopback:** Accurately records what you hear through your speakers (`--system`).
* **Microphone Capture:** Records your default input device (`--mic`).
* **Dual Recording:** Pass both flags to instantly mix and record your mic and system audio together.
* **Live UI:** Displays a real-time terminal volume meter and recording timer.
* **Auto-Stop:** Set a duration limit to automatically finish recording.
* **MP3 Conversion:** Built-in wrapper for FFmpeg to seamlessly export to `.mp3`.

---

## 🛠️ Prerequisites

Because this script relies on native Linux tools, you need to ensure the standard audio utilities and FFmpeg (for MP3s) are installed on your system. 

**1. Install System Dependencies:**
* **Ubuntu/Debian:** `sudo apt install pulseaudio-utils ffmpeg`
* **Fedora:** `sudo dnf install pulseaudio-utils ffmpeg`
* **Arch Linux:** `sudo pacman -S libpulse ffmpeg`

**2. Install Python Dependencies:**
*(Note: We do not use `sounddevice` or `PyAudio`, keeping the stack incredibly lightweight!)*

pip install numpy soundfile



---

## 🚀 Installation

To use `sound-recorder` as a global terminal command just like `ls` or `grep`, follow these steps:

1. **Make the script executable:**
```bash
chmod +x sound-recorder

```


2. **Move it to your local binaries folder:**
```bash
mkdir -p ~/.local/bin
mv sound-recorder ~/.local/bin/

```


3. **Verify your PATH:**
Ensure `~/.local/bin` is in your system's `$PATH`. If your terminal says `command not found`, add `export PATH="$HOME/.local/bin:$PATH"` to your `~/.bashrc` or `~/.zshrc` file, then run `source ~/.bashrc`.

---

## 📖 Usage & Commands

**Basic Syntax:**

```bash
sound-recorder [FLAGS] [filename]

```

*(If no `filename` is provided, it defaults to saving as `recording.wav` in your current directory)*

### 🚩 Available Flags

| Flag | Description |
| --- | --- |
| `--mic` | Captures audio from your default microphone. |
| `--system` | Captures the audio currently playing through your speakers. |
| `--duration N` | Automatically stops the recording after `N` seconds (e.g., `--duration 60`). |
| `--mp3` | Converts the final file to MP3 and deletes the temporary WAV file. |
| `-h, --help` | Shows the built-in help message and exits. |

### 💡 Examples

**Record your microphone until you press `Ctrl+C`:**

```bash
sound-recorder --mic my_voice_memo

```

**Record a 30-second snippet of a video playing on your computer:**

```bash
sound-recorder --system --duration 30 snippet

```

**Record a podcast/stream (Mic + System Audio) and save as MP3:**

```bash
sound-recorder --mic --system --mp3 my_podcast

```

**View the help menu:**

```bash
sound-recorder --help

```
