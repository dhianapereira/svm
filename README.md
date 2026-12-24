# SVM

SVM de um conjunto de dados de câncer de mama que gera uma probabilidade e categoriza novos pacientes.

## Dados para o treinamento

O modelo foi construído com a utilização de um conjunto de dados de 699 pacientes com câncer de mama. O conjunto de dados passou por normalização e limpeza, o que resultou em 500 pacientes no conjunto de dados finais para treinamento e teste.

São 500 pacientes no total, sendo 262 (52,4%) com casos de tumores benignos e 238 (47,6%) com casos de tumores malignos. Para o treinamento foram utilizados 80% dos dados, sendo 40% de casos de tumores benignos e 40% de tumores malignos, e para o teste os 20% restantes. Destes 20%, 12,4% são de tumores benignos e 7,6% são de tumores malignos.

### Origem e licença do dataset

Os dados são uma adaptação do dataset **Breast Cancer Wisconsin (Original)**, de William Wolberg, disponibilizado pelo [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/15/breast+cancer+wisconsin+original) ([DOI 10.24432/C5HP4Z](https://doi.org/10.24432/C5HP4Z)), sob a licença [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Os dados foram adaptados e convertidos para JSON, com seleção de 500 registros. A licença MIT deste projeto não substitui nem altera a licença CC BY 4.0 aplicável ao dataset.

## Como executar

- Clone o repositório
- Inicie o seu servidor

Agora você pode acessar os resultados da predição do SVM.

## Código de terceiros

O arquivo `src/svm.js` reutiliza e adapta código do projeto [svmjs](https://github.com/karpathy/svmjs), de Andrej Karpathy, copyright (c) 2012, licenciado sob a licença MIT. Os créditos existentes no código foram preservados e o texto integral da licença original está em [`licenses/svmjs-MIT.txt`](licenses/svmjs-MIT.txt).

O restante do projeto permanece sob a licença MIT indicada no arquivo [`LICENSE`](LICENSE). A licença do projeto não substitui as licenças aplicáveis ao código de terceiros ou ao dataset.
