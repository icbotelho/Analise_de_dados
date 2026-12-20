# Analise_de_dados
Diretório destino a disciplina de Análise de dados e Boas Práticas

## Base de dados 

O dataset escolhido para o projeto foi 'Saúde do sono e estilo de vida' (em tradução livre) na plaforma Kaggle através do link:
https://www.kaggle.com/datasets/srisyra02/sleep-health-and-lifestyle-dataset/data

A fonte possui 10 atributos, documentadas abaixo:

ID da pessoa (Person ID): Um identificador para cada indivíduo.

Gênero (Gender): O gênero da pessoa (Masculino/Feminino).

Idade (Age): A idade da pessoa em anos.

Ocupação (Occupation): A ocupação ou profissão da pessoa.

Duração do sono (Sleep Duration): O número de horas que a pessoa dorme por dia.

Qualidade do sono (Quality of Sleep): Uma avaliação subjetiva da qualidade do sono, variando de 1 a 10.

Nível de atividade física (Physical Activity Level): O número de minutos que a pessoa dedica à atividade física diariamente.

Nível de estresse (Stress Level): Uma avaliação subjetiva do nível de estresse vivenciado pela pessoa, variando de 1 a 10.

Categoria de IMC (BMI Category) : A categoria de IMC da pessoa (ex.: Abaixo do peso, Peso normal, Sobrepeso).

Pressão arterial (Blood Pressure): A medida da pressão arterial da pessoa, indicada como pressão sistólica sobre pressão diastólica.

Frequência cardíaca (Heart Rate): A frequência cardíaca em repouso da pessoa, em batimentos por minuto. Passos diários: O número de passos que a pessoa dá por dia.

Distúrbio do sono (Sleep Disorder): Presença ou ausência de distúrbio do sono na pessoa (Nenhum, Insônia, Apneia do sono).

## Objetivos da análise 
1. Encontrar as variáveis que mais impactam na qualidade do sono de um indivíduo
2. Clusterizar a base
3. Tentar responder a pergunta: entre 30 e 40 anos, quem dorme melhor, homens ou mulheres?

## Etapas do projeto
* Definição do problema: Entender o comportamento de sono da amostra
* Coleta e análise de dados: Dataset escolhido no Kaggle
* Pré-processamento: Tratar dados faltantes, incompletos e identificação de métricas básicas sobre os dados

> describe na tabela 
> contagem de registros
> média, media, moda

* Análise: Processamento e modelagem dos dados
  > correlação
  > k-means
  > filtros via query
  
* Apresentação: Resposta aos 3 cenários propostos
 (gráficos) 
   > Matriz de correlação | 
   > barras | 
   > bloxplot de cada gênero no recorte de idade proposto? 



