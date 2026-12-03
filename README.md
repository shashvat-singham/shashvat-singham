<div align="center">

# Shashvat Singham

**AI engineer and quant developer.** I build trading systems, LLM agents and data tooling that run in production,<br>
and I fix the libraries they run on.

IIT Kanpur · B.S. Physics · 3+ years · India, working remote

[![Portfolio](https://img.shields.io/badge/Portfolio-shashvat--singham.vercel.app-111?style=for-the-badge)](https://shashvat-singham.vercel.app)
&nbsp;
![Open to remote roles](https://img.shields.io/badge/Open%20to-remote%20AI%20%2F%20ML%20%2F%20quant%20roles-26a69a?style=for-the-badge)

</div>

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

## Selected work

Every project below is live: open it and use it.

<table>
<tr>
<td width="50%" valign="top">

**[RepoMind](https://github.com/shashvat-singham/repomind)** · [live](https://repomind-teal.vercel.app)<br>
Ask a GitHub repo anything; answers cite the exact file and line. Hybrid RAG (pgvector + BM25 + RRF), AST-aware chunking, an agentic tool loop, an MCP server and a CI-gated retrieval eval.

<a href="https://github.com/shashvat-singham/repomind"><img src="https://raw.githubusercontent.com/shashvat-singham/repomind/main/docs/demo/demo.gif" width="100%" alt="RepoMind answering a question about a codebase"></a>

</td>
<td width="50%" valign="top">

**[Stat Arb Lab](https://github.com/shashvat-singham/statarb-lab)** · [live](https://statarb-lab.vercel.app)<br>
Pairs trading that counts its own search: Engle–Granger on residual critical values, a causal Kalman hedge ratio, walk-forward testing and a deflated Sharpe ratio.

<a href="https://github.com/shashvat-singham/statarb-lab"><img src="https://raw.githubusercontent.com/shashvat-singham/statarb-lab/main/docs/demo/demo.gif" width="100%" alt="Stat Arb Lab walk-forward study"></a>

</td>
</tr>
</table>

**Quant and market microstructure**

| | |
| --- | --- |
| [Vol Desk](https://vol-surface-xi.vercel.app) | Live Deribit option board inverted to implied vol, SVI fitted per expiry and audited for butterfly, calendar and wing arbitrage |
| [Execution Desk](https://orderbook-lab.vercel.app) | Price-time matching engine with O(1) cancel, Almgren–Chriss optimal execution and slippage simulation |
| [Batch Auction](https://github.com/shashvat-singham/batch-auction) | Uniform-price on-chain batch auction that verifies its clearing price in O(log n) with a Fenwick tree |
| [GasPilot](https://github.com/shashvat-singham/gas-lab) | Eight beliefs about EVM gas, measured in an in-browser EVM instead of quoted |
| [Onchain Lens](https://onchain-lens.vercel.app) | Uniswap v3 pool state, liquidity-range simulation and real swap quotes read straight off the chain |

**AI and LLM systems**

| | |
| --- | --- |
| [Tokenizer Lab](https://github.com/shashvat-singham/tokenizer-lab) | Exact token counts across model families, cost per request, and byte-level BPE trained live in the browser |
| [Vector Index Lab](https://github.com/shashvat-singham/vector-index-lab) | Tunes pgvector's HNSW parameters against measured recall before the index reaches production |
| [Needle](https://needle-search.vercel.app) | Private semantic search over your own files, embedded and indexed entirely in the browser |
| [Tweet Emotion](https://github.com/shashvat-singham/tweet-response) | A 176k-parameter bidirectional LSTM that classifies tweets into six emotions, with a [live demo](https://tweet-response.vercel.app) |

**Security**

| | |
| --- | --- |
| [Contract X-Ray](https://contract-xray.vercel.app) | Reads a deployed contract's bytecode: dangerous opcodes, proxy and EIP-7702 detection, verified-source checks |
| [Perimeter](https://perimeter-pi.vercel.app) | Passive attack-surface scan: subdomains from Certificate Transparency, dangling DNS, email-spoofing exposure |
| [Decipher](https://github.com/shashvat-singham/Decipher) | Cryptanalysis workbench that breaks classical ciphers in the browser |

**Research**

- [ISRO Moon Mapping](https://inter-iit-isro-site.vercel.app) — attention-guided super-resolution of Chandrayaan-2 imagery, up to 16×. Bronze medal, Inter IIT Tech Meet 11.0.
- [NNRepair](https://github.com/shashvat-singham/CSE-Research) — constraint-based repair of neural-network classifiers through fault localisation.

---

## Stack

**Python** (PyTorch, JAX, pandas, Polars, scikit-learn) · **TypeScript** (Next.js, React, Node) · **SQL** (Postgres, pgvector) ·
**LLMs** (RAG, agents, evals, MCP) · **Quant** (options, stat arb, execution, backtesting) · **Solidity** · Docker, Cloudflare, Vercel, Linux servers

<div align="center">
<br>
<img src="assets/github-stats.svg" height="150" alt="GitHub stats">
<img src="assets/top-languages.svg" height="150" alt="Top languages">
</div>
