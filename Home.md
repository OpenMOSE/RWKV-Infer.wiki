# RWKV-Infer

A high-performance inference engine for RWKV v6 and v7 language models.

## Overview

RWKV-Infer is a powerful LLM inference system that supports both RWKV v6 "finch" and RWKV v7 "goose" architectures. The system leverages Flash-Linear-Attention as its inference kernel, enabling fast and memory-efficient inference even with large batch sizes.

## Key Features

### MRSS (Multi Recurrent State Sampling)

MRSS enables simultaneous inference of multiple trained RNN states for a single prompt, merging them during sampling. This feature:

- Allows mixing of multiple trained RNN states
- Functions similarly to MoE (Mixture of Experts) architecture, but only multiplies states instead of modifying LLM weights
- Uses fixed scalar Gating Weights for sampling-time merging
- Supports dynamic control of agent behavior, speaking style, and personality through batch-wise adjustable inference API

### FP8 Inference

Native FP8 inference support includes:

- Compatible with NVIDIA Ada generation and newer GPUs
- Utilizes native FP8 matmul operations
- Significantly reduces memory bandwidth pressure compared to solutions like BNB 8-bit that require decompression before matmul

### Core Functionality

#### OpenAI-Compatible API
- Supports ChatCompletions endpoint
- Compatible with instruct-tuned models

## Project Goals

RWKV-Infer aims to overcome the batch size limitations imposed by KV-Cache in traditional Transformer architectures by leveraging RWKV's unique RNN-based architecture. This approach offers greater flexibility and efficiency in large-scale inference operations.

## Development Status

This project is currently under active development. We welcome:
- Bug reports
- Feature suggestions
- General feedback
- Community contributions

## Acknowledgments

Special thanks to:
- The RWKV project community members
- BlinkDL, the founder of the RWKV project

## Call to Action

Join us in strengthening the RWKV ecosystem! Your contributions and feedback help make this project better for everyone.