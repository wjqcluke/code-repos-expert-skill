# vllm Reference

## Overview

vllm is a high-performance LLM inference engine. vllm-ascend is the Ascend NPU backend.

## vllm-project/vllm

- **Purpose**: High-throughput LLM inference engine
- **Framework**: PyTorch-based
- **Key features**: PagedAttention, continuous batching, tensor parallelism

## Ascend/vllm-ascend

- **Purpose**: Ascend NPU backend for vllm
- **Hardware**: Huawei Ascend NPUs (910, 310 series)
- **Key features**: NPU kernel optimization, memory management for NPU

## Common Questions

### Usage
- How to run inference with vllm?
- What model formats are supported?
- How to configure batch size?

### Deployment
- How to deploy on Ascend NPU?
- What are the hardware requirements?
- How to set up environment?

### Performance
- How to optimize throughput?
- What is PagedAttention?
- How to configure tensor parallelism?

### Troubleshooting
- Common error codes and solutions
- Memory issues on NPU
- Kernel compilation errors
