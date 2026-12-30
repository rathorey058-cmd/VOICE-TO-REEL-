# Voice-to-Reel Hindi (Antigravity Skill + Voice Cloning Pack)

अपनी आवाज़ को क्लोन करके **सीधे Hindi / Hinglish रील्स और वीडियो का वॉयसओवर** तैयार करने वाला आसान, नॉन-कोडर फ्रेंडली पैक।

> **ज़्यादा ज़रूरी सच:** Antigravity के लाइव वॉइस चैट का रॉ ऑडियो सीधे किसी रेपो को नहीं मिलता। इसलिए इस पैक में **1-कमांड वॉइस रिकॉर्डर + ऑडियो क्लीनर + Colab/Local क्लोनिंग स्क्रिप्ट + Antigravity Skill** दी गई है — जिससे आप अपनी 30 सेकंड से 5 मिनट की आवाज़ डालकर उसी आवाज़ में हर रील का वॉयसओवर बना सकते हैं।

---

## पैक में क्या-क्या है?

- `SKILL.md` — Antigravity Skill फ़ाइल (इसे Antigravity skills फ़ोल्डर में डालते ही AI आपकी स्क्रिप्ट और वॉइसओवर फ्लो समझ जाता है)।
- `scripts/record_sample.py` — माइक से 30 सेकंड से 5 मिनट का वॉइस सैंपल रिकॉर्ड करने के लिए।
- `scripts/prepare_sample.py` — `ffmpeg` से सैंपल को साफ़ (mono, 24kHz, noise/silence trim) करने के लिए।
- `scripts/clone_and_speak.py` — लोकल GPU/CPU पर `F5-TTS` या `XTTS v2` से क्लोन की गई आवाज़ में स्क्रिप्ट पढ़वाने के लिए।
- `colab/Voice_Clone_Hindi_Colab.ipynb` — **बिना महंगे लैपटॉप/GPU के** मुफ़्त Google Colab पर आवाज़ क्लोन करने की नोटबुक।
- `scripts/config.example.json` — आसान सेटिंग फ़ाइल।

---

## तेज़ शुरुआत (3 आसान स्टेप)

### स्टेप 1 — अपनी आवाज़ का सैंपल तैयार करें (30 सेकंड – 5 मिनट)
- शांत कमरे में रिकॉर्ड करें (फ़ोन के Voice Recorder या इस कमांड से):
  ```bash
  pip install -r requirements.txt
  python scripts/record_sample.py --seconds 60 --out samples/my_voice_raw.wav
  ```
- फिर ऑडियो को साफ़ करें:
  ```bash
  python scripts/prepare_sample.py --input samples/my_voice_raw.wav --output samples/my_voice_clean.wav
  ```

### स्टेप 2 — क्लोन आवाज़ में रील की स्क्रिप्ट बुलवाएं
- **लैपटॉप पर GPU नहीं है? (सबसे आसान):**
  `colab/Voice_Clone_Hindi_Colab.ipynb` को [Google Colab](https://colab.research.google.com/) में खोलें, `samples/my_voice_clean.wav` अपलोड करें, अपनी स्क्रिप्ट पेस्ट करें और `output/voiceover.wav` डाउनलोड कर लें।
- **लोकल मशीन पर (Python + F5-TTS/XTTS इंस्टॉल होने पर):**
  ```bash
  python scripts/clone_and_speak.py --ref samples/my_voice_clean.wav --text "नमस्ते दोस्तों, आज हम जानेंगे..." --out output/voiceover.wav
  ```

### स्टेप 3 — Antigravity Skill जोड़ें
1. `SKILL.md` को अपने Antigravity स्किल्स फ़ोल्डर में रखें (उदाहरण: `~/.gemini/config/skills/voice-to-reel-hindi/SKILL.md`)।
2. अब Antigravity में बस कहें:
   *"मेरी `output/voiceover.wav` आवाज़ और यह स्क्रिप्ट लेकर 9:16 हिंदी रील बना दो।"*

---

## ज़रूरी शर्तें (पहले यह पढ़ें)
- **आम यूज़र / बिना भारी लैपटॉप वालों के लिए (Recommended):** कोई इंस्टॉल नहीं — सीधे **Google Colab (मुफ़्त T4 GPU)** पर चलाएं। (0 GB लोकल स्पेस, कोई Python/GPU दिक्कत नहीं)।
- **लोकल मशीन पर चलाने वालों के लिए (Advanced):** केवल तभी जब आपके पास **Python 3.10–3.11**, **NVIDIA GPU**, **~8 GB खाली डिस्क स्पेस**, और **`ffmpeg`** इंस्टॉल हो (`TTS` / `f5-tts` अलग से डालना होगा)। *(Python 3.13/3.14 या बिना GPU वाले लैपटॉप पर Google Colab ही इस्तेमाल करें।)*

## लाइसेंस और नियम
- यह पैक केवल खरीददार के **व्यक्तिगत और कमर्शियल वीडियो प्रोजेक्ट्स** के लिए है।
- इसे दोबारा बेचना, पब्लिक GitHub पर अपलोड करना या बिना अनुमति बांटना मना है। पूरी जानकारी के लिए [LICENSE](LICENSE) पढ़ें।
