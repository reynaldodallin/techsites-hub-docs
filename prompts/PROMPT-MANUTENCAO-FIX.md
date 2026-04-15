# PROMPT-12 — MANUTENÇÃO / FIX: Debug e Reconstrução de Sites Existentes

**Agente:** Max Computer (Perplexity Computer)
**Data de criação:** 2026-04-19
**Versão:** 1.0
**Categoria:** Engenharia — Manutenção

---

## 🎯 OBJETIVO

Diagnosticar e corrigir problemas em sites existentes do ecossistema TechSites A.I. sem jamais tocar no site original em produção. O workflow é sempre: **identificar → clonar → rebuild em paralelo → testar → swap de DNS**. Se o site quebrar durante o processo, o original permanece intacto.

---

## ⚠️ REGRA PRINCIPAL — NUNCA MEXER NO ORIGINAL

> **Esta regra é inviolável. Sem exceções.**
>
> - **NUNCA** fazer push direto para o repo/branch do site em produção
> - **NUNCA** editar arquivos no projeto CF Pages de produção
> - **SEMPRE** criar um repo/branch separado para o fix
> - **SEMPRE** testar em URL de preview antes de fazer qualquer swap
> - **SE O ORIGINAL QUEBRAR:** o erro foi antes desta etapa — escalar para Reynaldo

---

## 📋 CONTEXTO E CREDENCIAIS

| Credencial | Valor |
|---|---|
| CF Account ID | `{{CF_ACCOUNT_ID}}` |
| CF Pages/Workers Token | `{{CF_PAGES_TOKEN}}` |
| CF DNS Token | `{{CF_DNS_TOKEN}}` |
| GitHub Token | `{{GITHUB_TOKEN}}` |
| GitHub Owner | `reynaldodallin` |

### Sites existentes (referência rápida)
| Site | Repo GitHub | CF Pages Project |
|---|---|---|
| techsites.ai | `reynaldodallin/techsites-site` | `techsites-site` |
| dubai.fond.coffee | `reynaldodallin/dubai-coffee-rebuild` | `dubai-coffee-rebuild` |
| techsites-rebuild-v2.pages.dev | `reynaldodallin/techsites-rebuild-v2` | `techsites-rebuild-v2` |

---

## ⚠️ PRÉ-REQUISITOS

- [ ] Identificar o site com problema (URL em produção)
- [ ] Descrever o problema com detalhes: o que está quebrado, em qual dispositivo/browser
- [ ] Confirmar que o problema existe agora (acessar a URL e verificar)
- [ ] Identificar o repo GitHub e o CF Pages project correspondentes
- [ ] **NÃO iniciar nenhum fix sem ter identificado esses dois elementos**

---

## 📐 PASSOS DETALHADOS

### PASSO 1 — Diagnóstico: identificar a causa raiz

```bash
# 1a. Verificar se o site está ao vivo
curl -I https://SITE-EM-PROBLEMA.com

# 1b. Verificar console de erros (via screenshot ou Playwright)
# Rodar headless Chrome para capturar erros JS:
npx playwright chromium --screenshot=debug.png https://SITE-EM-PROBLEMA.com 2>&1 | grep -i error

# 1c. Verificar integridade do deploy no CF Pages
curl -s "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/pages/projects/PROJETO-CF" \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['result']['latest_deployment']['status'])"

# 1d. Verificar último commit do repo
curl -s "https://api.github.com/repos/reynaldodallin/REPO-ORIGINAL/commits?per_page=5" \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  | python3 -c "import sys,json; [print(c['sha'][:8], c['commit']['message']) for c in json.load(sys.stdin)]"
```

**Classificar o tipo de problema:**
| Sintoma | Causa provável | Solução |
|---|---|---|
| 404 em todas as páginas | Deploy falhou ou branch errado | Re-deploy em branch fix |
| JS quebrado (filtros, busca) | Erro em `app.js` | Isolar e corrigir em branch |
| CSS desalinhado (mobile) | `fixes-mobile.css` corrompido | Rebuild do CSS base |
| Imagens 404 | Caminho errado ou arquivo faltando | Reupload de assets |
| Domínio não resolve | DNS errado ou CNAME faltando | Recriar DNS record |
| SSL expirado | Cert do CF expirado | Renovar via dashboard CF |

### PASSO 2 — Clonar o repo original para branch de fix

```bash
# Opção A: branch separado no mesmo repo (para problemas simples)
git clone https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/REPO-ORIGINAL.git
cd REPO-ORIGINAL
git checkout -b fix/DESCRICAO-DO-PROBLEMA-$(date +%Y%m%d)

# Opção B: repo completamente separado (PREFERIDA para problemas complexos)
git clone https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/REPO-ORIGINAL.git REPO-ORIGINAL-fix
cd REPO-ORIGINAL-fix
git remote remove origin

curl -s -X POST https://api.github.com/user/repos \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"name":"REPO-ORIGINAL-fix","private":false,"description":"FIX paralelo — REPO-ORIGINAL"}'

git remote add origin https://{{GITHUB_TOKEN}}@github.com/reynaldodallin/REPO-ORIGINAL-fix.git
git push -u origin main
```

### PASSO 3 — Executar o fix no repo paralelo

**Princípio:** corrigir somente o que está quebrado. Não refatorar, não reescrever, não "melhorar" o que não pediu.

```bash
# Exemplos de fixes comuns:

# Fix CSS mobile (editar o existente — não recriar)
vim assets/css/fixes-mobile.css

# Fix caminho de imagens (ajustar src nos HTML)
find . -name "*.html" -exec sed -i 's|/old-path/|/new-path/|g' {} \;

# Fix JS (corrigir função específica em app.js)
# Identificar a linha do erro via console e editar cirurgicamente

# Reupload de imagem faltando
cp /source/IMAGE.webp assets/images/listings/IMAGE.webp
```

### PASSO 4 — Deploy do site paralelo para teste

```bash
export CLOUDFLARE_API_TOKEN={{CF_PAGES_TOKEN}}
export CLOUDFLARE_ACCOUNT_ID={{CF_ACCOUNT_ID}}

# Deploy em projeto CF Pages SEPARADO (sufixo -fix)
npx wrangler pages deploy . --project-name="PROJETO-CF-fix" --branch=main
```

**URL de teste:** `PROJETO-CF-fix.pages.dev`

Validar TODOS os itens do checklist de QA (ver PROMPT-QA-TESTING.md) antes de prosseguir.

### PASSO 5 — Swap de DNS (produção)

Somente após validação completa do site paralelo:

```bash
# Opção A: atualizar CNAME para apontar para o projeto fix
ZONE_ID=$(curl -s "https://api.cloudflare.com/client/v4/zones?name=DOMINIO" \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['result'][0]['id'])")

# Obter ID do registro DNS existente
RECORD_ID=$(curl -s "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records?name=SUBDOMINIO.DOMINIO" \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['result'][0]['id'])")

# Atualizar CNAME para apontar para o projeto fix
curl -s -X PUT "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/$RECORD_ID" \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"type":"CNAME","name":"SUBDOMINIO","content":"PROJETO-CF-fix.pages.dev","proxied":true}'

# Opção B: adicionar domínio customizado ao projeto fix
curl -s -X POST "https://api.cloudflare.com/client/v4/accounts/{{CF_ACCOUNT_ID}}/pages/projects/PROJETO-CF-fix/domains" \
  -H "Authorization: Bearer {{CF_PAGES_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"name":"SUBDOMINIO.DOMINIO"}'
```

### PASSO 6 — Validação pós-swap e documentação

```bash
# Verificar resolução DNS
dig SUBDOMINIO.DOMINIO

# Verificar HTTPS
curl -I https://SUBDOMINIO.DOMINIO

# Registrar o fix no log de manutenção
echo "$(date '+%Y-%m-%d %H:%M') | SITE: SUBDOMINIO.DOMINIO | PROBLEMA: ... | FIX: ... | REPO-FIX: REPO-ORIGINAL-fix" \
  >> /hub-docs/logs/manutencao.log
```

---

## ✅ RESULTADO ESPERADO

- Site original **intacto** no repo e CF Pages original
- Site corrigido rodando em produção via DNS swap
- Repo de fix documentado no GitHub
- Log de manutenção atualizado

---

## 🔎 CHECKLIST DE VALIDAÇÃO

- [ ] Repo original **não foi modificado** (verificar com `git log` no repo original)
- [ ] Site de fix testado em `PROJETO-CF-fix.pages.dev` antes do swap
- [ ] Desktop (1280px+) funcionando
- [ ] Mobile (375px) funcionando
- [ ] Problema original **resolvido** (verificar o sintoma descrito no início)
- [ ] Nenhum erro novo introduzido
- [ ] DNS swap realizado e `SUBDOMINIO.DOMINIO` resolvendo para o site fix
- [ ] HTTPS ativo (sem warnings de cert)
- [ ] Log de manutenção atualizado com data, problema e solução
- [ ] Reynaldo notificado do resultado
