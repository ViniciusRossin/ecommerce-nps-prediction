# 4. Modelo Preditivo

Resumo em linguagem de negócio. O código completo está em
[`notebooks/02_modelo_preditivo.ipynb`](../notebooks/02_modelo_preditivo.ipynb) e o modelo treinado
em `models/nps_regressor.joblib`.

**Pergunta que o modelo responde:** com base no que aconteceu no pedido (entrega e atendimento),
qual nota de NPS esse cliente vai dar, e ele corre risco de virar detrator? A resposta sai **antes**
da pesquisa, a tempo de agir.

## 4.1 Qual estratégia foi adotada e por quê?

**Resposta:** Um modelo de **regressão** que prevê a nota de 0 a 10, transformada depois em
**faixas de risco** para a operação. A classificação (satisfeito x insatisfeito) foi testada como
complemento.

- **Justificativa de negócio:** 84% dos clientes são detratores. Um classificador "satisfeito x
  insatisfeito" marcaria quase todo mundo como insatisfeito e não ajudaria a decidir **quem atender
  primeiro**. A nota prevista diferencia um cliente com nota esperada 6 (ainda recuperável) de um
  com nota esperada 1, e permite ordenar a fila de ação.
- **Justificativa técnica:** prever a nota preserva mais informação do que uma variável sim/não. E
  o teste mostrou que a nota prevista separa detratores tão bem quanto um classificador treinado só
  para isso (AUC de 0,87 nos dois), então um único modelo atende às duas necessidades.

## 4.2 Definição da variável alvo

**Resposta:** `nps_score`, a nota de 0 a 10. Como apoio, `is_detractor` (nota abaixo de 7) foi usado
para medir a capacidade do modelo de identificar detratores.

## 4.3 Seleção e preparação das variáveis de entrada

**Resposta:** Regra de seleção: **só entra o que a empresa já sabe antes de aplicar a pesquisa**.

- **Entram (14 variáveis):** dados de entrega (atraso, prazo total, tentativas, frete), de
  atendimento (reclamações, contatos, tempo de resolução), do pedido (valor, itens, desconto,
  parcelas) e do cliente (idade, tempo de relacionamento, região).
- **Ficam de fora:**
  - `repeat_purchase_30d` — a recompra acontece **depois** da pesquisa; usá-la seria "ver o
    futuro" (vazamento de dados).
  - `csat_internal_score` — é outra medida de satisfação, não um fator da operação, e não há
    garantia de que exista antes do NPS.
  - `customer_id` e `order_id` — são só identificadores.
- **Preparação:** números padronizados na mesma escala e a região convertida em colunas 0/1. A base
  não tem nulos nem duplicados, então não houve imputação. Toda a preparação é ajustada só nos dados
  de treino, para não contaminar o teste.

## 4.4 Lógica de separação dos dados

**Resposta:** 80% dos pedidos para treino e 20% para teste, com a mesma proporção de detratores nos
dois grupos. A escolha do modelo foi feita com **validação cruzada de 5 partes** dentro do treino; os
500 pedidos de teste ficaram guardados e foram usados uma única vez, no final.

A base não tem data, então não foi possível testar "treinando no passado e prevendo o futuro", que
é o ideal para produção.

## 4.5 Escolha do modelo

**Resposta:** **Regressão linear.** Quatro abordagens foram comparadas:

| Modelo | Erro médio (pontos de NPS) | Quanto da variação explica (R²) |
|---|---|---|
| Baseline (chuta a média) | 2,07 | 0% |
| **Regressão linear** | **1,32** | **56%** |
| Gradient Boosting | 1,33 | 55% |
| Random Forest | 1,35 | 54% |

Os modelos mais complexos empataram com a regressão linear. Com o mesmo desempenho, a linear vence
por ser **explicável** (cada resultado vira uma frase que um gerente entende) e mais simples de
colocar em produção e auditar.

![Comparação dos modelos](figures/09_comparacao_modelos.png)

## 4.6 Avaliação dos resultados

**Resposta:** Nos 500 clientes de teste, que o modelo nunca tinha visto:

- A previsão erra em média **1,35 ponto** na escala de 0 a 10, contra 2,0 pontos de quem chuta a
  média (**32% menos erro**).
- O modelo explica **cerca de metade** da variação das notas (R² de 0,52). A outra metade depende de
  fatores que não estão na base, como a qualidade do produto e a expectativa do cliente.
- Para identificar detratores, atinge **AUC de 0,87** (1,0 seria perfeito; 0,5 seria sorteio).

O modelo também coloca **preço em cada problema**:

| Evento | Impacto na nota de NPS |
|---|---|
| +1 dia de atraso na entrega | **−0,94 ponto** |
| +1 reclamação | −0,38 ponto |
| +1 contato com o atendimento | −0,31 ponto |
| +1 dia para resolver o problema | −0,15 ponto |

Valor do pedido, frete, desconto, parcelas, prazo total, idade e região têm efeito próximo de zero.

![Impacto de cada evento no NPS](figures/11_impacto_por_evento.png)

## 4.7 Como a solução seria usada na prática

**Resposta:** De duas formas.

**1. Fila de ação diária.** Assim que a entrega e o atendimento acontecem, o modelo calcula a nota
prevista de cada pedido e o coloca em uma faixa de risco. Nos clientes de teste, as faixas acertaram:

| Faixa de risco | % dos clientes | Viraram detratores de fato | Ação sugerida |
|---|---|---|---|
| Crítico (prevista abaixo de 3) | 20% | 100% | Contato ativo imediato, com compensação (cupom, frete grátis) |
| Alto (3 a 5) | 43% | 94% | Contato proativo explicando o problema e oferecendo solução |
| Moderado (5 a 7) | 30% | 70% | Acompanhamento automático (status do pedido, pedido de desculpas) |
| Baixo (7 ou mais) | 6% | 36% | Nenhuma ação; candidatos a programas de indicação |

![Faixas de risco](figures/12_faixas_de_risco.png)

**2. Priorização de investimentos.** O modelo estima o efeito de melhorias operacionais na base
inteira:

| Cenário | Nota média prevista | Detratores esperados |
|---|---|---|
| Situação atual | 4,4 | 84% |
| Atraso máximo de 1 dia | 5,6 | 75% |
| Todas as entregas no prazo | 6,5 | 60% |
| 1 reclamação a menos por cliente | 4,8 | 78% |
| Entregas no prazo e 1 reclamação a menos | 6,8 | 49% |

Cumprir o prazo prometido é, de longe, a alavanca de maior retorno. Essas simulações se baseiam em
correlação: servem para decidir **onde** investir, e o efeito real deve ser confirmado com um teste
controlado (por exemplo, uma região piloto).

## Limitações do modelo

- **Correlação não é causa.** O modelo mostra associações fortes, mas não prova que corrigir o
  atraso, sozinho, vai subir o NPS na mesma medida.
- **Metade da variação não é explicada.** Faltam informações como categoria e qualidade do produto,
  transportadora e o motivo das reclamações.
- **Sem dimensão de tempo.** Em produção, é preciso monitorar se o modelo perde precisão com o tempo
  e retreiná-lo periodicamente.
- **Momento da previsão.** O modelo usa reclamações e contatos, que só existem depois que o problema
  aparece. Para agir ainda mais cedo, no despacho do pedido, seria preciso um segundo modelo só com
  o que se sabe naquele momento (por exemplo, a previsão de atraso da transportadora).
