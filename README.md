<div align="center">

# Noah Lorch

**AI / ML Engineer · LLM applications · Computer vision · Medical imaging**

I build AI systems end to end: from the model to a tested, measured product.<br/>
MSc Biomedical Engineering · TU Berlin

<a href="https://linkedin.com/in/noah-lorch"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" height="36"></a>
<a href="https://doi.org/10.5281/zenodo.22704988"><img alt="MSc thesis code on Zenodo" src="https://img.shields.io/badge/MSc%20thesis%20on%20Zenodo-1682D4?style=for-the-badge&logo=zenodo&logoColor=white" height="36"></a>

</div>

<br/>

## Featured: Mila, a voice agent for founder calls

<a href="https://github.com/noah-ml/unfuture-voice-agent">
  <img src="https://raw.githubusercontent.com/noah-ml/unfuture-voice-agent/main/docs/images/conversation-dark.png" alt="Mila during a live call: transcript, topic chips and the speaking orb">
</a>

A browser voice agent that runs the first call with startup founders. It listens, asks about six topics, follows up
once when an answer stays vague, and saves a structured summary. ~1.7 s median from the founder's last word to Mila's
first sound · 116 automated tests · live on Render with Cloudflare D1.

**[→ Code, architecture and tests](https://github.com/noah-ml/unfuture-voice-agent)**

## What I work on

| LLM apps & agents | Computer vision | ML research |
|---|---|---|
| Real-time voice agents, RAG with local models, tool use, evals | Object detection for robotics, medical image classification | Robustness of deep learning models to image-quality loss |

## Projects

| Project | What it does | Result | Built with |
|---|---|---|---|
| **[Mila](https://github.com/noah-ml/unfuture-voice-agent)** · voice agent | Runs first calls with startup founders in German or English: Deepgram speech-to-text → Claude Haiku → ElevenLabs voice, while Claude Sonnet tracks a six-topic checklist and saves the result by tool call | ~1.7 s median response · 116 tests · deployed | FastAPI · WebSockets · React · Docker · Cloudflare D1 |
| **TrustRAG** · local RAG | Searches large PDF documents for passages and phrases and answers with a local LLM; documents never leave the machine | Runs fully offline | Python · Ollama · Llama 3.2 |
| **[mammo-iq-metrics](https://github.com/noah-ml/mammo-iq-metrics)** · MSc thesis, PTB | Measures how classifiers degrade under noise, blur, contrast, compression and resolution loss, at six severities on 20,000 mammograms | 9 models · 31 variants per image · [code](https://doi.org/10.5281/zenodo.22704988) and [data](https://doi.org/10.5281/zenodo.22704688) on Zenodo | PyTorch · SLURM (HPC) |
| **[mammo-convnext-birads45](https://github.com/noah-ml/mammo-convnext-birads45)** | ConvNeXt-Tiny fine-tuned in two phases for a heavily imbalanced dataset (5 % positives) | AUC 0.84 · specificity 0.92 on the official VinDr-Mammo test split | PyTorch |
| **PAROL6** · robot arm vision | Object detection connected to ROS 2 so a 6-DOF arm finds and grasps objects on its own | Autonomous grasping on the real arm | YOLOv8 · ROS 2 · Jetson |
| **Compressor stall detection** | Compact 1D CNN that gives early warning of stall from pressure-sensor time series | F1 0.99 ± 0.03 (5-fold CV) · 3,377 parameters | Keras |

## Toolbox

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Ctensorflow%2Csklearn%2Copencv%2Cfastapi%2Cdocker%2Ccloudflare%2Csqlite%2Cros%2Clinux%2Cgit&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Ctensorflow%2Csklearn%2Copencv%2Cfastapi%2Cdocker%2Ccloudflare%2Csqlite%2Cros%2Clinux%2Cgit&theme=light" />
    <img src="https://skillicons.dev/icons?i=py%2Cpytorch%2Ctensorflow%2Csklearn%2Copencv%2Cfastapi%2Cdocker%2Ccloudflare%2Csqlite%2Cros%2Clinux%2Cgit&theme=dark" alt="Python, PyTorch, TensorFlow, scikit-learn, OpenCV, FastAPI, Docker, Cloudflare, SQLite, ROS, Linux, Git" />
  </picture>
</p>

| Area | Tools |
|---|---|
| **LLM apps** | Claude API · tool use · structured outputs · streaming · RAG with Ollama · Deepgram · ElevenLabs · evals |
| **ML & vision** | YOLO · ConvNeXt · ResNet · EfficientNet · Weights & Biases · Hydra · SLURM / HPC |
| **Shipping** | Docker · Render · Cloudflare D1 · pytest · end-to-end browser tests |
| **AI-assisted engineering** | Claude Code · gstack · pstack · spec-kit · PRD skill · Playwright MCP · Mobbin MCP · Figma · Arize Phoenix · Napkin · Ponytail · Elephant Goldfish · REA |

## How I build with AI

1. **Specify** the feature first: requirements and acceptance criteria with spec-kit and a PRD skill.
2. **Design** the interface from real-world patterns with Mobbin MCP and Figma.
3. **Build** with Claude Code, using the gstack and pstack skill sets for planning, review and shipping.
4. **Test** in a real browser through Playwright MCP, alongside unit tests.
5. **Measure** before calling it done: latency, test results, evals and cost, with traces in Arize Phoenix.
