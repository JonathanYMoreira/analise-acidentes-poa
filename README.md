# 🚦 Análise de Acidentes de Trânsito — Porto Alegre

> Projeto de análise exploratória de dados sobre acidentes de trânsito registrados
> em Porto Alegre, com foco em padrões temporais, geográficos e de gravidade.

---

## 📌 Sobre o Projeto

Este projeto utiliza dados públicos do catálogo de acidentes de trânsito de Porto Alegre
para responder perguntas práticas de segurança viária:

- Quais **dias e horários** concentram mais acidentes?
- A **gravidade** dos acidentes evoluiu ao longo dos anos?
- Quais são os **locais mais perigosos** da cidade?
- Quais **tipos de acidente** são mais frequentes?

---

## 📊 Principais Análises

| Análise | Descrição |
|--------|-----------|
| 📅 Evolução anual | Volume de acidentes por ano |
| 📆 Por dia da semana | Distribuição de ocorrências nos dias da semana |
| 🕐 Heatmap horário × dia | Cruzamento entre hora do dia e dia da semana |
| 🚗 Tipo de acidente | Ranking dos tipos mais frequentes |
| ⚠️ Gravidade ao longo do tempo | Evolução de acidentes com e sem vítimas |
| 📍 Locais mais perigosos | Top 10 ruas/cruzamentos com mais óbitos |
| 🗺️ Mapa interativo | Visualização geográfica com clusters |

---

## 🗂️ Estrutura do Projeto

```
📁 analise-acidentes-poa/
├── analise.ipynb        # Notebook principal com toda a análise
├── cat_acidentes.csv    # Dataset de acidentes (fonte: Dados Abertos POA)
├── requirements.txt     # Dependências do projeto
└── README.md            # Este arquivo
```

---

## ⚙️ Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/analise-acidentes-poa.git
cd analise-acidentes-poa
```

### 2. Crie um ambiente virtual (recomendado)

```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Execute o notebook

```bash
jupyter notebook analise.ipynb
```

---

## 📦 Dependências

```
pandas==2.2.2
numpy==1.26.4
matplotlib==3.9.0
seaborn==0.13.2
folium==0.17.0
jupyter==1.0.0
```

> Também disponível em `requirements.txt`

---

## 🗃️ Fonte dos Dados

- **Dataset:** Catálogo de Acidentes de Trânsito de Porto Alegre
- **Disponível em:** [Dados Abertos POA](https://dadosabertos.poa.br)
- **Formato:** CSV com separador `;` e encoding UTF-8

### Principais colunas utilizadas

| Coluna | Descrição |
|--------|-----------|
| `data` | Data do acidente |
| `hora` | Hora da ocorrência |
| `dia_sem` | Dia da semana |
| `tipo_acid` | Tipo do acidente |
| `feridos` | Número de feridos |
| `fatais` | Número de óbitos |
| `latitude` / `longitude` | Coordenadas geográficas |
| `log1` / `log2` | Logradouros (rua ou cruzamento) |

---

## 🔍 Destaques da Análise

- **Limpeza de encoding corrompido** nos nomes dos dias (`TERÃA-FEIRA` → `TERÇA-FEIRA`)
- **Tratamento de nulos** em hora e coordenadas geográficas
- **Duplo eixo Y** no gráfico de gravidade para comparar escalas distintas
- **Mapa interativo** com MarkerCluster para visualização geográfica
- **Top 10 locais com óbitos** — insight direto para políticas públicas de segurança viária

---

## 👤 Autor

**Jonathan Moreira**
[LinkedIn](https://www.linkedin.com/in/jonathangmoreira/) · [GitHub](https://github.com/JonathanYMoreira)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
