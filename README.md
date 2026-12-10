# Guardrails em Agent Skills

Código e dados para reproduzir o artigo sobre *guardrails* em arquivos `SKILL.md`
do GitSkills (MSR 2027 Mining Challenge): extração das frases de *guardrail*,
modelagem de tópicos com BERTopic e análises das questões de pesquisa.

## Conteúdo

| Caminho | O que é |
|---|---|
| `notebook/guardrails_bertopic.ipynb` | Notebook com todas as etapas, salvo com as saídas da execução de referência |
| `data/agent_skills_sample.zip` | Amostra do GitSkills usada (SQLite, 13.000 conteúdos distintos) |
| `data/intermediario/lda_bertopic/` | Saídas do notebook e artefatos da execução de referência |
| `requirements.txt` | Dependências (Python 3.11) |

## Como reproduzir (computador)

```bash
python -m venv venv                  # Python 3.11
venv\Scripts\activate                # Linux/Mac: source venv/bin/activate
pip install -r requirements.txt
python -c "import zipfile; zipfile.ZipFile('data/agent_skills_sample.zip').extractall('data')"
jupyter notebook notebook/guardrails_bertopic.ipynb
```

Execute todas as células (*Run all*). O notebook grava as saídas em
`data/intermediario/lda_bertopic/`.

## Como reproduzir (Google Colab)

1. No Google Drive, crie a pasta `Trabalho de KDD/data/` e copie para ela o
   `agent_skills_sample.zip`.
2. Abra o notebook no Colab e execute todas as células. A primeira célula
   instala as bibliotecas, monta o Drive e grava as saídas em
   `Trabalho de KDD/saidas/lda_bertopic/`.

## O que esperar

- **Impressão digital do corpus** (seção 1.6): `2cd6d53102ff5a46`. Ela é um
  *hash* SHA-256 das frases extraídas; se for outra, a extração não reproduziu o
  mesmo corpus.
- **Funil:** 29.786 ocorrências → 13.000 conteúdos → 11.363 *skills* em inglês →
  7.711 com *guardrail* → 83.353 frases → 75.272 frases únicas.
- **BERTopic:** as sementes estão fixas (UMAP com `random_state=42`;
  `langdetect` com `seed=0`), mas os *embeddings* e o UMAP variam ligeiramente
  entre ambientes. Para obter exatamente os números do artigo (226 tópicos,
  50,92% de ruído), coloque na pasta de saídas os artefatos da execução de
  referência:
  - `modelo_bertopic_fit/`
  - `guardrails_com_topicos_bertopic.parquet`
  - `bertopic_topicos.csv`

  Com eles, o notebook carrega o modelo salvo em vez de treinar
  (`TREINAR = False`). Sem eles, o BERTopic é treinado de novo: os temas
  principais e a proporção de ruído se mantêm, mas os números exatos mudam.

Na primeira execução, o modelo `all-MiniLM-L6-v2` é baixado da internet e os
*embeddings* são calculados (cerca de 10–20 min sem GPU).
