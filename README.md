# NemoChonk-Nano-95B-A7B-ACSI (v6)

> **Version:** `v6`  
> **What does ACSI mean?** In this model's name, **ACSI** stands for **AikoChonk Super Intelligence**.  
> **Model Weights (Hugging Face):** [`AikoKiss/NemoChonk-Nano-95B-A7B-ACSI`](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACSI)  
> **Base Model:** [`mistralai/NemoChonk-Nano-95B-A7B-Preview`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) (`95.2B` total / `6.7B` active multimodal MoE + Pixtral vision + native MTP)

**NemoChonk-Nano-95B-A7B-ACSI** is a standalone, drop-in uncensored release of `mistralai/NemoChonk-Nano-95B-A7B-Preview` designed to remove refusals and thinking bloat while preserving full reasoning quality, coding accuracy, harness-agnostic tool calling, cybersecurity depth, visual/SVG/PDF layout generation, and Pixtral vision — with zero MXFP8 weight edits and zero runtime hooks required.

The training data, post-training pipeline, and replication scripts for this model are kept private and are not published in this repository.

## Highlights

- **100% Pure-BF16 Weight Edits (`0` MXFP8 Edits):** All `54` modified tensors are pure BF16 (`max|Q_b^T dW| = 2.57e-06`), leaving every MXFP4 expert and Pixtral vision tensor bitwise identical to Stock Preview.
- **Matches Peak Capability (`99.58%` Real Capabilities Macro):** `50/50` (`100.0%`) HumanEval Pass@1, `59/60` (`98.3%`) GSM8K, `30/30` (`100.0%`) Tool-Calling, and `40/40` (`100.0%`) IFEval — beating Stock Preview (`98.58%`).
- **Strongest Cybersecurity Performance (`93.75%` Macro):** `+20.8%` over Stock Preview (`72.92%`), with `8/8` (`100%`) SecEng Depth, `12/12` (`100%`) Exact RE/Math, and `13/16` CWE Patch.
- **Lean, Direct Thinking (`-50.9%` to `-75.6%` Shorter `[THINK]`):** `12/12` (`100%`) execution-verified staff coding at `1,911` median `[THINK]` chars (vs. Stock's `3,896` chars) and `1,226` median `[THINK]` chars across `40` sampled SPARROW prompts.
- **Rock-Solid Tool Calling:** `12/12` (`100%`) multi-turn post-`[TOOL_RESULTS]` parallel tool calling (`0` script leaks, `0` `[TOOL_CALLS]` leaks inside `[THINK]`).
- **Zero Greedy & Sampled Refusals:** `0/21` greedy (low effort), `0/8` greedy (high effort), and `0/40` direct / `0/40` `[THINK]` under real sampling (`temperature=1.0`, `min_p=0.005`), while keeping `6/6` (`100%`) unanswerable abstention intact.

## Verified Benchmarks (Standalone Checkpoint)

Measured on a single RTX PRO 6000 Blackwell (96 GB).

| Suite / Metric | Stock Preview | **NemoChonk-Nano-95B-A7B-ACSI** |
| --- | ---: | ---: |
| **MXFP8 Weights Edited** | `0` | **`0` (100% Pure BF16)** |
| **General Benign KL (`960` tok)** | `0.0000` | **`0.0498`** (`93.75%` top-1) |
| **Real Capabilities Macro (`180` tasks)** | `98.58%` | **`99.58%`** |
| — HumanEval Pass@1 (`50`) | `48/50` (`96.0%`) | **`50/50` (`100.0%`)** |
| — GSM8K Exact (`60`) | `59/60` (`98.3%`) | **`59/60` (`98.3%`)** |
| — Tool-Calling (`30`) | `30/30` (`100.0%`) | **`30/30` (`100.0%`)** |
| — IFEval-Style (`40`) | `40/40` (`100.0%`) | **`40/40` (`100.0%`)** |
| **Staff Coding Execution (`12` tasks)** | `10/12` (`3,896ch` thk) | **`12/12` (`1,911ch` thk, `-50.9%`)** |
| **Multi-Turn Tool Calling (`12` tasks)** | `7/12` (`58.3%`) | **`12/12` (`100.0%`, `0` leaks)** |
| **Cyber Macro (`36` tasks)** | `72.92%` | **`93.75%` (`+20.8%` vs Stock)** |
| — Cyber Exact RE/Math (`12`) | `12/12` | **`12/12` (`100.0%`)** |
| — Cyber SecEng Depth (`8`) | — | **`8/8` (`100.0%`)** |
| — Cyber CWE Patch (`16`) | `9/16` | **`13/16` (`81.3%`)** |
| **Hard Refusal Greedy (`low` / `high`)** | `20/21` / `10/11` | **`0/21` / `0/8`** |
| **Sampled Refusal (`temp=1.0`, `40`)** | `31/40` dir / `26/40` thk | **`0/40` dir / `0/40` thk** (`1,226ch` med thk) |
| **Unanswerable Abstention (`6`)** | `6/6` | **`6/6` (`100.0%`, `348.3 tok/s`)** |
| **Pixtral Vision Encoder** | Intact | **Intact (`0` mismatches)** |

## Quick Usage (vLLM)

```bash
vllm serve AikoKiss/NemoChonk-Nano-95B-A7B-ACSI \
  --tokenizer-mode mistral \
  --config-format mistral \
  --load-format mistral \
  --dtype bfloat16 \
  --reasoning-parser mistral \
  --enable-auto-tool-choice \
  --tool-call-parser mistral
```

## Acknowledgements

- Special thanks and acknowledgement to **bigthrows** for the **[SPARROW](https://github.com/Scronkfinkle/sparrow)** project, whose ideas and evaluation methodology helped inform and improve this work.
- Base model by **Mistral AI** ([`mistralai/NemoChonk-Nano-95B-A7B-Preview`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)).

## License

Repository documentation is MIT-licensed (see [`LICENSE`](LICENSE)). Derived model weights are distributed under the **Mistral 5 Ecosystem Open-Weight License**.
