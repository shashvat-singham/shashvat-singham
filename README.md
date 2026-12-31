<div align="center">

# Shashvat Singham

**Senior Forward Deployed AI Engineer.** I take GenAI, agentic and RAG systems from a customer's whiteboard to production,<br>
and I fix the libraries they run on.

IIT Kanpur alumnus · Specialization in Computer Science & Engineering and Physics · 4+ years · India, working remote

[![Portfolio](https://img.shields.io/badge/Portfolio-shashvat--singham.vercel.app-111?style=for-the-badge)](https://shashvat-singham.vercel.app)
&nbsp;
![Open to remote roles](https://img.shields.io/badge/Open%20to-remote%20AI%20%2F%20ML%20%2F%20quant%20roles-26a69a?style=for-the-badge)

</div>

---

## About me

I'm a forward deployed AI engineer and **IIT Kanpur** graduate, specialising in Computer Science & Engineering and Physics, with 4+ years of building AI systems that run in production.
I work next to the customer: find the workflow that is costing money, prototype on their own data, ship it
(React frontends to Databricks pipelines, on AWS and Azure) and stay until it holds up.
I also founded **Alephix Intelligence**, where I build and operate automated trading desks across crypto, Indian and global markets.

I like taking research all the way to working software, and fixing the libraries I depend on along the way: my patches are merged in
**JAX**, **pandera** and **qdrant-client**, with more in review at vLLM, Hugging Face and Optax.

**Looking for:** remote roles in forward deployed and applied AI engineering, machine learning, or quant research and development.

---

## Experience

| Role | Where | What I shipped |
| --- | --- | --- |
| **Senior Forward Deployed AI Engineer** | SaxeCap · Apr 2026 – present | Full-stack GenAI, agentic and RAG platforms for PE portfolio companies in healthcare and financial services, working directly with C-suite stakeholders. VytlOne Analytics and Maintenance Hub are in production. |
| **AI Research Engineer** | EXL · May 2024 – Apr 2026 | An agentic bot for video segmentation, summarisation and structured extraction (LLMs, OCR, multimodal embeddings; accuracy up 40%), LangChain/LangGraph agents, NLP pipelines on SageMaker and Azure Kubernetes, and an MCP server for tool-augmented automation. |
| **Machine Learning Engineer** | Anthropic · Oct 2025 – Jan 2026 · Remote | Fine-tuning and post-training work on Claude Opus 4.6: data curation, supervised fine-tuning, evaluation pipelines, systematic error analysis and scalable evaluation tooling for model quality and reliability. |
| **Intern, then Software Engineer** | DeepInsights · May 2023 – Apr 2024 | A Zoom meeting bot on the Meeting SDK that captures raw audio and video and syncs it to S3 from a Django backend, behind a secured sign-in flow. |

---

## Open source

Merged upstream:

| Project | Change |
| --- | --- |
| [**jax-ml/jax**](https://github.com/jax-ml/jax/pull/40025) | `jnp.histogram` on an empty array raised instead of returning empty bins |
| [**unionai-oss/pandera**](https://github.com/unionai-oss/pandera/pull/2443) | Integer coercion overflow is reported instead of wrapping silently |
| [**unionai-oss/pandera**](https://github.com/unionai-oss/pandera/pull/2470) | A string `validation_depth` is coerced instead of silently turning validation off |
| [**qdrant/qdrant-client**](https://github.com/qdrant/qdrant-client/pull/1343) | Sparse vectors are validated with real errors instead of `assert` (stripped under `-O`) |
| [**qdrant/qdrant-client**](https://github.com/qdrant/qdrant-client/pull/1341) | Negative score indices in formula variables are rejected |
| [**agentvivekkumar/dontbemichael**](https://github.com/agentvivekkumar/dontbemichael/pull/93) | Overflowing tab rows scroll with the mouse wheel, with an edge fade |

In review: [vLLM](https://github.com/vllm-project/vllm/pull/52541), [Hugging Face datasets](https://github.com/huggingface/datasets/pulls?q=is%3Apr+author%3Ashashvat-singham),
[Optax](https://github.com/google-deepmind/optax/pull/1752), [DVC](https://github.com/treeverse/dvc/pull/11082),
[PyMilvus](https://github.com/milvus-io/pymilvus/pull/3760) and the [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python/pulls?q=is%3Apr+author%3Ashashvat-singham) —
[all pull requests →](https://github.com/pulls?q=is%3Apr+author%3Ashashvat-singham+-user%3Ashashvat-singham)

---

## Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://inter-iit-isro-site.vercel.app"><img src="https://raw.githubusercontent.com/shashvat-singham/Inter-IIT-ISRO/main/docs/demo/demo.gif" width="100%" alt="ISRO Moon Mapping demo"></a>
<h3>ISRO Moon Mapping</h3>
<b>Bronze medal, Inter IIT Tech Meet 11.0.</b> Attention-guided super-resolution of Chandrayaan-2 TMC imagery up to 16× (28.26 dB PSNR at 4×), stitched into 6400² lunar-atlas tiles.<br>
<sub>PyTorch · U-Net + spatial attention · conditional GAN · computer vision</sub><br>
<a href="https://inter-iit-isro-site.vercel.app"><b>Live</b></a> · <a href="https://github.com/shashvat-singham/Inter-IIT-ISRO"><b>Code</b></a>
</td>
<td width="50%" valign="top">
<a href="https://nnrepair.streamlit.app"><img src="https://raw.githubusercontent.com/shashvat-singham/CSE-Research/main/docs/demo/demo.gif" width="100%" alt="NNRepair demo"></a>
<h3>NNRepair</h3>
Repairs a trained neural network without retraining: fault localisation picks a layer, Z3 solves for the weight deltas, and per-label experts are combined. 184 experiment runs, browsable live.<br>
<sub>Python · Z3 SMT solver · TensorFlow · Streamlit</sub><br>
<a href="https://nnrepair.streamlit.app"><b>Live</b></a> · <a href="https://github.com/shashvat-singham/CSE-Research"><b>Code</b></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://shashvat-mbti.vercel.app"><img src="https://raw.githubusercontent.com/shashvat-singham/myers-briggs-personality-prediction/main/docs/demo/demo.gif" width="100%" alt="MBTI Personality Prediction demo"></a>
<h3>MBTI Personality Prediction</h3>
Predicts a Myers–Briggs type from how someone writes, one classifier per axis, served from a Flask API to a Next.js test-and-results app.<br>
<sub>scikit-learn · NLP · Flask · Next.js · Firebase</sub><br>
<a href="https://shashvat-mbti.vercel.app"><b>Live</b></a> · <a href="https://github.com/shashvat-singham/myers-briggs-personality-prediction"><b>Code</b></a>
</td>
<td width="50%" valign="top">
<a href="https://tweet-response.vercel.app"><img src="https://raw.githubusercontent.com/shashvat-singham/tweet-response/main/docs/demo/demo.gif" width="100%" alt="Tweet Emotion Recognition demo"></a>
<h3>Tweet Emotion Recognition</h3>
A 176k-parameter bidirectional LSTM that reads a tweet and names one of six emotions, with the architecture, training curves and error analysis on the page.<br>
<sub>TensorFlow / Keras · PyTorch port · RNN · NLP</sub><br>
<a href="https://tweet-response.vercel.app"><b>Live</b></a> · <a href="https://github.com/shashvat-singham/tweet-response"><b>Code</b></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/shashvat-singham/neural-style-transfer"><img src="https://raw.githubusercontent.com/shashvat-singham/neural-style-transfer/main/docs/demo/demo.gif" width="100%" alt="PixelMix · Neural Style Transfer demo"></a>
<h3>PixelMix · Neural Style Transfer</h3>
Paints any photo in the style of a reference artwork: VGG-19 features, Gram-matrix style loss and content loss optimised directly on the image.<br>
<sub>TensorFlow · VGG-19 · Streamlit</sub><br>
<a href="https://github.com/shashvat-singham/neural-style-transfer"><b>Code</b></a>
</td>
<td width="50%" valign="top">
<a href="https://blockchain-aadhar-voting.vercel.app"><img src="https://raw.githubusercontent.com/shashvat-singham/Blockchain-Aadhar-voting/main/docs/demo/demo.gif" width="100%" alt="Blockchain Aadhaar Voting demo"></a>
<h3>Blockchain Aadhaar Voting</h3>
Voting that needs no crypto wallet: Aadhaar + OTP identity, a gasless relayer, and one tamper-proof ballot per voter in a Solidity contract.<br>
<sub>Solidity · Hardhat · ethers.js · Node</sub><br>
<a href="https://blockchain-aadhar-voting.vercel.app"><b>Live</b></a> · <a href="https://github.com/shashvat-singham/Blockchain-Aadhar-voting"><b>Code</b></a>
</td>
</tr>
</table>

---

## Stack

**Python** (PyTorch, JAX, pandas, Polars, scikit-learn) · **TypeScript** (Next.js, React, Node) · **SQL** (Postgres, pgvector) ·
**LLMs** (RAG, agents, evals, MCP) · **Quant** (options, stat arb, execution, backtesting) · **Solidity** · Docker, Cloudflare, Vercel, Linux servers

<div align="center">
<br>
<img src="assets/github-stats.svg" height="150" alt="GitHub stats">
<img src="assets/top-languages.svg" height="150" alt="Top languages">
</div>
