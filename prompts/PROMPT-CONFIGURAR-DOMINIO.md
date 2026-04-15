# PROMPT-CONFIGURAR-DOMINIO.md
## Configurar Domínio Customizado via Cloudflare DNS API

**Objetivo:** Configurar registros DNS (CNAME, A, redirect) para domínios customizados em qualquer projeto TechSites, usando os domínios coringa disponíveis. Inclui SSL automático via Cloudflare proxy.

---

## Credenciais

```
CF Account ID:        {{CF_ACCOUNT_ID}}
CF DNS Token:         {{CF_DNS_TOKEN}}
CF Pages Token:       {{CF_PAGES_TOKEN}}
```

---

## Domínios Coringa Disponíveis

| Domínio         | Uso Sugerido                    |
|-----------------|---------------------------------|
| `fond.coffee`   | Cafés, coffee shops, directories |
| `ama.cafe`      | Restaurantes, gastronomia        |
| `places.guide`  | Directories de lugares/turismo   |
| `ht.tips`       | Hotéis, hospedagem, dicas        |
| `hho.expert`    | Serviços especializados, saúde   |
| `saas.tips`     | Produtos SaaS, ferramentas       |
| `waas.tips`     | Websites-as-a-Service, agências  |

---

## Pré-requisitos

- Projeto já deployado no CF Pages (verificar URL `*.pages.dev` ativa)
- Subdomínio escolhido (ex: `bella-vista` para `bella-vista.fond.coffee`)
- `curl` e `python3` disponíveis no terminal
- O domínio raiz (ex: `fond.coffee`) deve estar no Cloudflare sob a conta `{{CF_ACCOUNT_ID}}`

---

## Passos Detalhados

### 1. Definir variáveis

```bash
SUBDOMINIO="bella-vista-sp"          # ex: bella-vista-sp
DOMINIO_RAIZ="fond.coffee"           # escolher da lista acima
DOMINIO_COMPLETO="$SUBDOMINIO.$DOMINIO_RAIZ"
CF_PAGES_PROJECT="bella-vista-sp"    # nome do projeto CF Pages
CF_DNS_TOKEN="{{CF_DNS_TOKEN}}"
CF_PAGES_TOKEN="{{CF_PAGES_TOKEN}}"
CF_ACCOUNT="{{CF_ACCOUNT_ID}}"
```

### 2. Obter o Zone ID do domínio raiz

```bash
ZONE_ID=$(curl -s \
  -H "Authorization: Bearer $CF_DNS_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/zones?name=$DOMINIO_RAIZ" \
  | python3 -c "import sys,json; data=json.load(sys.stdin); print(data['result'][0]['id']) if data['result'] else print('ERRO: zona não encontrada')")

echo "Zone ID: $ZONE_ID"
# Se retornar ERRO, confirme se o domínio está na conta CF correta
```

### 3. Verificar se o registro já existe

```bash
EXISTING=$(curl -s \
  -H "Authorization: Bearer $CF_DNS_TOKEN" \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records?name=$DOMINIO_COMPLETO" \
  | python3 -c "import sys,json; r=json.load(sys.stdin)['result']; print(r[0]['id'] if r else 'NENHUM')")

echo "Registro existente: $EXISTING"
```

### 4a. Criar registro CNAME (se não existir)

```bash
curl -X POST \
  -H "Authorization: Bearer $CF_DNS_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -d "{
    \"type\": \"CNAME\",
    \"name\": \"$SUBDOMINIO\",
    \"content\": \"$CF_PAGES_PROJECT.pages.dev\",
    \"ttl\": 1,
    \"proxied\": true,
    \"comment\": \"TechSites: $CF_PAGES_PROJECT\"
  }" | python3 -c "import sys,json; r=json.load(sys.stdin); print('OK:', r['result']['id'] if r['success'] else 'ERRO:', r['errors'])"
```

### 4b. Atualizar registro CNAME (se já existir)

```bash
# Use o $EXISTING obtido no passo 3
curl -X PUT \
  -H "Authorization: Bearer $CF_DNS_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/$EXISTING" \
  -d "{
    \"type\": \"CNAME\",
    \"name\": \"$SUBDOMINIO\",
    \"content\": \"$CF_PAGES_PROJECT.pages.dev\",
    \"ttl\": 1,
    \"proxied\": true,
    \"comment\": \"TechSites: $CF_PAGES_PROJECT\"
  }" | python3 -c "import sys,json; r=json.load(sys.stdin); print('Atualizado:', r['success'])"
```

### 5. Vincular o domínio customizado ao projeto CF Pages

```bash
curl -X POST \
  -H "Authorization: Bearer $CF_PAGES_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/accounts/$CF_ACCOUNT/pages/projects/$CF_PAGES_PROJECT/domains" \
  -d "{\"name\": \"$DOMINIO_COMPLETO\"}" \
  | python3 -c "import sys,json; r=json.load(sys.stdin); print('Domínio vinculado:', r['success'], '| Erros:', r.get('errors','[]'))"
```

### 6. Configurar redirect www → raiz (opcional)

```bash
# Adicionar CNAME para www se necessário
curl -X POST \
  -H "Authorization: Bearer $CF_DNS_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -d "{
    \"type\": \"CNAME\",
    \"name\": \"www.$SUBDOMINIO\",
    \"content\": \"$CF_PAGES_PROJECT.pages.dev\",
    \"ttl\": 1,
    \"proxied\": true
  }"
```

### 7. Verificar SSL e propagação

```bash
# Aguardar propagação (geralmente 1-5 minutos com Cloudflare proxy)
echo "Aguardando propagação DNS..."
sleep 60

# Verificar resposta HTTP
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" "https://$DOMINIO_COMPLETO")
echo "HTTP Status: $HTTP_CODE"   # Esperado: 200

# Verificar SSL
curl -vI "https://$DOMINIO_COMPLETO" 2>&1 | grep -E "(SSL|TLS|certificate|HTTP/)"

# Verificar DNS com dig
dig $DOMINIO_COMPLETO CNAME +short
```

### 8. Configurar SSL/TLS em modo Full (Strict) — se ainda não estiver

```bash
curl -X PATCH \
  -H "Authorization: Bearer $CF_DNS_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/ssl" \
  -d '{"value": "full"}' \
  | python3 -c "import sys,json; r=json.load(sys.stdin); print('SSL configurado:', r['success'])"
```

### 9. Listar todos os CNAMEs do domínio (auditoria)

```bash
curl -s \
  -H "Authorization: Bearer $CF_DNS_TOKEN" \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records?type=CNAME&per_page=100" \
  | python3 -c "
import sys, json
records = json.load(sys.stdin)['result']
print(f'Total registros CNAME: {len(records)}')
for r in records:
    proxy = '(proxied)' if r['proxied'] else '(DNS only)'
    print(f\"  {r['name']} → {r['content']} {proxy}\")
"
```

---

## Resultado Esperado

- Registro CNAME `$SUBDOMINIO.$DOMINIO_RAIZ → $CF_PAGES_PROJECT.pages.dev` criado com proxy ativo
- `https://$DOMINIO_COMPLETO` retorna HTTP 200
- SSL ativo (cadeado verde no browser)
- Domínio visível na aba "Custom Domains" do projeto CF Pages no dashboard

---

## Checklist de Validação

- [ ] Zone ID obtido com sucesso (não retornou "ERRO")
- [ ] CNAME criado ou atualizado sem erros
- [ ] Domínio vinculado ao projeto CF Pages (`success: true`)
- [ ] `curl -I https://$DOMINIO_COMPLETO` retorna `HTTP/2 200`
- [ ] `dig $DOMINIO_COMPLETO CNAME` retorna o CNAME correto
- [ ] Cadeado SSL verde no Chrome/Firefox
- [ ] SSL em modo Full ou Full (Strict)
- [ ] Redirect HTTP → HTTPS funcionando
- [ ] Nenhum erro de certificado no console do browser
