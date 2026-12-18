# AtomGradient ⚡

> **Continual-learning memory for any cloud or local model — plus 4-modality native inference on the edge.**

*They said weights are frozen. We made them grow with you.*

**AI Models That Grow for You.** Local memory and multimodal inference built to persist across sessions, model upgrades, and heterogeneous devices while keeping user data encrypted under local device control.

🌐 [atomgradient.com](https://atomgradient.com) · 🛠️ [Developers Portal](https://www.atomgradient.com/en/developers) ([中文](https://www.atomgradient.com/zh/developers)) · 🤗 [Qwen3.5-Chronos](https://huggingface.co/collections/AtomGradient/qwen35-chronos-6b2152963c143dbe89a0e333) · [Gemma-4-Chronos](https://huggingface.co/collections/AtomGradient/gemma-4-chronos-6b22aa47c9a22ef7bb2872b4) · <a href="https://modelscope.cn/organization/AtomGradIent"><img src="https://raw.githubusercontent.com/AtomGradient/.github/main/profile/modelscope-logo.svg" height="16" align="absmiddle" alt="ModelScope" /></a> [ModelScope (魔搭)](https://modelscope.cn/organization/AtomGradIent) · 📄 [Next-Gen NI Whitepaper](https://atomgradient.github.io/whitepapers/neural-imprint/en/) ([中文](https://atomgradient.github.io/whitepapers/neural-imprint/))

---

## Chronos Stack (`v0.6.17`)

Two decoupled native C/C++ engines — adopt local continual-learning memory standalone with **any cloud or local LLM**, run **4-modality local inference**, or pair both for cross-model memory continuity.

| Layer | Repo / Package | What it does |
|-------|----------------|--------------|
| **SDK, CLI & Scaffolds** | [**chronos-kit**](https://github.com/AtomGradient/chronos-kit) | Unified 8-platform C/C++ Dual SDK (`libchronos_learn` + `libchronos_infer` across macOS, iOS, watchOS, Windows, Linux OpenVINO, **NVIDIA CUDA `sm_75–sm_90`**, Linux ARM64 & **Android `arm64-v8a`**), Python & Apple SwiftPM (`ChronosLearnKit` / `ChronosInferKit` / `ChronosKit`), zero-account `chronos-cli`, and Apple / Android / HarmonyOS app scaffolds |
| **Continual Memory** | [**chronos-learn**](https://pypi.org/project/chronos-learn/) | Zero-inference-dependency memory kernel (`12–17 MB` RAM, `< 0.55 ms` CPU write, instant fact override, record deletion, `64–320 KB` encrypted portable snapshots + `100K`-entry paged archive) for **any cloud API or local model** |
| **4-Modality Runtime** | [**chronos-infer**](https://pypi.org/project/chronos-infer/) | Native local runtime for **LLM, VLM, ASR & streaming TTS** across Apple Metal, Intel OpenVINO, NVIDIA CUDA (`sm_75–sm_90`), Android/Linux ARMv8 NEON & edge NPUs |
| **26 Open Models** | [**Qwen3.5-Chronos**](https://huggingface.co/collections/AtomGradient/qwen35-chronos-6b2152963c143dbe89a0e333) · [**Gemma-4-Chronos**](https://huggingface.co/collections/AtomGradient/gemma-4-chronos-6b22aa47c9a22ef7bb2872b4) · [**ModelScope**](https://modelscope.cn/organization/AtomGradIent) | 26 pre-quantized models on Hugging Face & ModelScope (`CHRONOS_MODEL_MIRROR=modelscope` for Mainland China): 18 Qwen3.5 / Qwen3.8 LLM/VLM/ASR/TTS (`0.8B`–`9B` in `safetensors` & `OpenVINO INT4/INT8` incl. `Qwen3.5-Chronos-2B-VLM-OpenVINO-INT4` & `Qwen3.5-Chronos-4B-VLM-OpenVINO-INT4`, plus `Qwen3.8-Chronos-27B-8bit` & `Qwen3.8-Chronos-27B-VLM-8bit`) + 8 cross-family **Gemma 4** (`E2B`, `E4B`, `26B-A4B MoE`, `31B` — full LLM & VLM pairs) with cross-family memory continuity |
| **Homebrew Tap** | [**homebrew-tap**](https://github.com/AtomGradient/homebrew-tap) | Official macOS & Linux formula (`brew install atomgradient/tap/chronos`) |
| **Sample Apps** | [**watch-health**](https://github.com/AtomGradient/chronos-watch-health) · [**jarvis**](https://github.com/AtomGradient/chronos-jarvis) · [**rokid-relay**](https://github.com/AtomGradient/chronos-rokid-relay) · [**office-hub**](https://github.com/AtomGradient/chronos-office-hub) | Four standalone open-source reference applications across watchOS/iOS, macOS Apple Metal, Android AR glasses + iPhone, and multi-camera macOS/Linux spatial hubs |
| **Whitepapers** | [**whitepapers**](https://github.com/AtomGradient/whitepapers) | *Next-Generation Neural Imprint (NI)* architecture & multi-domain continual-learning evidence |

```text
Applications, Cloud Agents & Edge Devices
  ├── Any Cloud / On-Prem LLM (OpenAI · Claude · Qwen · DeepSeek · vLLM) ──► chronos-learn
  └── Local 4-Modality Brain  (LLM · VLM · ASR · Streaming TTS)
        ├── libchronos_infer  (Apple Metal · Intel OpenVINO · NVIDIA CUDA · ARM NEON · NPU)
        │         ▲  continuous hidden-state memory coupling
        └── libchronos_learn  (Bounded Active Memory + Paged Archive + Bitemporal Ledger · 64–320 KB encrypted bundle)
```

---

## Sample Applications

All four repositories build exclusively against public `v0.6.16` packages and include hardware-free simulation or replay modes plus bilingual (`English` / `简体中文`) guides:

| Repository | Target Platforms & SDK | Overview |
|------------|------------------------|----------|
| [**chronos-watch-health**](https://github.com/AtomGradient/chronos-watch-health) | `watchOS` + `iOS` · SwiftPM (`ChronosLearnKit` `0.6.16`) | Records physiological windows (heart rate, HRV, sleep, wrist state) locally on Apple Watch without an LLM, exports encrypted bundles to a paired iPhone, and detects personal baseline shifts. |
| [**chronos-jarvis**](https://github.com/AtomGradient/chronos-jarvis) | `macOS` (`arm64` Metal) · SwiftPM (`ChronosKit` `0.6.16`) & PyPI | Local macOS menu bar assistant (`⌃⌥Space` push-to-talk) with encrypted memory across restarts, CoreAudio echo-cancelled voice barge-in, and optional speech and vision models. |
| [**chronos-rokid-relay**](https://github.com/AtomGradient/chronos-rokid-relay) | `Android` (`arm64-v8a` NDK) + `iOS` / `macOS` · C ABI & SwiftPM `0.6.16` | Wearable object memory on Rokid Glass3 without running a language model on the glasses, paired with X25519 encrypted bundle transfer to iPhone or Mac for local Metal Q&A (includes a no-glasses simulator). |
| [**chronos-office-hub**](https://github.com/AtomGradient/chronos-office-hub) | `macOS` & `Linux` · PyPI (`chronos-learn==0.6.16`, `chronos-infer==0.6.16`) | Multi-camera spatial memory hub binding camera feeds to room locations (`lobby`, `meeting_room`, `desk_a`), preserving out-of-view object locations, with built-in `--demo-stream` replay, `ffmpeg` webcam/video ingest, and `go2rtc` RTSP/ONVIF templates. |

---

## Quickstart

```bash
# macOS / Linux — C/C++ Dual SDK + zero-account chronos-cli
curl -fsSL https://github.com/AtomGradient/chronos-kit/releases/latest/download/install.sh | sh

# Homebrew (macOS arm64 / Linux x86_64 & arm64)
brew install atomgradient/tap/chronos

# Python (macOS arm64 · Linux x86_64/arm64 · Windows x86_64)
python -m pip install chronos-infer==0.6.17 chronos-learn==0.6.17

# Mainland China mirror (ModelScope — https://modelscope.cn/organization/AtomGradIent)
export CHRONOS_MODEL_MIRROR=modelscope

# 5-second zero-account continual-learning walkthrough
chronos-cli demo
```

```python
# Python — Local continual-learning memory + native Qwen3.5-Chronos-0.8B-4bit inference
from chronos_learn import from_pretrained
from chronos_infer import ChronosBrain

ref = from_pretrained("Qwen3.5-Chronos-0.8B-4bit", allow_network=True)
with ChronosBrain.open(str(ref.model_dir), state_dir="./mem") as brain:
    brain.remember("API gateway port moved from 8080 to 9443.", topic="gateway")
    print(brain.ask("What is the current API gateway port?").answer)
```

```swift
// SwiftPM — .package(url: "https://github.com/AtomGradient/chronos-kit.git", from: "0.6.17")
import ChronosLearnKit

let mem = try ChronosMemory(stateDir: "./mem", tier: .pro)
try mem.remember("Lab-7 freezer setpoint is -80C.", topic: "lab7")
print(try mem.ask("What is the Lab-7 freezer setpoint?").capsule)
```

---

## Verified Across 27 Heterogeneous Devices

- **Apple Silicon**: Mac (`M1–M6`), iPhone & iPad (`A12–A19`, 200-turn `9B` continual dialogue within `6 GB` RAM), and Apple Watch (`watchOS` `~15 MB` standalone memory engine)
- **Windows & Linux AI PCs & GPU Servers**: Intel Core Ultra CPU + Arc iGPU (`OpenVINO INT4/INT8`, `0.37 s` streaming TTS first audio, `0.45 s` `9B` TTFT) & prebuilt **NVIDIA CUDA (`linux-x86_64-cuda`, `sm_75–sm_90`)** GPU workstations/servers
- **Mobile & Smart Wearables**: Prebuilt **Android (`android-arm64-v8a`)** dual `.so` + JNI (`Snapdragon` / `Dimensity`), native HarmonyOS (`Kirin`), and **Rokid Glass 3** AI Smart Glasses (first-person visual/voice memory + encrypted phone relay)
- **Robotics, Dual-NPU Boxes & Ultra-Light Nodes**: Rockchip `RK3576 + RK1828` dual-NPU boxes, Horizon `Sunrise X3` robotics boards, Synology ARM NAS (`968 MB` RAM), and 32-bit ARMv7 edge terminals

---

## Research & Open-Source Tools

- **Continual Learning & Architecture**: [whitepapers](https://github.com/AtomGradient/whitepapers) · [Prism](https://github.com/AtomGradient/Prism)
- **Silicon & Inference Systems**: [speculative-moe-research](https://github.com/AtomGradient/speculative-moe-research) · [apple-silicon-llm-inference](https://github.com/AtomGradient/apple-silicon-llm-inference) · [hybrid-ane-mlx-bench](https://github.com/AtomGradient/hybrid-ane-mlx-bench) · [hybird-batch-prefill-on-ane](https://github.com/AtomGradient/hybird-batch-prefill-on-ane) · [MLXLayerStream](https://github.com/AtomGradient/MLXLayerStream) · [OptMLX](https://github.com/AtomGradient/OptMLX) · [bandwidth](https://github.com/AtomGradient/bandwidth)
- **Multimodal, Apps & Agent Tooling**: [swift-qwen3-tts](https://github.com/AtomGradient/swift-qwen3-tts) · [Swing](https://github.com/AtomGradient/Swing) · [Vanilla](https://github.com/AtomGradient/Vanilla) · [PingAgent](https://github.com/AtomGradient/PingAgent) · [whisper-mps](https://github.com/AtomGradient/whisper-mps)

---

<sub>© 2026 AtomGradient (质子梯度) · Chronos SDK & CLI licensed under Apache-2.0 · Research & tools open-source under Apache-2.0 / MIT</sub>
