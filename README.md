# Live Video Transcription — Vosk + OpenCV + sounddevice

A minimal Python script that performs **live speech-to-text transcription** from your microphone using **Vosk** and overlays the transcript in real-time onto a webcam video window using **OpenCV**.

This repo demonstrates a compact, low-latency pipeline that: captures microphone audio → feeds audio to Vosk (KaldiRecognizer) → keeps partial and final transcript text → draws the transcript on each video frame — all in a single process.

---

## Features

* Low-latency streaming transcription with **Vosk** (offline ASR)
* Real-time overlay of final + partial transcript on webcam video (OpenCV)
* Robust audio capture using `sounddevice` and a thread-safe `queue`
* Single-file script that's easy to adapt for recording, saving transcripts, or using a video file as source

---

## Requirements

* Python 3.8+ (3.9 or 3.10 recommended)
* A working microphone and webcam
* Packages:

  * `vosk` (offline ASR engine)
  * `sounddevice` (audio capture)
  * `opencv-python` (video capture & overlay)
  * `numpy`

Example `pip` install:

```bash
pip install vosk sounddevice opencv-python numpy
```

> On some platforms you may need to install PortAudio first (sounddevice depends on it). If pip install fails for `sounddevice`, consider using conda:
>
> ```bash
> conda install -c conda-forge python-sounddevice
> ```

---

## Download a Vosk model

Download an English model from the Vosk model page: [https://alphacephei.com/vosk/models](https://alphacephei.com/vosk/models)

Example models:

* `vosk-model-small-en-us-0.15` — small and fast
* `vosk-model-en-us-0.22` — larger and more accurate

Unpack the model and update the `Model(...)` path in the script to point to the model folder.

---

## Usage

1. Place the script (e.g. `live_transcribe.py`) somewhere convenient and open it in an editor.
2. Update the Vosk model path in the script (line that calls `Model(<path>)`) so it points to your downloaded model folder.
3. Run the script:

```bash
python live_transcribe.py
```

The script will open a window named **Live Video with Transcript**. Speak into the microphone — final sentence-level results will be appended to the transcript while in-progress speech is shown as a partial result. Press `q` in the video window to quit.

---

## Important script knobs (what you can change)

* `samplerate` (currently `16000`) — must match the Vosk model sample rate.
* `blocksize` — audio frames per callback; adjust for latency vs CPU.
* `channels` (1 = mono) — Vosk expects mono for this setup.
* `rec.SetWords(False)` — set to `True` to include word-level timestamps and confidences in results.
* Overlay font/position/scale — change OpenCV `putText` parameters to suit your video resolution.

Optional improvements you might add:

* Save transcripts to a text file or database
* Save annotated video output to disk with `cv2.VideoWriter`
* Use a separate thread/process for ASR to avoid any frame stalls on slower machines
* Use larger Vosk models or language-specific models for higher accuracy

---

## Troubleshooting

* **Model load error**: Verify the model path is correct and the model folder contains `ivector`, `conf` files and `model` subfolder. If Python throws an import error for `vosk`, double-check installation.

* **Microphone not capturing / audio device error**: Ensure the microphone is available and not blocked by another application. On Linux, check `arecord -l`. On Windows, verify microphone permissions in Settings.

* **sounddevice install fails**: Install PortAudio system dependency first or use conda-forge to install `python-sounddevice`.

* **No video / webcam error**: Make sure your webcam index is correct in `cv2.VideoCapture(0)`. If you have multiple cameras try `1` or `2`.

* **Transcript is empty**: Try using a smaller, faster Vosk model first (e.g., `vosk-model-small-*`) to confirm pipeline works, then switch to a larger model. Also confirm microphone is producing data by printing the queue bytes length or playing back a recorded sample.

---

## Security & Privacy

* Vosk runs **locally** on your machine — no audio is sent to the cloud. This makes the solution suitable for privacy-sensitive applications.
* Be mindful of local laws and consent when recording or transcribing other people.

---

## Extending the project

Here are a few small project ideas that extend this script:

* Add a GUI with controls to change model, toggle word timestamps, or save transcripts.
* Pipe the transcript to a subtitle file (.srt) while recording video.
* Add hotword detection to enable transcription only after a wake word.
* Integrate with a real-time captioning web app via websockets.

---

## License & Acknowledgements

This example uses the Vosk offline ASR engine — see the Vosk project for licensing details: [https://alphacephei.com/vosk](https://alphacephei.com/vosk)

You are free to use and adapt this script; include a license of your choice if you plan to publish it.

---

If you want, I can also generate a compact `requirements.txt`, a version of the script with command-line arguments, or add an example that saves the transcript as an `.srt` subtitle file. Just tell me which one to add!
