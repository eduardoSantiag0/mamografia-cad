# CAD de Mamografia: Classificação e Localização

Notebook acadêmico da disciplina **Aspectos de IA em soluções para saúde digital** (Infnet).

Sistema de CAD (Computer-Aided Detection) para mamografia, com duas redes neurais treinadas separadamente, em bases distintas: uma classifica o risco de câncer por mama e outra localiza regiões suspeitas com uma caixa delimitadora.

## Algoritmos e dados

- **EfficientNet-B0** — classificação binária (risco de câncer), treinada na base **RSNA** (rótulo por mama, sem anotação de lesão).
- **Faster R-CNN (ResNet-50 FPN)** — detecção/localização de lesões, treinada na base **CBIS-DDSM** (possui máscaras ROI aproximadas).
- **Grad-CAM** — mapa de calor exploratório sobre o classificador, apenas para inspeção visual (não é detecção validada).

## Arquitetura

```
                 RSNA (rótulo por mama)              CBIS-DDSM (imagem + máscara ROI)
                        │                                       │
                        ▼                                       ▼
               EfficientNet-B0                         Faster R-CNN (ResNet-50 FPN)
               (classificação)                          (localização de lesão)
                        │                                       │
                        ▼                                       ▼
              probabilidade de câncer                  caixa delimitadora da lesão
               por mama + Grad-CAM
```

As duas tarefas são treinadas de forma isolada, em bases diferentes, e não compartilham pesos.

## Executando

**Requisitos:** Google Colab com GPU, conta no Kaggle.

1. Abra `mamografia_cad_colab.ipynb` no Google Colab.
2. Em *Colab Secrets*, configure `KAGGLE_USERNAME` e `KAGGLE_KEY` (credenciais da sua conta Kaggle).
3. Execute as células em ordem, de cima para baixo.
4. Na seção 2, se o `train.csv` da competição RSNA não for baixado automaticamente, faça o upload manual para a pasta `rsna/metadata/` indicada pela célula.
5. Ao final, os modelos treinados e as métricas ficam salvos em `/content/cad_outputs/`.

> O notebook depende de `google.colab` e de caminhos fixos em `/content/`; não roda fora do Colab sem adaptação.

## Resultados (exemplo de execução)

| Métrica (classificação) | Valor |
| --- | ---: |
| AUC-ROC (teste) | 0,7081 |
| Sensibilidade (limiar calibrado na validação) | 96,88% |
| Falsos positivos por mama | 0,80 |

| Métrica (detecção) | Valor |
| --- | ---: |
| Recall por lesão (IoU ≥ 0,5) | baixo — treino curto (2 épocas) para caber no Colab |

## Limitações

- RSNA tem rótulo só por mama, sem caixa de lesão anotada.
- CBIS-DDSM tem ROI aproximada; pares imagem/máscara precisam de conferência manual.
- Grad-CAM é explicação visual, não detecção validada.
- As duas bases são públicas e distintas; não há validação cruzada entre elas.
- Protótipo de pesquisa — não é destinado a uso clínico.
