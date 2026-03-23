# modelslim Reference

## Overview

modelslim is Huawei's model compression toolkit for Ascend NPUs, providing various model optimization techniques.

## Ascend/modelslim

- **Purpose**: Model compression and optimization for Ascend NPUs
- **Repository**: `Ascend/modelslim`

## Key Features

### Quantization
- Weight-only quantization
- Activation quantization
- Dynamic quantization
- PTQ (Post-Training Quantization)
- QAT (Quantization-Aware Training)

### Pruning
- Structured pruning
- Unstructured pruning
- Gradient-based pruning

### Knowledge Distillation
- Teacher-student training
- Intermediate feature matching
- Response-based distillation

### Model Conversion
- FP16 conversion
- INT8 conversion
- Custom operator support

## Common Questions

### Usage
- How to quantize a model?
- What quantization methods are available?
- How to convert models for Ascend?

### Deployment
- How to deploy quantized models?
- Inference performance expectations
- Memory requirements after quantization

### Troubleshooting
- Accuracy degradation after quantization
- Conversion errors
- Performance issues
