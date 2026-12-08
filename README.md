<h1 align="center">Noah Lorch</h1>

<p align="center">
  <b>AI / ML Engineer · LLM Applications · Computer Vision</b><br/>
  MSc Biomedical Engineering · TU Berlin
</p>

<p align="center">
  <a href="https://linkedin.com/in/noah-lorch"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

<br/>

I build AI applications and take them all the way to production: LLM-powered products, computer vision systems, and the models underneath them. That includes the parts that make them usable: latency, tests, evals and cost.

Recent work covers a real-time voice agent built on LLMs, vision for a robot arm, and research on how robust deep learning models stay when their input data gets worse.

<br/>

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Mila · AI voice agent</h3>
      <p>Browser-based voice agent that holds structured interviews in German or English. Streams speech-to-text → Claude → text-to-speech, while a second model updates a checklist in the background and saves the result with a tool call.</p>
      <p>
        <code>~1.8 s response</code> <code>115 tests</code> <code>deployed</code><br/>
        FastAPI · WebSockets · Docker · Render · Cloudflare D1
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>PAROL6 robot arm vision</h3>
      <p>Computer vision for a PAROL6 6-DOF robot arm: YOLO object detection connected to ROS 2, so the arm can locate and grasp objects on its own.</p>
      <p>
        <code>YOLO</code> <code>ROS 2</code> <code>6-DOF</code><br/>
        Object detection · robot integration · autonomous grasping
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/noah-ml/mammo-iq-metrics">mammo-iq-metrics</a></h3>
      <p>MSc thesis with PTB: how much do deep learning classifiers degrade when image quality drops? Noise, blur, contrast, compression and resolution loss at six severities, on 20,000 mammograms.</p>
      <p>
        <code>9 models</code> <code>31 variants / image</code> <code>reproducible</code><br/>
        <a href="https://doi.org/10.5281/zenodo.22704988">Code</a> and <a href="https://doi.org/10.5281/zenodo.22704688">models & data</a> on Zenodo
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/noah-ml/mammo-convnext-birads45">mammo-convnext-birads45</a></h3>
      <p>ConvNeXt-Tiny image classifier fine-tuned in two phases, with sampling and loss weighting for a heavily imbalanced dataset (5% positives).</p>
      <p>
        <code>AUC 0.84</code> <code>Spec. 0.92</code> <code>PyTorch</code><br/>
        Evaluated on the official VinDr-Mammo test split
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>TrustRAG · local RAG agent for PDFs</h3>
      <p>Built a RAG agent that searches large PDF documents for text passages and phrases, retrieves the relevant pages and writes the answer with a local LLM served by Ollama. Documents never leave the machine, so it works for confidential files.</p>
      <p>
        <code>RAG</code> <code>local LLM</code> <code>large PDFs</code><br/>
        Python · Ollama · Llama 3.2 · PDF text extraction · retrieval
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>Compressor stall detection · 1D CNN</h3>
      <p>Early-warning classifier for an axial compressor: a compact 1D CNN that tells stable operation from stall in pressure-sensor time series (548 recordings, 1,400 time steps each). Three Conv1D blocks and global average pooling keep it at 3,377 parameters, small enough to generalise from little data. Applied Deep Learning in Engineering, TU Berlin.</p>
      <p>
        <code>F1 0.99 ± 0.03 (5-fold CV)</code> <code>hold-out F1 1.00</code> <code>3,377 params</code><br/>
        Keras · time-series classification · stratified k-fold · early stopping
      </p>
    </td>
  </tr>
</table>

<br/>

## Stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Ctensorflow%2Csklearn%2Copencv%2Cfastapi%2Cdocker%2Ccloudflare%2Csqlite%2Cros%2Clinux%2Cgit&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Ctensorflow%2Csklearn%2Copencv%2Cfastapi%2Cdocker%2Ccloudflare%2Csqlite%2Cros%2Clinux%2Cgit&theme=light" />
    <img src="https://skillicons.dev/icons?i=py%2Cpytorch%2Ctensorflow%2Csklearn%2Copencv%2Cfastapi%2Cdocker%2Ccloudflare%2Csqlite%2Cros%2Clinux%2Cgit&theme=dark" alt="Python, PyTorch, TensorFlow, scikit-learn, OpenCV, FastAPI, Docker, Cloudflare, SQLite, ROS, Linux, Git" />
  </picture>
</p>

**LLM apps:** Claude API · tool use · structured outputs · streaming · RAG with local models (Ollama) · speech-to-text and text-to-speech (Deepgram, ElevenLabs) · evals

**ML & vision:** YOLO · ConvNeXt / ResNet / EfficientNet · Weights & Biases · Hydra · SLURM / HPC

**Shipping:** Docker · Render · Cloudflare D1 · pytest · end-to-end browser tests

**AI-assisted engineering:** Claude Code · gstack · pstack · spec-kit · PRD skill · Playwright MCP · Mobbin MCP · Figma · Arize-Phoenix · Napkin · Ponytail · Elephant Goldfish · REA
