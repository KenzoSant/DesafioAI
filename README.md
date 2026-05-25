# 🔄 Santander Dev Week 2023 — Pipeline ETL com Python e IA

> Projeto prático do bootcamp na [Digital Innovation One (DIO)](https://www.dio.me/).  
> Implementa um pipeline ETL completo em Python, usando IA generativa (Claude) para criar mensagens financeiras personalizadas para clientes bancários fictícios.

---

## 💡 Sobre o Projeto

O desafio propõe construir um fluxo **ETL (Extract, Transform, Load)** simulando o sistema de notificações personalizadas do Santander. Como a API pública original ficou indisponível, foi utilizada a **Alternativa 1**: lista de usuários criada diretamente no código Python, com foco no aprendizado do pipeline de dados.

A IA generativa entra na etapa de **Transformação**, gerando uma dica financeira personalizada para cada cliente com base em seu perfil (saldo, limite de conta e limite de cartão).

---

## 🏗️ Arquitetura do Pipeline

```
┌─────────────────────┐     ┌──────────────────────────┐     ┌───────────────────────┐
│      EXTRAÇÃO       │────▶│      TRANSFORMAÇÃO        │────▶│     CARREGAMENTO      │
│                     │     │                          │     │                       │
│  Lista de usuários  │     │  Claude API gera dica    │     │  Salva resultado em   │
│  fictícios criada   │     │  financeira para cada    │     │  .CSV + exibe com     │
│  direto no Python   │     │  cliente via prompt      │     │  pandas DataFrame     │
└─────────────────────┘     └──────────────────────────┘     └───────────────────────┘
```

---

## 👤 Usuários de Exemplo

| # | Nome | Saldo | Limite Conta | Limite Cartão |
|---|------|-------|--------------|---------------|
| 1 | Ana Souza | R$ 1.500,00 | R$ 3.000,00 | R$ 2.000,00 |
| 2 | Bruno Lima | R$ 320,50 | R$ 1.000,00 | R$ 500,00 |
| 3 | Carla Mendes | R$ 8.750,00 | R$ 10.000,00 | R$ 7.000,00 |
| 4 | Diego Ferreira | R$ 50,00 | R$ 500,00 | R$ 300,00 |
| 5 | Elisa Costa | R$ 3.200,00 | R$ 5.000,00 | R$ 4.000,00 |

---

## 📂 Estrutura do Repositório

```
📁 santander-dev-week-etl/
│
├── 📓 ETL_AI.ipynb       # Notebook principal com o pipeline ETL
├── 📄 santander_etl_resultado.csv          # Saída gerada após execução (Load)
└── 📄 README.md                            # Este arquivo
```

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Uso no Projeto |
|------------|---------------|
| **Python 3.10+** | Linguagem principal |
| **Anthropic SDK** | Chamada à API do Claude (IA generativa) |
| **pandas** | Leitura e exibição do CSV final |
| **csv (stdlib)** | Escrita do arquivo de saída |
| **Jupyter Notebook** | Ambiente de execução interativo |

---

## 🚀 Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/KenzoSant/DesafioAI.git
cd DesafioAI
```

### 2. Instale a dependência

```bash
pip install anthropic
```

### 3. Configure sua API Key

No notebook, substitua a linha:

```python
ANTHROPIC_API_KEY = 'SUA_CHAVE_AQUI'
```

Pela sua chave gerada em [console.anthropic.com](https://console.anthropic.com).

### 4. Execute o notebook

Abra o arquivo `SantanderDevWeek2023_ETL.ipynb` no **Jupyter Notebook**, **JupyterLab** ou **Google Colab** e execute célula por célula (`Shift + Enter`).

> ☁️ **Executar no Google Colab** (sem instalar nada localmente):  
> Faça upload do `.ipynb` em [colab.research.google.com](https://colab.research.google.com) e rode diretamente no navegador.

---

## 📤 Saída Gerada

Ao final da execução, o arquivo `santander_etl_resultado.csv` é criado com as colunas:

```
id | nome | agencia | conta | saldo | limite_conta | limite_cartao | mensagem_ia
```

Exemplo de mensagem gerada pela IA para **Diego Ferreira** (saldo baixo):

> *"Diego, com R$ 50 em conta, o momento é de cautela. Evite parcelar compras no cartão e priorize quitar qualquer dívida antes de novos gastos. Pequenas reservas mensais, mesmo de R$ 20, já criam um colchão financeiro essencial."*

---

## 📌 Etapas do Pipeline

### ① Extração
Lista de 5 clientes fictícios criada diretamente no Python com atributos de conta e cartão — sem dependência de API externa.

### ② Transformação
Para cada usuário, a função `generate_ai_news()` monta um prompt personalizado com o perfil financeiro e chama o modelo `claude-sonnet-4-20250514` via SDK oficial. A resposta (máx. 100 palavras) é armazenada no campo `news` do usuário.

### ③ Carregamento
Todos os dados enriquecidos com as mensagens da IA são gravados em `santander_etl_resultado.csv` via biblioteca `csv` nativa do Python e exibidos em um DataFrame pandas.

---

## ⚠️ Por que a Alternativa 1?

Como o próprio instrutor Venilton menciona nas aulas, a API pública da Santander Dev Week pode ficar indisponível. Na vida real, Cientistas de Dados frequentemente precisam contornar falhas em fontes de dados — e este projeto demonstra exatamente isso: **o foco é o fluxo ETL, não a ferramenta específica**.

---

## 👤 Autor

Projeto desenvolvido durante o bootcamp na [Digital Innovation One](https://www.dio.me/).

---

## 📜 Licença

Projeto educacional. Todos os usuários, saldos e mensagens são **fictícios**, criados exclusivamente para fins de aprendizado.
