# 🔐 LGPD Compliance Analytics Dashboard

Dashboard interativo de portfólio para visualizar indicadores demonstrativos relacionados à privacidade, proteção de dados e governança.

Desenvolvido com Python, Pandas e Streamlit, o projeto organiza dados de demonstração sobre titulares, sistemas, incidentes e solicitações e os apresenta em indicadores, gráficos e tabelas.

> **Importante:** os dados deste projeto são fictícios e usados apenas para fins de estudo e portfólio. O dashboard não certifica nem garante conformidade legal com a LGPD.

![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-orange)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red)
![LGPD](https://img.shields.io/badge/LGPD-Privacidade-green)

---

## 📸 Prévia do dashboard

Adicione uma captura de tela do painel à pasta `assets` e salve o arquivo como `dashboard.png`.

![Prévia do dashboard](assets/dashboard.png)

---

## 📌 Visão geral

Este projeto demonstra como conceitos de Business Intelligence e análise de dados podem ser aplicados ao acompanhamento de informações relacionadas à privacidade e à proteção de dados.

O dashboard apresenta dados simulados sobre:

- Titulares de dados
- Bases legais
- Sistemas corporativos
- Incidentes de segurança
- Solicitações de titulares
- Indicadores demonstrativos de conformidade

---

## 🏢 Caso de negócio

Organizações precisam organizar informações sobre os dados pessoais que tratam, acompanhar solicitações de titulares e monitorar sistemas e incidentes.

Neste projeto de portfólio, dados simulados são apresentados em um dashboard para demonstrar como indicadores podem apoiar o acompanhamento desses processos.

A solução explora conceitos de:

- Governança de dados
- Business Intelligence
- Análise de dados
- Privacidade
- Segurança da informação
- Gestão de riscos

---

## 🏗️ Arquitetura da solução

```text
Arquivos CSV
     ↓
Tratamento e análise com Pandas
     ↓
Cálculo dos indicadores
     ↓
Visualizações no dashboard
     ↓
Análise das informações
```

---

## 🎯 Objetivos do projeto

- Construir um dashboard interativo com dados de demonstração.
- Acompanhar indicadores relacionados a sistemas, incidentes e solicitações.
- Organizar informações por setor, base legal, criticidade e status.
- Praticar análise e visualização de dados com Python.
- Demonstrar conceitos de BI, governança e proteção de dados.

---

## 🚀 Funcionalidades

### Dashboard executivo

- Exibição de indicadores em destaque.
- Visão consolidada dos dados de demonstração.
- Gráficos e tabelas para facilitar a análise.

### Dados de titulares

- Visualização da quantidade de registros de demonstração.
- Análise por setor.
- Análise por base legal.
- Organização por tipo de dado.

### Incidentes

- Visualização dos incidentes registrados nos dados de demonstração.
- Análise por criticidade.
- Acompanhamento por status.

### Sistemas

- Visualização dos sistemas monitorados.
- Separação conforme o status de conformidade informado nos dados.
- Cálculo demonstrativo do percentual de sistemas conformes.

### Solicitações de titulares

- Visualização das solicitações registradas.
- Acompanhamento por status.
- Identificação de solicitações pendentes e concluídas.

---

## 📊 Indicadores disponíveis

### 🔒 Sistemas

- Sistemas monitorados
- Sistemas conformes
- Sistemas não conformes
- Percentual de sistemas conformes

### 👤 Titulares

- Quantidade de registros de titulares
- Distribuição por setor
- Distribuição por base legal
- Distribuição por tipo de dado

### 🚨 Incidentes

- Total de incidentes registrados
- Incidentes por criticidade
- Incidentes por status

### 📄 Solicitações

- Total de solicitações registradas
- Solicitações pendentes
- Solicitações concluídas
- Distribuição por status

---

## 📌 KPIs demonstrativos

| KPI | Descrição |
|---|---|
| Compliance Score | Percentual demonstrativo calculado a partir do status dos sistemas |
| Sistemas conformes | Quantidade de sistemas marcados como conformes nos dados |
| Sistemas não conformes | Quantidade de sistemas marcados como não conformes nos dados |
| Incidentes críticos | Quantidade de incidentes classificados como críticos nos dados |
| Solicitações pendentes | Quantidade de solicitações com status pendente |
| Solicitações concluídas | Quantidade de solicitações com status concluído |

### Cálculo do Compliance Score

O score informado na demonstração é de **60%**. A fórmula abaixo deve corresponder à regra implementada no código:

```text
Compliance Score = (sistemas conformes ÷ sistemas monitorados) × 100
```

Esse indicador representa somente os dados fictícios carregados no projeto. Não é uma avaliação jurídica nem uma certificação de conformidade com a LGPD.

---

## 📈 Dados demonstrativos

Os valores abaixo são os que constam na versão documentada do projeto:

| Indicador | Valor demonstrativo |
|---|---:|
| Titulares cadastrados | 6 |
| Incidentes registrados | 5 |
| Sistemas monitorados | 5 |
| Solicitações registradas | 4 |
| Compliance Score | 60% |

Esses números demonstram o funcionamento do dashboard e não representam dados ou resultados de uma organização real.

O painel também apresenta filtros, gráficos e tabelas para explorar os dados por diferentes categorias.

---

## 🔒 Conceitos de privacidade e governança abordados

- Governança de dados
- Transparência
- Prestação de contas
- Gestão de riscos
- Segurança da informação
- Direitos dos titulares
- Monitoramento demonstrativo de incidentes

A presença desses conceitos no dashboard não significa que uma organização esteja em conformidade com a LGPD. A conformidade depende de processos, controles e avaliações adequados ao contexto de cada organização.

---

## 🛠️ Tecnologias utilizadas

### Linguagem

- Python

### Aplicação

- Streamlit

### Análise de dados

- Pandas

### Dados e consultas

- Arquivos CSV
- SQL, por meio do arquivo de consultas incluído no projeto

### Versionamento

- Git
- GitHub

---

## ⚙️ Instalação

### Clonar o repositório

```bash
git clone https://github.com/Maristelacosta-jpg/LGPD-Compliance-Analytics.git
cd LGPD-Compliance-Analytics
```

### Criar um ambiente virtual

#### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

#### Linux ou macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

### Instalar as dependências

```bash
pip install -r requirements.txt
```

---

## ▶️ Executar a aplicação

Se o arquivo principal estiver em `app/dashboard.py`, execute:

```bash
streamlit run app/dashboard.py
```

A aplicação ficará disponível localmente em:

```text
http://localhost:8501
```

---

## 📂 Estrutura do projeto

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
├── assets/
│   └── dashboard.png
├── requirements.txt
└── README.md
```

A pasta `assets` e a imagem `dashboard.png` devem ser adicionadas ao repositório para que a captura apareça nesta página.

---

## 📋 Dados utilizados

Os arquivos CSV são usados para demonstrar a organização e a visualização dos dados.

### Titulares

Campos de demonstração:

- Nome ou identificador fictício
- Tipo de dado
- Base legal
- Setor

### Incidentes

- Data
- Tipo de incidente
- Criticidade
- Status

### Sistemas

- Nome do sistema
- Status de conformidade

### Solicitações

- Data
- Tipo de solicitação
- Status

> Use somente dados fictícios. Não publique informações pessoais reais no repositório.

---

## 💡 Exemplos de análise

### Governança

- Comparar a distribuição dos registros por setor.
- Observar as bases legais informadas nos dados.
- Identificar sistemas marcados com status diferente de conforme.

### Segurança da informação

- Analisar incidentes por criticidade.
- Acompanhar o status dos incidentes registrados.
- Observar a distribuição dos tipos de incidente.

### Solicitações

- Comparar solicitações pendentes e concluídas.
- Visualizar solicitações por tipo e status.

As observações dependem dos dados utilizados e devem ser interpretadas como demonstrações do dashboard.

---

## 🚀 Próximas melhorias

- Adicionar exportação de dados e relatórios.
- Documentar os cálculos dos indicadores.
- Ampliar os filtros disponíveis.
- Melhorar a validação dos arquivos de entrada.
- Incluir testes para as regras de cálculo.
- Publicar uma demonstração online.
- Avaliar o uso de banco de dados em uma evolução futura.
- Adicionar novas visualizações e indicadores.

---

## 🎯 Competências demonstradas

Este projeto demonstra prática em:

- Business Intelligence
- Análise de dados
- Python
- Pandas
- Streamlit
- Visualização de dados
- Indicadores e KPIs
- Organização de dados
- Governança de dados
- Git e GitHub

---

## 👩‍💻 Autora

**Maristela Aparecida Costa**

Bacharel em Sistemas de Informação. Pós-graduanda em Business Intelligence, Big Data e Analytics e em Cibersegurança e Proteção de Dados.

- GitHub: [Maristelacosta-jpg](https://github.com/Maristelacosta-jpg)
- LinkedIn: [Maristela Costa](https://linkedin.com/in/maristela-costa-49b348216)

---

## 🏷️ Tags

LGPD · Privacidade · Governança de Dados · Business Intelligence · Data Analytics · Python · Pandas · Streamlit · SQL · Segurança da Informação · Gestão de Riscos · Dashboard

---

## 📄 Licença e finalidade

Projeto desenvolvido para fins de estudo, demonstração de portfólio e aplicação prática de conceitos relacionados a:

- LGPD
- Governança de dados
- Business Intelligence
- Análise e visualização de dados
- Segurança da informação

Os dados são fictícios. Este projeto não substitui análise jurídica, auditoria ou avaliação profissional de conformidade.
