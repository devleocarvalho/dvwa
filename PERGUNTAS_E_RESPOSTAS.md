# Perguntas e Respostas — 05 DVWA (PHP / Apache / MariaDB)

Guia específico de estudo e defesa oral para o projeto **`05-dvwa`**.

---

### 1. Por que na DVWA o Trivy SCA escaneia a **imagem Docker (`scan-type: image`)** em vez de `composer.lock`?
Excelente ponto técnico para destacar na banca: a **DVWA clássica em PHP não utiliza `composer.lock`** com árvore grande de dependências PHP de terceiros. Se rodássemos apenas `trivy fs` esperando um lockfile PHP, o SCA encontraria quase nada. Ao usar **`trivy image vulnerables/web-dvwa:latest`**, auditamos toda a cadeia de suprimentos de pacotes do sistema operacional (Debian/Ubuntu), runtime PHP, Apache e bibliotecas OpenSSL/MariaDB empacotadas no contêiner, revelando dezenas de CVEs críticos e altos reais!

### 2. Quais vulnerabilidades clássicas de PHP o Semgrep (`p/php` + `p/owasp-top-ten`) encontra na DVWA?
- **SQL Injection (`CWE-89`):** concatenação direta de `$_GET['id']` em `mysqli_query()` nos módulos `sqli/` e `sqli_blind/`.
- **OS Command Injection (`CWE-78`):** `shell_exec('ping -c 4 ' . $target)` em `vulnerabilities/exec/`.
- **Local/Remote File Inclusion (`CWE-98`):** `include($_GET['page'])` em `vulnerabilities/fi/`.
- **Cross-Site Scripting (`CWE-79`):** `echo $_GET['name']` sem `htmlspecialchars()`.
- **Criptografia fraca (`CWE-327`):** uso de `md5()` para senhas.

### 3. Como a DVWA se comporta nos níveis de segurança (`low`, `medium`, `high`, `impossible`) no SAST?
Os arquivos `low.php`, `medium.php`, `high.php` e `impossible.php` ficam todos no repositório `target-app/vulnerabilities/`. O Semgrep detecta os bugs em `low.php`/`medium.php` e **não dispara falso positivo** nos trechos corretamente parametrizados com PDO em `impossible.php` — excelente demonstração prática de como a correção de código elimina o alerta SAST!

### 4. Qual a limitação do OWASP ZAP não autenticado na DVWA?
Como a DVWA redireciona páginas internas para `login.php`, um scan não autenticado avalia principalmente a superfície pública (`login.php`, cookies `PHPSESSID` sem `HttpOnly`/`SameSite`, ausência de `CSP`/`X-Frame-Options` e banners de versão do Apache). Para testar os módulos internos dinamicamente no ZAP seria necessário configurar um contexto autenticado (*Form-Based Auth* com `admin/password`). Isso reforça na banca por que **SAST + SCA + IaC + DAST** trabalham em conjunto.

### 5. Por que o banner de versão do Apache pode ser tratado na triagem do DefectDojo?
Em arquiteturas reais com Kubernetes Ingress / WAF / Reverse Proxy, cabeçalhos como `Server: Apache/2.4.x` são sobrescritos ou removidos na borda (*edge*). Na triagem documentada em `scripts/defectdojo_import.py`, demonstramos como marcar alertas informativos/baixos de staging como `False Positive` (ou `Risk Accepted`) com justificativa auditável, mantendo bloqueio total sobre CVEs críticos/altos e injeções de código.
