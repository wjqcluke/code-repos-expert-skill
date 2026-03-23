# MindIE Reference

## Overview

MindIE (Mind Inference Engine) is Huawei's inference framework for Ascend NPUs, comprising multiple specialized variants.

## Repository Mapping

| Variant | DeepWiki Repo | Purpose |
|---------|---------------|---------|
| MindIE-LLM | `Ascend/MindIE-LLM` | Large language model inference |
| MindIE-SD | `Ascend/MindIE-SD` | Stable Diffusion / image generation |
| MindIE-Motor | `Ascend/MindIE-Motor` | Motor control and robotics |
| MindIE-Turbo | `Ascend/MindIE-Turbo` | High-performance turbo inference |

## MindIE-LLM

- **Focus**: LLM inference optimization
- **Features**: Weight-only quantization, prefix caching, continuous batching
- **Supported models**: Llama, GPT, Baichuan, ChatGLM, etc.

## MindIE-SD

- **Focus**: Image generation models
- **Features**: Diffusion model acceleration, VAE optimization
- **Supported models**: Stable Diffusion, SDXL, etc.

## MindIE-Motor

- **Focus**: Real-time motor control
- **Features**: Low-latency inference, real-time scheduling
- **Use cases**: Robotics, industrial control

## MindIE-Turbo

- **Focus**: High-performance inference
- **Features**: Maximum throughput, advanced caching, batch optimization
- **Target**: Production deployment with high QPS requirements

## Common Questions

### Deployment
- How to install MindIE on Ascend?
- Environment setup and dependencies
- Configuration files and parameters

### Model Support
- What models are supported?
- How to convert custom models?
- Model format requirements

### Performance
- How to optimize for throughput?
- Batch size configuration
- Memory optimization techniques

### Debugging
- Log analysis
- Common errors and solutions
- Performance profiling tools
