<p align="center">
  <img src="assets/banner.svg" alt="whitehat-passive-auditor banner" width="100%">
</p>

# whitehat-passive-auditor

MVP defensivo, passivo (somente leitura) e isolado em sandbox local para auditoria de segurança contra o OWASP Top 10, com guardrails rígidos de escopo e triagem humana obrigatória (**Human-in-the-Loop**).

## Princípios
- **Somente Leitura (Read-Only):** analisa artefatos estáticos locais (OpenAPI, snapshots HTTP, arquivos JS) e bloqueia métodos mutáveis (`POST`, `PUT`, `DELETE`, `PATCH`).
- **Allowlist Estrita:** bloqueia qualquer host fora de `localhost`, `127.0.0.1` ou `::1` e registra tentativas em `scope_violations.jsonl`.
- **Rate Limiting:** teto padrão de `5 req/s`.
- **Human-in-the-Loop:** todos os achados nascem como `PENDING_HUMAN_REVIEW` e nunca são submetidos automaticamente.

## Início Rápido

```bash
python -m pip install -e ".[dev]"
pytest
```

## Ambiente Controlado (Docker)

```bash
docker compose -f docker/docker-compose.yml up -d
```

Consulte [BLUEPRINT_WHITEHAT_SKILL.md](BLUEPRINT_WHITEHAT_SKILL.md) para a arquitetura completa e [SECURITY.md](SECURITY.md) para a política de uso ético.
