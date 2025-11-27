# Magic Formula Backtest - CAGR

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📊 Visão Geral

Este projeto implementa um sistema de **backtest para a estratégia Magic Formula** de Joel Greenblatt, aprimorada com fatores quantitativos adicionais para o mercado de ações brasileiro (B3).

### Características Principais

- ✅ **Dados Reais**: Utiliza `yfinance` para obter dados fundamentalistas reais (sem dados simulados)
- ✅ **Piotroski F-Score**: Implementação completa dos 9 critérios de qualidade financeira
- ✅ **Sistema Multifatorial**: Combinação de ROIC, EV/EBIT, Momentum, Volatilidade, Beta e Dividend Yield
- ✅ **Custos de Transação**: Simulação realista com corretagem, emolumentos e spread
- ✅ **Métricas Avançadas**: CAGR, Sharpe, Sortino, Calmar, Max Drawdown, VaR, Alpha, Beta e mais
- ✅ **Benchmark Dinâmico**: Comparação automática com Ibovespa (^BVSP)
- ✅ **Visualizações Profissionais**: Gráficos interativos e exportação de resultados

## 🚀 Instalação

### Requisitos
- Python 3.8 ou superior
- pip (gerenciador de pacotes Python)

### Passos de Instalação

```bash
# Clone o repositório
git clone https://github.com/igorsantos109/Magic_Formula_Backtest_CAGR.git
cd Magic_Formula_Backtest_CAGR

# Crie um ambiente virtual (recomendado)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate  # Windows

# Instale as dependências
pip install -r requirements.txt
```

## 📖 Uso

### Execução do Notebook

```bash
# Inicie o Jupyter Notebook
jupyter notebook Magic_Formula_Backtest_CAGR.ipynb
```

### Configuração de Parâmetros

O notebook permite customização através de variáveis no início:

```python
# Configurações principais
CONFIG = {
    'data_inicio': '2020-01-01',        # Data inicial do backtest
    'data_fim': '2024-12-31',           # Data final do backtest
    'capital_inicial': 100000,           # Capital inicial em R$
    'num_acoes_carteira': 10,            # Número de ações na carteira
    'frequencia_rebalanceamento': 'trimestral',  # 'mensal', 'trimestral', 'semestral'
    
    # Custos de transação
    'corretagem_pct': 0.0003,            # 0.03%
    'emolumentos_pct': 0.0003,           # 0.03%
    'spread_pct': 0.001,                 # 0.1%
    
    # Pesos dos fatores (devem somar 100%)
    'peso_roic': 0.25,
    'peso_ev_ebit': 0.20,
    'peso_volatilidade': 0.15,
    'peso_momentum': 0.15,
    'peso_dividend_yield': 0.15,
    'peso_beta': 0.10,
    
    # Opcionais
    'incluir_f_score': True,             # Incluir Piotroski F-Score
    'peso_f_score': 0.10,                # Peso do F-Score (ajusta outros proporcionalmente)
}
```

## 📁 Estrutura do Projeto

```
Magic_Formula_Backtest_CAGR/
├── Magic_Formula_Backtest_CAGR.ipynb   # Notebook principal
├── README.md                            # Este arquivo
├── PROJECT_DESCRIPTION.md               # Descrição detalhada da metodologia
├── requirements.txt                     # Dependências Python
└── resultados/                          # Outputs gerados
    ├── evolucao_capital.png             # Gráfico de evolução do capital
    ├── distribuicao_retornos.png        # Histograma de retornos
    ├── drawdown.png                     # Gráfico de drawdown
    ├── heatmap_correlacao.png           # Mapa de calor de correlações
    ├── df_resultados.csv                # Resultados detalhados
    ├── carteiras_hist.csv               # Histórico de alocações
    └── metricas_mf.json                 # Métricas calculadas
```

## 📈 Métricas Calculadas

### Performance
| Métrica | Descrição |
|---------|-----------|
| Retorno Total | Retorno acumulado no período |
| CAGR | Taxa de crescimento anual composta |
| Volatilidade | Desvio padrão anualizado dos retornos |
| Sharpe Ratio | Retorno ajustado ao risco (rf = CDI) |
| Sortino Ratio | Sharpe considerando apenas volatilidade negativa |
| Calmar Ratio | CAGR / Max Drawdown |

### Risco
| Métrica | Descrição |
|---------|-----------|
| Max Drawdown | Maior queda do pico ao vale |
| VaR 95% | Value at Risk no percentil 5% |
| Beta | Sensibilidade ao Ibovespa |
| Tracking Error | Volatilidade do excesso de retorno |

### Benchmark
| Métrica | Descrição |
|---------|-----------|
| Alpha | Retorno excedente ajustado pelo beta |
| Information Ratio | Alpha / Tracking Error |
| Win Rate | Percentual de períodos positivos |

## 🔬 Metodologia

### Magic Formula Original

A Magic Formula de Joel Greenblatt seleciona ações com base em:
1. **Return on Invested Capital (ROIC)** - Qualidade do negócio
2. **Enterprise Value / EBIT (EV/EBIT)** - Preço atrativo

### Fatores Adicionais

Este backtest estende a fórmula original com:

- **Piotroski F-Score**: 9 critérios de saúde financeira
- **Momentum**: Retorno 12 meses excluindo último mês
- **Beta**: Sensibilidade ao mercado
- **Volatilidade**: Risco histórico
- **Dividend Yield**: Retorno em dividendos

Para detalhes completos, consulte [PROJECT_DESCRIPTION.md](PROJECT_DESCRIPTION.md).

## ⚠️ Avisos Importantes

- **Não é recomendação de investimento**: Este é um projeto educacional
- **Dados históricos**: Performance passada não garante resultados futuros
- **Limitações de dados**: Alguns indicadores são aproximações devido a limitações da API
- **Custos reais podem variar**: Os custos simulados são estimativas

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Faça fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

## 📚 Referências

- Greenblatt, J. (2006). *The Little Book That Beats the Market*
- Piotroski, J. D. (2000). *Value Investing: The Use of Historical Financial Statement Information*
- Jegadeesh, N., & Titman, S. (1993). *Returns to Buying Winners and Selling Losers*

## 📧 Contato

Igor Santos - [@igorsantos109](https://github.com/igorsantos109)

---

⭐ Se este projeto foi útil, considere dar uma estrela!