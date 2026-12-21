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

## Declaração do uso de IA
Foi utilizada ferramenta de IA como apoio técnico à programação e à depuração do código. A análise exploratória, as interpretações, as decisões e as conclusões são de minha autoria.



