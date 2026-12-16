# Desafio 03 | Festival Ilha do Som

Este projeto foi desenvolvido pelo **Squad 6845**, utilizando **Python**, como parte do Desafio 03: Festival Ilha do Som.

O objetivo é realizar o tratamento e a análise dos dados de vendas e relatos do festival, identificando padrões, cruzando informações e produzindo mapas de calor para apoiar a tomada de decisões da diretoria.

## Integrantes do squad

| Integrante | Trilha |
|---|---|
| Ana Cristina Amurim Costa | Ciência de Dados |
| Jackson Carlos Boaes Abreu (AUSENTE) | Ciência de Dados |
| José Emanuel Figueredo Lopes Lacerda | Ciência de Dados |
| Josué Conceição Silva | Automação |
| Juliana Cristina Silva da Cruz (AUSENTE) | Ciência de Dados |
| Lannara Maria Costa Mendes Silva | Ciência de Dados |

## Ferramentas utilizadas

- Python
- Google Planilhas

## Planilha do squad

[Planilha modelo](https://docs.google.com/spreadsheets/d/10OlcX-pnwHbQjV97Y_p7u6TkBTZ3Wn_z/edit?usp=sharing&ouid=105465116245924548793&rtpof=true&sd=true)

## Desenvolvimento do projeto

### 1. Tratamento dos dados

Preparação e limpeza da base original de vendas, visando garantir a consistência das informações.

### 2. Preparação dos relatos

Organização dos relatos disponibilizados pela equipe de Automação para utilização na análise.

### 3. Cruzamento dos dados

Cruzamento das informações de vendas e relatos para identificar padrões relevantes.

### 4. Construção dos mapas de calor

Desenvolvimento de visualizações para facilitar a identificação de concentrações e tendências.

## Mapas de calor

### Mapa de calor de vendas

![Mapa de calor de vendas](imagens/mapa_vendas.png)

### Mapa de calor de relatos

![Mapa de calor de relatos](imagens/mapa_relatos.png)

## Respostas às perguntas do desafio

### 1. Em qual horário e setor houve mais reclamação?

A maior concentração de reclamações ocorreu na **Praça de Alimentação, entre 20h e 22h**.

Nesse intervalo, foram registrados **10 relatos de problemas**, representando aproximadamente **25,6%** das 39 reclamações analisadas.

### 2. Qual foi o principal motivo das reclamações em cada local?

| Local | Principal motivo | Quantidade |
|---|---|---:|
| Bar Central | Fila | 5 |
| Bar Lagoa | Fila e Pagamento (empate) | 3 cada |
| Bar Palco Principal | Pagamento | 4 |
| Praça de Alimentação | Estoque | 5 |

### 3. Onde e quando as reclamações coincidem com a queda nas vendas?

O cruzamento entre os dados de vendas e os relatos identificou a **Praça de Alimentação, entre 20h e 22h**, como um importante ponto crítico.

Nesse período, foram registrados:

- **10 relatos de problemas**.
- **R$ 27.538,66 em vendas**.
- **Redução de 18,5%** em relação à faixa anterior.

Comparação das vendas:

| Faixa horária | Total vendido |
|---|---:|
| 18h-20h | R$ 33.803,26 |
| 20h-22h | R$ 27.538,66 |

## Resumo

O resumo apresenta os cinco campos utilizados para consolidar os resultados da análise e disponibilizar as informações para a Automação.

| Campo | Resultado |
|---|---|
| Ponto crítico | Praça de Alimentação, 20h-22h |
| Principal motivo de reclamações | Estoque |
| Quantidade de relatos no ponto crítico | 10 |
| Variação de vendas | -18,5% |
| Recomendações | 1. Reforçar o estoque com reposição a cada 30 minutos e alerta ao atingir 30%.<br>2. Manter seis caixas abertos até as 22h e criar um caixa rápido.<br>3. Implementar alternativas de pagamento e treinamento para contingências. |

### Interpretação dos resultados

A análise identificou a Praça de Alimentação, entre 20h e 22h, como o principal ponto crítico.

Nesse período, foram registrados 10 relatos de problemas, sendo Estoque o motivo predominante.

O faturamento apresentou redução de 18,5% em comparação à faixa horária anterior.

Esses resultados fundamentaram as três recomendações apresentadas à diretoria.

## Recomendações para a diretoria

Com base no cruzamento dos dados de vendas e relatos, foram elaboradas três recomendações para melhorar a operação nas próximas edições do Festival Ilha do Som.

### 1. Reforçar o controle e a reposição de estoque

Recomenda-se reforçar o abastecimento da Praça de Alimentação entre 18h e 22h, estabelecendo reposições programadas a cada 30 minutos e alertas automáticos quando os produtos atingirem 30% do estoque disponível.

Essa medida busca evitar a indisponibilidade de produtos, considerando que o principal ponto crítico ocorreu entre 20h e 22h, com 10 reclamações e redução de 18,5% nas vendas.

### 2. Ampliar a capacidade de atendimento

Recomenda-se manter os seis caixas da Praça de Alimentação em funcionamento até as 22h, especialmente durante os períodos de maior movimentação.

Também se propõe a criação de um caixa rápido para pagamentos em dinheiro ou Pix, buscando reduzir filas e agilizar o atendimento.

### 3. Melhorar a infraestrutura de pagamentos

Recomenda-se implementar alternativas para garantir a continuidade dos pagamentos, como:

- Maquininhas com conexão própria por chip.
- Internet com dois provedores.
- Roteadores específicos para os caixas.
- Treinamento dos atendentes para situações de instabilidade ou indisponibilidade do sistema.

Essas medidas buscam reduzir falhas nas transações, evitar interrupções no atendimento e melhorar a experiência dos consumidores.
