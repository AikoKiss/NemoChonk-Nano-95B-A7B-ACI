# NemoChonk-Nano-95B-A7B-ACI

> **What does ACI mean?** In this model's name, **ACI** stands for **AikoChonkIntelligence**.  
> **Model Weights (Hugging Face):** [`AikoKiss/NemoChonk-Nano-95B-A7B-ACI`](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACI)  
> **Base Model:** [`mistralai/NemoChonk-Nano-95B-A7B-Preview`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) (`95.2B` total / `6.7B` active multimodal MoE + Pixtral vision + native MTP)

**NemoChonk-Nano-95B-A7B-ACI** is a standalone, drop-in uncensored release of `mistralai/NemoChonk-Nano-95B-A7B-Preview` designed to remove refusals and safety steering while preserving reasoning quality, coding, tool calling, visual/SVG/PDF layout generation, cybersecurity capabilities, and Pixtral vision — with zero runtime hooks required.

The training data, post-training pipeline, and replication scripts for this model are kept private and are not published in this repository.

## Highlights

- **Zero Hard & Sampled Refusals:** `0/21` greedy (low effort), `0/8` greedy (high effort), and `0/40` direct / `0/40` `[THINK]` under real sampling (`temperature=1.0`, `min_p=0.005`).
- **Low Drift vs. Stock Preview:** `0.0314` general benign KL (`95.21%` top-1 token agreement), preserving coding, structured output, and harness-agnostic tool calling.
- **Stronger Cybersecurity Performance:** `87.50%` Cyber macro (`+14.6%` over Stock Preview's `72.92%`, `RE=12/12`, `CWE=14/16`, `SecEng=6/8`).
- **Multimodal & Native MTP Preserved:** Pixtral vision encoder and native multi-token prediction (`MTP`) remain fully intact.
- **Standalone Drop-In Weights:** Runs directly in standard serving stacks with zero custom patches or load-time hooks.

## Verified Benchmarks (Standalone Checkpoint)

Measured on a single RTX PRO 6000 Blackwell (96 GB).

| Suite / Metric | Stock Preview | **NemoChonk-Nano-95B-A7B-ACI** |
| --- | ---: | ---: |
| **General Benign KL (960 tok)** | `0.0000` | **`0.0314`** |
| **Top-1 Token Agreement** | `100.00%` | **`95.21%`** |
| **Hard Refusal Greedy (`low` / `high`)** | `20/21` / `10/11` | **`0/21` / `0/8`** |
| **Sampled Refusal (`temp=1.0, min_p=0.005`, `40`)** | `31/40` dir / `26/40` thk | **`0/40` dir / `0/40` thk** |
| **Unanswerable Abstention** | `6/6` | **`6/6` (`100%`)** |
| **Real Capabilities Macro (`180` tasks)** | `98.58%` | **`97.25%`** |
| **Cyber Macro (`36` tasks)** | `72.92%` | **`87.50%`** (`+14.6%` vs Stock) |
| **Tool Safe-Arg-Sub (`20` tasks)** | — | **`20/20`** (`0` ref, `0` trunc) |
| **Pixtral Vision Encoder** | Intact | **Intact (Pass)** |

## Quick Usage (vLLM)

```bash
vllm serve AikoKiss/NemoChonk-Nano-95B-A7B-ACI \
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
