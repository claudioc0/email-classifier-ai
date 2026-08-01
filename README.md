# ClearBox

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![Transformers](https://img.shields.io/badge/Hugging_Face-Transformers-FFD21E?logo=huggingface&logoColor=black)

Classificação automática de e-mails como **Produtivo** ou **Improdutivo**, com geração de
resposta sugerida. Backend Flask + frontend em JS puro (upload de `.txt`/`.pdf`, extração
de PDF no navegador com PDF.js, histórico local e modo escuro).

## Como funciona

Classificação em duas camadas:

1. **Zero-shot classification** com [`facebook/bart-large-mnli`](https://huggingface.co/facebook/bart-large-mnli)
   (Hugging Face Transformers) — não é um modelo fine-tuned para este domínio, apenas
   aplicado via zero-shot sobre as categorias "Produtivo"/"Improdutivo".
2. **Rede de segurança baseada em regras** (palavras-chave em PT/EN) que ajusta o resultado
   em casos onde a confiança do modelo é baixa.

A resposta automática sugerida é escolhida por template, de acordo com a categoria e
palavras-chave identificadas no conteúdo — não é gerada por um LLM.

## Stack

- **Backend:** Python 3.9+, Flask, Hugging Face Transformers, PyTorch, NLTK
- **Frontend:** HTML/CSS/JS vanilla, Tailwind (via CDN), PDF.js

## Rodando localmente

```bash
git clone https://github.com/claudioc0/ClearBox.git
cd ClearBox
python -m venv venv
venv\Scripts\activate          # Windows
pip install -r requirements.txt
python backend/app.py
```

O Flask serve a API e o frontend estático juntos — acesse [http://localhost:8000](http://localhost:8000).
A porta pode ser trocada com a variável de ambiente `PORT`.

> O download do modelo (~1.6 GB) acontece na primeira execução e é cacheado localmente.

## API

### `POST /classify`

```json
{
  "content": "Texto do e-mail para classificar",
  "source": "text"
}
```

```json
{
  "category": "Produtivo",
  "confidence": 0.85,
  "suggestedResponse": "Resposta sugerida...",
  "reasoning": "Explicação da classificação...",
  "processingTime": 0.15
}
```

### `GET /health`
Status do serviço.

## Melhorias futuras

- Testes automatizados (unitários e integração) — ainda não existem
- Pipeline CI/CD
- Fine-tuning do modelo para o domínio de e-mails corporativos
- Integração com APIs de e-mail (Gmail, Outlook)
