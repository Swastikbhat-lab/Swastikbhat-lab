<h1 align="center">Swastik Bhat</h1>

<p align="center">
  <strong>AI/ML engineer</strong> building agents that make decisions — and systems that survive contact with reality.
</p>

<p align="center">
  MS in Computer Science @ GWU &nbsp;·&nbsp; Arlington, VA
</p>

<p align="center">
  <a href="mailto:s.bhat@gwu.edu"><img src="assets/badge-email.svg" alt="Email" height="36"></a>
  <a href="https://swastikbhat-lab.github.io/"><img src="assets/badge-portfolio.svg" alt="Portfolio" height="36"></a>
  <a href="https://github.com/Swastikbhat-lab"><img src="assets/badge-github.svg" alt="GitHub" height="36"></a>
</p>

I build **verification-first AI systems**: the model can propose, but the checks decide. That thread runs through my work on multi-agent code review, self-healing scrapers, and code-repair loops that only keep a patch after re-running the tests.

## Currently

- Building agent systems where every claim is backed by a test, a check, or the live page.
- Learning how to scale multi-agent systems past the prototype, plus the RL fundamentals underneath them.
- Open to applied AI/ML roles where the output changes a business decision.

## Selected work

| Project | What it does | Stack |
|---|---|---|
| **[kintsugi](https://github.com/Swastikbhat-lab/kintsugi)** | Self-healing repair loop for codebases; every fix is proven by re-running the checks before it ships. | TypeScript · Python |
| **[scrape-heal](https://github.com/Swastikbhat-lab/scrape-heal)** | Detects broken scraper selectors after a site redesign and repairs them only after verifying the fix on the live page. | TypeScript · Playwright |
| **[CodeGuardian](https://github.com/Swastikbhat-lab/CodeGuardian)** | 8-agent code review that finds bugs, generates tests, and proposes fixes with full Langfuse observability. | LangGraph · Claude · RAG |
| **[TurboForge](https://github.com/Swastikbhat-lab/TurboForge)** | Generative digital twin for wind farms; predicts turbine failures before downtime. | PyTorch · Temporal GANs |

## Selected results

- **TruthfulQA ≥ GPT-4** — no fine-tuning, no labels; an unsupervised label-elicitation algorithm from a 2025 paper.
- **Review time −60%** — CodeGuardian's 8-agent review also raised coverage to 87%.
- **0.91 AUC** — TurboForge catches wind-farm faults before downtime.

## Open source

Merged **[benoitc/gunicorn#3685](https://github.com/benoitc/gunicorn/pull/3685)** — reject chunked request bodies missing the final CRLF (RFC 9112 §7.1.2), closing a request-smuggling gap. Ships in gunicorn 26.1.0.

## Toolbox

**𝕷𝖆𝖓𝖌𝖚𝖆𝖌𝖊𝖘** — 𝑷𝒚𝒕𝒉𝒐𝒏 · 𝑻𝒚𝒑𝒆𝑺𝒄𝒓𝒊𝒑𝒕 · 𝑱𝒂𝒗𝒂 · 𝑪++ · 𝑺𝑸𝑳

**𝕬𝕴 / 𝕸𝕷** — 𝑷𝒚𝑻𝒐𝒓𝒄𝒉 · 𝑻𝒓𝒂𝒏𝒔𝒇𝒐𝒓𝒎𝒆𝒓𝒔 · 𝑮𝑵𝑵𝒔 · 𝑮𝑨𝑵𝒔 · 𝑿𝑮𝑩𝒐𝒐𝒔𝒕 · 𝒔𝒄𝒊𝒌𝒊𝒕-𝒍𝒆𝒂𝒓𝒏 · 𝑴𝑵𝑬-𝑷𝒚𝒕𝒉𝒐𝒏 · 𝑻𝒆𝒏𝒔𝒐𝒓𝑭𝒍𝒐𝒘 · 𝑺𝒊𝒈𝒏𝒂𝒍 𝑷𝒓𝒐𝒄𝒆𝒔𝒔𝒊𝒏𝒈

**𝕬𝖌𝖊𝖓𝖙𝖘 & 𝕯𝖆𝖙𝖆** — 𝑳𝒂𝒏𝒈𝑮𝒓𝒂𝒑𝒉 · 𝑴𝒖𝒍𝒕𝒊-𝑨𝒈𝒆𝒏𝒕 𝑺𝒚𝒔𝒕𝒆𝒎𝒔 · 𝑹𝑨𝑮 · 𝑬𝒎𝒃𝒆𝒅𝒅𝒊𝒏𝒈𝒔 · 𝑴𝒐𝒅𝒆𝒍 𝑬𝒗𝒂𝒍𝒖𝒂𝒕𝒊𝒐𝒏 · 𝑷𝒂𝒏𝒅𝒂𝒔 · 𝑵𝒖𝒎𝑷𝒚

**𝕭𝖆𝖈𝖐𝖊𝖓𝖉 & 𝕮𝖑𝖔𝖚𝖉** — 𝑭𝒂𝒔𝒕𝑨𝑷𝑰 · 𝑭𝒍𝒂𝒔𝒌 · 𝑺𝒑𝒓𝒊𝒏𝒈 𝑩𝒐𝒐𝒕 · 𝑵𝒐𝒅𝒆.𝒋𝒔 · 𝑮𝒓𝒂𝒑𝒉𝑸𝑳 · 𝑹𝑬𝑺𝑻 · 𝒈𝑹𝑷𝑪 · 𝑫𝒐𝒄𝒌𝒆𝒓 · 𝑲𝒖𝒃𝒆𝒓𝒏𝒆𝒕𝒆𝒔 · 𝑨𝑾𝑺 (𝑺𝟑, 𝑳𝒂𝒎𝒃𝒅𝒂, 𝑫𝒚𝒏𝒂𝒎𝒐𝑫𝑩) · 𝑷𝒐𝒔𝒕𝒈𝒓𝒆𝑺𝑸𝑳 · 𝑴𝒚𝑺𝑸𝑳 · 𝑺𝒕𝒓𝒊𝒑𝒆

**𝕯𝖊𝖛𝖊𝖑𝖔𝖕𝖊𝖗 𝕿𝖔𝖔𝖑𝖘** — 𝑮𝒊𝒕 · 𝑮𝒊𝒕𝑯𝒖𝒃 𝑨𝒄𝒕𝒊𝒐𝒏𝒔 · 𝒑𝒚𝒕𝒆𝒔𝒕 · 𝑳𝒊𝒏𝒖𝒙 · 𝑺𝒆𝒏𝒕𝒓𝒚 · 𝑳𝒂𝒏𝒈𝒇𝒖𝒔𝒆 · 𝑴𝑳𝒇𝒍𝒐𝒘 · 𝑴𝒂𝒕𝒑𝒍𝒐𝒕𝒍𝒊𝒃

---

> “If you want to win the lottery, you have to make the money to buy a ticket.”
>
> — Lou Bloom, *Nightcrawler*

<p align="center">
  <sub>Arlington, VA · <a href="mailto:s.bhat@gwu.edu">s.bhat@gwu.edu</a> · <a href="https://swastikbhat-lab.github.io/">swastikbhat-lab.github.io</a></sub>
</p>
