# fgv-ibre-data-science-challenge
Busca semântica e classificação de notícias usando NLP e Machine Learning

## 1. Visão Geral e arquitetura
- **Linguagem**: Python 3.11 (gerenciado via _uv_)
- **Bibliotecas usadas**: pandas

# Diário de decisões técnicas
## D001 - Gerenciamento de dependẽncias com uv
- Contexto: O projeto precisa ser facilmente reproduzível
- Decisão: utilizar uv para gerenciar o ambiente e as dependências
- Justificativa: é rápido, fácil e familiar. Permite registrar as versões com uv.lock e sincronizar o ambeinte de forma padronizada

## D002 - Preservação dos dados brutos
