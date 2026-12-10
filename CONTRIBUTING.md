# Contribuindo com o Workshop Jornada Cidadã

Este repositório segue o padrão da organização ConectaGyn (referência: `prototipo-campus`).

## Ambiente

Python 3.11.

```bash
python -m venv .venv
pip install -r requirements.txt
dvc repro
uvicorn src.app:app --reload
```

## Commits e PRs

- Mensagem no formato `tipo: resumo em minúsculas`, curta e no imperativo: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`, `perf`. Ex.: `fix: corrige colisão no labirinto`.
- A `main` é protegida: toda mudança entra por pull request, com o CI passando.
- Um assunto por PR, com descrição de como testar.

## Estilo

- `.editorconfig`: UTF-8, LF, 2 espaços (4 em Python e Kotlin).
- Textos para o usuário em português.

## Segurança

- Nunca commite `.env`, chaves de API ou credenciais. Use `.env.example` para documentar variáveis.
- Dados grandes (datasets brutos, dumps) não vão para o git.
