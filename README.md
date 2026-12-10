# `harness-governo` — Distribuição Oficial de Releases

Repositório público dedicado à distribuição de versões empacotadas (`.zip`) do plugin **`harness-governo`** (13 Skills modulares de SDLC + agente auditor somente-leitura `hg-auditor` + consolidador HTML offline) para Google Antigravity.

## Download Direto (Última Versão)

- **Download direto (`.zip`):** [harness-governo.zip](https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip)
- **Página da última Release e Checksums (`SHA256SUMS.txt`):** [Releases / Latest](https://github.com/alexvidotto/harness-governo-dist/releases/latest)
- **Histórico completo de versões:** [Todas as Releases](https://github.com/alexvidotto/harness-governo-dist/releases)

> A URL `https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip` é **fixa** e aponta automaticamente para a versão mais recente publicada.

---

## Instalação Rápida

### macOS / Linux (1 comando)

```bash
curl -fsSL -o /tmp/harness-governo.zip \
  https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip \
  && rm -rf ~/.gemini/config/plugins/harness-governo \
  && mkdir -p ~/.gemini/config/plugins \
  && unzip -oq /tmp/harness-governo.zip -d ~/.gemini/config/plugins \
  && rm -f /tmp/harness-governo.zip
```

### Windows (PowerShell)

```powershell
$zip = Join-Path $env:TEMP "harness-governo.zip"
$dest = Join-Path $env:USERPROFILE ".gemini\config\plugins"
Invoke-WebRequest -Uri "https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip" -OutFile $zip
Remove-Item -Recurse -Force (Join-Path $dest "harness-governo") -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Expand-Archive -Path $zip -DestinationPath $dest -Force
Remove-Item -Force $zip
```

### Instalação Manual (via navegador)

1. Baixe [harness-governo.zip](https://github.com/alexvidotto/harness-governo-dist/releases/latest/download/harness-governo.zip).
2. Descompacte o arquivo — ele contém uma única pasta raiz chamada `harness-governo/`.
3. Substitua (ou copie) a pasta `harness-governo/` dentro de `~/.gemini/config/plugins/` (no Windows: `%USERPROFILE%\.gemini\config\plugins\harness-governo`).
4. Reinicie ou recarregue a sessão do Google Antigravity para ativar as 13 Skills (`/hg-sec-audit`, `/hg-cloud-iac-audit`, `/hg-privacy-audit`, `/hg-code-review`, `/hg-qa-ux-audit`, `/hg-legacy-map`, `/hg-genai-eval`, `/hg-obs-sre`, `/hg-spec-architect`, `/hg-proto`, `/hg-tdd-build`, `/hg-release-ready`, `/hg-audit-report`).

---

## Verificação de Integridade (Opcional)

Cada Release inclui `SHA256SUMS.txt` publicado junto ao `.zip`:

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
