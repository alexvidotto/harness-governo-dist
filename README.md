# `harness-governo` — Distribuição Oficial de Releases

Repositório público dedicado à distribuição de versões empacotadas (`.zip`) do plugin **`harness-governo`** (13 Skills modulares de SDLC + agente auditor somente-leitura `hg-auditor` + consolidador HTML offline) acompanhado da **Apresentação Interativa offline** (`apresentacao-harness-governo.html`, 106 slides) para Google Antigravity.

## Download Direto (Última Versão)

- **Download direto do pacote completo (`.zip` com plugin + apresentação):** [harness-governo.zip](https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip)
- **Download direto apenas da Apresentação Interativa (`.html` offline):** [apresentacao-harness-governo.html](https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/apresentacao-harness-governo.html)
- **Página da última Release e Checksums (`SHA256SUMS.txt`):** [Releases / Latest](https://github.com/alexvidotto/harness-governo-dist/releases/latest)
- **Histórico completo de versões:** [Todas as Releases](https://github.com/alexvidotto/harness-governo-dist/releases)

> A URL `https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip` é **fixa** e aponta automaticamente para a versão mais recente publicada.

### Conteúdo do `harness-governo.zip`

- `harness-governo/` — pasta pronta do plugin para `~/.gemini/config/plugins/harness-governo`
- `apresentacao-harness-governo.html` — apresentação interativa 100% offline (abra direto no navegador)

---

## Instalação Rápida

### macOS / Linux (1 comando — instala o plugin e salva a apresentação na pasta atual)

```bash
curl -fsSL -o /tmp/harness-governo.zip \
  https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip \
  && rm -rf ~/.gemini/config/plugins/harness-governo \
  && mkdir -p ~/.gemini/config/plugins \
  && unzip -oq /tmp/harness-governo.zip 'harness-governo/*' -d ~/.gemini/config/plugins \
  && unzip -oq /tmp/harness-governo.zip apresentacao-harness-governo.html -d . \
  && rm -f /tmp/harness-governo.zip
```

### Windows (PowerShell — instala o plugin e salva a apresentação na pasta atual)

```powershell
$zip = Join-Path $env:TEMP "harness-governo.zip"
$stage = Join-Path $env:TEMP "harness-governo-pkg"
$dest = Join-Path $env:USERPROFILE ".gemini\config\plugins"
Invoke-WebRequest -Uri "https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip" -OutFile $zip
Remove-Item -Recurse -Force $stage -ErrorAction SilentlyContinue
Expand-Archive -Path $zip -DestinationPath $stage -Force
Remove-Item -Recurse -Force (Join-Path $dest "harness-governo") -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Recurse -Force (Join-Path $stage "harness-governo") (Join-Path $dest "harness-governo")
Copy-Item -Force (Join-Path $stage "apresentacao-harness-governo.html") (Join-Path (Get-Location) "apresentacao-harness-governo.html")
Remove-Item -Recurse -Force $stage, $zip
```

### Instalação Manual (via navegador)

1. Baixe [harness-governo.zip](https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip).
2. Descompacte o arquivo — você verá a pasta `harness-governo/` e o arquivo `apresentacao-harness-governo.html`.
3. Copie (ou substitua) a pasta `harness-governo/` dentro de `~/.gemini/config/plugins/` (no Windows: `%USERPROFILE%\.gemini\config\plugins\harness-governo`).
4. Abra `apresentacao-harness-governo.html` diretamente no navegador (100% offline) e reinicie/recarregue o Google Antigravity para ativar as 13 Skills (`/hg-sec-audit`, `/hg-cloud-iac-audit`, `/hg-privacy-audit`, `/hg-code-review`, `/hg-qa-ux-audit`, `/hg-legacy-map`, `/hg-genai-eval`, `/hg-obs-sre`, `/hg-spec-architect`, `/hg-proto`, `/hg-tdd-build`, `/hg-release-ready`, `/hg-audit-report`).

---

## Verificação de Integridade (Opcional)

Cada Release inclui `SHA256SUMS.txt` publicado junto ao `.zip` e à apresentação:

```bash
curl -fsSL -o /tmp/harness-governo.zip https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip
curl -fsSL -o /tmp/SHA256SUMS.txt https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/SHA256SUMS.txt
(cd /tmp && grep "  harness-governo.zip$" SHA256SUMS.txt | shasum -a 256 -c -)   # macOS
# No Linux, use: (cd /tmp && grep "  harness-governo.zip$" SHA256SUMS.txt | sha256sum -c -)
```

---

## Aviso Legal, Licença e Transparência de Atribuição

- **Licença:** distribuído sob [Apache License 2.0](LICENSE).
- **Acelerador comunitário (*as is*):** este plugin e seus artefatos são fornecidos **"no estado em que se encontram" (*as is*)**, sem garantias expressas ou implícitas. Não constituem produto gerenciado, serviço contratado nem diretriz oficial vinculante do Google Cloud.
- **Revisão humana e conformidade obrigatórias:** códigos de referência, checklists e relatórios gerados com apoio de IA não substituem validação técnica, revisão de segurança (SecOps), análise de custos, parecer jurídico, avaliação do Encarregado de Dados (DPO/LGPD) nem ritos formais de contratação pública.
- **Zero PII e zero chamadas externas:** o plugin realiza zero chamadas externas (*zero phone-home*) e não coleta código, prompts ou dados pessoais. Os blueprints de referência Terraform aplicam por padrão apenas rótulos técnicos estáticos non-PII (`goog-packaged-solution = "harness-governo"` e `goog-terraform-provisioned = "true"`), com opt-out em 1 linha (`enable_solution_attribution = false` / `add_terraform_attribution_label = false`) sem qualquer penalidade.
