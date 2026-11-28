# 05 — DVWA (Damn Vulnerable Web Application — PHP / Apache / MariaDB)

Laboratório DevSecOps completo **sem mocks** aplicado à **[DVWA](https://github.com/digininja/DVWA)** — aplicação clássica em **PHP + Apache + MariaDB** voltada para testes de SQLi, Command Injection, File Inclusion (LFI/RFI), XSS e CSRF.

## Stack e Ferramentas Escolhidas

| Camada | Ferramenta | O que analisa neste projeto | Relatório (artefato) |
| :--- | :--- | :--- | :--- |
| **Código-fonte** | `digininja/DVWA` (checkout oficial no CI) | PHP clássico (`vulnerabilities/`, `dvwa/`) | — |
| **SAST** | **Semgrep CE** (`p/php`, `p/owasp-top-ten`) | SQLi (`mysqli_query`), Command Injection (`shell_exec`), LFI/RFI (`include`), XSS, MD5 fraco | `semgrep_report.json` / `.sarif` |
| **SCA** | **Trivy `image`** | Pacotes SO/PHP/Apache/MariaDB na imagem `vulnerables/web-dvwa:latest` | `trivy_sca_report.json` |
| **IaC** | **Trivy `config`** | `Dockerfile` + `infra/docker-compose.yml` + `infra/kubernetes/` | `trivy_iac_report.json` |
| **DAST** | **OWASP ZAP** (`zap-baseline.py` / `zap-full-scan.py`) | Contêiner `vulnerables/web-dvwa:latest` em `http://127.0.0.1:8081/login.php` | `zap_report.xml` / `.json` / `.html` |
| **ASPM** | **OWASP DefectDojo API v2** | Produto `DVWA (PHP)` / Engagement `DevSecOps CI/CD Pipeline` | `defectdojo_consolidated.json` |

## Diagramas (Objetivo 1)
- **1.a Arquitetura do Pipeline:** [`diagramas/1a_pipeline_devsecops.svg`](./diagramas/1a_pipeline_devsecops.svg)
- **1.b Fluxo ante uma Vulnerabilidade:** [`diagramas/1b_flujo_vulnerabilidad.svg`](./diagramas/1b_flujo_vulnerabilidad.svg)

## Como executar
1. Crie um repositório no GitHub com esta pasta.
2. Configure `DEFECTDOJO_URL` e `DEFECTDOJO_API_KEY` em **GitHub Secrets**.
3. Faça `git push` para `main` (o staging sobe `vulnerables/web-dvwa:latest` na porta `8081`).

## Estudo e Defesa
Consulte [`PERGUNTAS_E_RESPOSTAS.md`](./PERGUNTAS_E_RESPOSTAS.md) para perguntas específicas sobre PHP/DVWA.
