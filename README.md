# LoopFM

**Training-Free Hidden-State Refinement for Flow-Matching Image Generators** · AAAI 2027

<a id="authors"></a>

**👥 Authors** · [Yuanyi Yan](https://yuanyiyan.com/)<sup>1</sup> · Xinzhe Rao<sup>1</sup> · [Canyu Shen](https://github.com/shuiiiiyu)<sup>2</sup> · [Yang Chen](https://github.com/cheyan9)<sup>1</sup> · [Yunlu Chen](https://yunlu-chen.github.io/)<sup>3</sup> · [Meng Tang](https://mengtang.org/)<sup>4</sup> · [Teng Long](https://tenglon.github.io/)<sup>5 *</sup> · [Vincent Tao Hu](https://taohu.me/)<sup>1 †</sup>

<sup>1</sup> Huazhong University of Science and Technology<br>
<sup>2</sup> Tongji University<br>
<sup>3</sup> King Abdullah University of Science and Technology<br>
<sup>4</sup> University of California, Merced<br>
<sup>5</sup> University of Amsterdam<br>
<sup>*</sup> Corresponding author · <sup>†</sup> Project leader

[🌐 Project website](https://vibe-hust.github.io/loopfm_page/) · [📄 Paper (arXiv)](https://arxiv.org/abs/2608.29160) · [PDF](https://arxiv.org/pdf/2608.29160)

LoopFM repeats selected transformer layers inside a frozen flow-matching
denoiser to improve image generation without retraining. This repository
provides the official inference code, exact paper presets, ordered benchmark
prompts, aggregate results, and tools for generation and evaluation.

<a id="method-matrix"></a>

## 🧩 Method overview

[![LoopFM method overview](https://vibe-hust.github.io/loopfm_page/images/looped-flow-matching/method_overview.png)](https://vibe-hust.github.io/loopfm_page/#method)

Choose a **Dense Token Loop** to repeat the selected layers across all tokens
or a **Sparse Token Loop** to concentrate the repeated computation. Apply
**Loop Guidance** to either loop to combine ordinary and looped predictions.

The Scale-RAE and RAEv2 adapters implement the complete 2-by-2 composition.
The PixArt-alpha and FLUX.2 transfer adapters implement the Dense Token Loop
column, with or without Loop Guidance; Sparse Token Loop was not evaluated for
those generators in the paper and is not claimed by their adapters.

| Base token loop | Without Loop Guidance | With Loop Guidance |
|---|---|---|
| Dense Token Loop | `dense_token_loop` | `loop_guidance_dense_token_loop` |
| Sparse Token Loop | `sparse_token_loop` | `loop_guidance_sparse_token_loop` |

`without_loop` is the ordinary denoiser path.  Loop Guidance never changes the
token-loop type: it combines an ordinary prediction with the prediction from
the selected Dense or Sparse Token Loop.

<a id="getting-started"></a>

## 🚀 Getting started

Use Python 3.10–3.12 for the CPU checks.

```bash
git clone https://github.com/vibe-hust/loopfm_code.git
cd loopfm_code
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test,media]'
python scripts/validate_release.py
python -m unittest discover tests
```

The checks run on CPU without loading a model. Inspect the exact RAEv2 preset
for Sparse Token Loop with Loop Guidance.

```bash
python scripts/resolve_config.py \
  --config configs/raev2.json \
  --token-loop sparse \
  --loop-guidance
```

See [environment setup](ENVIRONMENT.md) for backend dependencies and the
[reproduction guide](REPRODUCE.md) for prompt planning, batch generation,
evaluator export, and score aggregation.

## Adjustable paper parameters

Every runtime parameter requested by the paper protocol is exposed both in
`configs/*.json` and through the shared command-line resolver:

| Paper quantity | JSON field | CLI override |
|---|---|---|
| Outer sampler steps `N` | `generation.num_inference_steps` | `--outer-steps` |
| Image-generation seed | `generation.seed` | `--seed` |
| Loop count `K` | `num_loops` | `--loop-count` |
| Total loop strength `lambda_loop` | `lambda_value` | `--lambda-loop` |
| Loop-active sampling interval | `start_frac`, `end_frac` | `--loop-active START END` |
| Inclusive loop layer range `[a,b]` | `block_indices` | `--loop-layers FIRST LAST` |
| Dense/Sparse token scope | `token_operator` | `--token-loop dense|sparse` |
| Loop Guidance and scale `g_lg` | `loopguidance_*` | `--loop-guidance`, `--loop-guidance-weight` |

Sparse routing can additionally be changed with `--selector`,
`--selection-ratio`, `--selector-seed`, and `--token-domain`.

The JSON files are immutable paper presets. CLI overrides are applied to a
copy, and the resolved record says `"paper_preset": false`.  This prevents a
custom setting from being mistaken for a reported result.

## Layout

```text
configs/       Exact reported presets and backend capability declarations
data/          Revised tables, per-seed aggregates, and Figure 1 data
examples/      Scale-RAE and RAEv2 public-loader integration hooks
prompts/       Exact GenEval, DPG-Bench, and GenEval2 generation snapshots
requirements/ Backend-specific inference dependencies
scripts/       Resolve, generate, export, aggregate, and validate entry points
src/           Backend-neutral runtime and four backend adapters
tests/         CPU-only runtime, composition, and release-integrity tests
```

## Reproducing the paper settings

The revised main tables average seeds 42, 43, and 44 for DiT2.4B and the
615M RAEv2 proxy. DiT9.8B uses seed 42. The archived ablations retain their
single-seed scores. Table 1, Table 2, and Figure 1 use matched generation-call
latency. See [the data guide](data/README.md) for reporting details and the
[project gallery](https://vibe-hust.github.io/loopfm_page/#qualitative) for
prompt-matched examples. Model checkpoints and evaluators come from their
upstream projects. See [environment setup](ENVIRONMENT.md) for their sources.

<a id="citation"></a>

## 📚 Citation

Cite the AAAI 2027 paper when using the paper or implementation. GitHub also
provides citation metadata through [CITATION.cff](CITATION.cff).

```bibtex
@inproceedings{yan2026trainingfree,
  title={Training-Free Hidden-State Refinement for Flow-Matching Image Generators},
  author={Yan, Yuanyi and Rao, Xinzhe and Shen, Canyu and Chen, Yang and Chen, Yunlu and Tang, Meng and Long, Teng and Hu, Vincent Tao},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2027},
  url={https://arxiv.org/abs/2608.29160}
}
```

## License

Original code uses the [MIT license](LICENSE). See [third-party terms](THIRD_PARTY.md)
for the benchmark prompts and external model and evaluator components.
