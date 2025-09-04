# Mapeamento de Queimadas no Pantanal com Deep Learning (Attention U-Net)

Este repositório contém o código e os resultados do Trabalho de Conclusão de Curso de Guilherme de Freitas Moura para o curso de Engenharia de Computação na Universidade Federal de Mato Grosso (UFMT).

## Visão Geral do Projeto
O projeto desenvolve e avalia um pipeline de Deep Learning para a segmentação semântica de cicatrizes de queimadas no bioma Pantanal, utilizando imagens multiespectrais do satélite Sentinel-2. A solução emprega uma arquitetura Attention U-Net para lidar com os padrões de queimada heterogêneos e fragmentados característicos da região.

## Metodologia
O fluxo de trabalho completo é dividido em três etapas principais:

1.  **Aquisição de Dados (Google Earth Engine):** Um script (`/GEE-script.js`) é utilizado para filtrar, processar e exportar 100 tiles de imagens Sentinel-2 da região do Pantanal. O script enriquece os dados com 6 bandas espectrais base e 2 índices (NBR e NDWI), totalizando 8 bandas.

2.  **Rotulação (QGIS):** As 100 imagens exportadas foram rotuladas manualmente no QGIS para criar as máscaras de ground-truth, definindo as áreas queimadas e não queimadas.

3.  **Treinamento do Modelo (Google Colab):** O notebook (`/Notebook-colab/Treinamento_Modelo.ipynb`) executa todo o pipeline de treinamento, que inclui:
    * Pré-processamento e padronização dos dados.
    * Implementação de uma arquitetura Attention U-Net.
    * Uso de uma função de perda combinada (BCE Ponderada + Dice Loss) para mitigar o desbalanceamento de classes.
    * Treinamento do modelo com callbacks de otimização (`EarlyStopping`, `ReduceLROnPlateau`).
    * Avaliação quantitativa e qualitativa dos resultados.

## Resultados
O modelo final atingiu um **Dice Coefficient maior que 0.95** no conjunto de teste, demonstrando alta precisão na delimitação das cicatrizes de queimada. Abaixo, um exemplo da performance do modelo, olhe os exemplos em (`/Resultados_Visuais_Finais`) .


## Como Usar
1.  **Gerar os Dados:** Use o script em `/GEE-script.js/` no Google Earth Engine para exportar os tiles de imagem para o seu Google Drive.
2.  **Preparar as Máscaras:** Crie as máscaras de treinamento para os tiles exportados.
3.  **Treinar o Modelo:** Abra o notebook `/Notebook-colab/Treinamento_Modelo.ipynb` no Google Colab, ajuste os caminhos no início do script e execute as células em ordem.
4.  **Fazer Previsões:** Carregue o modelo pré-treinado (`/meu_modelo_queimadas_final.keras`) e use-o para prever em novas imagens.

## Dependências
Para executar o notebook, as seguintes bibliotecas Python são necessárias:
```
tensorflow
rasterio
opencv-python-headless
scikit-learn
matplotlib
```

## Citação
Se utilizar este trabalho, por favor, cite-o.

## Licença
Este projeto está licenciado sob a Licença MIT. Veja o arquivo `LICENSE` para mais detalhes.
