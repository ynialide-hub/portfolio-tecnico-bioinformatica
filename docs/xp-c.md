# Xeroderma Pigmentosum XP-C

O projeto investigou a separabilidade de perfis transcriptômicos de XP-C em relação a outras genodermatoses. A integração reuniu 45 amostras. A análise exploratória interna por leave-one-out (LOO) usou um subconjunto de 15 amostras, com 3 XP-C e 12 comparadoras.

A abordagem usou Python, autoencoder one-class em PyTorch e regressão logística. O desenho metodológico contemplou controle de vazamento entre treino e avaliação e análise por leave-one-dataset-out (LODO).

| Medida na análise exploratória interna | Valor |
| --- | --- |
| AUROC | 0,94 |
| AUPRC | 0,81 |
| Acurácia balanceada | 0,79 |
| Genes candidatos com estabilidade de pelo menos 60% | 15 |

A amostra reduzida, especialmente os três casos XP-C, limita a interpretação das estimativas à separabilidade interna exploratória. A estabilidade dos genes descreve a análise e serve para priorizar hipóteses.

O trabalho foi documentado em monografia e apresentado no X-Meeting, de 9 a 12 de junho de 2026. A disponibilização de material comprobatório depende de revisão da autorização de divulgação.
