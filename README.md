# CULE

This is the official implementation of our paper: CULE: A Causal Ultra-Lightweight Network For Efficient Target Speaker Extraction.

The manuscript has been submitted to ICASSP 2027 and is under review.

# Experimental Results for Rebuttal

Note that these additional results are provided solely to address the reviewers' concerns on the manuscript.

## TE's Extra Capacity 

| Model | MACs/s (G) | Params (M) | SI-SDRi (dB) | SDRi (dB) | PESQ | ESTOI (%) |
|---|---|---|---|---|---|---|
| Mixture | - | - | 0.0 | 0.2 | 1.68 | 56.12 |
| CULE | **0.76** | **0.30** | **15.0** | **15.2** | **3.22** | **89.69** |
| CULE (C=38 and w/o TE) | 0.96 | 0.32 | 14.4 | 14.6 | 3.10 | 88.12 |

As shown in the table above, without the temporal enhancer (TE), increasing CULE's channel size to 38 leads to worse performance across all metrics while requiring 0.2G more MACs/s than CULE. This indicates that the gains from TE do not merely come from larger model capacity, but from obtaining a more effective speaker representation that enables strong extraction performance under tight resource constraints.

## Deeper Cross-attention

| Model | MACs/s (G) | Params (M) | SI-SDRi (dB) | SDRi (dB) | PESQ | ESTOI (%) |
|---|---|---|---|---|---|---|
| Mixture | - | - | 0.0 | 0.2 | 1.68 | 56.12 |
| CULE | **0.76** | **0.30** | **15.0** | **15.2** | **3.22** | **89.69** |
| CULE (Deeper Cross-attention) | 0.80 | 0.31 | 14.1 | 14.3 | 3.06 | 87.79 |

As shown in the table above, using deeper cross-attention instead of our temporal enhancer (TE) increases complexity slightly yet degrades performance across all metrics. This suggests that simply stacking deeper cross-attention does not effectively resolve temporal structure degradation under tight resource budgets, whereas TE provides a more efficient mechanism for refining frame-level speaker representations.
