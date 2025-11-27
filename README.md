# Magic Formula Backtest CAGR

## Descrição

Sistema de backtest para a estratégia Magic Formula de Joel Greenblatt, implementado em Python com dados reais do mercado brasileiro. O projeto inclui scoring multifatorial, Piotroski F-Score, momentum, beta e simulação com custos de transação.

## Funcionalidades

- **Coleta de Dados Reais**: Indicadores fundamentalistas via yfinance (sem dados simulados)
- **Magic Formula**: Implementação do ranking por ROIC e EV/EBIT
- **Piotroski F-Score**: 9 critérios para análise de qualidade financeira
- **Momentum**: Retorno de 12 meses excluindo último mês (Jegadeesh & Titman)
- **Beta**: Cálculo em relação ao Ibovespa (^BVSP)
- **Scoring Multifatorial**: Combinação ponderada de múltiplos fatores
- **Custos de Transação**: Corretagem, emolumentos e spread
- **Métricas Avançadas**: CAGR, Sharpe, Sortino, Calmar, Max Drawdown, VaR, Alpha, Beta, Information Ratio
- **Visualizações**: Gráficos de evolução, drawdown, distribuição de retornos e heatmaps

## Requisitos

- Python 3.8+
- Dependências listadas em `requirements.txt`

## Instalação

```bash
# Clonar o repositório
git clone https://github.com/igorsantos109/Magic_Formula_Backtest_CAGR.git
cd Magic_Formula_Backtest_CAGR

# Criar ambiente virtual (recomendado)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate  # Windows

# Instalar dependências
pip install -r requirements.txt
```

## Uso

### Executar o Notebook

```bash
jupyter notebook Magic_Formula_Backtest_CAGR.ipynb
```

### Parâmetros Configuráveis

No início do notebook, você pode ajustar:

```python
CONFIG = {
    'data_inicio': '2021-01-01',
    'data_fim': '2024-01-01',
    'num_acoes_carteira': 10,
    'frequencia_rebalanceamento': 'trimestral',  # 'mensal', 'trimestral', 'semestral', 'anual'
    'custo_corretagem': 0.0003,  # 0.03%
    'custo_emolumentos': 0.00005,  # 0.005%
    'custo_spread': 0.001,  # 0.1%
    'usar_f_score': True,
    'pesos': {
        'roic': 0.25,
        'ev_ebit': 0.20,
        'volatilidade': 0.15,
        'momentum': 0.15,
        'dividend_yield': 0.15,
        'beta': 0.10
    }
}
```

## Estrutura do Projeto

```
Magic_Formula_Backtest_CAGR/
├── Magic_Formula_Backtest_CAGR.ipynb  # Notebook principal
├── README.md                           # Este arquivo
├── PROJECT_DESCRIPTION.md              # Descrição detalhada do projeto
├── requirements.txt                    # Dependências Python
└── resultados/                         # Outputs gerados
    ├── df_resultados.csv               # Evolução do capital e retornos
    ├── carteiras_hist.csv              # Histórico de alocações
    ├── metricas_mf.csv                 # Métricas calculadas
    ├── evolucao_capital.png            # Gráfico de evolução
    ├── drawdown.png                    # Gráfico de drawdown
    ├── distribuicao_retornos.png       # Distribuição de retornos
    └── correlacao_fatores.png          # Heatmap de correlação
```

## Metodologia

### Magic Formula (Joel Greenblatt)
1. Ordenar ações por ROIC (Return on Invested Capital)
2. Ordenar ações por Earnings Yield (EV/EBIT invertido)
3. Combinar rankings para selecionar as melhores ações

### Piotroski F-Score
Score de 0-9 baseado em 9 critérios de qualidade financeira:
- Rentabilidade (4 critérios)
- Alavancagem e Liquidez (3 critérios)
- Eficiência Operacional (2 critérios)

### Scoring Multifatorial
Combinação ponderada de:
- ROIC (25%)
- EV/EBIT (20%)
- Volatilidade (15%)
- Momentum 12M (15%)
- Dividend Yield (15%)
- Beta (10%)

## Limitações e Considerações

1. **Fonte de Dados**: yfinance pode ter limitações para dados do mercado brasileiro
2. **Look-Ahead Bias**: O sistema evita viés de antecipação usando apenas dados disponíveis até a data de rebalanceamento
3. **Proxies**: Alguns indicadores são aproximações quando dados exatos não estão disponíveis
4. **Custos**: Custos de transação são estimativas e podem variar
5. **Liquidez**: Ações com baixa liquidez podem ter execução diferente do simulado

## Resultados de Exemplo

A pasta `resultados/` contém outputs de uma execução de exemplo. Esses arquivos demonstram o formato e tipo de análises geradas pelo sistema.

## Contribuindo

Contribuições são bem-vindas! Por favor, abra uma issue para discutir mudanças propostas.

## Licença

Este projeto é disponibilizado para fins educacionais e de pesquisa.

## Referências

- Greenblatt, J. (2006). *The Little Book That Beats the Market*
- Piotroski, J. D. (2000). *Value Investing: The Use of Historical Financial Statement Information to Separate Winners from Losers*
- Jegadeesh, N., & Titman, S. (1993). *Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency*