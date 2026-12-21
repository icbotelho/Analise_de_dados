# Analise_de_dados
Diretório destino a disciplina de Análise de dados e Boas Práticas

## Base de dados 

O dataset escolhido para o projeto foi 'Saúde do sono e estilo de vida' (em tradução livre) na plataforma Kaggle através do link:
https://www.kaggle.com/datasets/srisyra02/sleep-health-and-lifestyle-dataset/data

Baixado em 17/12/2026.

Os dados não tem recorte temporal, tratam-se de observações onde cada linha é um indivíduo e as colunas trazem informações quantitativa e qualitativas.

A fonte possui 10 atributos, descritas abaixo:

* ID da pessoa (Person ID): Um identificador para cada indivíduo.
* Gênero (Gender): O gênero da pessoa (Masculino/Feminino).
* Idade (Age): A idade da pessoa em anos.
* Ocupação (Occupation): A ocupação ou profissão da pessoa.
* Duração do sono (Sleep Duration): O número de horas que a pessoa dorme por dia.
* Qualidade do sono (Quality of Sleep): Uma avaliação subjetiva da qualidade do sono, variando de 1 a 10.
* Nível de atividade física (Physical Activity Level): O número de minutos que a pessoa dedica à atividade física diariamente.
* Nível de estresse (Stress Level): Uma avaliação subjetiva do nível de estresse vivenciado pela pessoa, variando de 1 a 10.
* Categoria de IMC (BMI Category) : A categoria de IMC da pessoa (ex.: Peso normal, Sobrepeso, obeso).
* Pressão arterial (Blood Pressure): A medida da pressão arterial da pessoa, indicada como pressão sistólica sobre pressão diastólica.

## Objetivos da análise 
1. Encontrar as variáveis que mais impactam na qualidade do sono de um indivíduo
2. Clusterizar a base
3. Tentar responder a pergunta: entre 30 e 40 anos, quem dorme melhor, homens ou mulheres?

## Etapas do projeto
* Definição do problema: Entender o comportamento de sono da amostra
* Coleta e análise de dados: Dataset escolhido no Kaggle
* Pré-processamento: identificação de variáveis, tipos de dados, checagem de nulos e métricas básicas sobre os dados
* Ajustes na base: substituição/agrupamento na classificação de IMc | separação da coluna de pressão arterial no modelo x/y em 2 colunas numéricas distintas
* Análise: Processamento e modelagem dos dados
* Apresentação: Resposta aos 3 cenários propostos

## Checklist de entrega

| Item | Onde encontrar 
|---|---
| Problema, unidade de observação e objetivos | README: "Base de dados" e "Objetivos da análise". Notebook: H1, H2 e H3 
| Origem e dicionário das variáveis | README: "Base de dados" (link do Kaggle, data de download e descrição dos 10 atributos) 
| Recorte dos dados | Não se aplica, a base foi baixada completa
| Dimensões, tipos e estatísticas descritivas | Notebook: "Pré-processamento e Análise exploratória da base" (`dtypes`, `shape`, `count`, `describe`) 
| Valores faltantes | Notebook: "Avaliando tamanho da base e itens faltantes" 
| Inconsistências | Notebook: "Contagem de valores por classificação de IMC"
| Distribuições e relações | Notebook: gráfico de gênero, distribuição por profissão, histogramas das variáveis numéricas, matriz de correlação (H1), perfil dos clusters (H2), boxplots e análise complementar (H3)
| Interpretações | Notebook: texto após cada gráfico e tabela 
| Transformações com antes e depois | Notebook: "Validação da correção (camada silver criada)" (IMC) e "Ajuste na coluna pressão arterial"
| Comparação entre alternativas | Notebook: H2 (escalonadores MinMax e Standard, k de 2 a 8) 
| Divisão dos dados e vazamento | Notebook: observação ao final de H2 
| Conclusões | README: seção "Conclusão" 
| Reprodutibilidade | Notebook: botão do Colab, célula de importações com as versões das bibliotecas e carga do CSV por URL do repositório 
| Declaração de uso de IA | Notebook (final) e README | — |


## Declaração do uso de IA
Foi utilizada ferramenta de IA como apoio técnico à programação e à depuração do código. A análise exploratória, as interpretações, as decisões e as conclusões são de minha autoria.

## Conclusão

**H1: quais variáveis mais se associam à qualidade do sono?**
Estresse (Spearman −0,91) e duração do sono (0,89) são as variáveis mais associadas à qualidade do sono: quanto maior o estresse, menor a qualidade, e quanto maior a duração, maior a qualidade. A idade apresentou associação moderada (0,42). Atividade física (0,18) e pressão arterial (diastólica −0,14 e sistólica −0,12) apresentaram associação fraca.

**H2: como as pessoas se agrupam?**
O K-Means foi aplicado com k de 2 a 8, comparando os escalonamentos MinMax e Standard pelo coeficiente de silhueta. Foi escolhido o MinMax com k = 8 (silhueta 0,650, contra 0,621 do Standard). Os grupos formados estão bastante relacionados à profissão, e apenas três delas (médico, engenheiro e advogado) apresentaram boa distribuição entre os clusters.

**H3: entre 30 e 40 anos, quem dorme melhor, homens ou mulheres?**
O recorte tem 99 homens e 47 mulheres. As mulheres apresentaram qualidade do sono maior (média 7,57 contra 7,09; mediana 8 contra 7; Mann-Whitney p = 0,0001). Na duração do sono as médias são praticamente iguais (7,07 h para mulheres e 7,09 h para homens). Na análise complementar, os homens se distribuem entre médicos, advogados e engenheiros, com qualidade do sono mais dispersa, enquanto as mulheres se concentram em uma única profissão. Como a distribuição de gênero no recorte não é equilibrada, não deve ser levada como padrão para o todo.

**Limitações.** A base tem apenas 374 registros e não descreve como os dados foram coletados. 





