# Relatório — Transformer Simplificado para Tradução PT→EN

## Objetivo
O objetivo deste projeto foi implementar e analisar um modelo **Transformer** para a tarefa de **tradução automática do português para o inglês**, baseado no tutorial oficial do TensorFlow.  
A ideia central foi aplicar os conceitos teóricos em um experimento prático **simplificado**, permitindo observar métricas de tempo e desempenho em **CPU vs GPU**, além de visualizar **mapas de atenção**.

## Dataset
- Foi utilizado um **dataset toy** com cerca de 20 pares de sentenças PT→EN (ex.: "olá" → "hello", "eu gosto de café" → "i like coffee").  
- O objetivo não é atingir **qualidade real de tradução**, mas sim demonstrar a arquitetura e o fluxo de treinamento.  
- Para uso real, datasets como **Tatoeba**, **TED Talks** ou **WMT** seriam necessários.

## Como rodar
### Dependências
- Python 3.9+
- TensorFlow 2.15+
- NumPy, Pandas, Matplotlib

### Instalação rápida (Colab ou local)
```bash
pip install tensorflow pandas matplotlib
 ```

## Resultados obtidos
A seguir, a tabela com os resultados que também podem ser encontrados no arquivo *results_transformer.csv*.

| Device | Epochs | Mean Epoch Time (s) | Total Time (s) | Final Loss | TensorFlow Version | Platform |
|--------|--------|-------------------|----------------|------------|------------------|----------|
| CPU    | 10     | 3.676             | 36.763         | 0.6742     | 2.19.0           | Linux-6.1.123+-x86_64-with-glibc2.35 |
| GPU    | 10     | 2.442             | 24.418         | 0.7321     | 2.19.0           | Linux-6.1.123+-x86_64-with-glibc2.35 |

## Gráficos

### CPU

#### Perda por época

![alt text](./imagens-cpu/image.png)

#### Visualização de Atenção (prints/heatmaps)

![alt text](./imagens-cpu/image-1.png)
![alt text](./imagens-cpu/image-2.png)
![alt text](./imagens-cpu/image-3.png)

#### Tempo médio por época

![alt text](./imagens-cpu/image-4.png)

### GPU

#### Perda por época

![alt text](./imagens-gpu/image.png)

#### Visualização de Atenção (prints/heatmaps)

![alt text](./imagens-gpu/image-1.png)
![alt text](./imagens-gpu/image-2.png)
![alt text](./imagens-gpu/image-3.png)

#### Tempo médio por época

![alt text](./imagens-gpu/image-4.png)

## Percepções pessoais

- Fácil: montar a pipeline com TextVectorization e adaptar o exemplo oficial do TensorFlow para um dataset pequeno.
- Difícil: capturar e plotar corretamente os attention scores no Keras, já que a API retorna tensores em formatos diferentes.
- Trade-offs:
    - Um modelo pequeno roda rápido, mas gera resultados de tradução limitados.
    - O número de camadas e cabeças foi reduzido para viabilizar execução em CPU.
- Gargalos: o pré-processamento com TextVectorization não pesa, mas o treino em CPU ainda é lento, mostrando claramente a vantagem do uso de GPU.

## Próximos passos

- Usar tokenizadores melhores (ex.: SentencePiece, WordPiece ou keras_nlp.tokenizers).
- Treinar em datasets maiores para qualidade real de tradução.
- Explorar KerasNLP (camadas já prontas de Transformer).
- Implementar mixed precision training para acelerar em GPU.
- Comparar diferentes otimizadores (Adam, AdamW) e taxas de aprendizado.
- Incluir métricas de avaliação específicas de tradução (ex.: BLEU score).

## Conclusão
O experimento cumpriu o objetivo de validar a arquitetura Transformer em PT→EN num cenário reduzido, permitindo medir performance CPU vs GPU, visualizar atenção e discutir desafios e próximos passos. Apesar do dataset mínimo, a implementação serviu como prova de conceito prática para consolidar a teoria estudada.