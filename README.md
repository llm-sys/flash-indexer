# DoSA: Dots Sparse Attention

[DoSA (PDF)](dosa_report.pdf) · [DoSA++ (PDF)](dosapp_report.pdf)

## Implementations

- **DoSA for SGLang** · [Repository](https://github.com/llm-sys/dosa-sglang) · [PR #44439](https://github.com/sgl-project/sglang/pull/44439)
- **DoSA for vLLM** · [Repository](https://github.com/llm-sys/dosa-vllm/tree/dosa-main) · [PR #63381](https://github.com/vllm-project/vllm/pull/63381)

## DoSA++

[DoSA++: One Query, One Scan for Sparse Attention](dosapp_report.pdf) uses query folding and shared reranking. The [artifact](https://github.com/llm-sys/dosapp-artifact) includes the implementation and benchmarks for latency, retrieval fidelity and downstream tasks.

## Citation

**[DoSA: Dots Sparse Attention](https://arxiv.org/abs/2610.13990)**

```bibtex
@misc{meng2026dosa,
  title = {{DoSA}: Dots Sparse Attention},
  author = {Meng, Fanxu and Fang, Taosong},
  year = {2026},
  eprint = {2610.13990},
  archivePrefix = {arXiv},
  primaryClass = {cs.LG},
  url = {https://arxiv.org/abs/2610.13990}
}
```

**[DoSA++: One Query, One Scan for Sparse Attention](https://www.alphaxiv.org/abs/2612.dosa-plus-plus-sparse-attention)**

```bibtex
@misc{2612.dosa-plus-plus-sparse-attention,
  title = {{DoSA++}: One Query, One Scan for Sparse Attention},
  author = {Taosong Fang and Zhixin Pan and Fanxu Meng},
  year = {2026},
  publisher = {alphaXiv},
  url = {https://www.alphaxiv.org/abs/2612.dosa-plus-plus-sparse-attention},
}
```
