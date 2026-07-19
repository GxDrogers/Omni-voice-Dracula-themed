# 🎙️ OmniVoice Free - Google Colab + Gradio UI

Run **OmniVoice** completely free on **Google Colab** with a simple **Gradio interface**—no local installation required.

Generate realistic AI voices, clone voices, design custom voices, and synthesize speech in **600+ languages**, all from your browser.

---

## 🚀 Features

✅ Run entirely on **Google Colab**

✅ No installation required on your PC

✅ Voice Cloning

✅ Voice Design using text prompts

✅ Automatic Voice Generation

✅ Supports **646+ languages**

✅ Built-in Gradio Web Interface

✅ Free to use

---

# 📌 Open in Google Colab

Click the notebook below to get started.

> **(Add your Colab badge here after uploading the notebook.)**

```md
[![Open In Colab]([https://colab.research.google.com/assets/colab-badge.svg](https://colab.research.google.com/drive/1tgfxR5xY2ZZixi2B2Er0hR7EEw4qCW9b?usp=sharing))](YOUR_COLAB_LINK)
```

---

# ✨ Voice Generation Modes

## 🎤 Voice Cloning

Upload a reference audio clip and OmniVoice will clone the speaker's voice.

You may also provide the transcript for better accuracy.

If left blank, the notebook automatically transcribes the audio.

---

## 🎨 Voice Design

Create completely new voices simply by describing them.

Example:

```
female, young adult, british accent, high pitch
```

You can control:

- Gender
- Age
- Pitch
- Speaking Style
- Accent
- Chinese Dialects
- And more...

---

## 🤖 Auto Voice

Don't want to choose a voice?

Simply type your text and let OmniVoice automatically select a suitable voice.

---

# 🌎 Multilingual Support

OmniVoice supports speech generation in over **646 languages**, making it one of the most capable multilingual text-to-speech models available.

---

# 😂 Expressive Speech

You can insert emotion tags directly into your text.

Example:

```
Hello!

[laughter]

How are you today?
```

Supported tags include:

```
[laughter]
[sigh]
[sniff]
[question-en]
[surprise-ah]
[dissatisfaction-hnn]
```

---

# ⚙️ Generation Settings

| Parameter | Description |
|-----------|-------------|
| Diffusion Steps | Higher values improve quality but increase generation time. |
| Speed | Control speaking speed (<1 slower, >1 faster). |

Recommended:

- **16 Steps** → Fast previews
- **32 Steps** → Best quality

---

# 🚀 Quick Start

1. Open the Google Colab notebook.
2. Change Runtime → **GPU (T4 recommended)**.
3. Run the installation cell.
4. Run the model loading cell (first download is around **3–5 GB**).
5. Launch the Gradio interface.
6. Open the generated public URL.
7. Start generating voices!

---

# 💻 Requirements

- Google Account
- Google Colab
- GPU Runtime (T4 recommended)

No additional software is required.

---

# 📂 Repository Structure

```
Omni-voice-free/
│
├── OmniVoice_my_version.ipynb
├── README.md
└── LICENSE
```

---

# 🙏 Credits

This repository provides an easy-to-use **Google Colab implementation** of OmniVoice.

### Original Project

- **OmniVoice Team (k2-fsa)** for the amazing model.
- **Gradio** for the web interface.

This repository simply makes the model easier to run on Google Colab.

---

# 📜 License

The notebook in this repository is provided for educational and personal use.

The original **OmniVoice** model is licensed under the **Apache-2.0 License**.

Please refer to the original OmniVoice repository for licensing details.

---

# ⭐ Support

If this repository helped you, consider giving it a ⭐ on GitHub!

It helps others discover the project and supports future updates.

Happy Voice Cloning! 🎙️
