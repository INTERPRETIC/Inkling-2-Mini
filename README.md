<p align="center">
  <a href="https://interpretic.ai"><img src="https://interpretic.ai/brand/og.png" width="720" alt="INTERPRETIC AI"></a>
</p>

# Inkling-2-Mini

Quantized builds of [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini): a multimodal looped mixture-of-experts model with 26.4B parameters, 3.4B active, text and image input and up to 1M tokens of context. Unmodified quantizations of the official checkpoint. Apache 2.0.

![Inkling-2-Mini quantized builds](inkling_2_mini.png)

## Downloads

[Collection: Inkling 2 Mini](https://huggingface.co/collections/InterpreticAI/inkling-2-mini)

| Format | Size | Runtime |
|---|---|---|
| [W4A16 GPTQ](https://huggingface.co/InterpreticAI/Inkling-2-Mini-W4A16-GPTQ) | 17.2 GB | vLLM ([HyperInkling](https://github.com/Pento95/HyperInkling)) · one 24 GB GPU |
| [GGUF Q4_K_M](https://huggingface.co/InterpreticAI/Inkling-2-Mini-GGUF) | 18.5 GB | llama.cpp, LM Studio · one 24 GB GPU |
| [GGUF IQ3_XXS](https://huggingface.co/InterpreticAI/Inkling-2-Mini-IQ3_XXS-GGUF) | 12.7 GB | llama.cpp, LM Studio · 16 GB GPUs and Macs |
| [MLX 4-bit](https://huggingface.co/InterpreticAI/Inkling-2-Mini-MLX-4bit) | 17.3 GB | mlx-lm on Apple silicon |

GGUF sizes include the vision projector and the optional DSpark draft model.

## vLLM on Ampere GPUs

The official vLLM image for Inkling 2 Mini targets Hopper. [inkling-2-mini-ampere](https://github.com/INTERPRETIC/inkling-2-mini-ampere) runs it on NVIDIA Ampere (sm_80/sm_86: A100, A40, RTX A6000, RTX 30 series), with vision and an FP8 KV cache.

## Quick start

```bash
# llama.cpp (a recent build with Inkling 2 Mini support)
llama-server -m Inkling-2-Mini-Q4_K_M.gguf \
  --mmproj mmproj-Inkling-2-Mini-F16.gguf -ngl 999 -c 32768 --jinja

# MLX (support is in ml-explore/mlx-lm#2086, not yet released)
pip install -U "git+https://github.com/ml-explore/mlx-lm.git@refs/pull/2086/head"
mlx_lm.generate --model InterpreticAI/Inkling-2-Mini-MLX-4bit --prompt "Hello" --max-tokens 512
```

Support for this architecture is new in all runtimes. Use a recent build. Per-format notes are on each model card.

## Links

[interpretic.ai](https://interpretic.ai) · [Hugging Face](https://huggingface.co/InterpreticAI) · [LM Studio Hub](https://lmstudio.ai/interpretic) · [X @INTERPRETIC](https://x.com/INTERPRETIC) · [Discord](https://discord.gg/DqS9kU8Qbw)
