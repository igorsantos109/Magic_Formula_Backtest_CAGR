# Descrição do Projeto - Magic Formula Backtest

## 1. Introdução

Este documento descreve a metodologia implementada no backtest da estratégia Magic Formula aprimorada para o mercado brasileiro de ações.

## 2. Fundamentação Teórica

### 2.1 Magic Formula Original

A Magic Formula foi desenvolvida por Joel Greenblatt e apresentada em seu livro "The Little Book That Beats the Market" (2006). A estratégia busca identificar empresas de alta qualidade negociadas a preços atrativos através de dois indicadores:

#### Return on Invested Capital (ROIC)
Mede a eficiência com que a empresa utiliza seu capital investido para gerar lucros.

```
ROIC = NOPAT / Capital Investido
     = EBIT × (1 - Taxa de Imposto) / (Patrimônio Líquido + Dívida - Caixa)
```

**Interpretação**: Empresas com ROIC alto conseguem gerar mais lucro por unidade de capital investido, indicando vantagem competitiva.

#### Enterprise Value / EBIT
Relaciona o valor total da empresa (incluindo dívidas) ao seu lucro operacional.

```
EV/EBIT = (Market Cap + Dívida Total - Caixa) / EBIT
```

**Interpretação**: Valores baixos indicam que a empresa pode estar subvalorizada em relação à sua capacidade de geração de lucro.

### 2.2 Piotroski F-Score

O F-Score, desenvolvido por Joseph Piotroski em 2000, é um sistema de pontuação de 0 a 9 que avalia a saúde financeira de uma empresa com base em 9 critérios:

#### Rentabilidade (4 pontos)
1. **ROA positivo**: ROA > 0 (+1 ponto)
2. **Fluxo de Caixa Operacional positivo**: FCO > 0 (+1 ponto)
3. **Melhoria do ROA**: ROA atual > ROA anterior (+1 ponto)
4. **Qualidade do lucro**: FCO > Lucro Líquido (+1 ponto)

#### Alavancagem/Liquidez (3 pontos)
5. **Redução da dívida de longo prazo**: Dívida LP atual < Dívida LP anterior (+1 ponto)
6. **Melhoria da liquidez corrente**: LC atual > LC anterior (+1 ponto)
7. **Sem emissão de ações**: Ações em circulação não aumentaram (+1 ponto)

#### Eficiência Operacional (2 pontos)
8. **Melhoria da margem bruta**: Margem atual > Margem anterior (+1 ponto)
9. **Melhoria do giro do ativo**: Giro atual > Giro anterior (+1 ponto)

**Interpretação**:
- F-Score 8-9: Empresas muito saudáveis
- F-Score 5-7: Empresas em situação mediana
- F-Score 0-4: Empresas com possíveis problemas financeiros

### 2.3 Momentum

Baseado nos trabalhos de Jegadeesh & Titman (1993), o fator momentum captura a tendência de ações que tiveram bom desempenho recente continuarem performando bem.

```
Momentum (12-1) = Retorno acumulado dos últimos 12 meses excluindo o último mês
```

**Exclusão do último mês**: Evita o efeito de reversão de curto prazo documentado na literatura.

### 2.4 Beta

O beta mede a sensibilidade de uma ação em relação ao mercado (Ibovespa).

```
Beta = Cov(Ri, Rm) / Var(Rm)
```

Onde:
- Ri = retornos da ação
- Rm = retornos do mercado (Ibovespa)

**Interpretação**:
- Beta > 1: Ação mais volátil que o mercado
- Beta = 1: Volatilidade igual ao mercado
- Beta < 1: Ação menos volátil que o mercado

## 3. Implementação

### 3.1 Universo de Ações

O universo de ações é definido por tickers da B3 (bolsa brasileira). Critérios de elegibilidade:

1. **Liquidez mínima**: Mínimo de 100 dias de negociação no período
2. **Dados recentes**: Negociação nos últimos 30 dias
3. **Dados fundamentalistas disponíveis**: Pelo menos ROIC ou EV/EBIT calculáveis

### 3.2 Obtenção de Dados

#### Dados de Preços
- Fonte: Yahoo Finance via `yfinance`
- Frequência: Diária
- Ajuste: Preços ajustados por dividendos e splits

#### Dados Fundamentalistas
- Fonte: Yahoo Finance (`Ticker.info` e demonstrações financeiras)
- Indicadores extraídos:
  - `enterpriseValue`: Valor da empresa
  - `ebit`: Lucro operacional
  - `ebitda`: EBITDA
  - `totalAssets`: Ativos totais
  - `totalLiab`: Passivos totais
  - `dividendYield`: Dividend Yield
  - `trailingPE`: P/L
  - `returnOnEquity`: ROE
  - `marketCap`: Valor de mercado

#### Tratamento de Dados Faltantes
- Tickers sem dados fundamentalistas suficientes são registrados e excluídos
- **Não há preenchimento com dados aleatórios**
- Log detalhado de tickers removidos e motivo

### 3.3 Sistema de Scoring Multifatorial

#### Normalização
Os fatores são normalizados usando ranking percentual (0-100):

```python
rank_normalizado = (rank - 1) / (n - 1) * 100
```

#### Pesos Padrão
| Fator | Peso | Direção |
|-------|------|---------|
| ROIC | 25% | Maior é melhor |
| EV/EBIT | 20% | Menor é melhor |
| Volatilidade | 15% | Menor é melhor |
| Momentum | 15% | Maior é melhor |
| Dividend Yield | 15% | Maior é melhor |
| Beta | 10% | Menor é melhor |

#### Score Final
```
Score = Σ (peso_i × rank_normalizado_i)
```

Com F-Score opcional, os pesos são ajustados proporcionalmente.

### 3.4 Simulação de Carteira

#### Rebalanceamento
- Frequência padrão: Trimestral
- Opções: Mensal, Trimestral, Semestral, Anual
- No rebalanceamento, a carteira é completamente reconstruída

#### Custos de Transação

| Custo | Taxa Padrão | Aplicação |
|-------|-------------|-----------|
| Corretagem | 0.03% | Compra e venda |
| Emolumentos B3 | 0.03% | Compra e venda |
| Spread estimado | 0.10% | Compra e venda |

**Custo total por operação**: ~0.16% (entrada) + ~0.16% (saída) = ~0.32%

#### Alocação
- **Pesos iguais**: Cada ação recebe 1/N do capital
- **Pesos por score** (opcional): Proporcionais ao score de cada ação

### 3.5 Cálculo de Métricas

#### Retorno Total
```
Retorno Total = (Valor Final / Valor Inicial) - 1
```

#### CAGR (Compound Annual Growth Rate)
```
CAGR = (Valor Final / Valor Inicial)^(1/anos) - 1
```

#### Volatilidade Anualizada
```
Vol = σ(retornos diários) × √252
```

#### Sharpe Ratio
```
Sharpe = (CAGR - taxa livre de risco) / Volatilidade
```
Taxa livre de risco: CDI anualizado (~13.75% a.a. em 2024)

#### Sortino Ratio
```
Sortino = (CAGR - taxa livre de risco) / Downside Deviation
```
Downside Deviation considera apenas retornos negativos.

#### Calmar Ratio
```
Calmar = CAGR / |Max Drawdown|
```

#### Maximum Drawdown
```
Max DD = min[(Valor_t - Máximo até t) / Máximo até t]
```

#### Value at Risk (VaR 95%)
```
VaR 95% = Percentil 5% dos retornos diários × √252
```

#### Alpha (Jensen's Alpha)
```
Alpha = Rp - [Rf + β × (Rm - Rf)]
```
Onde Rp = retorno do portfólio, Rm = retorno do mercado.

#### Information Ratio
```
IR = (Rp - Rb) / Tracking Error
```
Onde Tracking Error = σ(Rp - Rb).

## 4. Prevenção de Look-Ahead Bias

Para garantir que o backtest seja realista:

1. **Dados fundamentalistas**: Usamos apenas dados disponíveis até a data de rebalanceamento
2. **Preços de entrada**: Usamos preços do dia seguinte ao sinal
3. **Indicadores técnicos**: Calculados apenas com dados históricos disponíveis

## 5. Limitações

### 5.1 Limitações de Dados
- Yahoo Finance pode não ter todos os dados fundamentalistas
- Dados históricos de demonstrações financeiras são limitados
- Alguns indicadores são aproximações

### 5.2 Limitações de Simulação
- Não considera impacto de mercado (market impact)
- Liquidez real pode impedir execução
- Custos reais podem variar por corretora

### 5.3 Limitações do Modelo
- Performance passada não garante resultados futuros
- Fatores que funcionaram historicamente podem perder eficácia
- Mercado brasileiro tem características específicas

## 6. Outputs do Backtest

### 6.1 DataFrames Exportados

#### df_resultados.csv
- Data
- Valor da carteira
- Retorno diário
- Retorno acumulado
- Drawdown

#### carteiras_hist.csv
- Data de rebalanceamento
- Lista de tickers
- Pesos alocados
- Scores de cada ação

#### metricas_mf.json
- Todas as métricas calculadas
- Parâmetros utilizados
- Timestamp de execução

### 6.2 Visualizações

1. **Evolução do Capital**: Carteira vs Ibovespa
2. **Distribuição de Retornos**: Histograma com estatísticas
3. **Drawdown**: Série temporal de drawdowns
4. **Heatmap de Correlação**: Entre ativos da carteira
5. **Contribuição por Ativo**: Performance individual
6. **Composição ao Longo do Tempo**: Alocação histórica

## 7. Referências Bibliográficas

1. Greenblatt, J. (2006). *The Little Book That Beats the Market*. John Wiley & Sons.

2. Piotroski, J. D. (2000). Value Investing: The Use of Historical Financial Statement Information to Separate Winners from Losers. *Journal of Accounting Research*, 38, 1-41.

3. Jegadeesh, N., & Titman, S. (1993). Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency. *The Journal of Finance*, 48(1), 65-91.

4. Fama, E. F., & French, K. R. (1992). The Cross-Section of Expected Stock Returns. *The Journal of Finance*, 47(2), 427-465.

5. Carhart, M. M. (1997). On Persistence in Mutual Fund Performance. *The Journal of Finance*, 52(1), 57-82.

---

*Documento atualizado em: Novembro 2024*
