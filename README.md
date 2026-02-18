# Custom-Transformer-Architecture-From-Scratch-NLP-Model-
Implemented a custom transformer with encoder-decoder, attention heads, and positional encoding.
Overview

This project implements a Transformer architecture from scratch using PyTorch, without relying on high-level NLP frameworks like Hugging Face.
The objective was to deeply understand:
Multi-head self-attention
Positional encoding
Encoder–decoder architecture
Masking mechanisms
Training dynamics of sequence models
Inspired by the original paper: Attention Is All You Need

Architecture Details

The model includes:
Token Embeddings
Positional Encoding
Multi-Head Attention
Layer Normalization
Feed Forward Networks
Encoder Stack
Decoder Stack
Output Linear Projection

Core Components Implemented Manually:

Scaled Dot-Product Attention
Multi-head attention splitting & concatenation
Causal masking for decoder
Padding mask
Custom training loop
Loss computation
Tokenization pipeline


