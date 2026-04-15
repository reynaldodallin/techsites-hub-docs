# PROMPT-11 — WHITE-LABEL SETUP: Preparar Pacote para Nova Agência Franqueada

**Agente:** Max Computer (Perplexity Computer)
**Data de criação:** 2026-04-19
**Versão:** 1.0
**Categoria:** Engenharia — Franquia / White-Label

---

## 🎯 OBJETIVO

Preparar o pacote completo de white-label da TechSites A.I. para uma nova agência franqueada: rebranding do ecossistema, setup de infraestrutura (CF Pages, GitHub org, DNS), acesso ao Template Master, documentação personalizada e material de venda. Ao final, o franqueado terá tudo que precisa para operar de forma independente.

---

## 📋 CONTEXTO E CREDENCIAIS (TechSites A.I. — Master)

| Credencial | Valor |
|---|---|
| CF Account ID | `{{CF_ACCOUNT_ID}}` |
| CF Pages/Workers Token | `{{CF_PAGES_TOKEN}}` |
| CF DNS Token | `{{CF_DNS_TOKEN}}` |
| GitHub Token | `{{GITHUB_TOKEN}}` |
| GitHub Owner | `reynaldodallin` |

---

## ⚠️ PRÉ-REQUISITOS

Coletar do franqueado ANTES de iniciar:
- [ ] **Nome da agência** (ex.: WebCity Agency)
- [ ] **Logo da agência** (formato .svg ou .png, fundo transparente)
- [ ] **Paleta de cores** (primary hex, secondary hex, accent hex)
- [ ] **Domínio principal** da agência (ex.: webcity.agency)
- [ ] **Email do admin** do franqueado
- [ ] **Conta GitHub** do franqueado (username)
- [ ] **Conta Cloudflare** do franqueado (Account ID — o franqueado cria a própria conta)
- [ ] **Plano contratado** (Starter $299 | Pro $549 | Growth $799)
- [ ] Contrato assinado

---

## 📐 PASSOS DETALHADOS

### PASSO 1 — Criar repositório GitHub da agência (fork do Template Master)

```bash
# Fork do template-master-directory para a conta do franqueado via API
curl -s -X POST "https://api.github.com/repos/reynaldodallin/template-master-directory/forks" \
  -H "Authorization: token {{GITHUB_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"organization":"GITHUB_USERNAME_FRANQUEADO","name":"template-master-AGENCIA","default_branch_only":true}'

# Clonar localmente para customização
git clone https://{{GITHUB_TOKEN}}@github.com/GITHUB_USERNAME_FRANQUEADO/template-master-AGENCIA.git
cd template-master-AGENCIA
```

### PASSO 2 — Rebranding: substituir identidade visual TechSites → Agência

**Arquivos a atualizar (NÃO reescrever do zero — editar os existentes):**

```bash
# Substituição do nome da marca em todos os HTMLs e configs
find . -name "*.html" -o -name "*.json" -o -name "*.md" | \
  xargs sed -i \
    -e 's/TechSites A\.I\./NOME_AGENCIA/g' \
    -e 's/techsites\.ai/DOMINIO_AGENCIA/g' \
    -e 's/TechSites/NOME_AGENCIA/g'
```

**CSS: substituir variáveis de cor (editar `assets/css/base.css` existente):**
```css
/* ANTES */
--color-primary: #2563eb;
--color-secondary: #7c3aed;
--color-accent: #f59e0b;

/* DEPOIS (substituir com cores da agência) */
--color-primary: #COR_PRIMARY;
--color-secondary: #COR_SECONDARY;
--color-accent: #COR_ACCENT;
```

**Logo: substituir arquivo (não recriar CSS):**
```bash
cp LOGO_AGENCIA.svg assets/images/logo.svg
cp LOGO_AGENCIA.png assets/images/logo.png
# Verificar referências no HTML — devem apontar para assets/images/logo.svg
```

### PASSO 3 — Criar conta Cloudflare Pages para a agência

O franqueado deve criar a própria conta em cloudflare.com. Após criação:
```bash
# Verificar Account ID do franqueado (eles fornecem)
CF_ACCOUNT_FRANQUEADO="ACCOUNT_ID_DO_FRANQUEADO"
CF_TOKEN_FRANQUEADO="TOKEN_DO_FRANQUEADO"

# Deploy inicial do template customizado na conta do franqueado
export CLOUDFLARE_API_TOKEN=$CF_TOKEN_FRANQUEADO
export CLOUDFLARE_ACCOUNT_ID=$CF_ACCOUNT_FRANQUEADO

npx wrangler pages deploy . --project-name="template-master-AGENCIA" --branch=main
```

### PASSO 4 — Configurar domínio principal da agência

```bash
# Na conta CF do FRANQUEADO — adicionar zona do domínio deles
# (feito via dashboard CF do franqueado ou API com token deles)

# Se usar subdomínio em domínio TechSites (ex.: agencia.waas.tips):
ZONE_ID_WAAS=$(curl -s "https://api.cloudflare.com/client/v4/zones?name=waas.tips" \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['result'][0]['id'])")

curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID_WAAS/dns_records" \
  -H "Authorization: Bearer {{CF_DNS_TOKEN}}" \
  -H "Content-Type: application/json" \
  -d '{"type":"CNAME","name":"AGENCIA","content":"template-master-AGENCIA.pages.dev","proxied":true}'
```

### PASSO 5 — Criar documento de onboarding personalizado

Gerar arquivo `ONBOARDING-AGENCIA.md` baseado no template padrão (não escrever do zero — copiar e editar):

```bash
cp /hub-docs/templates/ONBOARDING-TEMPLATE.md ONBOARDING-NOME_AGENCIA.md
# Editar seções: nome, domínios, credenciais, contatos de suporte
```

Conteúdo obrigatório do onboarding:
1. Credenciais de acesso (CF account, GitHub, senha admin)
2. URLs de acesso ao painel e sites
3. Como criar um novo directory (link para PROMPT-NOVO-DIRECTORY.md)
4. Como criar um novo site de portfolio (link para PROMPT-NOVO-SITE-PORTFOLIO.md)
5. Como fazer deploy e configurar domínio
6. Contato de suporte TechSites A.I.
7. SLA e limites do plano

### PASSO 6 — Pricing sugerido para revenda

O franqueado pode usar a seguinte tabela de revenda:

| Produto | Custo TechSites | Revenda sugerida | Margem |
|---|---|---|---|
| Site portfolio básico | $299 | $599–$799 | ~100% |
| Site portfolio pro | $549 | $999–$1.299 | ~80% |
| Directory local (cidade) | $399/setup + $99/mês | $799/setup + $199/mês | ~100% |
| Directory afiliados | $299/setup | $599–$799 | ~100% |
| Pacote 5 sites | $1.200 | $2.500–$3.000 | ~110% |
| Manutenção mensal | $99/site | $199–$299/site | ~100–200% |

### PASSO 7 — Material de venda

Criar ou copiar os seguintes materiais para a pasta da agência no GitHub:

```bash
mkdir -p docs/material-venda
# Copiar do repo hub-docs (não recriar do zero)
cp /hub-docs/templates/PROPOSTA-COMERCIAL-TEMPLATE.md docs/material-venda/
cp /hub-docs/templates/PITCH-DECK-TEMPLATE.md docs/material-venda/
cp /hub-docs/templates/CONTRATO-WHITE-LABEL-TEMPLATE.md docs/material-venda/
```

### PASSO 8 — Entrega final e push

```bash
git add -A
git commit -m "feat: white-label setup NOME_AGENCIA v1.0"
git push origin main
```

Enviar ao franqueado por email:
- Link do repo GitHub
- URL do site template (AGENCIA.pages.dev ou domínio próprio)
- Documento ONBOARDING-NOME_AGENCIA.md
- Credenciais de acesso ao CF e GitHub

---

## ✅ RESULTADO ESPERADO

- Repo GitHub `template-master-AGENCIA` com branding da agência
- Site template ao vivo em `AGENCIA.pages.dev` (ou domínio próprio)
- Documento de onboarding personalizado entregue
- Franqueado consegue criar directories e sites sem intervenção TechSites
- Material de venda disponível no repo

---

## 🔎 CHECKLIST DE VALIDAÇÃO

- [ ] Logo da agência exibido no header do template (sem logo TechSites visível)
- [ ] Cores primárias corretas no site (verificar visualmente)
- [ ] Nenhuma menção a "TechSites A.I." nos textos públicos do site
- [ ] Domínio/subdomínio resolvendo corretamente (HTTPS ativo)
- [ ] Franqueado consegue logar no GitHub e ver o repo
- [ ] Franqueado consegue logar no Cloudflare e ver o project
- [ ] ONBOARDING-AGENCIA.md entregue e revisado
- [ ] Pricing sugerido documentado
- [ ] Material de venda copiado para o repo
- [ ] Email de entrega enviado com todas as credenciais
- [ ] Repositório tem README com índice de documentos
