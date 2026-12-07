# CULE

This is the official implementation of our paper: CULE: A Causal Ultra-Lightweight Network For Efficient Target Speaker Extraction.

The manuscript has been submitted to ICASSP 2027 and is under review.

# Experimental Results for Rebuttal

## TE's Extra Capacity 

| Model | MACs/s (G) | Params (M) | SI-SDRi (dB) | SDRi (dB) | PESQ | ESTOI (%) |
|---|---|---|---|---|---|---|
| Mixture | - | - | 0.0 | 0.2 | 1.68 | 56.12 |
| CULE | **0.76** | **0.30** | **15.0** | **15.2** | **3.22** | **89.69** |
| CULE (C=38 and w/o TE) | 0.96 | 0.32 | 14.4 | 14.6 | 3.10 | 88.12 |

## Deeper Cross-attention

| Model | MACs/s (G) | Params (M) | SI-SDRi (dB) | SDRi (dB) | PESQ | ESTOI (%) |
|---|---|---|---|---|---|---|
| Mixture | - | - | 0.0 | 0.2 | 1.68 | 56.12 |
| CULE | **0.76** | **0.30** | **15.0** | **15.2** | **3.22** | **89.69** |
| CULE (Deeper Cross-attention) | 0.80 | 0.31 | 14.1 | 14.3 | 3.06 | 87.79 |
