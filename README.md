# ✂️ QuickClip — Zero-Download Video Clipper

Extract exact video clips and **9:16 vertical Shorts/Reels** from long YouTube or direct video URLs **without downloading the full file**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/quickclip/blob/main/QuickClip.ipynb)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Gradio-orange)](https://3a692979187e829d5e.gradio.live/)

## 🚀 Live Demo
Try it right now in your browser (no setup needed):  
👉 **[https://3a692979187e829d5e.gradio.live/](https://3a692979187e829d5e.gradio.live/)**  
*(Note: This temporary Colab/Gradio demo link is active for 72 hours. If it's offline, click the **Open in Colab** badge above to run your own instance in 1 click!)*

## 🎥 Demo
![QuickClip Demo](demo.gif)

## ✨ Features
- **Zero Full Download:** Fetches only the exact timestamp range using `yt-dlp --download-sections` + `ffmpeg`.
- **Auto 9:16 Vertical Reframe:** One-click center crop to `1080x1920` for YouTube Shorts and Instagram Reels.
- **Clean Web UI:** Built with **Gradio** — paste a URL, pick timestamps, preview inline, and download.
- **Zero Local Setup:** Runs completely in the browser via Google Colab.

## 🛠️ Tech Stack
- **Python**
- **yt-dlp** (partial stream extraction)
- **FFmpeg** (precise cutting & 9:16 scaling)
- **Gradio** (interactive web frontend)

## 📖 How to Use (1-Click)
1. Open the **Live Demo** link above (or click **Open in Colab**).
2. Paste a public YouTube or direct video URL.
3. Enter your **Start Time** and **End Time** (e.g., `00:01:00` → `00:01:15`).
4. Toggle **Auto-crop to 9:16 Vertical** if you're making a Short/Reel.
5. Click **Extract Clip**, preview the result, and hit **Download**.

## 🗺️ Roadmap
- [ ] Keyword / quote search using transcripts (`youtube-transcript-api`)
- [ ] Auto-burned subtitles for Shorts/Reels
- [ ] Permanent hosted web app on Hugging Face Spaces

## ⭐ Support
If this tool saves you time or bandwidth, please give the repo a **star**!
