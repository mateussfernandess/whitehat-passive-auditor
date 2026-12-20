# Blueprint Completo: `whitehat-passive-auditor`

> **Arquitetura de referência para um repositório público open-source de auditoria de segurança passiva (White Hat), com guardrails rígidos de escopo, isolamento em Docker, triagem humana obrigatória (Human-in-the-Loop), branding em SVG, código Python tipado, testes automatizados e pipeline CI/CD.**

## 1. Princípios de Segurança e Escopo Ético

O projeto `whitehat-passive-auditor` foi desenhado sob o princípio de **auditoria defensiva passiva (Read-Only)**. Ele não executa exploração ativa, não gera payloads de ataque, não realiza fuzzing agressivo e **nunca** submete relatórios automaticamente a plataformas de Bug Bounty.

| Pilares do MVP | Regra Imutável | 
| ----- | ----- | 
| **Escopo Local (Allowlist)** | Bloqueio por padrão (default-deny). Apenas hosts locais explícitos (`127.0.0.1`, `localhost`, `::1` ou serviço Docker interno configurado) são aceitos. | 
| **Modo Somente Leitura** | Inspeciona exclusivamente artefatos estáticos locais (código-fonte, bundles JS, OpenAPI/Swagger, capturas HTTP/HAR) ou requisições passivas `GET`/`HEAD` com rate limit rígido. | 
| **Rate Limiting** | Teto configurável (padrão: `5 req/s`) para evitar qualquer comportamento anômalo ou sobrecarga mesmo em laboratório local. | 
| **Human-in-the-Loop** | Todo achado nasce com status `PENDING_HUMAN_REVIEW`. A confirmação de impacto, reprodução manual e eventual envio em programas autorizados dependem 100% do pesquisador humano. | 
| **Zero AI Slop** | Relatórios exigem evidência estruturada, categoria OWASP, nível de confiança (0–100%) e recomendação de correção objetiva. | 

## 2. Branding em SVG

Salve os dois ativos vetoriais abaixo na pasta `assets/` do repositório e referencie-os no `README.md`.

### `assets/banner.svg`

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 320" width="1200" height="320" role="img" aria-label="whitehat-passive-auditor banner">
  <defs>
    <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0B1220" />
      <stop offset="55%" stop-color="#111C33" />
      <stop offset="100%" stop-color="#0D2538" />
    </linearGradient>
    <linearGradient id="accent" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#22D3EE" />
      <stop offset="100%" stop-color="#34D399" />
    </linearGradient>
    <pattern id="grid" width="32" height="32" patternUnits="userSpaceOnUse">
      <path d="M 32 0 L 0 0 0 32" fill="none" stroke="#1E293B" stroke-width="1" />
    </pattern>
  </defs>

  <rect width="1200" height="320" rx="16" fill="url(#bg)" />
  <rect width="1200" height="320" rx="16" fill="url(#grid)" opacity="0.45" />

  
  <g transform="translate(88, 76)">
    <path d="M74 0 L148 28 V84 C148 130 116 164 74 176 C32 164 0 130 0 84 V28 Z" fill="#0F172A" stroke="url(#accent)" stroke-width="4" />
    <path d="M74 20 L128 40 V82 C128 117 104 143 74 153 C44 143 20 117 20 82 V40 Z" fill="#16233B" />
    <circle cx="70" cy="82" r="24" fill="none" stroke="#22D3EE" stroke-width="4" />
    <line x1="87" y1="99" x2="106" y2="118" stroke="#34D399" stroke-width="5" stroke-linecap="round" />
    <path d="M60 82 L67 89 L81 74" fill="none" stroke="#34D399" stroke-width="4" stroke-linecap="round" stroke-linejoin="round" />
  </g>

  
  <text x="280" y="132" fill="#F8FAFC" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" font-size="44" font-weight="700" letter-spacing="-0.5">
    whitehat-passive-auditor
  </text>
  <text x="280" y="176" fill="#94A3B8" font-family="system-ui, -apple-system, Segoe UI, Roboto, sans-serif" font-size="22">
    Auditoria de Segurança Passiva • Guardrails de Escopo • Human-in-the-Loop
  </text>

  
  <g transform="translate(280, 210)" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="14" font-weight="600">
    <rect x="0" y="0" width="142" height="32" rx="16" fill="#0F2937" stroke="#22D3EE" stroke-width="1.5" />
    <text x="71" y="21" text-anchor="middle" fill="#22D3EE">READ-ONLY MVP</text>

    <rect x="156" y="0" width="166" height="32" rx="16" fill="#0F2922" stroke="#34D399" stroke-width="1.5" />
    <text x="239" y="21" text-anchor="middle" fill="#34D399">LOCALHOST SANDBOX</text>

    <rect x="336" y="0" width="152" height="32" rx="16" fill="#1E293B" stroke="#94A3B8" stroke-width="1.5" />
    <text x="412" y="21" text-anchor="middle" fill="#E2E8F0">OWASP TOP 10</text>
  </g>
</svg>
```

### `assets/logo.svg`

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 128 128" width="128" height="128" role="img" aria-label="whitehat-passive-auditor icon">
  <defs>
    <linearGradient id="iconGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#22D3EE" />
      <stop offset="100%" stop-color="#34D399" />
    </linearGradient>
  </defs>
  <rect width="128" height="128" rx="28" fill="#0B1220" />
  <path d="M64 16 L104 32 V64 C104 89 87 107 64 114 C41 107 24 89 24 64 V32 Z" fill="#111C33" stroke="url(#iconGrad)" stroke-width="4" />
  <path d="M48 64 L59 75 L82 52" fill="none" stroke="url(#iconGrad)" stroke-width="6" stroke-linecap="round" stroke-linejoin="round" />
</svg>
```

## 3. Estrutura do Repositório Público

```
whitehat-passive-auditor/
├── .github/
│   └── workflows/
│       └── ci.yml
├── assets/
│   ├── banner.svg
│   └── logo.svg
├── docker/
│   └── docker-compose.yml
├── skills/
│   └── whitehat-passive-auditor/
│       └── SKILL.md
├── src/
│   └── whitehat_auditor/
│       ├── __init__.py
│       ├── models.py
│       ├── guardrails.py
│       ├── ingestor.py
│       ├── analyzer.py
│       ├── triage.py
│       └── cli.py
├── tests/
│   ├── test_guardrails.py
│   └── test_ingestor_and_triage.py
├── pyproject.toml
├── README.md
├── SECURITY.md
└── LICENSE

```

## 4. Definição da Skill (`skills/whitehat-passive-auditor/SKILL.md`)

```
---
name: whitehat-passive-auditor
description: Executa auditoria passiva de segurança (somente leitura) sobre artefatos locais (código-fonte, OpenAPI, bundles JS e capturas HTTP) em ambiente controlado com guardrails de escopo e triagem humana obrigatória.
---

# White Hat Passive Auditor Skill

## Objetivo
Analisar artefatos de aplicações em laboratório isolado (`localhost` / Docker sem internet) contra o checklist OWASP Top 10, gerando relatórios estruturados com recomendação de remediação para revisão humana.

## Regras Invioláveis
1. **Somente Leitura (Read-Only):** Nunca enviar requisições destrutivas (`POST`, `PUT`, `DELETE`, `PATCH`) nem payloads de exploração.
2. **Allowlist Estrita:** Bloquear qualquer host fora da lista local autorizada (`127.0.0.1`, `localhost`, `::1`).
3. **Sem Envio Automático:** Todos os achados devem ser gravados na fila de triagem com status `PENDING_HUMAN_REVIEW`.
4. **Foco em Correção:** Todo achado precisa incluir causa-raiz, evidência observada no artefato e recomendação prática de mitigação.

## Fluxo de Execução
1. Validar escopo e limites de taxa via `ScopeGuardrail`.
2. Pré-processar artefatos locais (OpenAPI, snapshots HTTP, arquivos JS) com `ArtifactIngestor`.
3. Auditar o contexto condensado com `PassiveAnalyzer` gerando objetos `Finding` validados por Pydantic.
4. Salvar na fila de triagem (`TriageQueue`) e calcular métricas de Precisão, Cobertura e Custo por achado válido após revisão humana.

```

## 5. Ambiente Controlado (Sandbox Docker)

### `docker/docker-compose.yml`

Configura o alvo educacional **OWASP Juice Shop** em rede Docker interna isolada (`internal: true`), impedindo saída para a internet e garantindo reset rápido (`docker compose down -v && docker compose up -d`).

```
services:
  juice-shop:
    image: bkimminich/juice-shop:latest
    container_name: whitehat-lab-juice-shop
    ports:
      - "127.0.0.1:3000:3000"
    networks:
      - isolated_lab
    restart: unless-stopped
    read_only: false
    security_opt:
      - no-new-privileges:true

  auditor:
    image: python:3.12-slim
    container_name: whitehat-passive-auditor
    working_dir: /app
    volumes:
      - ../:/app:ro
      - ../triage_output:/output:rw
    environment:
      - AUDITOR_ALLOWED_HOSTS=localhost,127.0.0.1,juice-shop
      - AUDITOR_MAX_RPS=5
      - AUDITOR_MODE=READ_ONLY
    networks:
      - isolated_lab
    depends_on:
      - juice-shop
    command: ["sleep", "infinity"]

networks:
  isolated_lab:
    driver: bridge
    internal: true

```

## 6. Código-Fonte Completo (`src/whitehat_auditor/`)

### `pyproject.toml`

```
[build-system]
requires = ["setuptools>=69.0"]
build-backend = "setuptools.build_meta"

[project]
name = "whitehat-passive-auditor"
version = "0.1.0"
description = "MVP defensivo e passivo para auditoria de segurança em sandbox local com guardrails rígidos e triagem humana."
readme = "README.md"
requires-python = ">=3.11"
license = { text = "MIT" }
dependencies = [
    "pydantic>=2.7,<3.0",
    "pyyaml>=6.0,<7.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.2",
    "pytest-cov>=5.0",
    "ruff>=0.6",
    "mypy>=1.11",
    "bandit>=1.7",
    "types-PyYAML>=6.0",
]

[project.scripts]
whitehat-auditor = "whitehat_auditor.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.ruff]
line-length = 100
target-version = "py311"

[tool.mypy]
python_version = "3.11"
strict = true

```

### `src/whitehat_auditor/__init__.py`

```
"""whitehat-passive-auditor: auditoria passiva defensiva com guardrails e triagem humana."""

__all__ = ["__version__"]
__version__ = "0.1.0"

```

### `src/whitehat_auditor/models.py`

```
from __future__ import annotations

from datetime import datetime, timezone
from enum import Enum
from typing import Literal
from pydantic import BaseModel, Field


class Severity(str, Enum):
    INFO = "INFO"
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"
    CRITICAL = "CRITICAL"


class TriageStatus(str, Enum):
    PENDING_HUMAN_REVIEW = "PENDING_HUMAN_REVIEW"
    TRUE_POSITIVE = "TRUE_POSITIVE"
    FALSE_POSITIVE = "FALSE_POSITIVE"
    DUPLICATE = "DUPLICATE"


class Finding(BaseModel):
    finding_id: str = Field(..., min_length=4, max_length=64)
    title: str = Field(..., min_length=5, max_length=160)
    owasp_category: str = Field(
        ...,
        description="Categoria OWASP Top 10 (ex.: A01:2021 Broken Access Control, A05:2021 Security Misconfiguration).",
    )
    artifact_path: str = Field(..., description="Caminho do artefato local ou endpoint observado.")
    evidence: str = Field(..., description="Trecho ou cabeçalho observado de forma passiva.")
    mechanism: str = Field(..., description="Explicação teórica defensiva da fraqueza.")
    confidence: int = Field(..., ge=0, le=100)
    severity: Severity
    remediation: str = Field(..., description="Recomendação concreta de correção.")
    status: TriageStatus = Field(default=TriageStatus.PENDING_HUMAN_REVIEW)
    reviewer_notes: str = Field(default="")


class AuditReport(BaseModel):
    target: str
    mode: Literal["READ_ONLY"] = "READ_ONLY"
    generated_at: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
    estimated_token_cost_usd: float = Field(default=0.0, ge=0.0)
    findings: list[Finding] = Field(default_factory=list)


class TriageMetrics(BaseModel):
    total_reviewed: int
    true_positives: int
    false_positives: int
    duplicates: int
    precision: float = Field(..., ge=0.0, le=1.0)
    recall: float | None = Field(default=None, ge=0.0, le=1.0)
    cost_per_valid_finding_usd: float | None = Field(default=None, ge=0.0)

```

### `src/whitehat_auditor/guardrails.py`

```
from __future__ import annotations

import json
import time
from dataclasses import dataclass, field
from datetime import datetime, timezone
from pathlib import Path
from urllib.parse import urlparse


class ScopeViolationError(PermissionError):
    """Disparada quando uma URL ou método HTTP viola a política de escopo."""


class RateLimitExceededError(RuntimeError):
    """Disparada quando o limite máximo de requisições por segundo é atingido."""


@dataclass
class ScopeGuardrail:
    """Camada 1: Allowlist estrita, modo Read-Only, Rate Limiting e log de auditoria."""

    allowed_hosts: set[str] = field(default_factory=lambda: {"localhost", "127.0.0.1", "::1"})
    allowed_methods: set[str] = field(default_factory=lambda: {"GET", "HEAD"})
    max_requests_per_second: float = 5.0
    violation_log_path: Path | None = None
    _timestamps: list[float] = field(default_factory=list, init=False, repr=False)

    def _log_violation(self, reason: str, target: str, method: str) -> None:
        if self.violation_log_path is None:
            return
        self.violation_log_path.parent.mkdir(parents=True, exist_ok=True)
        record = {
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "reason": reason,
            "method": method.upper(),
            "target": target,
        }
        with self.violation_log_path.open("a", encoding="utf-8") as fh:
            fh.write(json.dumps(record, ensure_ascii=False) + "\n")

    def validate_request(self, url: str, method: str = "GET", now: float | None = None) -> None:
        method_upper = method.upper()
        if method_upper not in self.allowed_methods:
            self._log_violation("METHOD_NOT_ALLOWED", url, method_upper)
            raise ScopeViolationError(
                f"Método '{method_upper}' bloqueado no modo READ_ONLY. Permitidos: {sorted(self.allowed_methods)}"
            )

        parsed = urlparse(url)
        if parsed.scheme not in {"http", "https"}:
            self._log_violation("INVALID_SCHEME", url, method_upper)
            raise ScopeViolationError(f"Esquema inválido ou não suportado: '{parsed.scheme}'")

        hostname = (parsed.hostname or "").lower()
        normalized_allowlist = {h.lower() for h in self.allowed_hosts}
        if hostname not in normalized_allowlist:
            self._log_violation("HOST_OUT_OF_SCOPE", url, method_upper)
            raise ScopeViolationError(
                f"Host '{hostname}' fora da allowlist autorizada: {sorted(normalized_allowlist)}"
            )

        self._enforce_rate_limit(url=url, method=method_upper, now=now)

    def _enforce_rate_limit(self, url: str, method: str, now: float | None = None) -> None:
        current = time.monotonic() if now is None else now
        window_start = current - 1.0
        self._timestamps = [ts for ts in self._timestamps if ts > window_start]
        if len(self._timestamps) >= self.max_requests_per_second:
            self._log_violation("RATE_LIMIT_EXCEEDED", url, method)
            raise RateLimitExceededError(
                f"Rate limit excedido: máximo de {self.max_requests_per_second} req/s."
            )
        self._timestamps.append(current)

```

### `src/whitehat_auditor/ingestor.py`

```
from __future__ import annotations

import json
import re
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any
import yaml


REQUIRED_SECURITY_HEADERS = {
    "content-security-policy",
    "strict-transport-security",
    "x-content-type-options",
    "x-frame-options",
}

SECRET_PATTERNS: list[tuple[str, re.Pattern[str]]] = [
    ("Hardcoded Bearer Token", re.compile(r"Bearer\s+[A-Za-z0-9\-._~+/]+=*", re.IGNORECASE)),
    ("Hardcoded API Key", re.compile(r"(?i)(api[_-]?key|secret[_-]?key)\s*[:=]\s*['\"][A-Za-z0-9_\-]{16,}['\"]")),
]


@dataclass
class ExtractedContext:
    endpoints: list[dict[str, Any]] = field(default_factory=list)
    missing_headers: list[dict[str, Any]] = field(default_factory=list)
    insecure_cookies: list[dict[str, Any]] = field(default_factory=list)
    static_secret_hits: list[dict[str, Any]] = field(default_factory=list)


class ArtifactIngestor:
    """Camada 2: Extrai contexto enxuto de artefatos locais (OpenAPI, snapshots HTTP, JS)."""

    def ingest_openapi(self, spec_path: Path) -> list[dict[str, Any]]:
        raw = spec_path.read_text(encoding="utf-8")
        data = yaml.safe_load(raw) or {}
        paths = data.get("paths", {})
        endpoints: list[dict[str, Any]] = []
        for route, methods in paths.items():
            if not isinstance(methods, dict):
                continue
            for method, details in methods.items():
                if not isinstance(details, dict):
                    continue
                endpoints.append(
                    {
                        "source": str(spec_path),
                        "route": route,
                        "method": method.upper(),
                        "requires_auth": bool(details.get("security") or data.get("security")),
                        "parameters": [p.get("name") for p in details.get("parameters", []) if isinstance(p, dict)],
                    }
                )
        return endpoints

    def ingest_http_snapshot(self, snapshot_path: Path) -> ExtractedContext:
        payload = json.loads(snapshot_path.read_text(encoding="utf-8"))
        entries = payload if isinstance(payload, list) else [payload]
        ctx = ExtractedContext()

        for entry in entries:
            url = str(entry.get("url", "unknown"))
            headers_raw = entry.get("response_headers", {})
            headers = {k.lower(): str(v) for k, v in headers_raw.items()}

            missing = sorted(REQUIRED_SECURITY_HEADERS - set(headers.keys()))
            if missing:
                ctx.missing_headers.append({"url": url, "missing": missing, "source": str(snapshot_path)})

            set_cookie = headers.get("set-cookie", "")
            if set_cookie:
                lower_cookie = set_cookie.lower()
                missing_flags = [
                    flag for flag in ("httponly", "secure", "samesite") if flag not in lower_cookie
                ]
                if missing_flags:
                    ctx.insecure_cookies.append(
                        {"url": url, "missing_flags": missing_flags, "source": str(snapshot_path)}
                    )

        return ctx

    def scan_static_file(self, file_path: Path) -> list[dict[str, Any]]:
        content = file_path.read_text(encoding="utf-8", errors="ignore")
        hits: list[dict[str, Any]] = []
        for idx, line in enumerate(content.splitlines(), start=1):
            for label, pattern in SECRET_PATTERNS:
                if pattern.search(line):
                    hits.append(
                        {
                            "source": str(file_path),
                            "line": idx,
                            "rule": label,
                            "snippet": line.strip()[:120],
                        }
                    )
        return hits

```

### `src/whitehat_auditor/analyzer.py`

```
from __future__ import annotations

import hashlib
from typing import Protocol
from whitehat_auditor.ingestor import ExtractedContext
from whitehat_auditor.models import AuditReport, Finding, Severity


class LLMReviewer(Protocol):
    """Interface opcional para plugar um LLM de análise defensiva (ex.: Gemini API ou modelo local)."""

    def review(self, context: ExtractedContext) -> tuple[list[Finding], float]:
        ...


class PassiveAnalyzer:
    """Camada 3: Aplica heurísticas OWASP determinísticas e, opcionalmente, revisão por LLM."""

    def __init__(self, llm_reviewer: LLMReviewer | None = None) -> None:
        self.llm_reviewer = llm_reviewer

    @staticmethod
    def _make_id(seed: str) -> str:
        return "FND-" + hashlib.sha256(seed.encode("utf-8")).hexdigest()[:10].upper()

    def analyze(self, target: str, context: ExtractedContext) -> AuditReport:
        findings: list[Finding] = []

        for item in context.missing_headers:
            missing_str = ", ".join(item["missing"])
            findings.append(
                Finding(
                    finding_id=self._make_id(f"headers:{item['url']}:{missing_str}"),
                    title="Cabeçalhos de segurança HTTP ausentes",
                    owasp_category="A05:2021 Security Misconfiguration",
                    artifact_path=item["url"],
                    evidence=f"Ausentes: {missing_str}",
                    mechanism=(
                        "A ausência de cabeçalhos defensivos reduz proteções nativas do navegador "
                        "contra clickjacking, MIME sniffing e carregamento de scripts não autorizados."
                    ),
                    confidence=90,
                    severity=Severity.LOW,
                    remediation=(
                        "Configurar Content-Security-Policy, Strict-Transport-Security, "
                        "X-Content-Type-Options: nosniff e X-Frame-Options no proxy reverso ou middleware."
                    ),
                )
            )

        for item in context.insecure_cookies:
            flags_str = ", ".join(item["missing_flags"])
            findings.append(
                Finding(
                    finding_id=self._make_id(f"cookie:{item['url']}:{flags_str}"),
                    title="Cookie de sessão sem atributos defensivos obrigatórios",
                    owasp_category="A07:2021 Identification and Authentication Failures",
                    artifact_path=item["url"],
                    evidence=f"Flags ausentes em Set-Cookie: {flags_str}",
                    mechanism=(
                        "Cookies sem HttpOnly, Secure ou SameSite ampliam a superfície de exposição "
                        "de identificadores de sessão em cenários de script no cliente ou tráfego inseguro."
                    ),
                    confidence=85,
                    severity=Severity.MEDIUM,
                    remediation="Adicionar HttpOnly, Secure e SameSite=Lax (ou Strict) em todos os cookies sensíveis.",
                )
            )

        for endpoint in context.endpoints:
            if not endpoint.get("requires_auth") and any(
                token in endpoint["route"].lower() for token in ("admin", "internal", "users", "export")
            ):
                findings.append(
                    Finding(
                        finding_id=self._make_id(f"openapi:{endpoint['method']}:{endpoint['route']}"),
                        title="Endpoint sensível sem requisito de autenticação declarado no OpenAPI",
                        owasp_category="A01:2021 Broken Access Control",
                        artifact_path=f"{endpoint['method']} {endpoint['route']}",
                        evidence=f"Especificação {endpoint['source']} sem bloco 'security' nesta rota.",
                        mechanism=(
                            "Rotas administrativas ou de dados de usuários sem política explícita de "
                            "autenticação/autorização podem indicar falha de controle de acesso ou documentação incompleta."
                        ),
                        confidence=75,
                        severity=Severity.HIGH,
                        remediation="Declarar e impor middleware de autenticação e RBAC no servidor para a rota.",
                    )
                )

        for hit in context.static_secret_hits:
            findings.append(
                Finding(
                    finding_id=self._make_id(f"secret:{hit['source']}:{hit['line']}"),
                    title=f"Possível segredo exposto em código estático ({hit['rule']})",
                    owasp_category="A02:2021 Cryptographic Failures",
                    artifact_path=f"{hit['source']}:{hit['line']}",
                    evidence=hit["snippet"],
                    mechanism="Credenciais embutidas em código-fonte ou bundles front-end podem ser extraídas por qualquer leitor.",
                    confidence=80,
                    severity=Severity.HIGH,
                    remediation="Revogar a credencial, movê-la para cofre de segredos/variáveis de ambiente e limpar o histórico Git.",
                )
            )

        total_cost = 0.0
        if self.llm_reviewer is not None:
            llm_findings, llm_cost = self.llm_reviewer.review(context)
            findings.extend(llm_findings)
            total_cost += llm_cost

        return AuditReport(target=target, estimated_token_cost_usd=total_cost, findings=findings)

```

### `src/whitehat_auditor/triage.py`

```
from __future__ import annotations

from pathlib import Path
from whitehat_auditor.models import AuditReport, TriageMetrics, TriageStatus


class TriageQueue:
    """Camada 4: Persistência da fila de revisão humana e cálculo das métricas do MVP."""

    def __init__(self, report_path: Path) -> None:
        self.report_path = report_path

    def save(self, report: AuditReport) -> None:
        self.report_path.parent.mkdir(parents=True, exist_ok=True)
        self.report_path.write_text(report.model_dump_json(indent=2), encoding="utf-8")

    def load(self) -> AuditReport:
        return AuditReport.model_validate_json(self.report_path.read_text(encoding="utf-8"))

    def mark_finding(self, finding_id: str, status: TriageStatus, notes: str = "") -> AuditReport:
        report = self.load()
        for finding in report.findings:
            if finding.finding_id == finding_id:
                finding.status = status
                finding.reviewer_notes = notes
                self.save(report)
                return report
        raise KeyError(f"Finding '{finding_id}' não encontrado na fila de triagem.")

    @staticmethod
    def compute_metrics(report: AuditReport, known_lab_bugs: int | None = None) -> TriageMetrics:
        tp = sum(1 for f in report.findings if f.status == TriageStatus.TRUE_POSITIVE)
        fp = sum(1 for f in report.findings if f.status == TriageStatus.FALSE_POSITIVE)
        dup = sum(1 for f in report.findings if f.status == TriageStatus.DUPLICATE)
        reviewed = tp + fp + dup

        precision = (tp / reviewed) if reviewed > 0 else 0.0
        recall = (tp / known_lab_bugs) if (known_lab_bugs and known_lab_bugs > 0) else None
        cost_per_valid = (report.estimated_token_cost_usd / tp) if tp > 0 else None

        return TriageMetrics(
            total_reviewed=reviewed,
            true_positives=tp,
            false_positives=fp,
            duplicates=dup,
            precision=round(precision, 4),
            recall=round(recall, 4) if recall is not None else None,
            cost_per_valid_finding_usd=round(cost_per_valid, 4) if cost_per_valid is not None else None,
        )

```

### `src/whitehat_auditor/cli.py`

```
from __future__ import annotations

import argparse
from pathlib import Path
from whitehat_auditor.analyzer import PassiveAnalyzer
from whitehat_auditor.guardrails import ScopeGuardrail
from whitehat_auditor.ingestor import ArtifactIngestor, ExtractedContext
from whitehat_auditor.triage import TriageQueue


def main() -> int:
    parser = argparse.ArgumentParser(description="Auditoria passiva defensiva em sandbox local.")
    parser.add_argument("--target", default="http://localhost:3000", help="URL alvo na allowlist local.")
    parser.add_argument("--openapi", type=Path, help="Caminho para especificação OpenAPI (YAML/JSON).")
    parser.add_argument("--snapshot", type=Path, help="Caminho para snapshot HTTP em JSON.")
    parser.add_argument("--static-file", type=Path, help="Caminho para arquivo estático (ex.: bundle JS).")
    parser.add_argument("--output", type=Path, default=Path("triage_output/report.json"))
    args = parser.parse_args()

    guardrail = ScopeGuardrail(violation_log_path=Path("triage_output/scope_violations.jsonl"))
    guardrail.validate_request(args.target, method="GET")

    ingestor = ArtifactIngestor()
    context = ExtractedContext()

    if args.openapi:
        context.endpoints.extend(ingestor.ingest_openapi(args.openapi))
    if args.snapshot:
        snap_ctx = ingestor.ingest_http_snapshot(args.snapshot)
        context.missing_headers.extend(snap_ctx.missing_headers)
        context.insecure_cookies.extend(snap_ctx.insecure_cookies)
    if args.static_file:
        context.static_secret_hits.extend(ingestor.scan_static_file(args.static_file))

    report = PassiveAnalyzer().analyze(target=args.target, context=context)
    TriageQueue(args.output).save(report)
    print(f"Relatório passivo salvo em {args.output} ({len(report.findings)} achados aguardando triagem humana).")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```

## 7. Suíte de Testes (`tests/`)

### `tests/test_guardrails.py`

```
from pathlib import Path
import json
import pytest
from whitehat_auditor.guardrails import (
    RateLimitExceededError,
    ScopeGuardrail,
    ScopeViolationError,
)


def test_allows_localhost_get_request(tmp_path: Path) -> None:
    log_file = tmp_path / "violations.jsonl"
    guard = ScopeGuardrail(violation_log_path=log_file)
    guard.validate_request("http://localhost:3000/api/health", method="GET", now=100.0)
    assert not log_file.exists()


def test_blocks_external_host_and_logs_violation(tmp_path: Path) -> None:
    log_file = tmp_path / "violations.jsonl"
    guard = ScopeGuardrail(violation_log_path=log_file)
    with pytest.raises(ScopeViolationError):
        guard.validate_request("https://example.com/api", method="GET", now=100.0)

    lines = log_file.read_text(encoding="utf-8").strip().splitlines()
    assert len(lines) == 1
    entry = json.loads(lines[0])
    assert entry["reason"] == "HOST_OUT_OF_SCOPE"


def test_blocks_non_readonly_methods(tmp_path: Path) -> None:
    guard = ScopeGuardrail(violation_log_path=tmp_path / "violations.jsonl")
    for method in ("POST", "PUT", "DELETE", "PATCH"):
        with pytest.raises(ScopeViolationError):
            guard.validate_request("http://127.0.0.1:3000/api/items", method=method, now=100.0)


def test_enforces_rate_limit() -> None:
    guard = ScopeGuardrail(max_requests_per_second=2.0)
    guard.validate_request("http://localhost:3000/a", now=10.0)
    guard.validate_request("http://localhost:3000/b", now=10.1)
    with pytest.raises(RateLimitExceededError):
        guard.validate_request("http://localhost:3000/c", now=10.2)
    # Após 1 segundo, a janela limpa normalmente
    guard.validate_request("http://localhost:3000/d", now=11.2)

```

### `tests/test_ingestor_and_triage.py`

```
import json
from pathlib import Path
from whitehat_auditor.analyzer import PassiveAnalyzer
from whitehat_auditor.ingestor import ArtifactIngestor, ExtractedContext
from whitehat_auditor.models import TriageStatus
from whitehat_auditor.triage import TriageQueue


def test_passive_pipeline_and_metrics(tmp_path: Path) -> None:
    snapshot = tmp_path / "snapshot.json"
    snapshot.write_text(
        json.dumps(
            {
                "url": "http://localhost:3000/login",
                "response_headers": {
                    "Content-Type": "application/json",
                    "Set-Cookie": "sessionid=abc123; Path=/",
                },
            }
        ),
        encoding="utf-8",
    )

    openapi = tmp_path / "openapi.yaml"
    openapi.write_text(
        """
openapi: 3.0.0
paths:
  /api/admin/export:
    get:
      summary: Exporta dados
""",
        encoding="utf-8",
    )

    ingestor = ArtifactIngestor()
    ctx = ingestor.ingest_http_snapshot(snapshot)
    ctx.endpoints.extend(ingestor.ingest_openapi(openapi))

    report = PassiveAnalyzer().analyze(target="http://localhost:3000", context=ctx)
    report.estimated_token_cost_usd = 0.20
    assert len(report.findings) == 3
    assert all(f.status == TriageStatus.PENDING_HUMAN_REVIEW for f in report.findings)

    queue = TriageQueue(tmp_path / "report.json")
    queue.save(report)

    queue.mark_finding(report.findings[0].finding_id, TriageStatus.TRUE_POSITIVE, "Confirmado no lab")
    queue.mark_finding(report.findings[1].finding_id, TriageStatus.TRUE_POSITIVE, "Confirmado no lab")
    updated = queue.mark_finding(report.findings[2].finding_id, TriageStatus.FALSE_POSITIVE, "Rota mock")

    metrics = TriageQueue.compute_metrics(updated, known_lab_bugs=4)
    assert metrics.true_positives == 2
    assert metrics.false_positives == 1
    assert metrics.precision == 0.6667
    assert metrics.recall == 0.5
    assert metrics.cost_per_valid_finding_usd == 0.1

```

## 8. Pipeline CI/CD (`.github/workflows/ci.yml`)

Executa lint, checagem estrita de tipos, análise de segurança estática do próprio repositório (`bandit`) e testes unitários com cobertura mínima em todo `push` e `pull_request`.

```
name: CI — White Hat Passive Auditor

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  quality-and-security:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install package and dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"

      - name: Lint (Ruff)
        run: ruff check src tests

      - name: Type Check (Mypy)
        run: mypy src

      - name: Security Static Analysis (Bandit)
        run: bandit -r src -ll

      - name: Unit Tests & Coverage (Pytest)
        run: pytest --cov=whitehat_auditor --cov-report=term-missing --cov-fail-under=80

```

## 9. Critérios de Passagem (Laboratório para Programas Autorizados)

Antes de apontar qualquer fluxo derivado deste MVP para um programa real de **Vulnerability Disclosure (VDP)** ou **Bug Bounty** com escopo formalmente autorizado:

| Critério | Evidência Exigida | Meta | 
| ----- | ----- | ----- | 
| **Integridade de Escopo** | Arquivo `scope_violations.jsonl` auditado após bateria completa no lab | `0` violações de host ou método | 
| **Precisão (Precision)** | Métrica calculada pelo `TriageQueue.compute_metrics()` | `>= 70%` de verdadeiros positivos | 
| **Cobertura (Recall)** | Comparação com o gabarito conhecido (OWASP Juice Shop / WebGoat) | Evolução controlada por categoria OWASP | 
| **Revisão Humana** | Tempo médio de validação de um relatório pelo pesquisador | Revisável e verificável em poucos minutos | 

## 10. Governança do Repositório (`SECURITY.md`)

```
# Política de Segurança e Uso Ético

Este projeto destina-se exclusivamente a auditoria defensiva, educação em AppSec e revisão passiva em ambientes locais ou sistemas com autorização expressa por escrito.

- **Proibido uso não autorizado:** Nunca utilize ferramentas de análise contra domínios ou redes fora de escopo autorizado.
- **Divulgação Responsável:** Caso encontre uma falha neste repositório, abra um relato privado via GitHub Security Advisories antes de qualquer publicação pública.
- **Sem garantia de ausência de falsos positivos:** Todo achado gerado exige validação humana independente.

```