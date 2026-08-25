# Projeto acadêmico em Python: k-NN aplicado a dados clinicos e de qualidade de vinho

Dois estudos de caso de classificação com **k-Nearest Neighbors**, cobrindo o pipeline completo:
divisão em treino/validação/teste, normalização, busca do melhor valor de k e avaliação final em dados nunca vistos pelo modelo.

## Doença cardiovascular

Classificação binária (presença/ausência da doença) a partir de dados objetivos (idade, altura, peso, genero), de exame (pressao arterial, colesterol, glicose) e outros dados de hábitos como fumo, álcool e atividade física.

O notebook testa duas versões de atributos: versão A (peso e altura como colunas separadas) e a versão B (peso e altura substituídos por IMC) (IMC = peso/altura). Compara qual conjunto de atributos generaliza melhor.

## Qualidade de vinhos tintos 

Classificacao da nota de qualidade (3 a 8) de vinhos tintos a partir de 11 atributos (acidez, teor alcoólico, pH, ...), usando o [Wine Quality Dataset](https://archive.ics.uci.edu/dataset/186/wine+quality) do UCI.

- Divisão dos dados: 80% treino, 10% validação, 10% teste, com estratificação pela classe alvo para preservar as proporções em cada parte.
- Normalização (`StandardScaler`) ajustada apenas no treino, para evitar vazamento de informação dos conjuntos de validação e teste.
- Busca do melhor k: testado de k=2 a k=29, escolhendo o valor com mais acertos no conjunto de validação.
- Avaliacao: o k escolhido é avaliado uma única vez no conjunto de teste.


Cada notebook traz a curva de acurácia por k, matriz de confusão e uma discussão sobre os resultados, incluindo limitações do k-NN em cada caso.
