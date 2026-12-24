# LGPD Compliance Analytics Dashboard

Dashboard interativo de portfólio para visualizar indicadores simulados de privacidade, proteção de dados e governança.

O projeto foi desenvolvido com Python, Pandas e Streamlit. Ele organiza dados de demonstração sobre sistemas, incidentes e solicitações de titulares e os apresenta em indicadores e gráficos.

> **Importante:** os dados são fictícios e usados somente para demonstração. O dashboard não certifica nem garante conformidade legal com a LGPD.

## Prévia

![Prévia do dashboard](assets/dashboard.png)

## Objetivo

Demonstrar como conceitos de Business Intelligence e análise de dados podem ajudar a acompanhar indicadores relacionados à privacidade e à proteção de dados.

O painel permite explorar informações simuladas sobre:

- Sistemas corporativos e seu status de conformidade
- Incidentes de segurança e níveis de criticidade
- Solicitações de titulares e status de atendimento
- Distribuição dos dados por setor e base legal

## Indicadores apresentados

- Percentual de sistemas marcados como conformes
- Quantidade de sistemas conformes e não conformes
- Incidentes por criticidade e status
- Solicitações pendentes e concluídas
- Quantidade de titulares por setor e base legal

### Cálculo do Compliance Score

Na demonstração, o score representa a porcentagem de sistemas marcados como conformes:

**Compliance Score = (sistemas conformes ÷ sistemas monitorados) × 100**

O valor depende dos dados carregados no projeto. É um indicador demonstrativo, não uma avaliação jurídica ou certificação de conformidade.

## Tecnologias

- Python
- Pandas
- Streamlit
- SQL
- Git e GitHub

## Estrutura do projeto

```text
LGPD-Compliance-Analytics/
├── app/
│   ├── app.py
│   ├── dashboard.py
│   └── dashboard_backup.py
├── data/
│   ├── titulares.csv
│   ├── incidentes.csv
│   ├── sistemas.csv
│   └── solicitacoes.csv
├── sql/
│   └── consultas_lgpd.sql
├── requirements.txt
└── README.md
