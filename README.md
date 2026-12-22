# DoSA: Dots Sparse Attention

[Read the paper (PDF)](dosa_report.pdf)

## Implementations

- [DoSA for SGLang](https://github.com/llm-sys/dosa-sglang) · [Benchmarks](https://github.com/llm-sys/dosa-sglang/blob/dosa-main/benchmark/dosa/README.md)
- [DoSA for vLLM](https://github.com/llm-sys/dosa-vllm/tree/dosa-main) · [Usage](https://github.com/llm-sys/dosa-vllm/blob/dosa-main/docs/features/dosa.md)

## DoSA++

[DoSA++: One Query, One Scan for Sparse Attention](https://github.com/llm-sys/dosapp-artifact) uses query folding and shared reranking. The artifact includes the implementation and benchmarks for latency, retrieval fidelity and downstream tasks.

## Citation

If you find this work useful, please cite:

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
