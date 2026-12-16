# Kimi K3.0 GGUF patch tool

Stdlib-only Python delta patch tool for `audnai/penclaw-Kimi-K3.0-abliterated-GGUF` vs base `moonshotai/Kimi-K3`.
No weights, data, patches, tokens, or private material are included.

GGUF variant: chunk-diff/chunk-apply between a local base GGUF of the same quantisation and the variant GGUF. Chunk delta only saves space when layout/quantisation match; if every chunk differs, the patch is the file.

## Modes

- `chunk-diff` / `chunk-apply` — fixed-size chunk delta between two local
  files, any format (GGUF, safetensors, dataset files). Keeps changed
  chunks only; rebuild is hash-verified byte-identical.
- `tensor-diff` / `tensor-apply` — safetensors tensor delta between two
  local shards. Keeps changed tensors only plus exact variant header.
- `probe` — remote safetensors header comparison, base repo vs variant
  repo, HTTP range reads only. Needs `HF_TOKEN` (read token) in the
  environment for gated files; the token is never printed and
  Authorization is stripped on redirect away from huggingface.co.

## Usage

    python3 patch_tool.py chunk-diff --base base.gguf --variant variant.gguf --out patch/
    python3 patch_tool.py chunk-apply --base base.gguf --patch patch/ --out rebuilt.gguf
    python3 patch_tool.py tensor-diff --base base.safetensors --variant variant.safetensors --out patch/
    python3 patch_tool.py tensor-apply --base base.safetensors --patch patch/ --out rebuilt.safetensors
    HF_TOKEN=<read token> python3 patch_tool.py probe --shard model.safetensors

Defaults come from `config.json`; `--base-repo` / `--variant-repo` override.

## Test

    python3 test_patch_tool.py

Synthetic files: chunk and tensor deltas rebuild byte-identical, only
changed parts kept.

## Licence

Tool code: MIT, see LICENSE. Underlying model under the Kimi K3 License (modified-MIT style); Audn variant terms apply to variant weights. Tool code MIT; no weights included.
