# 🎙️ choravox - Understand Every Voice in the Room

[![Download choravox](https://img.shields.io/badge/Download_choravox-7B68EE?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SammyCxu/choravox)

choravox is a free, offline toolkit that listens to a recording of a meeting and tells you who spoke, when they spoke, when two people talked over each other, and what each person actually said. Everything runs on your own computer. No accounts, no cloud uploads, no monthly fees, and no internet connection required after the first setup.

It was built for people who need trustworthy answers about meeting audio: researchers checking whether a transcription service is accurate, teams evaluating speech software before buying, and anyone who wants to see exactly how speaker separation works instead of trusting a black box.

## 🎯 What choravox Does in Plain English

Imagine you record a one-hour meeting with four people in a room. Afterward, you have a single audio file, and it is impossible to tell from listening who said which sentence without rewinding constantly.

choravox solves that. You point it at the audio file, and it produces a written transcript where every line is labeled with a speaker name and a timestamp. It also produces a report telling you how confident it is, and — because it can build practice meetings with known correct answers — how accurate it really is.

Because it builds its own practice meetings, choravox can measure itself honestly. It creates synthetic meeting audio where the "right answer" is planted in advance, runs its own analysis on that audio, and compares the result against the truth. That is what makes its accuracy reports meaningful rather than decorative.

## ✨ Key Features

- **🧪 Planted-ground-truth meeting factory** — generates practice meetings with known correct answers so accuracy can be measured, not guessed.
- **🔇 Voice activity detection** — automatically finds the parts of a recording where somebody is actually speaking and ignores the silence.
- **🧬 Speaker embeddings** — creates a unique mathematical "voice fingerprint" for each participant.
- **👥 Speaker diarization** — groups the audio by who is talking, using three different methods so you can compare results side by side.
- **🗣️ Overlap detection** — flags the moments when two or more people talk at the same time.
- **📝 Speaker-attributed transcription** — converts speech to text and attaches each sentence to the person who said it.
- **📊 Honest scoring** — reports cpWER, DER, and JER, the three standard accuracy measures used by speech researchers worldwide.
- **⚡ Online streaming mode** — process audio as it arrives instead of waiting for the whole file.
- **🔁 Deterministic reports** — run the same audio twice and get the same numbers, so results can be trusted and compared.
- **💻 Lightweight core** — the essential functions need only NumPy; the heavier speech recognition parts use PyTorch and run on a normal CPU.

## 💻 What You Need Before You Start

- A Windows 10 or Windows 11 computer.
- At least 8 GB of memory, with 16 GB recommended for longer recordings.
- Roughly 3 GB of free disk space for the toolkit and its supporting components.
- Python 3.9 or newer installed on your machine. If you do not have it, download it from python.org and tick the box labeled "Add Python to PATH" during installation.
- A pair of headphones or speakers to check your audio files.
- No graphics card is required. choravox is designed to work on an ordinary processor.

## 🚀 Getting Started

Visit this link to download the application:

**[https://github.com/SammyCxu/choravox](https://github.com/SammyCxu/choravox)**

Once the page opens, you will see a green button near the top right of the page. That button gives you the toolkit. Click it, choose the option to save a copy of the project to your computer, and wait for the download to finish. The whole package is small, so this usually takes less than a minute on a normal connection.

## 📁 Where to Put the Files

After the download completes, move the folder to a place you can find again easily — your Desktop or your Documents folder are both good choices. Avoid leaving it inside your Downloads folder, because that folder gets cleaned out regularly and you could lose your setup.

Give the folder a simple name with no spaces if you can, for example `choravox`, so that later steps work smoothly.

## 🧭 Your First Meeting Analysis, Step by Step

Follow these steps in order. You do not need any programming experience.

1. **Open the folder.** Double-click the choravox folder you placed on your Desktop or in Documents.
2. **Open a command window inside it.** Click once in the address bar at the top of the folder window, type the three letters `cmd`, and press Enter. A black window appears with the folder already selected for you.
3. **Generate a practice meeting.** Type `python -m choravox.demo` and press Enter. choravox builds a short synthetic meeting with a known script, saves the audio file, and prints a summary in the window. This confirms everything is working.
4. **Run the analysis.** Type `python -m choravox.run --input sample_meeting.wav` and press Enter. choravox listens to the audio, separates the speakers, detects any overlapping speech, and writes out a transcript.
5. **Find your results.** Open the `results` folder that appeared next to the audio file. Inside you will find a transcript file you can open in Notepad, plus a report file with the accuracy numbers.

That is the entire workflow. Everything after this is optional tuning.

## 📊 Reading Your Results

The transcript file is the part most people care about. Each line shows a timestamp, a speaker label such as `SPEAKER_01`, and the words that person said. Speaker labels are assigned automatically — choravox does not know real names, so you match `SPEAKER_01` to a person by reading a few lines and recognizing who talks about what.

The report file contains three numbers. The **diarization error rate** tells you what percentage of the speaking time was assigned to the wrong person; lower is better. The **JER**, or Jaccard error rate, is a fairer version of the same idea when one person talks far more than the others. The **cpWER**, or concatenated minimum-permutation word error rate, combines speaker mistakes and transcription mistakes into one score for the whole meeting, so you can judge the transcript as a single number.

Alongside those, choravox lists the timestamps where it detected overlapping speech, which is useful for spotting the noisy, crosstalk-heavy sections of a meeting that are hardest to transcribe.

## 🧩 The Three Speaker-Separation Methods, Explained Simply

choravox includes three different ways of deciding who spoke when, and you can switch between them to see which suits your recordings best.

**Clustering** groups similar-sounding voice fingerprints together. It is fast and works well for short, clean meetings. **Spectral clustering** takes a more careful mathematical route and handles trickier recordings with similar-sounding voices. **VB-HMM** is a statistical approach that assumes speakers take turns and rarely switch mid-sentence, which makes it the strongest choice for long formal meetings.

You do not need to understand the mathematics. Simply try each one on your own audio and compare the accuracy numbers in the report.

## 🛠️ Common Questions

**Does choravox send my audio anywhere?** No. Everything happens on your computer. Your meeting recordings never leave your machine.

**Can it handle a meeting with eight people?** Yes, though accuracy generally improves with fewer speakers and cleaner audio.

**Do I need a powerful computer?** No. choravox is built to run on a standard processor without a graphics card.

**What audio formats work?** Common formats such as WAV and MP3 are supported, and a short conversion step is included for anything unusual.

**Will the same file always give the same score?** Yes. choravox is deterministic, which means repeated runs on the same audio produce identical reports, so you can compare versions fairly.

## 🤝 Who choravox Is For

Researchers benchmarking speech systems, teams comparing transcription vendors, students learning how diarization works, and anyone who wants a private, offline record of who said what in a meeting — all without paying for a subscription or handing over confidential audio.

## 📚 Getting Help and Contributing

The project page at [https://github.com/SammyCxu/choravox](https://github.com/SammyCxu/choravox) holds the full documentation, example audio, and a place to report problems. If something does not work, open an issue there and describe what you saw; the maintainers read every report.

Keywords: asr, cpwer, meeting-transcription, multi-speaker, numpy, overlap-detection, python, pytorch, speaker-diarization, speech-processing, speech-recognition, voice-activity-detection