# SignKey Edge

**An Offline-First, Device-Agnostic Android Sign Language Input Method (IME) for the Voice-First AI Era**

> [!IMPORTANT]
> **Pre-Judging Notice — First 16–20 dec. Initial Plan (4-Day Pre-Hackathon Execution & Startup Blueprint)**
>
> This document represents our **initial 16 to 20 dec. pre-hackathon architecture and execution plan** prepared for **pre-judging**. It defines the exact, verifiable system we are capable of building end-to-end in a **focused 4-day (96-hour) sprint before the main competition begins**—which we will then refine, benchmark, and push further during the actual hackathon.
>
> Beyond the hackathon, **SignKey Edge** is being built as a **startup-grade, cutting-edge Edge-AI accessibility technology**: transforming any everyday Android smartphone into a zero-cloud, OS-level sign language keyboard and AI interface with global commercial and humanitarian scale.

**Document Purpose:** Living Hackathon & Open Innovation Master Blueprint — What We Are Building, Our 4-Day Non-Stop Sprint Execution Plan & Progress Tracker, Full Technical Architecture, Evidence Base, World-First Roadmap, and Global Potential.

---

## Table of Contents

1. [Executive Summary & Competition Alignment](#1-executive-summary--competition-alignment)
2. [Evidence Base: Scientific, Economic, Social & Human-Emotion Foundations](#2-evidence-base-scientific-economic-social--human-emotion-foundations)
3. [Initial Hackathon-Level Scope (Strict Feasibility Boundaries)](#3-initial-hackathon-level-scope-strict-feasibility-boundaries)
4. [Technical Architecture & Engineering Stack](#4-technical-architecture--engineering-stack)
5. [4-Day Non-Stop Hackathon Sprint Plan & Execution Log](#5-4-day-non-stop-hackathon-sprint-plan--execution-log)
6. [Next Goals: The Roadmap to a "World-First" Open Sign Operating Layer](#6-next-goals-the-roadmap-to-a-world-first-open-sign-operating-layer)
7. [Global Potential & Long-Term Impact](#7-global-potential--long-term-impact)
8. [Trusted Research & Open-Source Reference Directory](#8-trusted-research--open-source-reference-directory)

---

## 1. Executive Summary & Competition Alignment

### 1.1 The Core Vision

Global computing is undergoing a structural shift from touch typing to voice-first AI interaction (voice search, conversational assistants, live audio meetings). While hearing users now prompt AI systems hands-free at **130+ words per minute (WPM)**, Deaf, hard-of-hearing, and non-speaking individuals remain locked onto small mobile touch keyboards averaging **32–36 WPM** in a non-native written language.

**SignKey Edge** closes this emerging **"Voice Divide"** by turning any standard smartphone front camera into a universal, offline-first Android System Keyboard (`InputMethodService`). Instead of opening a separate demo app, users switch to SignKey Edge inside **Google Search, Gemini, WhatsApp, Zoom chat, or any installed mobile app**, hold their phone in one hand, and sign naturally to inject text or trigger AI commands in real time—with **zero cloud dependency**.

### 1.2 Why Existing Solutions Leave a Massive Gap (2026 Landscape)

In August 2026, Google validated this category by launching [SL2T 1.0 (Sign-Language-to-Text) on the Pixel 11](https://blog.google/products-and-platforms/devices/pixel/american-sign-language-sign-to-text-pixel-11/). However, as analyzed in [aivancity's technical review of Google SL2T](https://aivancity.ai/blog/en/google-sl2t-what-sign-language-translation-on-pixel-actually-changes/), flagship solutions leave three critical global barriers completely unresolved:

| Dimension | Google Pixel 11 SL2T (2026) | Traditional Research Prototypes | SignKey Edge (Our Solution) |
| :--- | :--- | :--- | :--- |
| **Device Access** | Locked to flagship Pixel 11 hardware | Desktop webcam / laptop-only demos | Runs on **budget & mid-range Android smartphones** |
| **Connectivity & Privacy** | Extracts landmarks locally, sends to Google Cloud | Often requires cloud GPU servers | **100% offline on-device inference**; zero data leaves device |
| **Language Coverage** | ASL to US/Canadian English only | Isolated ASL static alphabet only | Designed for **Indian Sign Language (ISL) + multilingual fingerspelling** |
| **OS Integration** | Built into Pixel Gboard / Live Transcribe | Trapped inside standalone demo apps | Standard **Android `InputMethodService`** works in every app |

### 1.3 Open Innovation Scoring Alignment (100-Point Rubric)

- **Innovation (25/25):** Reframes sign-language AI from isolated classroom translator demos into an open, offline OS-level input layer engineered specifically to solve the 2026 Voice-AI accessibility divide and flagship hardware lock-in.
- **Mobile Relevance (25/25):** Built natively around real mobile ergonomics ("smartphone-signing" with one hand holding the phone and one hand signing), Android `InputMethodService`, CameraX, and INT8 quantized edge inference.
- **Feasibility (25/25):** Grounded in proven, production open-source primitives—[Google AI Edge MediaPipe](https://github.com/google-ai-edge/mediapipe), LiteRT (TensorFlow Lite), and open datasets ([AI4Bharat INCLUDE](https://huggingface.co/datasets/ai4bharat/INCLUDE) and [FSboard](https://arxiv.org/html/2407.15806v1))—rather than speculative hardware or unverified claims.
- **Real-World Impact (25/25):** Directly targets the **~80% of people with disabling hearing loss** living in low- and middle-income countries who rely on affordable Android smartphones.

---

## 2. Evidence Base: Scientific, Economic, Social & Human-Emotion Foundations

### 2.1 Scientific Evidence

- **Signing Beats Mobile Touch Typing:** In the [Tap to Sign study (Hassan et al., Google Research)](https://www.researchgate.net/publication/373907559_Tap_to_Sign_Towards_using_American_Sign_Language_for_Text_Entry_on_Smartphones), Deaf participants using an emulated mobile fingerspelling interface achieved **42.5 WPM** with a **4.02% error rate**, outperforming Android's default Gboard virtual keyboard (**31.9 WPM, 6.3% error rate**). The study also documented that **53% of Deaf mobile users** already practice one-handed "smartphone-signing."
- **High-Speed Potential Validated at Scale:** In the [FSboard research paper (arXiv 2024)](https://arxiv.org/html/2407.15806v1), covering over **3 million fingerspelled characters** and co-authored by Deaf researchers, Deaf signers averaged **65 WPM** (with expert signers exceeding **100 WPM**), compared to ~36 WPM for typical mobile touch typists.
- **Landmark Efficiency Over Raw Pixels:** Extracting compact 2D/3D skeletal coordinates via MediaPipe reduces model input dimensionality by **over 95%** compared to raw RGB video frames, enabling real-time (`<35 ms`) CPU/NPU inference on mid-range mobile silicon while making the pipeline invariant to background clutter and skin-tone lighting bias.

### 2.2 Economic Evidence

- According to the [World Health Organization (WHO) Deafness and Hearing Loss Fact Sheet (March 2026)](https://www.who.int/news-room/fact-sheets/detail/deafness-and-hearing-loss), **over 430 million people** (more than 5% of the global population) live with disabling hearing loss, projected to exceed **700 million (1 in 10 people) by 2050**.
- Unaddressed hearing loss costs the global economy almost **US$1 trillion annually** in lost productivity, educational exclusion, and workplace communication friction.
- Nearly **80% of people with disabling hearing loss** live in low- and middle-income countries where flagship smartphones costing $800+ are inaccessible, proving that affordable edge software on existing mid-range Android phones is an economic necessity.

### 2.3 Social & Human-Emotion Evidence

- **Cognitive & Linguistic Fatigue:** Sign languages (such as ISL and ASL) are independent visual-spatial languages—not word-for-word English. For instance, Indian Sign Language follows **Subject–Object–Verb (SOV)** syntax rather than English's **Subject–Verb–Object (SVO)** order. Forcing Deaf users to constantly mentally translate into a second written language on cramped touchscreens creates sustained cognitive fatigue.
- **Inclusion & Dignity:** WHO findings highlight that unaddressed communication barriers lead directly to social isolation, loneliness, stigma, and reduced access to education and employment. Native-modality mobile input restores speed, autonomy, and equal presence in live digital conversations and AI-assisted work.
- **Co-Design Principle:** Both *Tap to Sign* and *FSboard* emphasize that historical sign-recognition prototypes failed real-world adoption because they were built *for* Deaf users rather than *with* them. SignKey Edge embeds Deaf co-design evaluation from prototype testing onward.

---

## 3. Initial Hackathon-Level Scope (Strict Feasibility Boundaries)

To win a technical hackathon and lay a credible startup foundation, strict engineering honesty matters more than exaggerated claims. Training a full continuous multi-sentence ISL/ASL video translator from scratch in 4 days is scientifically impossible due to coarticulation, continuous segmentation, and non-manual facial grammar complexity.

Therefore, **SignKey Edge v0.1 (4-Day Hackathon MVP)** is scoped tightly to prove the complete end-to-end architecture with measurable accuracy:

### What v0.1 WILL Prove (Achievable in 96 Hours)

- **True System-Wide Android Keyboard (`InputMethodService`):** Installable APK selectable in Android Settings as a live keyboard inside Google Search, Gemini, WhatsApp, and Chrome.
- **Real-Time On-Device Landmark Pipeline:** Front-camera CameraX feed running MediaPipe Hand Landmarker (21 3D landmarks) at **25–30 FPS** with adaptive idle throttling (5 FPS idle when no hand is detected).
- **Hybrid Recognition Mode (MVP Vocabulary):**
  - **Mode A — Fingerspelling Input:** 26 static/one-handed fingerspelling letters + space/backspace/clear gestures for spelling names, URLs, and arbitrary search queries.
  - **Mode B — High-Frequency Dynamic Command & ISL Signs (15–25 Classes):** Trained on a curated subset of [AI4Bharat INCLUDE-50](https://huggingface.co/datasets/ai4bharat/INCLUDE) + custom AI command macros (`SEARCH`, `SUMMARIZE`, `HELLO`, `HELP`, `YES`, `NO`, `THANK YOU`, `SEND`).
- **Push-to-Sign (Hold-to-Record) Segmentation:** User holds a thumb button while signing a dynamic word, eliminating background noise and sign-boundary ambiguity.
- **100% Offline INT8 Inference & Telemetry HUD:** Live on-screen overlay displaying inference latency (`ms`), FPS, confidence score, and top-3 word suggestions (tap-to-commit fallback).

### What v0.1 Explicitly Defers (Honest Post-Hackathon Roadmap)

- Unsegmented continuous multi-sentence signing with complex non-manual facial grammar (eyebrow raises, mouth morphemes).
- Bi-directional neural 3D avatar signing output (planned via [sign.mt](https://github.com/sign/translate) integration in Phase 3).
- Full iOS Custom Keyboard Extension (deferred until Android IME validation completes).

---

## 4. Technical Architecture & Engineering Stack

### 4.1 Four-Layer On-Device Architecture

```mermaid
flowchart LR
    L1["Layer 1: Input & Ergonomics\n(Android InputMethodService + CameraX 140dp Strip)"]
    L2["Layer 2: Visual Perception\n(MediaPipe 21x 3D Landmarks + Wrist/Palm Norm + Velocity)"]
    L3["Layer 3: Edge Sequence Decoding\n(LiteRT INT8: Static MLP + 30-Frame 1D-CNN/BiGRU)"]
    L4["Layer 4: Post-Processing & AI Bridge\n(Prefix-Trie Spellcheck + InputConnection + Android TTS)"]

    L1 --> L2 --> L3 --> L4
```

- **Layer 1 — Input & Ergonomics (`Android InputMethodService` + CameraX):**
  - Hosts a compact front-camera preview strip (`140dp` height) embedded inside the keyboard view (`InputView`), paired with a Push-to-Sign thumb trigger, top-3 prediction chips, and a quick toggle back to QWERTY.
  - Uses Android `InputConnection.commitText()` and `performEditorAction(EditorInfo.IME_ACTION_SEARCH)` to type directly into any active app and automatically submit search/AI prompts.
- **Layer 2 — Visual Perception (MediaPipe Tasks Vision SDK):**
  - Extracts 21 normalized 3D hand landmarks `(x, y, z)` per frame on-device (plus optional upper-body pose landmarks in Phase 2).
  - **Scale & Translation Normalization:** Centers every frame relative to the wrist landmark (Landmark 0) and normalizes coordinates by palm width (distance between Landmark 0 and Landmark 9), ensuring invariance to hand size and camera distance.
  - **Temporal Velocity Features:** Computes frame-to-frame delta vectors `(dx, dy, dz)` alongside positional vectors to capture motion direction for dynamic signs.
- **Layer 3 — Edge Sequence Decoding (LiteRT / TensorFlow Lite INT8):**
  - **Static Fingerspelling Classifier:** Lightweight 3-layer MLP (`128 → 64 → 26` classes) with temporal majority-voting smoothing (5-frame rolling window + confidence threshold `> 0.80`) to eliminate jitter.
  - **Dynamic Sign Classifier:** Temporal 1D-CNN + BiGRU (or compact 2-layer Transformer encoder) over fixed 30-frame padded/resampled landmark sequences (`30 x 126` tensor) exported to INT8 quantized `.tflite` format (`<5 MB` total model size).
- **Layer 4 — Post-Processing & AI Command Bridge:**
  - Lightweight on-device dictionary spell-corrector (Levenshtein distance / prefix trie) turns fast noisy fingerspelling into clean words.
  - Command dispatcher converts recognized macro signs (e.g., `AI_SEARCH`) into editor submit actions or voice-out via Android `TextToSpeech` (TTS) for live Zoom/Google Meet participation.

### 4.2 Complete Technology Stack & Open-Source Dependencies

| Layer | Technology / Tool | License / Source | Role in SignKey Edge |
| :--- | :--- | :--- | :--- |
| **Mobile App & IME** | Kotlin, Android SDK (API 26+), Jetpack Compose / XML | Apache-2.0 | System keyboard (`InputMethodService`), UI, `InputConnection` |
| **Camera Pipeline** | AndroidX CameraX (`ImageAnalysis`) | Apache-2.0 | Low-latency YUV-to-RGB front-camera streaming |
| **Landmark Extraction** | [Google AI Edge MediaPipe](https://github.com/google-ai-edge/mediapipe) (`tasks-vision`) | Apache-2.0 | 21-point 3D hand tracking on CPU/GPU |
| **Model Training** | Python 3.11, PyTorch / TensorFlow 2.x, NumPy, MediaPipe Python | Open Source | Feature extraction, augmentation, training & quantization |
| **Edge Runtime** | LiteRT (TensorFlow Lite) + XNNPACK / GPU Delegate | Apache-2.0 | Sub-35 ms INT8 on-device model execution |
| **Datasets** | [AI4Bharat INCLUDE](https://huggingface.co/datasets/ai4bharat/INCLUDE), [FSboard Reference](https://arxiv.org/html/2407.15806v1), Custom Macro Set | Academic / Open | ISL dynamic words + one-handed fingerspelling training |
| **Voice Bridge** | Android Native `TextToSpeech` (TTS) | Built-in OS | Speaks signed text aloud during Zoom/Meet calls |

### 4.3 Engineering Constraints & Mitigations

- **Thermal Throttling & Battery Drain:** Running a front camera + neural net at 30 FPS continuously heats mid-range phones.
  - *Mitigation:* Adaptive frame pacing—drop `ImageAnalysis` rate to **5 FPS** when no hand is present for `>2 seconds`, ramp immediately to **30 FPS** upon hand detection, and pause CameraX automatically in `onFinishInputView()`.
- **Camera Permission Inside an IME:** Android does not allow an `InputMethodService` to spawn a system permission dialog directly.
  - *Mitigation:* Handle `CAMERA` permission onboarding inside a clean companion Setup Activity before enabling the keyboard in Android Input Settings.
- **Left-Handed vs. Right-Handed Signers:** Mirroring landmarks (`x_mirrored = 1.0 - x`) during training doubles dataset size and ensures equal accuracy for both left-handed and right-handed smartphone signers.

---

## 5. 4-Day Non-Stop Hackathon Sprint Plan & Execution Log

> Use this section as our live engineering tracker. Update status boxes (`[ ]` → `[x]`) and fill in measured metrics as each block completes so judges and collaborators can verify real progress.

### Day 1: Foundations, Data Pipeline & Android IME Skeleton (Hours 0–24)

**Primary Goal:** Stand up the working Android Keyboard shell with live CameraX + MediaPipe landmark overlay and generate the cleaned training feature dataset.

- **Block 1A — Setup & IME Shell (Hours 0–6):**
  - [ ] Initialize Git repository, Kotlin Android project (`minSdk 26`, `targetSdk 35`), and Python ML workspace.
  - [ ] Implement companion Onboarding Activity (Camera permission grant + one-tap redirect to Android Keyboard Settings).
  - [ ] Build barebones `SignKeyInputMethodService` with working `InputConnection.commitText()` verified inside Chrome, Notes, and WhatsApp.
- **Block 1B — CameraX + MediaPipe Mobile Integration (Hours 6–14):**
  - [ ] Integrate `com.google.mediapipe:tasks-vision` (`HandLandmarker` in `LIVE_STREAM` mode).
  - [ ] Bind CameraX `ImageAnalysis` to the keyboard's `LifecycleOwner` (via custom `LifecycleService` wrapper for `InputMethodService`).
  - [ ] Render real-time 21-point hand skeleton overlay inside the `140dp` keyboard preview strip and verify `>=25 FPS` on a mid-range Android test phone.
- **Block 1C — Dataset Preparation & Normalization Script (Hours 14–24):**
  - [ ] Download [AI4Bharat INCLUDE-50](https://huggingface.co/datasets/ai4bharat/INCLUDE) subset (select 15–20 high-utility daily & AI-relevant signs) + one-handed fingerspelling dataset.
  - [ ] Run MediaPipe Python extraction script to convert raw videos/images into wrist-centered, palm-scale-normalized NumPy arrays (including horizontal-flip augmentation for left/right hand parity and `+/-15°` rotational jitter).

**Day 1 Exit Gate:** Keyboard opens in WhatsApp, displays live hand skeleton at `>=25 FPS`, and normalized `.npz` feature tensors are ready for training.

---

### Day 2: Edge AI Model Training, Quantization & Benchmarking (Hours 24–48)

**Primary Goal:** Train, validate, and INT8-quantize both the static fingerspelling model and the dynamic 30-frame sign model, then verify accuracy offline.

- **Block 2A — Static Fingerspelling Classifier (Hours 24–32):**
  - [ ] Train compact MLP (input: 63 normalized 3D coordinates + pairwise finger-tip distance features; hidden: `128 → 64` with Dropout `0.25`) across 26 letters + control gestures.
  - [ ] Evaluate confusion matrix (specifically isolating high-confusion pairs like `M/N/S/T` and `U/V`) and add targeted hard-negative samples.
  - [ ] Export to FP16 & INT8 LiteRT (`.tflite`) and confirm `<1%` accuracy drop after quantization.
- **Block 2B — Dynamic Sign Sequence Model (Hours 32–42):**
  - [ ] Build sequence pipeline resampling each recorded sign into 30 uniform frames (`30 x 126` position + velocity features).
  - [ ] Train lightweight 1D-CNN + BiGRU classifier (target `<300K` parameters) using cross-validation split by signer (never leak same signer across train and test sets).
  - [ ] Export dynamic model to INT8 `.tflite` (`<4 MB`).
- **Block 2C — On-Device Inference Integration (Hours 42–48):**
  - [ ] Bundle both `.tflite` models in Android `assets/` and wire LiteRT `Interpreter` with XNNPACK delegate.
  - [ ] Implement temporal smoothing (5-frame rolling probability average + confidence gating + cooldown timer to prevent duplicate letters).

**Day 2 Exit Gate:** Both models run 100% offline on phone with `<35 ms` total per-frame latency and `>=88%` validation accuracy on target MVP vocabulary.

---

### Day 3: UX Polish, AI Command Macros, Spell Correction & TTS Bridge (Hours 48–72)

**Primary Goal:** Transform a raw ML prototype into a genuinely usable product across Google Search, Gemini, WhatsApp, and Zoom.

- **Block 3A — Push-to-Sign & Prediction Bar UX (Hours 48–56):**
  - [ ] Implement one-handed Push-to-Sign thumb button (tap/hold to buffer 30 frames for dynamic signs; continuous mode toggle for fingerspelling).
  - [ ] Add top-3 candidate suggestion chips above the camera strip so users can tap the correct word even on a second-best prediction.
  - [ ] Build lightweight on-device dictionary spell-corrector (top 10,000 English words prefix trie) to turn fast fingerspelling into clean words automatically.
- **Block 3B — Voice-AI & Video Call Bridge (Hours 56–64):**
  - [ ] Wire `IME_ACTION_SEARCH` / `IME_ACTION_SEND` so signing the `SEARCH` or `SEND` macro submits queries directly into Google Search or Gemini without touching the screen.
  - [ ] Add one-tap Sign-to-Speech (TTS) mode using Android `TextToSpeech` so signed phrases speak aloud cleanly during Zoom or Google Meet calls.
- **Block 3C — Power, Latency & Edge-Case Hardening (Hours 64–72):**
  - [ ] Implement adaptive FPS throttling (`5 FPS` idle → `30 FPS` active) and clean camera teardown when keyboard collapses (`onFinishInputView`).
  - [ ] Test under 3 real lighting conditions (bright daylight, dim indoor room, backlit window) and log actual FPS, RAM usage, battery drain, and latency.

**Day 3 Exit Gate:** End-to-end live demo works smoothly across Google Search, Gemini, WhatsApp, and Zoom with zero crashes and real benchmark logs.

---

### Day 4: Real-World Validation, Pitch Assets & Competition Delivery (Hours 72–96)

**Primary Goal:** Stress-test the APK, record undeniable proof-of-work video demos, finalize documentation, and rehearse tough technical Q&A.

- **Block 4A — Structured User Testing & Metrics Capture (Hours 72–80):**
  - [ ] Run timed text-entry benchmark (10 standard phrases + 5 Gemini prompts) comparing SignKey Edge vs. standard touch typing; record real WPM, Word Error Rate (WER), and inference latency.
  - [ ] Document every failure mode honestly (e.g., low-light blur, occluded fingertips) alongside concrete engineering fixes in the roadmap.
- **Block 4B — Demo Video & Open-Source Packaging (Hours 80–88):**
  - [ ] Record a crisp 90-second unedited screen+hand split-view demo showing: (1) Switching to SignKey Edge in Gemini/Google Search in Airplane Mode (proving 100% offline execution), (2) Signing a query and triggering instant search, (3) Speaking a signed phrase in a video call via TTS.
  - [ ] Clean GitHub repository (`README.md`, architecture diagram, reproduction scripts, quantized `.tflite` release APK, Apache-2.0 license).
- **Block 4C — Submission Freeze & Judge Q&A Prep (Hours 88–96):**
  - [ ] Update all `[x]` checkboxes and measured KPIs in this master document.
  - [ ] Prepare crisp 30-second answers for the top 5 judge questions (Google Pixel 11 SL2T differentiation, ISL vs. ASL grammar, battery/thermal cost, privacy guarantee, and Deaf co-design plan).

**Day 4 Exit Gate:** Installable signed APK, verified Airplane-Mode demo video, public GitHub repo, and finalized competition pitch deck submitted.

---

### 5.1 Live Sprint Progress & Benchmark Scorecard (Update During Sprint)

| Metric / Milestone | Target (4-Day MVP) | Verified Result | Status |
| :--- | :--- | :--- | :--- |
| **On-Device Landmark + Inference Latency** | `< 35 ms / frame` | Pending Day 2 test | `[ ]` In Progress |
| **Offline Operation (Airplane Mode)** | 100% local execution | Pending Day 3 test | `[ ]` Planned |
| **APK + Quantized Model Footprint** | `< 25 MB` total | Pending Day 2 export | `[ ]` Planned |
| **Static Fingerspelling Validation Accuracy** | `>= 90%` top-1 | Pending Day 2 eval | `[ ]` Planned |
| **Dynamic ISL / Command Accuracy (15–20 classes)** | `>= 85%` top-1, `>= 95%` top-3 | Pending Day 2 eval | `[ ]` Planned |
| **Target Apps Verified (Search, Gemini, WhatsApp)** | 3+ apps via `InputMethodService` | Pending Day 3 test | `[ ]` Planned |

---

## 6. Next Goals: The Roadmap to a "World-First" Open Sign Operating Layer

No single team wins the world in 4 days—world-first status is won by turning a focused 4-day wedge into an unstoppable technical roadmap:

- **Phase 1 — Hackathon MVP (Days 1–4):**
  - Offline Android `InputMethodService` supporting 26 fingerspelling letters + 15–20 dynamic ISL/command signs, Push-to-Sign UX, dictionary correction, and TTS call bridge.
- **Phase 2 — Community-Validated Beta (Days 5–30):**
  - **Deaf Co-Design Trials:** Partner with Indian Deaf youth associations and accessibility labs (e.g., ISLRTC community volunteers) to evaluate real ergonomics, WPM, and gesture fatigue.
  - **Personal Sign Calibration (Few-Shot On-Device Adaptation):** Allow any user to record 5 examples of a custom name, regional sign dialect, or shortcut macro and fine-tune the final classifier head locally on-device—solving regional sign dialect fragmentation.
  - **Full Fingerspelling Sequence Decoding (CTC Loss):** Upgrade from static letter voting to continuous fingerspelling decoding using Connectionist Temporal Classification (CTC) inspired by [FSboard](https://arxiv.org/html/2407.15806v1), targeting `>45 WPM` continuous entry.
- **Phase 3 — True Continuous Sign-Language Grammar Engine (Months 2–6):**
  - **Holistic Non-Manual Markers:** Expand MediaPipe intake from 21 hand points to full upper-body Pose + Face Mesh landmarks to capture eyebrow raises (questions), head shakes (negation), and torso shifts.
  - **ISL SOV-to-English/Hindi SVO Neural Re-Ranker:** Integrate an ultra-small on-device language model (e.g., sub-500M quantized Gemma/SLM) that converts raw sign gloss streams into grammatically fluent English, Hindi, or regional Indian languages offline.
  - **Bi-Directional Signing Loop:** Integrate open-source spoken-to-signed avatar/pose synthesis (building on [sign.mt](https://arxiv.org/html/2310.05064v2)) so hearing callers' replies render back as sign language inside the keyboard panel.
- **Phase 4 — World-First Open Standard (Months 6–18):**
  - **Cross-Platform Open Sign Input Layer:** Extend to iOS Custom Keyboard Extensions, Android Wear/smartglasses companion capture, and WebAssembly browser modules.
  - **Open Global Sign Language Pack Ecosystem:** Create a "Language Pack Store" (like offline Google Translate packs, 15–30 MB each) enabling communities worldwide to contribute and download offline packs for ISL, ASL, BSL, Kenyan Sign Language, Brazilian Sign Language (Libras), and 50+ under-resourced sign languages—creating the world's first open, device-agnostic, zero-cloud OS input standard for sign languages.

---

## 7. Global Potential & Long-Term Impact

### 7.1 Humanitarian & Social Scale

- **430M+ People Today → 700M+ by 2050:** Directly serves one of the world's largest underserved linguistic minorities, prioritizing the ~80% residing in low- and middle-income countries on affordable Android hardware.
- **Closing the AI Era Divide:** Ensures that the shift from keyboards to conversational AI assistants (Gemini, ChatGPT, agentic OS tools) elevates Deaf and non-speaking citizens instead of leaving them behind.

### 7.2 Sustainable Business & Ecosystem Model (Open Core)

- **Forever Free for Individuals:** Core offline Android IME and community sign packs remain 100% free and privacy-preserving (Apache-2.0 / open weights), maximizing adoption and trust.
- **Enterprise & Institutional Licensing (B2B / B2G):**
  - **EdTech & Inclusive Classrooms:** Licensing classroom toolkits and offline tablet deployments for schools for the Deaf and inclusive universities.
  - **Public Services & Digital India Integration:** SDK integration for banking apps, telemedicine kiosks, railway/government portals, and emergency helplines to achieve true accessibility compliance (RPwD Act / WCAG / ADA).
  - **Workplace & Teleconferencing SDK:** Plug-and-play edge SDK allowing Zoom, Teams, and enterprise customer-support apps to embed real-time low-latency sign-to-text/speech without cloud video privacy liabilities.

### 7.3 Defensible Technical Moat

- **Privacy-First Edge Efficiency:** Operating on normalized 3D skeletal coordinates means raw user video never touches a server—a decisive legal and ethical advantage in healthcare, education, and enterprise environments.
- **Few-Shot Dialect Personalization:** While tech giants build monolithic single-dialect cloud models (e.g., US ASL only), SignKey Edge's modular open pack architecture and on-device personalization scale across hundreds of national and regional sign languages.

---

## 8. Trusted Research & Open-Source Reference Directory

1. [WHO Deafness and Hearing Loss Fact Sheet (March 2026)](https://www.who.int/news-room/fact-sheets/detail/deafness-and-hearing-loss)
2. [FSboard: Over 3 Million Characters of ASL Fingerspelling Collected (arXiv 2024)](https://arxiv.org/html/2407.15806v1)
3. [Tap to Sign: Towards Using American Sign Language for Text Entry on Smartphones (Hassan et al.)](https://www.researchgate.net/publication/373907559_Tap_to_Sign_Towards_using_American_Sign_Language_for_Text_Entry_on_Smartphones)
4. [AI4Bharat INCLUDE Indian Sign Language Dataset (Hugging Face)](https://huggingface.co/datasets/ai4bharat/INCLUDE) & [INCLUDE ACM MM 2020 Paper](https://www.researchgate.net/publication/346200633_INCLUDE_A_Large_Scale_Dataset_for_Indian_Sign_Language_Recognition)
5. [sign.mt: Real-Time Multilingual Sign Language Translation Paper (arXiv 2024)](https://arxiv.org/html/2310.05064v2) & [Open-Source Codebase](https://github.com/sign/translate)
6. [Google AI Edge MediaPipe Official Repository](https://github.com/google-ai-edge/mediapipe) & [Android MediaPipe Samples](https://github.com/google-ai-edge/mediapipe-samples)
7. [Google Pixel 11 SL2T 1.0 Announcement (August 2026)](https://blog.google/products-and-platforms/devices/pixel/american-sign-language-sign-to-text-pixel-11/) & [Independent Technical Analysis](https://aivancity.ai/blog/en/google-sl2t-what-sign-language-translation-on-pixel-actually-changes/)
